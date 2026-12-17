# 操作系统实践 A 期末综合实验报告

## 摘要

本报告面向学号 `2024302111427`、姓名杜浩源、班级 7班，在 RISC-V 64 教学操作系统上完成全学期系统架构综述、个性化参数检验、真实开发故障复盘、工程方法总结及 Lab7 本地文件系统故障排查。第 14 周领取的个人题单为 `F11`，属于 `L3 梯队`单核题，对应 `fs` 模块与 `lab6` 基线，运行约束为单核 `CPUS=1`。

当前稳定主干提交为 `e150d45`，位于分支 `main` 与标签 `lab6-submit`；纯源码交付包 `lab1-6-2024302111427.zip` 含 118 个文件，已完成洁净复建与同哈希磁盘校验。在稳定基线上，24 项仓库静态单测与 Lab1 至 Lab6 全量 QEMU 单核回归均以退出码 `0` 通过。

针对 `F11` 涉及的 `bget: no buffers` 与提交前断电文件半写两项表象，未改动基线下的高压力排查表明 `e150d45` 已内建完整防护。在隔离实验树中通过单变量受控注入可稳定复现两类失控机理并排除竞争解释，撤除临时注入后同负载与定向 LFU 断电对照均恢复通过。全文实验结论均基于单核 `-smp 1` 基线得出。

# 一、系统全栈架构总图与跨层贯通

## 1.1 全栈软件架构与演化脉络

在 QEMU `virt` 单核仿真平台之上，内核以 `-smp 1` 与现代 VirtIO 块设备模式运行，由最初 Lab0 的物理态裸机原型逐步演化为包含特权级隔离、Sv39 虚存管理、步长抢占调度、写时复制 COW 以及 WAL 写前日志持久化的五层软件系统，整体结构见图 1。

对照仓库既有机制图示可见三条清晰的演化脉络。存储路径由 Lab0 `01-echo-control-flow` 的控制台轮询与基础调用桩，发展为具备 VFS 分层抽象、11 槽 LFU 块缓存与 3 描述符异步 VirtIO DMA 唤醒链的持久化栈。内存路径由 `02-exec-state-snapshot` 的早期平坦内存映像，演进为高地址双页跳板、2 页无权 Guard 保护洞、位图二分分配器与全局引用计数驱动的 COW 内存池。调度与中断路径由 `03-timer-interrupt-journey` 的基础时钟抢占，扩展为集成 CLINT 节拍 `LAB2_TICK=3`、PLIC 外部中断、单核 `wait_lock → p->lock` 睡眠锁序以及防饥饿 `align_pass` 算法的步长调度器。

![图 1 RISC-V 教学内核全栈软件架构总图](../images/fig1-fullstack-arch.png)

内核态与用户态的地址空间及磁盘物理介质均受严格分区契约约束，关键布局列于表 1。内核态维持 `KERNBASE` `0x80000000` 至 `PHYSTOP` `0x88000000` 以及 CLINT `0x02000000`、PLIC `0x0c000000`、UART0 `0x10000000`、VIRTIO0 `0x10001000` 与热复位设备 `TEST_DEV` `0x100000` 的恒等映射。每个用户进程拥有独立 Sv39 页表，并在高虚拟地址映射共享跳板 `TRAMPOLINE` 与专属上下文页 `TRAPFRAME`，二者均不含 `PTE_U` 位，以物理隔离用户态对上下文的直接篡改。磁盘镜像 `fs.img` 固定 2000 块，每块 `1024 B`，经 `mkfs` 划分 44 块元数据与 1956 块数据区，开局预装 `sh`、`fstest`、`fsstress`、`crashtest` 等 23 个磁盘 ELF 程序并消耗前 233 块。

*表 1  实测 Sv39 页表映射契约与 `fs.img` 物理扇区布局*

| 地址或扇区范围 | 物理页框或扇区布局 | 权限与核心属性 | 依据与源码位置 |
| --- | --- | --- | --- |
| 低址分段<br/>`0x0 .. 0x5000` | `0x0` 代码、`0x1000` 数据、`0x2000..0x3fff` 空洞、`0x4000` 栈 | 代码 `r-xu`，数据/栈 `rw-u`；中间 2 页未映射 Guard | `DUMP-PAGETABLE`<br/>`proc.c:117` |
| 高址跳板<br/>`0x3fffffe000 ..` | `0x3fffffe000` `TRAPFRAME`<br/>`0x3ffffff000` `TRAMPOLINE` | `rw--` 与 `r-x-`，无 `PTE_U`；专供 `uservec`/`userret` 切表 | `memlayout.h:52,67`<br/>`vm.c:165,192`<br/>`proc.c:89-95` |
| 引导与超级块<br/>扇区 `0..1` | 扇区 `0` 引导区<br/>扇区 `1` 超级块 `0x10203040` | `size=2000`, `nblocks=1956`<br/>`ninodes=200`, `nlog=28` | `fs.h:14-25`<br/>`zip_verify.json` |
| 日志与元数据<br/>扇区 `2..43` | 日志 `2..29`（头 1 + 块 27）<br/>Inode `30..42` · 位图 `43` | `nmeta=44`；`crashfile` 为 inode #25 `blk=31`，首数据块 `233` | `mkfs` 输出<br/>`wal_torn` 实测 |

## 1.2 核心接口契约与跨层贯通链路

围绕陷入处理、虚拟内存、进程调度、写时复制与文件系统五个核心子系统，内核通过明确的调用原语与单调锁偏序维持跨层安全隔离，汇总于表 2。在单核基线下，自旋锁仅在持有阶段关闭本地中断并递增 `noff` 计数；长路径休眠严格遵循 `wait_lock → p->lock` 以及 `log.lock → ip->lock → bc.lock → b->lock → vdisk_lock` 的偏序规则，避免环路等待。

*表 2  内核五层核心子系统接口原语、锁偏序与职责边界*

| 子系统层次 | 核心暴露接口与原语 `defs.h` | 持锁条件与硬件隔离边界 |
| --- | --- | --- |
| 陷入与系统调用 | `uservec`, `userret`, `usertrap`<br/>`argint`, `argaddr`, `argstr`, `plicinit` | 进入 S-Mode 时屏蔽中断；凭 `TRAPFRAME` 保存 31 个通用寄存器与 `sepc` |
| 虚拟内存与物理页 | `kvminit`, `mappages`, `uvmalloc`<br/>`walkaddr`, `copyin`, `copyout`, `kalloc`, `kfree` | 启用 `SSTATUS_SUM` 后逐页查权跨界读写；`kfree` 清零后置 `0x5a` 毒化 |
| 进程控制与调度 | `proc_fork`, `proc_exec`, `scheduler`, `swtch`<br/>`proc_sleep`, `proc_wakeup`, `align_pass` | `sched` 仅持单把 `p->lock` 且 `noff=1`；`wait_lock → p->lock` 防掉唤醒 |
| 写时复制 COW | `uvmcopy`, `cow_alloc`, `kref_inc`, `kref_get`<br/>全局数组 `uint16 refcnt[32768]` | 严守 `cow_lock → kmem.lock`；复制完成后本核执行 `sfence.vma` 刷新 |
| 本地文件系统 | `filewrite`, `readi`, `writei`, `begin_op`<br/>`log_write`, `end_op`, `bread`, `bwrite`, `bpin` | 严守 `log.lock → ip->lock → bc.lock → b->lock → vdisk_lock` 偏序 |

