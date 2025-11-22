Web3 Trading Team – Data Science Assignment

This repository contains my complete submission for the Market Sentiment vs Trader Behaviour Analysis assignment as part of the Web3 Trading Team Data Science Internship process.

📁 Project Structure
ds_<your_name>/
│
├── notebook_1.ipynb           # Main EDA notebook (required)
├── notebook_2.ipynb           # Optional advanced analysis
│
├── csv_files/                 # Raw + processed datasets
│     ├── trader_data.csv
│     ├── fear_greed.csv
│     └── merged_data.csv
│
├── outputs/                   # All generated charts (PNG)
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
│     └── (others as generated)
│
├── ds_report.pdf              # Final summarized report (required)
└── README.md                  # Project documentation (this file)

🎯 Project Objective

The goal of this assignment is to analyze how market sentiment (Fear/Greed) impacts trader behaviour using:

Bitcoin Fear & Greed Index

Hyperliquid historical trader dataset

The analysis focuses on:

Profitability patterns

Trading volume changes

Risk-taking behaviour

Buy/Sell tendencies

Hourly trading habits

Symbol-level performance

📓 Notebook Explanations
✅ notebook_1.ipynb (Required)

Contains the full data preparation + EDA pipeline:

Import libraries

Load datasets

Preprocessing

Merge sentiment with trader data

Exploratory Data Analysis:

Sentiment distribution

Profit vs sentiment

Volume vs sentiment

Buy vs Sell trade behaviour

Trade count distribution

Average profit & volume

PnL distribution + outlier check

Most traded coins

Most profitable coins

Sentiment trend over time

Average profit by hour

All charts are exported to /outputs.


📄 Final Report

ds_report.pdf provides a clear, humanized summary including:

Project overview

Methodology

Key insights

Visual explanations

Conclusion

This report highlights how sentiment meaningfully impacts trader behaviour.

▶️ How to Run the Project
Google Colab

Open notebook_1.ipynb in Google Colab

Upload CSVs when prompted (or mount Google Drive)

Run cells one by one

All charts will automatically save to outputs/

For extended analysis, open and run notebook_2.ipynb.

✔️ Submission Checklist

notebook_1.ipynb

csv_files folder

outputs folder (all visuals)

ds_report.pdf

README.md

Google Colab share link

GitHub repository with exact structure


Prepared By:-

Juvvala Sri Varaprasad