# 魏来平 | 投资学 × 数学

上海财经大学 投资学 × 数学 双学位本科，大三（2028 届）。数学分析、高等代数、常微分方程均为 4.0。关注 A 股量化研究与因子建模。

**求职方向**：量化研究 / 量化数据实习（上海）｜ 2027.01 – 2027.06 可实习 ｜ 寒假每周 5 天，开学后每周 4 天

**联系邮箱**：2024111285@stu.sufe.edu.cn

## 先看这两个

### [A 股量价因子研究：IC 检验与分层回测](https://github.com/lpwei-quant/a-share-factor-research)

`因子构建` · `行业市值中性化` · `Rank IC / ICIR` · `分层回测` · `稳健性检验`

- 2018–2026 年 5,220 只沪深 A 股、919 万条日频数据，检验反转、动量、波动率、换手率、非流动性、市值 6 个因子。
- 低换手因子月均 Rank IC 0.083、年化 ICIR 2.61；12-1 月动量在 A 股无显著效应（t = −0.88）。
- 回测前固定权重的合成因子 IC 0.090、年化 ICIR 2.66；扣费后多空年化 14.9%、夏普 0.87，2019–2026 年每年收益为正。
- ICIR 高而夏普不足 1 的原因：亏损集中在少数风格反转月份，剔除最差 3 个月后夏普为 1.23。
- 尚未剔除 ST、未处理涨跌停、未含退市股，三项均可能高估结果，仓库 README 中逐条说明。

### [微网购电与储能调度优化](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/microgrid-2026)

`2026 全国大学生数学建模竞赛 C 题 · 上海赛区二等奖 · 团队` · `线性规划` · `不确定性决策`

- 我负责审题、建模方案取舍与最终结果核验；模型实现与求解由团队借助 AI 编程工具完成。
- 发现初版用 144 个二元变量刻画充放电互斥（共 865 个变量），推动重做第一问，改写为 289 个连续变量的精确线性规划；代表日费用较无储能降低 26.90%。
- 按预报发布时间限制可用信息、避免前视偏差；334 天回放中日内反馈策略较场景固定调度降低总费用 3.59%（51.24 万元）。

## 其他项目

| 项目 | 一句话 |
|---|---|
| [信用评分卡](https://github.com/lpwei-quant/credit-scorecard) | 训练集内完成分箱与 WOE / IV，NumPy 实现 IRLS 逻辑回归；留出集 AUC 0.764、KS 0.405 |
| [邮件营销 A/B 实验分析](https://github.com/lpwei-quant/marketing-ab-analysis) | 64,000 名用户三组随机实验，Holm 校正后购买率提升显著，含 SRM 与协变量平衡检查 |
| [分时需求预测](https://github.com/lpwei-quant/demand-forecasting) | 严格按时间切分，测试期 MAE 较“上周同小时”基线降低 8.1%，块 bootstrap 区间不含 0 |
| [农业种植规划](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/agriculture-2024) | 60 个优化情景生成方案，3,000 条样本外路径评价收益与下尾 CVaR |
| [Olist 电商 SQL 分析](https://github.com/lpwei-quant/olist-sql-analysis) | 8 张表、99,441 笔订单的 12 项 SQL 分析（窗口函数、RFM） |
| [沪深 300 收益率练习](https://github.com/lpwei-quant/quant-research-2026) | 学习量化时的第一个练习：收益率、净值与极端交易日 |

## 技能

- **编程**：Python（NumPy、pandas、Matplotlib、scikit-learn）、SQL（CTE、窗口函数）、Git
- **量化研究**：因子构建与中性化、IC 分析、分层回测与交易成本处理、稳健性检验、防前视偏差的时间序列验证

<sub>各项目使用 AI 编程工具（Claude Code / Codex）辅助开发，选题、方案取舍、结果核验与结论由本人负责。</sub>