上述接口通过两条纵贯硬件启动到用户态磁盘写盘的关键执行链完成贯通，如图 2 所示。加电后硬件进入 M 态 `_entry`（`entry.S:8-15`），仅放行 `hart 0` 建立 12 KiB 引导栈 `bootstack`（`start.c:12`）。随后 `start()` 开放 PMP 全地址空间、设定 `medeleg=0xffff` 委托并按 `LAB2_TICK=3` 初始化 CLINT 时钟，经 `mret` 切换进入 S 态 `main()`（`main.c:21`）。`main()` 打印学号横幅并初始化物理页池、11 槽块缓存、inode 表、VirtIO 磁盘队列及进程表，构造首进程 `init` 的 `forkret` 上下文。待 `scheduler()` 经 `swtch()` 切入 `forkret()`（`proc.c:141`），后者释放 `p->lock` 并开中断，调用 `fsinit(ROOTDEV)` 触发 `initlog()` 完成日志头读取与必要重放，对应课程说明书通用名称 `recover_from_log`。打开控制台描述符后，`proc_exec("/sh")` 从 `fs.img` 装载 `/sh` 并输出 `DUMP-PAGETABLE`，最终经 `userret()` 执行 `sret` 进入用户态呈现 `sh>`。

![图 2 跨层贯通控制与数据流](../images/fig2-crosslayer-flow.png)

进入多进程运行态后，父子进程借 `proc_fork()` 与 `uvmcopy()` 清除写位 `PTE_W`、置位 `PTE_COW` 并递增共享引用。当用户态向共享页面写入或发起 2048 B 文件写入时，数据流按以下六个阶段闭环推进。写共享页触发 `scause=15` 页故障后，`uservec` 切换上下文至 `usertrap()` 并调用 `cow_alloc()`：若 `refcnt==1` 就地恢复 `PTE_W`，否则申请新页拷贝 4 KiB 并执行 `sfence.vma`。系统调用 `ecall` 号 16 经 `sys_write()` 抵达 `filewrite()`（`file.c:152-190`），依 `OP_MAX_BLOCKS=8` 自动将写请求切分为单笔不超过 `2048 B` 的子事务。

进入日志层后，`begin_op()`（`log.c:14`）检查 `log.lh.n + (log.outstanding + 1) * OP_MAX_BLOCKS <= 8` 准入条件，`writei()` 通过 `copyin()` 读入用户缓冲，更新脏块后由 `log_write()` 首次记录并执行 `bpin(b)`。若 `bread()` 缓存失命中，则由 `virtio_disk_rw(b, 0)` 递交 3 描述符 DMA 链并调用 `proc_sleep(b, &disk.vdisk_lock)` 让渡 CPU，待 PLIC IRQ1 中断注入后由 `virtio_disk_intr()` 唤醒。最后 `end_op()` 在活跃计数归零时触发 `commit()`（`log.c:16`），依次写日志数据块、写非零提交头 `head(1)`、`install(0)` 写回原位盘块并解除 `bunpin(d)`，再清零日志头；`usertrapret()` 切回用户页表并借 `tf->a0` 返回写入字节数。

# 二、个性化参数全学期设计落点

学号 `2024302111427` 的全局学号宏及 Lab1 至 Lab6 共 15 个个性化参数合计 16 项宏定义，均收敛定义在 `code/kernel/course_sid.h` 第 5 至 21 行，并与 `course-config/student-parameters.txt` 严格一致。表 3 完整汇总各参数的取值逻辑、实现锚点、边界约束及跨模块协同关系。

*表 3  学号 `2024302111427` 全学期 16 项个性化参数设计落点与实测表现*

| 实验 | 参数宏与取值 | 课程公式与设计意图 | 内核源码位置 | 边界约束与实测表现 |
| --- | --- | --- | --- | --- |
| 全局 | `COURSE_SID`<br/>`2024302111427` | 学号唯一标识<br/>`mod 97 = 23` · `0x17` | `course_sid.h:5`<br/>`main.c:32`<br/>`console.c:18` | 打印 `OSLAB1 sid=2024302111427 mod97=0x17`；UART 节流 `19` |
| Lab1 | `LAB1_BANNER_PROTOCOL`<br/>`2` | 协议 2，横幅末尾附加 `mod 10000` 校验和 | `main.c:29-43` | 实测 `[chk=3981]`，与 `expect_banner.txt` 294 B 一致 |
| Lab1 | `LAB1_STACK_KB`<br/>`12` | M/S 阶段启动引导栈容量，单位 KiB | `entry.S:15`<br/>`start.c:12` | 开辟 12 KiB `bootstack`；每进程运行期内核栈仍固定 4 KiB |
| Lab2 | `LAB2_TICK`<br/>`3` | CLINT 定时器抢占周期系数 | `start.c:36`<br/>`trap.c:54,78` | 每 `3×10^6` 时钟周期抢占，支撑 `stride_test` 与 `bench` |
| Lab2 | `LAB2_BUF_SEMANTICS`<br/>`1` | `1` 表示字符流可读唤醒语义 | `console.c:157` | 非 `0` 分支按 `input_count > 0` 判定可读，支持无换行消费 |
| Lab2 | `LAB2_BUF_SIZE`<br/>`128` | UART 环形输入缓冲区容量，单位字节 | `console.c:24,136-144`<br/>`console.c:174` | 满覆写同步递减被覆盖换行符，保障高并发录入守恒 |
| Lab3 | `LAB3_ALLOC_ORDER`<br/>`2` | `2` 表示物理页位图二分中点优先搜索 | `kalloc.c:58` | 自 `free/2` 起步分配；自测输出可用总页 `free=32532` |
| Lab3 | `LAB3_GUARD_PAGES`<br/>`2` | 用户数据段与用户栈间无权保护空洞 | `proc.c:117`<br/>`vm.c:268` | `0x2000..0x3fff` 未映射；`sbrk` 上界扣除两页 |
| Lab3 | `LAB3_MEMCAP_DELTA`<br/>`3` | 可用物理页上限扣减保留页数 | `kalloc.c:43` | 内存顶部限为 `PHYSTOP - 3*PGSIZE`；`2023 chunks` OOM |
| Lab4 | `LAB4_POLICY_ID`<br/>`7` | 课程分配表中 `7` 对应步长调度 | `proc.c:122-139`<br/>`proc.c:423,456` | 实装 Stride 与 `align_pass`；实测 `stride_ratio=75:225` |
| Lab5 | `LAB5_REFCNT_SCHEME`<br/>`2` | 课程表标明页表扫描，采 `O(1)` 计数替代 | `kalloc.c:16,91`<br/>`vm.c:316` | 禁用 `SCHEME==0`，改用 64 KiB `uint16 refcnt[32768]` |
| Lab5 | `LAB5_COW_BUDGET`<br/>`195` | `128 + SID % 128 = 195` 次副本预算 | `vm.c:357-359` | `cowtest` 2 次触达 195 降级放行；`exec` 自动清零 |
| Lab5 | `LAB5_KILL_SEMANTICS`<br/>`1` | `1` 表示完成当前 COW 复制后再退出 | `trap.c:160-175` | 先执行 `cow_alloc`，再于 `usertrap` 尾部检出 `killed` |
| Lab6 | `LAB6_REPLACE_POLICY`<br/>`3` | `3` 表示最不经常使用置换策略 LFU | `bio.c:18-22` | 以最小 `freq, stamp` 替换；自测淘汰 `victim=1901` |
| Lab6 | `LAB6_BUF_SLOTS`<br/>`11` | 块缓存槽位容量，取自 `8..16` 区间 | `bio.c:8-18` · `log.c:8`<br/>`file.c:18` | 导出 `LOG_PIN_CAP=8` 并留 3 槽；旧宏 `NBUF=30` 未启用 |
| Lab6 | `LAB6_LOG_BLOCKS`<br/>`27` | WAL 磁盘日志区最大数据块数 | `log.c:8,13`<br/>`file.c:18` | `mkfs` 设 `nlog=28`（头 1 + 数据 27），`initlog` 强校验 |

