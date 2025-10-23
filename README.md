# Web3 Trading Data Analysis – Harsh Koli

## Overview
This project explores the relationship between **trader behavior** and **market sentiment** using historical trading data and Bitcoin Fear & Greed Index. The goal is to analyze how profitability, trade size, risk, and trade direction align with or diverge from market sentiment, and to identify trends that can inform smarter trading strategies.

--- 




---

## Datasets

1. **Historical Trader Data**  
   - Source: Hyperliquid  
   - Key columns: `Account`, `Coin`, `Execution Price`, `Size USD`, `Side`, `Timestamp IST`, `Closed PnL`, etc.

2. **Bitcoin Market Sentiment Dataset**  
   - Source: Fear & Greed Index  
   - Key columns: `Date`, `Classification` (Fear / Greed)

> Both datasets are stored in `csv_files/` folder.

---

## Analysis Summary

- **Profitability**: Average Closed PnL is higher during Greed periods; traders are more profitable in bullish markets.  
- **Trading Volume**: Total trade size increases during Greed, indicating more active trading.  
- **Trade Direction**: Traders buy more during Greed and sell or remain cautious during Fear.  
- **Risk/Leverage (Approximation)**: Larger trades (relative risk) occur in Greed, smaller in Fear.  
- **Correlation Analysis**: Trade size is positively correlated with profit; execution price has little effect.  
- **Visualization**: Boxplots, bar charts, scatter plots, and heatmaps were generated to support insights.

---

## Notebooks

- `notebook_1.ipynb` contains:  
  - Data cleaning and preprocessing  
  - Merging datasets  
  - Exploratory Data Analysis (EDA)  
  - Calculating approximate risk / leverage  
  - Correlation analysis  
  - Visualizations with insights  

- `notebook_2.ipynb` (optional) may contain additional analyses or experiments.

---

## How to Run

1. Open `notebook_1.ipynb` in **Google Colab**.  
2. Mount Google Drive to access CSV files (if stored there).  
3. Run all cells sequentially to reproduce the analysis and plots.  
4. Plots are automatically saved in the `outputs/` folder.  

---

## Insights

- Traders behave more aggressively during **Greed**: higher trade size, higher PnL, more Buy trades.  
- During **Fear**, traders are cautious: smaller trades, lower PnL, more Sell trades.  
- Market sentiment can be a **predictive signal** for trading strategy and risk management.  

---

## Contact

- **Name:** Harsh Koli  
- **Email:** [your-email@example.com]  
- **LinkedIn/GitHub:** [your-link]  

