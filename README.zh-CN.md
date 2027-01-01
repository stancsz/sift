# Sift

[English](README.md) | **简体中文** · [交互演示](https://stancsz.github.io/sift/#try) · [快速开始](README.md#quick-start)

**昨天的部署日志里有一行关键配置。今天上下文快满了，智能体还能看到它吗？**

Sift 在 CPU 上筛选历史记录。它完整保留当前请求和正在进行的工具调用，再用剩余空间装入相关旧片段。当前工作本身就超出预算时，Sift 会报错。整个过程无需调用模型生成摘要。

## 先看看它留下了什么

打开[离线示例](https://stancsz.github.io/sift/#try)，对照原始记录和筛选结果。想在本机复现，可以按[命令行指南](README.md#quick-start)运行模拟后端示例，检查旧配置有没有传过去。该示例不调用模型，也无法判断回答质量。

## 节省多少，代价是什么？

在开发期间已看过的 344 道 LongBench v2 公开题上，汇总有效请求回执后，Sift 比完整上下文少用了 **59.66% 的输入 token**。其中 343 道题在两组都有完整的三次结果，按多数答对计分，Sift **低了 5.25 个百分点**。这组数据还无法说明它在陌生编程任务上的效果。

[实验数据](README.md#broader-longbench-v2-cohort-344-questions-three-repeats-per-arm) · [预览版限制](docs/market-position.md)

## 一起测试

[反馈丢失的线索](https://github.com/stancsz/sift/issues/new?labels=context-quality)时，请用模拟日志标出应该保留的行、当前问题和 token 预算。也欢迎[复现实验](README.md#reproduce-and-contribute)，同时报告用量和任务结果。