跨模块参数协同形成了清晰的资源受限传播链条。`LAB6_BUF_SLOTS=11` 与 `LAB6_LOG_BLOCKS=27` 在 `log.c:8-9` 联合导出 `LOG_PIN_CAP = min(11 - 3, 27) = 8` 及单事务上限 `OP_MAX_BLOCKS = 8`，随即在 `file.c:164` 自动推导 `filewrite()` 写入切片阈值 `max = ((8 - 1 - 1 - 2) / 2) * 1024 = 2048 B`，确保高强度写入不侵占提交与安装必需的 3 个周转槽位。另一方面，对于 `LAB5_REFCNT_SCHEME=2`、`LAB4_POLICY_ID=7` 与 `LAB6_REPLACE_POLICY=3`，实现均结合单核确定性与无死锁需求直接实装核心策略及 `64 KiB` 全局 `refcnt[]` 数组，消除扫表并发环路并与自动化测试脚本保持兼容。

# 三、全学期 3 个真实疑难缺陷复盘

在 Lab2 至 Lab4 演进周期内，本仓库暴露并修复了三起具有典型隐蔽性的真实内核缺陷，对照汇总见表 4。以下均基于修复提交与其直接父提交，在独立只读源码快照上复现父提交故障并对照修复结果，梳理无 GDB 定位与防范规范。

## 3.1 Lab2 串口覆盖计数失衡与外设中断偏移

修复提交 `6ae700cb` 的父提交为 `8f4224c7`。在父提交上运行高密度串行测试 `bufstorm`，连续注入 4 行各 140 字节超限命令行后，控制台发生严重截断吞字，统计结果仅为 `BUFSTORM lines=4 bytes=327`。本应被覆写丢弃的多余字符残留于输入流中，随即被用户 Shell 误判为独立指令并诱发连环报错 `exec xxxxxx... failed`。

无 GDB 条件下借助串口比对与 `git show 6ae700cb` 审查，确认存在两重叠加根因。一方面，`console.c` 的中断接收函数 `consoleintr()` 在缓冲区满时推进读指针覆盖最旧字符，却未检查被覆盖字符是否为换行符并同步执行 `input_lines--`，导致换行计数膨胀与 `consoleread()` 提前返回；另一方面，`trap.c` `plicinit()` 初始化外部中断优先级时误写基址偏移 `+0`，遗漏了 `+ 4 * UART0_IRQ`，且 Sv39 页表切换锚点尚未借 `lab2.ld` 与 `trampoline_anchor.S` 对齐锁定。修复提交补全下列防护逻辑，重跑即输出 `BUFSTORM lines=4 bytes=512` 并洁净返回 `sh>`：

```c
// git show 6ae700cb -- code/kernel/console.c:130, trap.c:38
if (input_count == LAB2_BUF_SIZE) {
  char dropped = input_buf[input_r];
  if ((dropped == '\n' || dropped == '\r') && input_lines != 0)
    input_lines--;
}
volatile uint32 *priority = (volatile uint32 *)(PLIC_PRIORITY + 4 * UART0_IRQ);
```

该案例确立的工程规范为：同一环形缓冲区的写指针覆写与行数事件计数器必须构成严格守恒关系，任何越界覆写路径均不可遗漏事件状态回滚。

## 3.2 Lab3 页表事务回滚状态覆写与 fork 堆截断

在父提交 `67589efc` 上，常规 `64 KiB` 定长扩充测试 `memcap` 打印 `TEST-4 PASS: OOM returned error after 2025 chunks`，看似虚存分配与内存耗尽回收毫无异常。然而对提交 `313879c8` 的 `git diff` 逐行审计，涉及 7 个文件、69 行新增与 13 行删除，揭示出定长小步测试无法触及的四重隐蔽缺陷。

其一，`code/kernel/vm.c` 内层 `mappages()` 进出时无条件覆写全局变量 `map_track_active`，清除了外层 `uvmalloc()` 尚未提交的多页事务追踪上下文；其二，`MAP_TRACK_MAX` 上限仅 `128`，越界后静默丢弃后续新分配页表页记录；其三，异常分支 `bad:` 调用 `unmap_one` 时使用静态上限 `MAX_PHYS_PAGES` 而非实际已映射计数 `mapped + 1`，且 `walkaddr()` 缺少 `!(*pte & PTE_R)` 可读校验；其四，`proc_fork()` 仅复制父进程空间至 `stack_top`，导致父进程经 `sbrk()` 扩张的堆内存未能同步映射给子进程。正因 `64 KiB` 扩充恰好于末尾单页自清成功，才制造出零泄漏假象。修复引入外层独占所有权判定与按堆顶完整拷贝：

```c
// git show 313879c8 -- code/kernel/vm.c, code/kernel/proc.c
int owner = !map_track_active;              // 防止内层 mappages 清除外层追踪
if (!(*pte & PTE_R)) return 0;              // walkaddr 补齐可读权限校验
for (a = start; a < start + (uint64)(mapped + 1) * PGSIZE; a += PGSIZE)
  unmap_one(pagetable, a, 1);
if (uvmcopy(parent->pagetable, child->pagetable, parent->brk) < 0) ...
```

由此提炼的防范规范为：对齐边界的温和回归极易掩盖跨多级目录的事务状态破坏，页表分配事务必须强制校验所有权嵌套与越界 OOM 回滚闭环。

## 3.3 Lab4 扁平二进制入口错序与唤醒锁缺口

