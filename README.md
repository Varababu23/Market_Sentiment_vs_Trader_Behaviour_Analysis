# Market Sentiment vs Trader Behaviour Analysis

This project explores how cryptocurrency market sentiment influences trader behaviour by combining the **Bitcoin Fear & Greed Index** with **trade-level market data**.  
The goal is to understand how emotions such as *fear* and *greed* correlate with trading actions, profitability, and market participation.

---

## 📁 Project Structure

```
Market_Sentiment_vs_Trader_Behaviour_Analysis/
│
├── notebook_1.ipynb           # Main analysis & complete EDA
│
├── csv_files/                 # Raw and processed datasets
│     ├── fear_greed.csv
│     ├── trader_data.csv
│     └── merged_data.csv
│
├── outputs/                   # Generated charts and visual insights
│     ├── sentiment_distribution.png
│     ├── profit_vs_sentiment.png
│     ├── volume_vs_sentiment.png
│     ├── side_vs_sentiment.png
│     ├── trade_count_sentiment.png
│     ├── avg_stats_sentiment.png
│     ├── pnl_distribution.png
│     ├── outliers.png
│     ├── top_symbols.png
│     ├── profitable_symbols.png
│     ├── sentiment_time_trend.png
│     ├── avg_profit_by_hour.png
│
├── ds_report.pdf              # Human-readable project report
└── README.md                  # Documentation
```

---

## 📊 Project Overview

This project investigates:

- How market sentiment (Fear, Greed, Neutral, etc.) impacts trading decisions  
- Profitability patterns across sentiment phases  
- Trading volume behaviour  
- Differences in buy/sell actions  
- Time-based trading performance (hourly trends)  
- Which crypto assets are most traded and most profitable  
- Multi-factor EDA to uncover relationships between sentiment and trader behaviour  

The analysis is entirely exploratory (EDA) and focuses on delivering insights from real trading data.

---

## 🔧 Features & Analysis Performed

### **Data Preparation**
- Standardized column names  
- Converted timestamps  
- Merged trading data with sentiment data  
- Cleaned missing values  
- Extracted hourly and date-based features  

### **Exploratory Data Analysis**
- Sentiment distribution  
- Profit vs sentiment  
- Volume vs sentiment  
- Buy vs Sell breakdown  
- Trade count differences  
- Average PnL & average trade size  
- Distribution plots (PnL, volume)  
- Outlier detection  
- Most traded coins  
- Most profitable coins  
- Sentiment trend over time  
- Hour-wise average profit  

All corresponding visualizations are saved in `outputs/`.

---

## 📄 Report

A complete, easy-to-read report summarizing the insights is available here:

👉 **ds_report.pdf**

The report includes:
- Project introduction  
- Data explanation  
- Human-readable insights  
- Clear conclusions drawn from visual analysis  

---

## ▶️ Running the Project

### **Google Colab**
1. Open `notebook_1.ipynb` in Colab  
2. Upload CSV files when prompted (or mount Drive)  
3. Run all cells sequentially  
4. Visual outputs will be generated in the `outputs/` folder  

---

## 🛠 Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Google Colab / Jupyter Notebook  

---


Prepared By:-
**Prasad**  


