# 汪成浩 · 尤利西斯

独立开发者，关注 Agent 工具调用、数据分析与可复现实验。

我喜欢从一条能复查的记录开始。一次跨站服务请求到底传了哪些字段？一份分析报告换了数据还能不能得出正确结论？我用可以在本地运行的小工具回答这些问题。

## 公开项目

| 项目 | 可以验证什么 |
| --- | --- |
| [RepairRelay](https://github.com/wangchenghaois/RepairRelay) | 用两个本地站点演示笔记本维修询价。拒绝授权后检查是否发出请求，再确认共享范围、报价和模拟回执。 |
| [CellCheck](https://github.com/wangchenghaois/CellCheck) | 通过合成演示复查数据对齐、基线比较和按情境分组的误差报告。 |
| [MetaboLoop](https://github.com/wangchenghaois/MetaboLoop) | 对齐带时区的连续记录和事件日志，生成本地可读的统计表与离线报告。 |
| [歧见 · Fault Lines](https://github.com/wangchenghaois/fault-lines) | 从讨论中整理主张、前提和分歧，查看不同选择会如何影响其他争点。 |

## 正在做的本地实验

**[TraceForge](https://github.com/wangchenghaois/TraceForge)** 把两版缓存仿真批次表转换成可重置的 Agent SQL 任务。评分器用独立 Python 计算核对每个字段，并把同一条 SQL 放到变更表上复查：15 个标注样例中，换表复算把误收错例从 3/9 降到 0/9，6 个正确解全部保留。本地 Ollama 两个模型共 6 次工具调用基线中 1 次完全通过，失败轨迹和评分都可回放。

**KVReplay** 回放多轮请求，比较缓存策略与容量。当前进度为 CPU 仿真，计划逐请求和真实 SGLang 服务核对。