在父提交 `a657c134` 上运行调度策略热切换测例 `policychange` 时，进程启动即报错终止，串口输出 `FAIL: initial tickets rejected`，定位至 `user/policychange.c:11`。由于该阶段部分扁平测试映像从虚拟地址 `0x0` 原地起跳且未借助符号重定位引导，无 GDB 下直接对 `policychange.elf` 执行 `riscv64-unknown-elf-objdump -d`，证实 `0x0` 首地址的入口函数竟是子辅助函数 `<child>` 而非 `<main>`。

编译器优化在常规 `.text` 节重排了源码声明序，致使进入用户态后立即携随机栈寄存器落入子分支票数校验。同步排查内核路径还发现，`proc_wakeup()` 遍历扫描 `ptable` 并改写 `p->state` 与 `p->chan` 时未取得目标锁 `p->lock`，存在中断打断导致的唤醒丢失风险。修复提交 `be314e93` 重构链接段序与唤醒临界区后，重跑 60 秒内输出 `policy_before = 20:60`、`after = 60:20` 与 `PASS: policychange`：

```c
// git show be314e93 -- code/user/user-lab3.ld & code/kernel/proc.c
.text : { *(.text.aaa) *(.text .text.*) }   // 锚定 0x0000000000000000 <main>
acquire(&p->lock);                          // 保护 SLEEPING/chan 状态跃迁
if (p->state == SLEEPING && p->chan == chan) { p->state = RUNNABLE; p->chan = 0; align_pass(p); }
release(&p->lock);
```

由此确立两条工程规范：扁平无头加载二进制的入口布局须由链接脚本段规则硬性约束，任何进程状态字段的读写跃迁全程不可脱离对象持锁保护。

*表 4  全学期三项真实开发提交缺陷无 GDB 排查对照汇总*

| 阶段与提交 | 修复前异常表现 | 无 GDB 实证与根因 | 修复措施与结果 | 防范规范 |
| --- | --- | --- | --- | --- |
| Lab2 `6ae700cb`<br/>父 `8f4224c7` | `bufstorm` 截断为 `bytes=327`，残留字符触发 `exec failed` | 串口比对与 `git show`；覆写 `\n` 未减 `input_lines`；`plicinit` 漏偏移 | 补齐换行扣减、PLIC 偏移与链接锚点；实测 `bytes=512` | 环形缓冲写入、覆盖与行计数须严格守恒 |
| Lab3 `313879c8`<br/>父 `67589efc` | 跨 2 MiB 目录 OOM 泄漏；`fork` 丢失父堆 | `git diff` 核查；内层清除外层追踪，`fork` 遗漏 `parent->brk` | 引入 `owner` 判定、`MAP_TRACK_MAX=1024` 与按 `brk` 拷贝 | 页表事务须标记所有权并专项测越界扩容 |
| Lab4 `be314e93`<br/>父 `a657c134` | `policychange` 报 `initial tickets rejected` | `objdump -d` 实见 `0x0 <child>`；`proc_wakeup` 缺少 `p->lock` | `.text.aaa` 锚定 `<main>` 并补 `p->lock`；`20:60→60:20` PASS | 扁平入口由链接脚本钉死；状态切换须持锁 |

# 四、工程实践反思与取舍总结

## 4.1 Git 版本演化与故障定位体验

课程远程仓库 `https://github.com/hoyuand/2024302111427` 与本地主干 `main` 同步锁定在稳定基线 `e150d45`，远程 `origin` 为 `2024302111427.git`。仓库累计沉淀 44 次有效增量提交与 20 个可追溯标签，覆盖 `lab0`、`lab0-v2`、`lab0-submit` 至 `lab6-submit`；期间曾开辟 `codex/lab4` 特性分支隔离调度重构试验，验证稳定后平滑并入主干。

贯穿 15 周迭代与上述三次父子提交回溯的最大工程体会，在于细粒度可编译提交与只读历史快照回放的协同价值。只要每次机制增改后确保工作区洁净并绑定提交节点，出现复杂表象时无需通读全库，依据 `git show` 核对变更边界或借助 `git bisect` 对数级收敛问题引入节点，即可迅速锁定逻辑缺陷。进入 Lab7 后，仓库进一步执行主干只读维护、独立工作树注入复现宏，并使用 `git archive --format=zip` 净导 118 项纯源码交付包，如表 5 所示，杜绝调试代码与临时镜像污染提交版。

*表 5  仓库关键里程碑标签与分支演进记录*

| 里程碑阶段 | 标签与分支锚点 | 提交哈希与日期 | 核心架构演进内容 |
| --- | --- | --- | --- |
| Lab0 原型起步 | `lab0` | `3e297e8` · `2026-09-07` | 完成 `echo`、中断及 `exec` 状态三份机制图 |
| Lab1 物理引导 | `lab0-submit`, `lab1-submit` | `2556770` · `2026-09-21` | 确立 M/S 引导、12 KiB 栈与协议 2 横幅 `[chk=3981]` |
| Lab2 陷入串口 | `lab2-start`, `lab2-submit` | `43c675b` → `e2e1008`<br/>`2026-09-21` 至 `09-23` | 引入 `TRAMPOLINE` 切页、PLIC 偏移修正与 128 B 环形队列 |
| Lab3 虚存隔离 | `lab3-start`, `lab3-submit` | `313879c` · `2026-10-26` | 落地 Sv39 双页保护、位图二分分配与跨目录页表回滚 |
| Lab4 步长调度 | `codex/lab4`, `lab4-submit` | `be314e9` · `2026-10-26` | 独立分支隔离调度重构；锚定 `0x0 <main>`、Stride 与锁序 |
| Lab5 写时复制 | `lab5-start`, `lab5-submit` | `2b788cd` · `2026-11-15` | 引入 `refcnt[32768]` COW 共享与 195 次副本降级预算 |
| Lab6 日志存储 | `lab6-start`, `lab6-submit` | `e150d45` · `2026-11-26` | 合入现代 VirtIO-Blk v2、11 槽 LFU 与 `LOG_PIN_CAP=8` WAL |

## 4.2 单核基线与双核并发锁权衡

本教学内核基于课程单核约定构建，`CPUS=1`，维护唯一运行态指针 `current_proc` 与单一核心数组 `cpus[0]`。在此模型下，自旋锁 `acquire()` 与 `release()` 退化为关中断保护临界区与嵌套计数 `noff` 管理，工程复杂度主要集中在避免中断重入造成掉唤醒以及维持磁盘长休眠通道上的单调偏序锁纪律。若向双核 `CPUS=2` 扩展，现有诸多依赖单核互斥的结构都将转化为显式并发瓶颈或死锁风险，具体对比见表 6。权衡来看，单核设计以放弃多核并行吞吐为代价，换取页表与块缓存全局协调的低心智复杂度与强确定性。

*表 6  单核 `CPUS=1` 与双核 `CPUS=2` 并发锁的工程权衡*

