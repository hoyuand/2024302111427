# Lab7 内核故障排查与期末综合实验（F11 · L3 梯队 · 单核题）

- **学号 / 姓名 / 班级**：`2024302111427` / 杜浩源 / `7班`
- **个人题单**：`F11`（`L3 梯队`单核题，子系统 `fs`，最低代码基线 `lab6`，固定单核 `CPUS=1`）
- **稳定源码基线**：`e150d4511bbd069034cbbdbff9105b0c1d629302`（标签 `lab6` / `lab6-submit` / `lab1-6-final`）
- **主报告 Markdown**：[`docs/lab7-experiment-report.md`](docs/lab7-experiment-report.md)
- **规范要求对照**：[`course-config/lab7-v5-requirements.md`](../../course-config/lab7-v5-requirements.md)

## 官方课程平台双交付物（V5 与《操作系统实践 A》最新提交规范）

遵照《lab7-实验说明书-学生版-V5》与《操作系统实践 A》期末综合实验报告撰写与提交规范，本目录已同步归档两项正式交付文件（`code/` 内核源码相对 `lab6-submit` / `lab1-6-final` 零修改、无临时 `LAB7_REPRO` 宏残留；截止日期 `2026 年 12 月 30 日 22:05`）：

| 交付文件 | 说明与校对口径 | 实测体积与 SHA-256 |
|---|---|---|
| [`2024302111427-杜浩源-操作系统实践A期末综合实验报告.pdf`](2024302111427-杜浩源-操作系统实践A期末综合实验报告.pdf) | 14 页正式提交版 PDF（纯黑白 LaTeX `booktabs` 正文/表格 + 10 张科研风图表；第 1 页封面；第 2–9 页为第一至四部分；第 10–14 页为第五部分及含手写签名的真实性承诺，日期 `2026 年 12 月 17 日`） | `4,962,051 B` · `578d18c1edd7019d4f8acb31c91aa6fc3bb5da53d32df57a407b032e9031b857` |
| [`lab1-6-2024302111427.zip`](lab1-6-2024302111427.zip) | 由 `lab1-6-final`（`e150d45`）导出的已跟踪 `code/`、`.gitignore`、`.gitattributes` 共 118 项纯源码 | `128,374 B` · `b8eda0b8b61bb2fa66f566ad4ada15134cafb95a2be58502c5d8855cccd1ab75` |

> 说明：个人手写签名仅嵌入正式提交 PDF 中，Markdown 可读版使用占位文本 `[本人电子签名见正式提交 PDF]`，不在公开仓库单独存放原始签名图片。

## 目录结构

| 目录或文件 | 用途 |
|---|---|
| [`docs/lab7-experiment-report.md`](docs/lab7-experiment-report.md) | 综合实验报告可读 Markdown 版，内含全五部分图文、表格与真实性承诺 |
| [`images/`](images/) | 图 1 至图 10 的高分 PNG 展示图及同名 SVG 矢量源（科研风柔和配色；含内存/磁盘布局、三缺陷父子对照、Git 时间线、调度/COW 对比与 `crashfile` 字节级解剖图） |
| [`evidence/evidence-index.md`](evidence/evidence-index.md) | 实测验证证据索引与行号基准说明 |
| [`evidence/`](evidence/) | 基线环境、纯源码 ZIP 复建校对、`addr2line` 反查、F11 压力/WAL 断电与 Lab1–Lab5 回归摘要 |

## 复核命令（仓库根目录 WSL2 执行）

```bash
# 1. 核对 code/ 相对稳定基线 lab1-6-final / lab6-submit (e150d45) 零改动
git diff lab1-6-final -- code .gitignore .gitattributes

# 2. 验证纯净构建、Banner、全仓库 24 项单元测试与 Lab6 QEMU 回归
make -C code clean && make -C code -j2 && make -C code fs.img
python3 code/check_expect.py 2024302111427 code/expect_banner.txt
python3 -m unittest discover -s code/tests -p 'test_*.py' -v
python3 code/tests/verify_lab6_qemu.py
git diff --check
```
