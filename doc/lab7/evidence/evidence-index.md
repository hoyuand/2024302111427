# Lab7 实测验证证据索引（F11 单核）

- **学号 / 姓名 / 班级**：`2024302111427` / 杜浩源 / `7班`
- **个人题单**：`F11`（`L3 梯队`单核题 · 模块 `fs` · 最低基线 `lab6` · 单核 `CPUS=1`）
- **稳定源码基线**：`e150d4511bbd069034cbbdbff9105b0c1d629302`（`lab6` / `lab6-submit` / `lab1-6-final`）
- **正式 PDF 报告**：[`2024302111427-杜浩源-操作系统实践A期末综合实验报告.pdf`](../2024302111427-杜浩源-操作系统实践A期末综合实验报告.pdf)（14 页，`5,081,233 B`，SHA-256: `e5d9084e7e793fa6503bef85750fc17bc80ff649f649e9f7335b78287304573c`）
- **纯源码交付包**：[`lab1-6-2024302111427.zip`](../lab1-6-2024302111427.zip)（118 项，`128,374 B`，SHA-256: `b8eda0b8b61bb2fa66f566ad4ada15134cafb95a2be58502c5d8855cccd1ab75`）
- **源码行号校验基准**：[`source_line_index.txt`](source_line_index.txt)（对应提交 `e150d45` 稳定内核与 `mkfs` 行号索引）

> 注：为保持 Git 仓库轻量且无二进制磁盘映像（`.img`）及大容量汇编转储污染，本目录收入结构化实测摘要、校验清单与行号索引；完整大体积 `.img` 与 `-d int` 原始轨迹保留于本地交付证据工作目录，可按 [`docs/lab7-experiment-report.md`](../docs/lab7-experiment-report.md) 所示单变量方法在隔离工作树重现。

| 证据类别 | 仓库归档文件 | 覆盖实验与关键实测结论 |
|---|---|---|
| 基线环境与提交锚点 | [`environment.txt`](environment.txt)、[`commit.txt`](commit.txt)、[`qemu-command.txt`](qemu-command.txt) | WSL2 `6.6.87.2`、QEMU `8.2.2`（`-smp 1` 与现代 VirtIO）、GCC `13.2.0`、`HEAD`/`lab6-submit` 锚定 `e150d45` |
| 构建、Banner 与单测 | [`build-sha256.txt`](build-sha256.txt)、[`banner.txt`](banner.txt)、[`unit.txt`](unit.txt) | `-Wall -Werror` 零警告；`fs.img` `2000×1024 B` SHA-256 `63b357b3...a516d03`；Banner `294 B [chk=3981]`；24 项单测 `0.054 s` 全 PASS |
| 纯源码 ZIP 解压重验 | [`zip_verify.json`](zip_verify.json) | `lab1-6-2024302111427.zip`（118 项，`128,374 B`，`b8eda0...cccd1ab75`）洁净重编零错误、重构 `fs.img` 同哈希、`verify_lab6_qemu.py rc=0` |
| 表象 A 无 GDB 反查 | [`bread_addr2line.json`](bread_addr2line.json) | `0x8000315c: jal <panic>` 映射至排查树 `bget`（`bio.c:47`）/ `bread`（`bio.c:60`），对应归档源码 `bio.c:23, 32` |
| 表象 A 压力对比实测 | [`f11_experiment_summary.json`](f11_experiment_summary.json) | `stable_probed`（`pins <= 4`, `free=11, refs=0`）、`UNTHROTTLED_CAP`（`multi_r1 seq=14` 满 11 槽崩溃）、`DUP_BPIN`（`absorb 3/3` 崩溃，`blk=31 ref=11`）与 `pressure_restored`（6/6 PASS） |
| 表象 B 断电对照实测 | [`wal_lfu4_summary.json`](wal_lfu4_summary.json)、[`wal_torn_summary.json`](wal_torn_summary.json) | 排除 `repro_early_head`（`header.n=2`, `ilock: no type`）与 1–4 轮泛扫；`6×10+3` 高压无 `bpin` 复现 `STAGE-1-COMM` / `STAGE-2-COMM`（`inode.size=12`, `blk=233` 提前刷盘）；恢复原生 `bpin` 后 Stage 1/2 4/4 保守 `OLD-CONTENT`、Stage 3 2/2 恢复 `STAGE-3-COMMITTED` |
| 全学期回归与缺陷对照 | [`regressions_summary.json`](regressions_summary.json)、[`history_extra.json`](history_extra.json) | Lab1–Lab5 QEMU 实测全 PASS（`overflow bytes=397`、`OOM 2023 chunks`、`stride 75:225`、`COW 预算 195`、`vmtest shared=0`）及 Lab2 `6ae700cb` / Lab3 `313879c8` / Lab4 `be314e93` 父子提交实证 |