| 设计维度 | 当前 `CPUS=1` 单核基线 | 迈向 `CPUS=2` 多核改造与开销 |
| --- | --- | --- |
| 调度与唤醒互斥 | `push_off` 关中断配合单 `ptable` 线性扫描，零总线自旋争用 | 须启用 RISC-V `amoswap` 原子自旋锁，拆建每核运行队列与均衡逻辑 |
| 页回收与 COW 同步 | `cow_lock → kmem.lock` 单核串行，拷贝后仅刷新本核 `sfence.vma` | 多核共享页表或 `refcnt` 时须配合核间中断 IPI 实施 TLB 击落 |
| 存储缓存与吞吐 | 唯一全局锁 `bc.lock` 与 `LOG_PIN_CAP=8` 串行事务，`outstanding=1` | 单锁配紧凑 11 槽易致锁等待与抖动，须拆哈希桶锁与每核视图 |

## 4.3 全系统回归验证与后续演进

基于稳定基线 `e150d45` 及据此导出的纯源码归档 `lab1-6-2024302111427.zip`，包大小 `128,374 B`，我们在 WSL2 环境通过 `make -C code -n qemu` 确认单核形态后完成全周期回归测试，结果汇总于表 7。由于 `code/tests/test_lab*_artifacts.py` 校验仓库根目录 `README.md` 与 `doc/` 文档完整性，24 项全仓库单测在完整代码库中运行 `0.054 s` 全数 `OK`；而在仅含 `code/` 的纯源码解压目录中主要验证构建、横幅比对与 `verify_lab6_qemu.py` 真实 VirtIO 磁盘验收，复建 `fs.img` 与基线哈希完全一致。

面向后续演进，系统有三处高价值优化方向：第一，为 `bio.c` 的单调无衰减 LFU 计数增设定期右移衰减位或引入 CLOCK-Pro，防止偶发高频块长期固化占槽；第二，将 `LAB6_BUF_SLOTS` 扩至 32 以上后在 `begin_op()` 开放组提交，使多个非冲突小写进程共享一次 `head(1)` 同步延迟；第三，将 `vm.c` 全局静态事务日志 `MAP_TRACK_MAX` 与局部页表保护绑定至进程地址空间或每核结构，为无锁化 SMP 扩展消除障碍。

*表 7  稳定基线 `e150d45` 与纯源码归档全系统回归验收汇总*

| 验证项目 | 执行命令与条件 | 关键实测结果 · 退出码均为 `0` |
| --- | --- | --- |
| 洁净构建与单测 | `make -C code clean / -j2 / fs.img`<br/>`check_expect.py` · `unittest discover` | 编译零警告；`fs.img` 2000 块哈希 `63b357b3...a516d03`；横幅 294 B `[chk=3981]`；24 项单测 `OK` `0.054 s` |
| Lab1–Lab3 回归 | `verify_lab1_qemu.py`<br/>`lab2-*.script` 4 组<br/>`lab3-smoke.script` | 双冷启动一致、`-d int` 无异常；4 组 Lab2 全通，`overflow bytes=397`、`spin` 抢占；`TEST-3a/3b` 与 `OOM 2023 chunks` PASS |
| Lab4–Lab5 回归 | `verify_lab4_qemu.py`<br/>`verify_lab5_qemu.py` 9 项测例 | `abi=10`、`sleep_wait=9021610`、`bench 10999`、`stride 75:225`、`policychange 20:60→60:20`；COW 9 项与预算 195 降级全过 |
| Lab6 与 ZIP 复建 | `verify_lab6_qemu.py` 与 `--selftests`<br/>`lab1-6-2024302111427.zip` 解压重编 | `fstest`、`fsstress`、`Stage 0–5` 全通；自测 `victim=1901, slots=11, pin-cap=8`；ZIP 118 文件同哈希且 QEMU `rc=0` |

# 五、故障排查分析报告（Lab7 · F11 · 单核题）

## 1. 故障现象与复现条件

依据个人题单 `students/2024302111427-F11.md` 与课程 V5 及提交规范，第 14 周领取题号为 `F11`，属于 `L3 梯队`单核题，面向 `fs` 子系统与 `lab6` 最低基线，固定单核 `CPUS=1` 排查两项关联表象。表象 A 为在小槽位学号配置下，`LAB6_BUF_SLOTS=11`、`LAB6_LOG_BLOCKS=27`、置换策略 `LAB6_REPLACE_POLICY=3` LFU，压力程序 `fsstress` 触发 `panic("bget: no buffers")`。表象 B 为在提交前 `Stage 1` 写日志半途或 `Stage 2` 日志写完但提交头未落盘时，`header.n == 0` 经 QEMU 热复位重启后，恢复入口 `log.c:13` 的 `initlog()` 合规放弃重放，却于 `cat crashfile` 读出新旧混杂的半写撕裂内容；此处 `initlog()` 对应课程通用名称 `recover_from_log`。

复现发生概率与触发命令方面，放开限流 `H-A2` 属并发敏感间歇崩溃，`f11probe multi` 触发 1/3 崩溃；取消吸收去重 `H-A3` 在高频覆写 `f11probe absorb` 下 3/3 必现；无 `bpin` 叠加 `6×10+3` 定向 LFU 高压 `H-B3` 在 `crashtest 1` 与 `crashtest 2` 后接 `cat crashfile` 时 4/4 必现半写撕裂。全部试验运行在本地 WSL2、Ubuntu 24.04.3 LTS、QEMU 8.2.2、`riscv64-unknown-elf-gcc 13.2.0` 与 GNU `objdump 2.42` 环境，经 `make -C code -n qemu` 确认所有实测保持单核 `-smp 1` 与现代 VirtIO 参数 `-global virtio-mmio.force-legacy=false`。稳定核查基于主干 `e150d45` 的独立磁盘镜像副本 `63b357b3...a516d03`，隔离复现仅在临时工作树使用默认关闭的 `#ifdef LAB7_REPRO_*` 与只读探针 `-DL7_TRACE_*`，与主干及归档 ZIP 完全物理隔离。

## 2. 定位过程与排除证据

排查遵循先验稳定基线、再做单变量对照并逐一排除竞争解释的流程。首先在未经任何修改的稳定提交 `e150d45` 上连续施加 5 轮 `fsstress`、12 文件高重复覆写 `f11probe absorb` 及 3 轮 10 并发混合读写 `f11probe conc`，结果全部 PASS，分别返回 `T1 PASS: concurrent rw + link/unlink consistent`、`F11PROBE-ABSORB PASS files=12` 与 `F11PROBE-CONC PASS workers=10`。挂载只读计数探针 `-DL7_TRACE_PRESSURE` 的对照组 `stable_probed` 观测显示，高压期间单事务固定块上限 `pins <= 4`，最低剩余空闲槽 `free >= 7`；每次 `commit()` 收尾后均稳态归零为 `L7 BCACHE[POST-COMMIT] slots=11 free=11 busy=0 dirty=0 refs=0`。由此确证稳定基线 `e150d45` 已内建防呆保护并拦截 F11 故障；以下借助隔离树受控注入验证防护链路有效性并排除误判假设。

