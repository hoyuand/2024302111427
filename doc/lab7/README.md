# Lab7 内核故障排查与期末综合实验（F11 单核）

- **学号 / 姓名**：`2024302111427` / 杜浩源
- **个人题单**：`F11`（子系统 `fs`，最低代码基线 `lab6`，固定单核 `CPUS=1`）
- **稳定源码基线**：[`e150d4511bbd069034cbbdbff9105b0c1d629302`](../../README.md)（标签 `lab6` / `lab6-submit`）
- **主报告 Markdown**：[`docs/lab7-experiment-report.md`](docs/lab7-experiment-report.md)
- **V5 要求对照**：[`course-config/lab7-v5-requirements.md`](../../course-config/lab7-v5-requirements.md)

## 官方课程平台双交付物（V5 §3.2）

遵照实验 7 V5 说明书要求，本目录已同步归档两项直接用于课程平台提交的交付文件（`code/` 内核源码相对 `lab6-submit` 零修改、无临时 `LAB7_REPRO` 宏残留）：

| 交付文件 | 说明与校对口径 | 实测体积与 SHA-256 |
|---|---|---|
| [`2024302111427-杜浩源-操作系统实践期末综合实验报告.pdf`](2024302111427-杜浩源-操作系统实践期末综合实验报告.pdf) | 13 页《期末综合实验报告》完整版（第一至四部分占第 2–9 页，第五部分为 F11 五段式排查报告） | `4,198,242 B` · `0674e72d71c1113a7887a41801d51287561a462fefaa093642c78613befc9714` |
| [`lab1-6-2024302111427.zip`](lab1-6-2024302111427.zip) | 仅含 `e150d45`（`lab6-submit`）已跟踪 `code/`、`.gitignore`、`.gitattributes` 共 118 项纯源码 | `128,374 B` · `b8eda0b8b61bb2fa66f566ad4ada15134cafb95a2be58502c5d8855cccd1ab75` |

## 目录结构

| 目录或文件 | 用途 |
|---|---|
| [`docs/lab7-experiment-report.md`](docs/lab7-experiment-report.md) | 综合实验报告可读 Markdown 版，内含全五部分图文与表格 |
| [`images/`](images/) | 图 1 至图 5 的高分 PNG 展示图及同名 SVG 矢量源（含 `fig4b-f11-leak-curve.png`） |
| [`evidence/evidence-index.md`](evidence/evidence-index.md) | 实测验证证据索引与行号基准说明 |
| [`evidence/`](evidence/) | 基线环境、纯源码 ZIP 复建校对、`addr2line` 反查、F11 压力/WAL 断电与 Lab1–Lab5 回归摘要 |

## 复核命令（仓库根目录 WSL2 执行）

```bash
# 1. 核对 code/ 相对稳定基线 lab6-submit (e150d45) 零改动
git diff lab6-submit -- code .gitignore .gitattributes

# 2. 验证纯净构建、Banner、全仓库 24 项单元测试与 Lab6 QEMU 回归
make -C code clean && make -C code -j2 && make -C code fs.img
python3 code/check_expect.py 2024302111427 code/expect_banner.txt
python3 -m unittest discover -s code/tests -p 'test_*.py' -v
python3 code/tests/verify_lab6_qemu.py
git diff --check
```
