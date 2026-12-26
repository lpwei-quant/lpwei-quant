# Laiping Wei

Investment and Mathematics dual-degree undergraduate at Shanghai University of Finance and Economics, class of 2028. Seeking a quantitative research or data internship in Shanghai, January–June 2027. Available five days a week during winter break and four during term.

[2024111285@stu.sufe.edu.cn](mailto:2024111285@stu.sufe.edu.cn) · [中文主页](README.md)

## Two research decisions

**[Chinese A-share factor research](https://github.com/lpwei-quant/a-share-factor-research)**

Do stable rank correlations imply stable performance? I compared six factors using 9.48 million daily records for 5,459 stocks, including 240 delisted names. The equal-weight composite had a mean monthly Rank IC of 0.0868 over 92 observations. Across a 2023 split, the average IC barely moved, yet annualized volatility of the top-minus-bottom net-return spread increased from 12.6% to 21.9%.

Subtracting two net returns adds back the bottom portfolio's costs. At 15 bp per side, charging both legs reduces the estimated annualized arithmetic spread from 14.57% to 10.75%. The [cost analysis](https://github.com/lpwei-quant/a-share-factor-research/blob/main/AUDIT.md) uses mean turnover. The simulation assumes same-close execution and does not model borrowing or market impact.

**[Microgrid scheduling](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/microgrid-2026)**

Second prize in the Shanghai division of the 2026 China Undergraduate Mathematical Contest in Modeling, team award. I challenged the binary charge/discharge formulation and reviewed the final results. Under the problem's positive prices and permitted solar curtailment, a 289-variable linear program matched the original 865-variable model's optimal daily cost. In a separate 334-day historical replay, intraday feedback lowered cash costs on 317 days, by 3.59% in aggregate. Terminal inventories differed.

## Reproducible examples

| Project | What to check |
|---|---|
| [Scorecard](https://github.com/lpwei-quant/credit-scorecard) | Why a 65.31-point scoring error left rank metrics unchanged |
| [Credit data audit](https://github.com/lpwei-quant/machine-learning-journey) | How filtering 2.21% of records discards 12.34% of positive labels |
| [Demand forecasting](https://github.com/lpwei-quant/demand-forecasting) | Why morning errors grew despite an 8.1% drop in overall MAE |
| [Marketing experiment](https://github.com/lpwei-quant/marketing-ab-analysis) | When an incremental purchase rate can justify outreach costs |
| [E-commerce SQL](https://github.com/lpwei-quant/olist-sql-analysis) | How review timing changes the observed rate of poor ratings |
| [Financial news](https://github.com/lpwei-quant/AI-Financial-News-Agent) | A no-key offline demo of duplicate filtering, validation and human review routing |
| [CSI 300 attribution](https://github.com/lpwei-quant/quant-research-2026) | Six daily returns that outweighed the three-year index gain |
| [Crop planning](https://github.com/lpwei-quant/modeling-analytics-portfolio/tree/main/projects/agriculture-2024) | Fixed plans compared on 3,000 shared simulated paths |

I use Python, SQL and Git, with AI assistance for implementation, testing and documentation. [Team responsibilities](https://github.com/lpwei-quant/modeling-analytics-portfolio/blob/main/docs/contribution-and-ai.md)