针对表象 A `bget: no buffers`，设立三项候选解释并以单变量实验裁定，汇总于表 8。假设 `H-A1` 怀疑缓存槽位总量 11 本身不足。实测表明 `stable_probed` 在保留限流前提下，`fsstress` 3/3、`f11probe absorb` 与 6 写 2 读 `f11probe multi` 全部零错通过且提交后 `refs` 归零，据此排除 `H-A1`。

假设 `H-A2` 注入 `LAB7_REPRO_UNTHROTTLED_CAP`，将 `LOG_PIN_CAP` 放宽至 27 且 `OP_MAX_BLOCKS=10`。单线程主导的 `fsstress` 3/3 仍偶发通过，但并发写 `f11probe multi` 第 1 轮在事务 `seq=14` 聚集 11 个独立未重块，`n=11, pins=11, absorbed=17, cap=27`，占满全部 11 槽 `blk=32, 43, 280, 281, 275, 277, 278, 274, 31, 276, 279` 且 `free=0`，随后日志写盘调用 `bread()` 立即崩溃于 `panic: bget: no buffers`；第 2、3 轮因调度交织未凑足 11 块而未崩，体现了并发间歇崩溃特征。

假设 `H-A3` 开启 `LAB7_REPRO_DUP_BPIN`，取消 `log_write()` 的同块吸收去重并直接重复 `bpin(b)`。浅层重复较低的 `fsstress` 3/3 仍未崩出，但高频复写 `f11probe absorb` 3 轮 100% 崩溃：自 `seq=1` `free=10, refs=2` 起逐轮泄漏引用至 `seq=16` 后榨干周转槽，耗尽瞬时 `refs=21, free=0`，其中 `SLOT[8] blk=31` 单块累积 `ref=11`，触发 `panic: bget: no buffers`。

在崩溃组 `multi_r1` 计 438 行中断日志与 94 次 `async=0`，以及 `absorb_r1` 的 QEMU `-d int` 跟踪中，崩溃前所有同步陷入均为正常系统调用 `cause=0x0000000000000008` `user_ecall`，无缺页或非法访存硬件异常 EPC。用对应构建镜像配合 `objdump -d` 与 `addr2line` 反查唯一调用指令 `0x8000315c: jal <panic>`，在临时树定位至 `bget()` 第 47 行及内联调用方 `bread()` 第 60 行，严格对应稳定归档源码 `code/kernel/bio.c:23` 与 `bio.c:32`。撤除故障宏恢复防护后，`pressure_restored` 组 6/6 全通且提交后计数稳定归零。

*表 8  表象 A 单变量对照组复现与反查实证*

| 对照组 | 单变量实验条件 | `fsstress` | `absorb` | `multi` | 核心串口观测与反查判据 |
| --- | --- | :---: | :---: | :---: | --- |
| `stable_probed` | 稳定基线 `e150d45` 加只读计数 | 3/3 PASS | PASS<br/>12 文件 | PASS<br/>6w+2r | `pins <= 4`；提交后 `free=11, refs=0`，排除 `H-A1` |
| `repro_unthrottled_cap` | `LOG_PIN_CAP=27`<br/>`OP_MAX=10` | 3/3 PASS | — | 1/3 崩溃 | `seq=14`: `n=11, pins=11`，全 11 槽占满，`0x8000315c` `bio.c:23` 崩溃 |
| `repro_dup_bpin` | 取消吸收去重并重复 `bpin` | 3/3 PASS | 3/3 崩溃 | — | `refs` 泄漏至 21，`blk=31 ref=11`，`0x8000315c` 必崩 |
| `pressure_restored` | 撤销故障宏并恢复基线保护 | — | 3/3 PASS | 3/3 PASS | 6/6 全通，提交后引用与脏标记稳态归零 |

针对表象 B `Stage 1/2` 提交前热复位数据撕裂，在独立拷贝的磁盘副本上检验三项竞争解释并实施离线块解析，结果见表 9。首先排除 `H-B1` 即日志写顺序颠倒：注入 `LAB7_REPRO_EARLY_HEAD` 提前写非零提交头 `head(1)` 后，重启时 `initlog()` 误读 `header.n=2` 并重放未落盘日志至 `blk=233` 与 `blk=31`，破坏 `dinode.type` 致使 `cat crashfile` 报错 `panic: ilock: no type` 且 `size=0`，与表象 B 不符。

其次排除 `H-B2` 即仅去除 `bpin` 即可自然撕裂：开启 `LAB7_REPRO_UNPINNED_WAL` 后在无额外干扰及 4 轮 12 块顺序泛扫下执行 `Stage 1/2` 断电，12 组复测重启头均为 `header.n=0` 且 `cat crashfile` 全数维持完好旧值 `OLD-CONTENT` 12 B。追踪访问频次发现，新写块 `blk=233` 在流程中已达 `freq >= 2`，而浅扫冷块初值仅有 `freq=1`，致使 LFU 淘汰器仅轮替冷块而令温脏块巧合留存至断电。

最终由 `H-B3` 完成真实复现闭环。在维持 `LAB7_REPRO_UNPINNED_WAL` 条件下，于写日志后、提交头前由用户态高频读取 6 个常驻块各 10 轮以抬高 `freq >= 10`，再以 3 个冷块循环冲刷剩余槽位。串口立即捕获 `L7 EVICT-DIRTY blk=233 freq=1` 与 `L7 BWRITE-HOME blk=233`，证明低频脏数据块在提交前被提前刷回原位，而高频元数据块 `blk=31` 仍滞留缓存随复位丢失。重启时 `initlog()` 打印 `WAL recover header.n=0` 放弃重放，读取 `cat crashfile` 却精准输出截断半写内容：`Stage 1` 2/2 读出 `STAGE-1-COMM`，`Stage 2` 2/2 读出 `STAGE-2-COMM`，长度均为 12 B，十六进制分别为 `53544147452d312d434f4d4d` 与 `53544147452d322d434f4d4d`。离线解析实锤 `inode #25` 的 `blk=31` 磁盘 `size` 滞留旧值 `12`，而 `blk=233` 前缀已被覆写为 `STAGE-X-COMMITTED`。作为阳性对照，`Stage 3` 断电 2/2 完整恢复 18 B `STAGE-3-COMMITTED`；恢复原生 `bpin` 后于同等高压下 `Stage 1/2` 四次复位全数维持 `OLD-CONTENT`。

*表 9  表象 B 提交前复位撕裂竞争假设对照与离线磁盘检验*

| 对照组 · Stage 1/2 | `bpin` 与 LFU 压力 | 重启日志头 | `cat crashfile` 实测 | 离线原块检验与结论 |
| --- | --- | :---: | --- | --- |
| `repro_early_head` | 有 `bpin` · `head(1)` 提前 | `header.n=2` | `panic: ilock: no type` | `size=0, type=0`，与表象 B 不符，排除 `H-B1` |
| `repro_unpinned_wal`<br/>1 至 4 轮泛扫 | 无 `bpin` · 浅轮顺序扫 | `header.n=0` | `OLD-CONTENT`<br/>12 B · 12/12 | `blk=233` 受 LFU 频次保护未落盘，排除 `H-B2` |
| `repro_unpinned_wal_torn` | 无 `bpin` · `6×10+3` 高压 | `header.n=0` | `STAGE-1-COMM` 2/2<br/>`STAGE-2-COMM` 2/2 | `inode.size=12` 配新数据块 `blk=233`，证实 `H-B3` |
| `wal_restored_torn` | 恢复原生 `bpin`<br/>同 `6×10+3` 高压 | `header.n=0` | `OLD-CONTENT`<br/>12 B · 4/4 | 阻断提前刷盘；`Stage 3` 阳性组 2/2 全通 |

