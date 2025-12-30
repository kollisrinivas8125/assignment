# Data Science Assignment – Trader Behavior vs Market Sentiment

## 📌 Overview
This project analyzes the relationship between trader behaviour and Bitcoin market sentiment (Fear & Greed Index).  
The objective is to understand how profitability, trading volume, and activity vary across different market sentiment conditions.

This assignment is part of the Data Science internship selection process for the Web3 Trading Team.




## 📊 Datasets Used

### 1. Historical Trader Data
Contains individual trade-level information such as:
- Execution price
- Trade size
- Side (Buy/Sell)
- Closed PnL
- Timestamp

### 2. Fear & Greed Index
Daily Bitcoin market sentiment data including:
- Sentiment classification (Fear, Greed, Extreme Fear, Extreme Greed)
- Index value (0–100)



## 🧠 Methodology

1. Loaded and cleaned both datasets  
2. Converted timestamps to daily granularity  
3. Aggregated trader behavior metrics per day:
   - Daily PnL
   - Trading volume
   - Number of trades
4. Merged trader data with market sentiment data
5. Analyzed sentiment-wise patterns using:
   - Boxplots
   - Bar charts
   - Summary statistics


## 🔍 Key Insights

- Greed-dominated periods show higher trading activity and volume  
- Average PnL per trade is higher during Greed phases, indicating increased risk-taking  
- Fear periods reflect more conservative trading behavior with reduced activity  
- Market sentiment plays a significant role in influencing trader behavior

Detailed findings are documented in **ds_report.pdf**.



## 🛠 Tools & Libraries

- Python
- pandas
- numpy
- matplotlib
- seaborn
- Google Colab


## 📎 Notebook Access

All analysis was performed in **Google Colab**.  
Notebook access has been set to **“Anyone with the link can view”**.


## ✅ Conclusion

This analysis demonstrates how trader behavior aligns with overall market sentiment, offering insights that can help inform smarter trading strategies in Web3 markets.


## 📬 Author

kolli srinivas  
Data Science Internship Applicant


