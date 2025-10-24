# Trader Behavior Insights – Data Science Assignment

### Overview
This project analyzes how Bitcoin market sentiment (Fear & Greed Index) influences trader performance metrics using Hyperliquid’s historical trading data.

### Objectives
- Examine correlations between sentiment and trading performance.
- Identify patterns in profitability, win rate, and trade size across sentiment phases.

### Datasets
1. **Fear & Greed Index** — Sentiment classification over time.  
2. **Hyperliquid Trader Data** — Trade-level metrics like size, PnL, win rate, etc.

### Analysis Summary
- Weak to moderate correlation between sentiment and performance metrics (max r ≈ 0.26).
- Extreme Greed phase shows the highest average win rate (0.42).
- Extreme Fear shows the largest total PnL due to fewer, high-volume trades.
- Overall, sentiment alone doesn’t dictate outcomes—volatility and leverage likely influence results.

### Tech Stack
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook
- Git & GitHub

### Deliverables
- `analysis.ipynb` – complete analysis code  
- `report/Trader_Sentiment_Insights.pdf` – concise summary with visuals  
- `results/` – key charts and plots  

---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
