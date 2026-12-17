# 教师验收材料

本目录集中放置各实验的教师验收材料。每个已完成 Lab 使用相同的结构：

* `README.md`：该实验的短索引，列出目录层次和每个文件用途；
* `images/`：真实运行截图及黑白实验图示；展示图为 PNG，流程图保留同名 Mermaid 源文件；
* `docs/`：一篇中文主报告，合并要求摘要、设计与实现、实测结果、图示说明和归档信息。

详细实现要求对照仍集中保存在 [`course-config/`](../course-config/)，不与面向教师的主报告重复。

## 已完成实验

* [Lab0：课程阅读、环境自检与架构图](lab0/) — 主报告：[lab0-experiment-report.md](lab0/docs/lab0-experiment-report.md)
* [Lab1：启动、UART、printf 与 QEMU 验证](lab1/) — 主报告：[lab1-experiment-report.md](lab1/docs/lab1-experiment-report.md)
* [Lab2：陷入、系统调用、中断驱动控制台与 Shell](lab2/) — 主报告：[lab2-experiment-report.md](lab2/docs/lab2-experiment-report.md)
* [Lab3：物理页分配与 SV39 虚拟内存](lab3/) — 主报告：[lab3-experiment-report.md](lab3/docs/lab3-experiment-report.md)
* [Lab4：进程上下文切换、阻塞唤醒与步长调度](lab4/) — 主报告：[lab4-experiment-report.md](lab4/docs/lab4-experiment-report.md)

* [Lab5：COW fork、引用计数与exec参数栈](lab5/) — 主报告：[lab5-experiment-report.md](lab5/docs/lab5-experiment-report.md)

查看顺序：先看该 Lab 的 README 了解文件位置，再阅读唯一主报告；PNG 图和真实终端截图已嵌入报告，源图文件留在 `images/` 供复查和修改。

Lab6：[索引](lab6/README.md)与[中文主报告](lab6/docs/lab6-experiment-report.md)。

Lab7：[索引与双交付物](lab7/README.md)、[期末综合实验报告（Markdown）](lab7/docs/lab7-experiment-report.md)、[正式 PDF](lab7/2024302111427-杜浩源-操作系统实践A期末综合实验报告.pdf) 与 [纯源码归档 ZIP](lab7/lab1-6-2024302111427.zip)。