以下摘录本人实测串口、`-d int`、`objdump -d` 及 `addr2line` 原样关键输出，供逐项复核上述排除与确认结论：

```text
# stable_probed/multi_r1 (基线 e150d45 + 只读计数)
L7 BCACHE[POST-COMMIT] slots=11 free=11 busy=0 dirty=0 refs=0 reads=18 writes=8
# repro_unthrottled_cap/multi_r1 (H-A2: LOG_PIN_CAP=27, OP_MAX_BLOCKS=10)
L7 COMMIT-PRE seq=14 n=11 pins=11 absorbed=17 cap=27
L7 BCACHE[NO-BUFFERS] slots=11 free=0 busy=11 dirty=11 refs=11 reads=182 writes=162
panic: bget: no buffers
# repro_dup_bpin/absorb_r1 (H-A3: 取消吸收去重并重复 bpin)
L7 COMMIT-PRE seq=1 n=3 pins=5 absorbed=2 cap=8
L7 BCACHE[NO-BUFFERS] slots=11 free=0 busy=11 dirty=3 refs=21 reads=84 writes=120
L7 SLOT[8] dev=1 blk=31 ref=11 dirty=1 valid=1 freq=125
panic: bget: no buffers
# objdump -d + addr2line -e kernel/kernel 0x8000315c (隔离树 -> 归档 bio.c:23, 32)
8000315c: 5aa020ef jal 80005706 <panic>  =>  bget bio.c:47 / bread bio.c:60
# repro_early_head/stage1_r1 (排除 H-B1) | repro_unpinned_wal_torn/stage1_r1 (证实 H-B3)
WAL recover header.n=2  /  panic: ilock: no type
L7 EVICT-DIRTY blk=233 freq=1  ->  L7 BWRITE-HOME blk=233  ->  WAL recover header.n=0  ->  STAGE-1-COMM
# wal_restored_torn/stage1_r1 & stage3_r1 (恢复原生 bpin 后同条件 6x10+3 高压)
WAL recover header.n=0  ->  OLD-CONTENT   |   WAL recover header.n=2  ->  STAGE-3-COMMITTED
```

## 3. 根本原因与因果推导

F11 两项故障本质上是小槽位缓存池与 WAL 事务隔离不变量在容量边界与提交时序两条路径上的破坏结果，涉及三类正确性条件：缓冲区预留边界不变式、引用计数守恒不变式以及 WAL 提交前禁止偷写 Steal-forbidden 崩溃一致性不变式。就缓存预算守恒而言，一次提交 `commit()` 与重启重放 `install()` 在最坏步骤须保证除已固定脏块外尚有 3 个非固定周转槽，用于同时周转日志头块 `log.start`、目标日志槽 `log.start+1+i` 以及原位盘块或间接索引查找。依据学号 `LAB6_BUF_SLOTS=11` 与 `LAB6_LOG_BLOCKS=27`，`code/kernel/log.c:8` 严格限定事务总固定槽上界：

$$LOG_PIN_CAP = min(LAB6_BUF_SLOTS − 3, LAB6_LOG_BLOCKS) = min(11 − 3, 27) = 8$$

由此可按时间因果顺序推导出表象 A 的两条失效链。若放开准入限流 `UNTHROTTLED_CAP`，`begin_op()` 在 `log.c:14` 未约束事务块数小于 8；当并发写单次聚集 11 个不重复脏块并全部 `bpin(b)` 时，全池 11 槽均满足 `refcnt >= 1`。待 `commit()` 调用 `bread(log.start+1)` 进入 `bget()`，`bio.c:18-23` 扫描全部 11 槽寻找 `refcnt==0` 牺牲品失败，直接在 `bio.c:23` 触发 `panic("bget: no buffers")`。若移除吸收去重判定 `DUP_BPIN`，即便表面满足 `LOG_PIN_CAP=8`，对热块 `blk=31` 在同一事务写 `k` 次会执行 `k` 次 `bpin(b)`，而 `install(0)` 仅对去重后的 `log.lh.block[]` 配对一次 `bunpin(d)`，每笔净泄漏 `k - 1` 个孤儿引用。连续提交至 `seq=1..16` 后空闲槽跌至 0、残余引用攀升至 21 且 `blk=31` 独占 `ref=11`，下一笔 `bread()` 同样崩于 `bio.c:23`，快照与演化曲线见图 3 与图 4。

![图 3 缓存槽位预算分配与两条耗尽故障下的实测槽位快照](../images/fig4a-f11-bcache-slots.png)

![图 4 DUP_BPIN 故障注入与稳定基线的空闲槽衰减及引用泄漏曲线](../images/fig4b-f11-leak-curve.png)

对于表象 B，WAL 持久化依赖提交点生效前禁止脏缓存块回写磁盘原位的不变量，时序对照见图 5。在 `commit()` 执行 `head(1)` 将非零提交数写入扇区 2 前，`writei()` 修改的缓冲块应锚定在内存等待先复制至日志区。取消 `bpin(b)` 后，`brelse()` 令各修改块 `refcnt` 回落为 0；混合写路径中新建数据块 `blk=233` 的历史频次仅为 `freq=1`，而包含目录项与 `dinode.size` 的元数据块 `blk=31` 因多次路径遍历拥有更高频次。当提交前遭遇工作集热点访问挤占缓存，`bget()` 按最小 `freq, stamp` 选择 `refcnt==0` 牺牲块时，必然跨越高频 `blk=31` 而选中低频脏块 `blk=233` 并提前 `bwrite(v)` 写回原位，造成磁盘状态分裂为新数据块与旧 `size=12` 元数据块。此后于 `Stage 1` 或 `Stage 2` 掉电，重启 `initlog()` 见 `header.n==0` 跳过恢复，上层按旧长度截取新块前 12 字节，必然输出 `STAGE-1-COMM` 或 `STAGE-2-COMM`。

![图 5 WAL 四步提交时序与 Stage 0–5 断电分界对照图](../images/fig3-f11-wal-timeline.png)

## 4. 修复方案与设计权衡

经对照纯源码归档 `lab1-6-2024302111427.zip` 与主干提交 `e150d45` 核查，本人稳定代码已完整部署上述防呆保护机制，主干无需新增补丁，全部临时探针与故障注入均已剥离且 `git status` 洁净。核心防护锚点汇总于表 10：通过 `log.c:8-9, 14` 与 `file.c:18, 164` 导出 `LOG_PIN_CAP=8` 与 `2048 B` 写入切片，借 `begin_op()` 阻断超预算并保底留存 3 个周转槽；由 `log_write(b)` 在 `log.c:15` 扫描去重合并吸收并仅对新块执行一次 `bpin(b)`，既防引用泄漏又锁定未提交脏块；延迟至 `install(0)` 原位刷盘后配对 `bunpin(d)`，并在冷启动恢复入口 `install(1)` 中借 `if (!recovering)` 绕过解引用，避免 `panic("bunpin count")`。

