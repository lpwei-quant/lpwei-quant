# 魏来平 | Investment × Mathematics

上海财经大学 投资学 × 数学 双学位本科（2028 届）。数学分析、高等代数、常微分方程均为 4.0。关注 A 股量化研究、因子建模与可复现的实证分析。

**求职方向**：量化研究 / 量化数据实习（上海）｜ 可立即到岗 · 每周 5 天 · 可连续实习 6 个月

## 量化研究

### [A 股量价因子研究：IC 检验与分层回测](https://github.com/lpwei-quant/a-share-factor-research)

`因子构建` · `行业市值中性化` · `Rank IC / ICIR` · `分层回测` · `稳健性检验`

- 基于 2018–2026 年 5,220 只沪深 A 股、919 万条日频数据，检验反转、动量、波动率、换手率、非流动性、市值 6 个因子。
- 低换手因子月均 Rank IC 0.083、年化 ICIR 2.61；12-1 月动量在 A 股无显著效应（t = −0.88）。
- 事先固定权重的合成因子 IC 0.090、年化 ICIR 2.66；五分组收益单调，扣费后多空年化 14.9%、夏普 0.87。
- 经分段、剔除小市值、次日成交三项检验结论稳健，并量化幸存者偏差与小盘依赖的影响方向。

### [沪深 300 收益率与极端交易日研究](https://github.com/lpwei-quant/quant-research-2026)

`收益率与净值` · `极值归因` · `可实现收益` · `pytest`

- 726 个交易日数据上用简单收益率与对数收益率两条路径重构净值并交叉验证，三年累计收益 23.97%。
- 发现 2024.09.24–10.08 的 9 个交易日累计上涨约 32.5%，超过三年总回报；10.08 开盘即最高价，开盘买入者当日亏损 4.37%。

## 建模与统计

### [微网购电与储能调度优化](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/microgrid-2026)

`2026 全国大学生数学建模竞赛 C 题` · `线性规划` · `不确定性决策` · `334 日回放`

- 推动重审充放电互斥建模，将 865 个变量（含 144 个二元变量）的模型改写为 289 个连续变量的精确线性规划，代表日费用较无储能降低 26.90%。
- 按预报发布时间限制可用信息、避免前视偏差；334 日回放中日内反馈策略较场景固定调度降低总费用 3.59%（51.24 万元）。

### [信用评分卡：WOE / IV 与逻辑回归](https://github.com/lpwei-quant/credit-scorecard)

`WOE / IV` · `IRLS 逻辑回归` · `PDO 评分` · `AUC / KS`

- 分箱与 WOE / IV 估计只用训练集，NumPy 实现带岭正则的 IRLS 逻辑回归；留出集 AUC 0.764、KS 0.405。
- 审计中定位并修正评分公式遗漏截距的问题，7 项单元测试覆盖关键计算。

### [邮件营销 A/B 实验分析](https://github.com/lpwei-quant/marketing-ab-analysis)

`随机实验` · `置信区间` · `Holm 多重校正` · `SRM 检验`

- 64,000 名用户的三组随机实验：男装邮件将两周购买率从 0.573% 提升至 1.253%，Holm 校正后显著。
- SRM 检验与协变量平衡检查排除分组异常，SQL 与 pandas 两套独立计算结果一致。

### [农业种植规划：收益与风险的情景分析](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/agriculture-2024)

`数学规划` · `情景分析` · `Monte Carlo` · `CVaR`

- 54 个地块、41 种作物的种植规划：60 个优化情景生成方案，3,000 条样本外模拟路径评价收益与下尾风险。

## 数据分析

### [Olist 电商经营分析与看板](https://github.com/lpwei-quant/olist-sql-analysis)

`SQL 窗口函数` · `复购与回流` · `RFM` · `经营看板`

- 8 张表、99,441 笔订单，12 项 SQL 分析：配送超过 21 天订单差评率 38.21%，是 7 天内订单的 5 倍以上。

### [分时需求预测与时间验证](https://github.com/lpwei-quant/demand-forecasting)

`时间序列` · `防信息泄漏` · `块 bootstrap`

- 严格按时间切分训练 / 验证 / 测试，测试期 MAE 较“上周同小时”基线降低 8.11%。

## 其他作品

- [高等代数交互式学习平台](https://github.com/lpwei-quant/linear-algebra-learning-platform)：React + Three.js 动画演示线性变换、特征值、二次型与 PCA。
- [AI 金融新闻分析 Agent](https://github.com/lpwei-quant/AI-Financial-News-Agent)：新闻采集、信号打分、LLM 结构化分析与日报生成。
- [机器学习学习笔记](https://github.com/lpwei-quant/machine-learning-journey)：分类误差分析、数据审计与模型原理笔记。

## 技能

- **编程**：Python（NumPy、pandas、Matplotlib、scikit-learn）、SQL（MySQL 8 / SQLite，CTE、窗口函数）、Git
- **量化方法**：因子构建与中性化、IC 分析、分层回测、交易成本处理、稳健性检验
- **统计与建模**：回归与计量、假设检验与多重校正、线性规划、Monte Carlo 模拟、时间序列验证

## 联系方式

- 邮箱：2024111285@stu.sufe.edu.cn

<sub>各项目使用 AI 编程工具辅助开发，选题、方案取舍与结论由本人负责。</sub>
