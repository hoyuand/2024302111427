# 2024302111427

操作系统实践 A 课程仓库（学号 `2024302111427` · 姓名：杜浩源 · 班级：`7班`）。基于课程 RISC-V 64 教学内核框架完成 Lab0–Lab6 实现与 Lab7（`F11` 单核）排查及期末综合实验报告。

GitHub 仓库：<https://github.com/hoyuand/2024302111427>（克隆地址：`https://github.com/hoyuand/2024302111427.git`）。

## 竞赛获奖与验收说明

> [!NOTE]
> 本人曾参加 2026 年全国大学生计算机系统能力大赛操作系统设计赛 OS 内核实现赛道，有幸晋级全国总决赛并获优胜奖。
>
> 此前已向任课老师汇报并承蒙老师指导与同意：本学期免去各次 Lab 的现场验收环节（按验收通过计入实验成绩），其余平时作业、各 Lab 代码提交、期末考试及《操作系统实践 A》期末综合实验报告均照常认真完成。因此，本人谨按常规选课学生规范准备并提交本报告与纯源码归档，不另行撰写《竞赛获奖作品折抵实验报告》，敬请老师审阅指正。

## 仓库导航

| 目录 | 内容 | 审计入口 |
|---|---|---|
| [`doc/lab7/`](doc/lab7/) | **期末综合交付**：正式 PDF、纯源码 ZIP、Markdown 主报告、图表与实测证据 | [`doc/lab7/README.md`](doc/lab7/README.md) |
| [`code/`](code/) | 内核源码、构建文件、测试脚本和运行工具（锁定 `e150d45`） | [`code/kernel/`](code/kernel/)、[`code/tests/`](code/tests/)、[`code/tools/`](code/tools/) |
| [`course-config/`](course-config/) | 课程说明、个人参数与各轮规范对照 | [`course-config/README.md`](course-config/README.md) |
| [`doc/`](doc/) | Lab0–Lab7 全部实验报告、截图与图示 | [`doc/README.md`](doc/README.md) |

## 期末提交与审计入口

| 项目 | 路径或锚点 | 说明 |
|---|---|---|
| 正式 PDF 报告 | [`2024302111427-杜浩源-操作系统实践A期末综合实验报告.pdf`](doc/lab7/2024302111427-杜浩源-操作系统实践A期末综合实验报告.pdf) | 14 页（纯黑白顶会 booktabs 正文/表格 + 10 张科研风图表；第 2–9 页为第一至四部分，第 10–14 页为第五部分及签名承诺），`5,081,233 B`，SHA-256 `e5d9084e7e793fa6503bef85750fc17bc80ff649f649e9f7335b78287304573c` |
| 纯源码归档包 | [`lab1-6-2024302111427.zip`](doc/lab7/lab1-6-2024302111427.zip) | 由 `lab1-6-final`（`e150d45`）导出，118 项纯源码，`128,374 B`，SHA-256 `b8eda0b8b61bb2fa66f566ad4ada15134cafb95a2be58502c5d8855cccd1ab75` |
| 可读报告源 | [`doc/lab7/docs/lab7-experiment-report.md`](doc/lab7/docs/lab7-experiment-report.md) | 与正式 PDF 同源，便于检索和比对 |
| 实测证据索引 | [`doc/lab7/evidence/evidence-index.md`](doc/lab7/evidence/evidence-index.md) | 环境、单测、`addr2line` 反查、F11 压力/WAL 对照与行号索引 |
| 规范对照表 | [`course-config/lab7-v5-requirements.md`](course-config/lab7-v5-requirements.md) | Lab7 V5 与《操作系统实践 A》最新提交规范逐项映射（截止 `2026-12-30 22:05`） |
| 源码基线标签 | `lab6` / `lab6-submit` / `lab1-6-final` | 固定于 `e150d4511bbd069034cbbdbff9105b0c1d629302`；`code/` 无临时 `LAB7_REPRO` 残留 |

## 实验完成情况

| 实验 | 核心内容 | 报告与材料 | 归档标签 |
|---|---|---|---|
| Lab0 | 代码阅读、环境自检与 `echo`/`exec`/时钟中断三张机制图 | [`doc/lab0/`](doc/lab0/) | `lab0`、`lab0-v2`、`lab0-submit` |
| Lab1 | 启动汇编、M→S 切换、PMP、UART、`printf` 与个性化 banner | [`doc/lab1/`](doc/lab1/) | `lab1`、`lab1-submit` |
| Lab2 | U/S 陷入、系统调用、UART 环形缓冲、内嵌程序与最小进程生命周期 | [`doc/lab2/`](doc/lab2/) | `lab2-start`、`lab2`、`lab2-submit` |
| Lab3 | 位图物理页分配、Sv39 页表、`copyin`/`copyout`、`sbrk`、`fork`/`exec` 与 OOM 测试 | [`doc/lab3/`](doc/lab3/) | `lab3-start`、`lab3`、`lab3-submit` |
| Lab4 | 上下文切换、每进程锁、`sleep`/`wakeup` 与步长调度（`stride`） | [`doc/lab4/`](doc/lab4/) | `lab4-start`、`lab4`、`lab4-submit` |
| Lab5 | COW `fork`、引用计数、副本预算与 `exec` 参数栈 | [`doc/lab5/`](doc/lab5/) | `lab5-start`、`lab5`、`lab5-submit` |
| Lab6 | 磁盘 ELF 加载、11 槽 LFU 缓存、WAL 与六阶段恢复 | [`doc/lab6/`](doc/lab6/README.md) | `lab6-start`、`lab6`、`lab6-submit`、`lab1-6-final` |
| Lab7 | `F11`（`L3 梯队` · `fs` · 单核 `CPUS=1`）排查与期末综合实验报告 | [`doc/lab7/`](doc/lab7/README.md) | `main`（无新增内核改动） |

各实验目录统一包含索引 `README.md`、`images/` 图示与截图、`docs/` 中文主报告。

## 常用复核命令

在 WSL2 中从仓库根目录执行：

```bash
# 1. 校验纯源码基线未被修改
git diff lab1-6-final -- code .gitignore .gitattributes
git diff --check

# 2. 构建内核与镜像，验证 banner、全仓库 24 项单测与 Lab6 QEMU 回归
make -C code clean && make -C code -j2 && make -C code fs.img
python3 code/check_expect.py 2024302111427 code/expect_banner.txt
python3 -m unittest discover -s code/tests -p 'test_*.py' -v
python3 code/tests/verify_lab6_qemu.py
```

缓存与日志自测需在独立工作树执行 `make -C code clean && make -C code EXTRA_CFLAGS=-DLAB6_SELFTEST` 后运行 `python3 code/tests/verify_lab6_qemu.py --selftests`；Lab1–Lab5 的单步回归命令与历史说明见各对应实验报告（如 [`doc/lab6/README.md`](doc/lab6/README.md) 与 [`doc/lab7/evidence/evidence-index.md`](doc/lab7/evidence/evidence-index.md)）。