*表 10  稳定基线 `e150d45` 内建防护源码清单*

| 防护机制 | 归档源码精确位置 | 关键实现与不变式保护作用 |
| --- | --- | --- |
| 事务限流与周转槽 | `log.c:8-9, 14`<br/>`file.c:18, 164` | 导出 `LOG_PIN_CAP=8` 与 2048 B 切分；`begin_op` 保底留存 3 个周转槽 |
| 吸收写引用守恒 | `log.c:15` · `log_write` | 扫描 `log.lh.block[]` 命中即跳过登记，仅新入块调用 1 次 `bpin` |
| 锁死未提交写回 | `log.c:15, 12`<br/>`bio.c:18-28` | 提交前 `refcnt >= 1` 阻断驱逐；延迟至 `install(0)` 落盘后方解 `pin` |
| 恢复态解 pin 防护 | `log.c:12-13` · `install` | 上电恢复调用 `install(1)` 时以 `if (!recovering)` 绕过 `bunpin` |

下列短片段摘自归档包 `lab1-6-2024302111427.zip` 中对应的核心防护行，可逐行核对：

```c
// code/kernel/log.c:8, 12, 14-15 & code/kernel/bio.c:19, 23, 25-27
#define LOG_PIN_CAP ((LAB6_BUF_SLOTS-3<LAB6_LOG_BLOCKS)?LAB6_BUF_SLOTS-3:LAB6_LOG_BLOCKS)
if (!recovering) bunpin(d);                  // log.c:12 install() 跳过恢复态解 pin
while (log.committing || log.lh.n+(log.outstanding+1)*OP_MAX_BLOCKS>LOG_PIN_CAP)
  sleep(&log, &log.lock);                    // log.c:14 begin_op() 预留 3 周转槽
if (i==log.lh.n) { log.lh.block[i]=b->blockno; log.lh.n++; bpin(b); } // log.c:15
if (b->refcnt) continue;                     // bio.c:19 跳过已固定槽位，禁偷写
if (!v) panic("bget: no buffers");           // bio.c:23 预留边界破坏时触发
if (v->valid && v->dirty) { release(&bc.lock); acquiresleep(&v->lock); bwrite(v);
  releasesleep(&v->lock); acquire(&bc.lock); v->refcnt--; release(&bc.lock); goto retry; }
```

就设计权衡而言，上述防护全程在单向加锁序 `log.lock → ip->lock → bc.lock → vdisk_lock` 下运行，且 `bio.c:26` 在持有睡眠锁 `b->lock` 回写前先行释放 `bc.lock`，在单核调度下零死锁隐患。相较放开并发上限扩容多槽或维护影子副本表，当前方案选择以同刻最多 1 笔活跃写事务、单次限片 `2048 B` 换取 11 槽小缓存下的确定性零耗尽与零提交前撕裂，虽牺牲多写并发吞吐并保留无衰减 `freq` 对热块驻留的倾向，却精确契合 `course_sid.h` 的低内存边界。

## 5. 回归测试验证

撤除隔离树临时故障开关并切换回洁净主干 `e150d45` 后，我们在相同单核 QEMU `virt` 环境下使用独立复制镜像副本完成回归对照与纯源码归档再构建验收，结果汇总于表 11。恢复防护后的 `pressure_restored` 组在此前触发崩溃的两套压力负载下连续 6/6 通过，提交收尾恒定回归 `free=11, refs=0`。在完全一致的 `6×10+3` 高压定向 LFU 复位下，`wal_restored_torn` 组 `Stage 1` 与 `Stage 2` 共 4/4 维持 `header.n=0` 并读出完好 `OLD-CONTENT`，`Stage 3` 阳性组 2/2 恢复 `STAGE-3-COMMITTED`。

主干 `-DLAB6_SELFTEST` 自测全部通过；从洁净目录解压不含任何 `LAB7_REPRO` 宏的纯源码档案 `lab1-6-2024302111427.zip` 共 118 个文件，重新编译零警告，生成 `fs.img` 哈希与基线 `63b357b3...a516d03` 完全一致，并一次性通过 `check_expect.py` 与 `verify_lab6_qemu.py`，退出码均为 `0`。前序核心回归亦全部通过：`cowpair` 实测 `copies delta = 2`、`bench` 实测 `avg_fork_wait = 10999`、控制台交互 `lab2-*.script` 四组失败 0 条。遵照 `entry.S:26-29` 从核停在 `wfi` 与 `Makefile:94` 固定 `-smp 1` 的单核基线现实，全部结论仅针对 `CPUS=1` 条件，不申请双核 `-smp 2` 加分，也不外推声明多核支持。

*表 11  Lab7 F11 恢复基线保护与纯源码归档回归验证汇总*

| 回归阶段 | 测试负载与运行条件 | 连续轮数 | 实测对照结果与状态 |
| --- | --- | :---: | --- |
| 原生基线混合压测<br/>`e150d45` | `fsstress`×5 · `absorb`<br/>`conc`×3 · 6 写 4 读 | 9 组执行 | 9/9 PASS，零 `panic`；`CONC PASS workers=10` |
| Lab6 核心机制自测 | `-DLAB6_SELFTEST`<br/>`verify_lab6_qemu.py`<br/>`--selftests` | 全套自测<br/>Stage 0–5 | `KREF`、`BIO victim=1901, slots=11`、`LOG pin-cap=8` 全过 |
| 压力注入撤销对照<br/>`pressure_restored` | 恢复 `LOG_PIN_CAP=8` 与吸收去重<br/>重跑 `absorb` 与 `multi` | 各 3 轮<br/>共 6 轮 | 6/6 PASS，注入前曾 1/3 与 3/3 崩溃；收尾 `free=11, refs=0` |
| WAL 注入撤销对照<br/>`wal_restored_torn` | 恢复 `bpin` 与 `bunpin`<br/>施加同条件 `6×10+3` LFU 高压 | Stage 1×2<br/>2×2 · 3×2 | Stage 1/2 4/4 保持 `OLD-CONTENT` 12 B；Stage 3 2/2 恢复 18 B 新值 |
| 纯源码 ZIP 解压重验 | 解压 118 文件洁净重编<br/>`check_expect.py`<br/>`verify_lab6_qemu.py` | 1 轮端到端 | 编译零警告；`fs.img` 同哈希；Stage 0–5 全 PASS `rc=0` |

## 真实性承诺与签名

本人承诺：本报告及配套源码归档包均由本人独立完成，所述源码行号、学号参数、故障日志与回归测试数据真实可核对，未复制他人代码或运行记录。

本人签名：[本人电子签名见正式提交 PDF]    日期：2026 年 12 月 17 日
