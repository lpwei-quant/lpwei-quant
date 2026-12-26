# 魏来平　Laiping Wei

上海财经大学投资学与数学双学位本科，2028 届。关注 A 股量化研究、风险建模与实验分析。数学分析、高等代数、常微分方程均为 4.0。

**上海 · 量化研究 / 量化数据实习**　2027 年 1–6 月，寒假每周 5 天，开学后每周 4 天。

[2024111285@stu.sufe.edu.cn](mailto:2024111285@stu.sufe.edu.cn)　/　[六页建模作品集](https://github.com/lpwei-quant/modeling-analytics-portfolio/blob/main/output/pdf/modeling-analytics-portfolio.pdf)　/　[English](EN.md)

## 因子排序稳定，组合表现就稳定吗？

[**A 股量价因子研究**](https://github.com/lpwei-quant/a-share-factor-research)　[逐月 IC](https://github.com/lpwei-quant/a-share-factor-research/blob/main/results/ic_monthly.csv)　[成本复核](https://github.com/lpwei-quant/a-share-factor-research/blob/main/AUDIT.md)

在 5,459 只沪深 A 股中纳入 240 只退市股，用约 948 万条日频记录检验 6 个量价因子。事先等权合成反转、低波动、低换手和非流动性，92 个调仓月中有 70 个月 Rank IC 为正。

| 调仓区间 | 月均 Rank IC | 首尾组净收益差的年化波动 | 组差夏普 |
|---|---:|---:|---:|
| 2019.01–2022.12 | 0.0874 | 12.6% | 1.27 |
| 2023.01–2026.08 | 0.0862 | 21.9% | 0.59 |

排序相关性变化很小，首尾组表现的波动却明显增大。我进一步检查了交易费用。两组各自扣费后再相减，会把最低组的费用加回来。按月均换手估算，单边 15 bp 时，首尾组净收益差的算术年化为 **14.57%**，两腿都扣费的理论价差为 **10.75%**。基准回测使用同一收盘价计算信号与成交，未模拟借券可得性或冲击成本。

## 哪些约束真的需要整数变量？

[**微网购电与储能调度**](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/microgrid-2026)　2026 年全国大学生数学建模竞赛 C 题，上海赛区本科组二等奖（团队）

我负责审题、建模取舍和结果核验，推动团队重新审查充放电互斥条件。在正电价、允许弃光等题设下，用储能净变化恢复充放电动作，把含 144 个二元变量的 865 变量模型改为 **289 个连续变量**的线性规划，代表日最优费用不变。

按预报发布时间限制可用信息。[334 天历史回放](https://github.com/lpwei-quant/modeling-analytics-portfolio/blob/main/projects/microgrid-2026/data/F06_q2_annual.csv)中，日内反馈相对场景固定调度有 **317 天**现金费用更低，合计少 51.24 万元（3.59%）。两方案末库存不同，金额仅代表题设下的策略比较。

## 更多可复核的项目

| 方向 | 问题与发现 | 直接查看 |
|---|---|---|
| [信用评分卡](https://github.com/lpwei-quant/credit-scorecard) | 截距漏算使每个人少 65.31 分，排序指标仍不变。用分数与概率互算发现偏差。 | [算分审计](https://github.com/lpwei-quant/credit-scorecard/blob/main/AUDIT.md) |
| [风险数据审计](https://github.com/lpwei-quant/machine-learning-journey) | 删除额度使用率大于 1 的 2.21% 样本，会丢失 12.34% 的严重逾期正例。 | [分组结果](https://github.com/lpwei-quant/machine-learning-journey/tree/main/experiments/credit-risk) |
| [分时需求预测](https://github.com/lpwei-quant/demand-forecasting) | 测试期 MAE 下降 8.1%，早高峰却比上周同小时基线高 3.67 次/小时。 | [分时诊断](https://github.com/lpwei-quant/demand-forecasting/blob/main/diagnostics.py) |
| [电商履约分析](https://github.com/lpwei-quant/olist-sql-analysis) | 长于 21 天且超期的订单占有效样本 5.72%，集中了 29.71% 的差评。 | [13 项 SQL](https://github.com/lpwei-quant/olist-sql-analysis/blob/main/sql/queries.sql) |
| [邮件随机实验](https://github.com/lpwei-quant/marketing-ab-analysis) | 重算 6.4 万名用户的购买率增量，进一步估计什么毛利和成本下值得触达。 | [收支测算](https://github.com/lpwei-quant/marketing-ab-analysis/blob/main/results/decision.md) |
| [金融新闻 Agent](https://github.com/lpwei-quant/AI-Financial-News-Agent) | 共用在线和离线筛选逻辑，重复 URL 和不完整输出均不进入复核队列。 | [离线演示](https://github.com/lpwei-quant/AI-Financial-News-Agent/blob/master/demo.py) |
| [沪深 300 收益归因](https://github.com/lpwei-quant/quant-research-2026) | 在 725 段日收益中，最强的连续 6 段复合上涨 32.47%，其余 719 段合计下跌 6.42%。 | [归因明细](https://github.com/lpwei-quant/quant-research-2026/blob/main/output/attribution.json) |
| [农业种植规划](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/agriculture-2024) | 在 3,000 条共同模拟路径中，原方案有 2,998 条利润高于扩展方案。 | [配对复核](https://github.com/lpwei-quant/modeling-analytics-portfolio/blob/main/scripts/compare_plans.py) |

Python（NumPy、pandas、scikit-learn）、SQL（CTE、窗口函数）、Git。项目使用 Claude Code、Codex 等工具辅助实现、测试与整理。[竞赛分工与工具使用](https://github.com/lpwei-quant/modeling-analytics-portfolio/blob/main/docs/contribution-and-ai.md)
