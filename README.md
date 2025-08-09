# Web3 Trading Sentiment Analysis

## Project Overview

This project analyzes the relationship between cryptocurrency market sentiment (Fear & Greed Index) and actual trading behavior on the Hyperliquid platform. The goal is to identify patterns and correlations that can inform better trading strategies.

## 📊 What This Project Does

- **Merges** historical trading data with market sentiment indicators
- **Analyzes** profitability patterns during Fear vs. Greed periods
- **Visualizes** trading volume and behavior changes based on market emotion
- **Identifies** actionable insights for trading strategy optimization

## 🗂️ Project Structure

```
ds_KavinM/
├── notebook_1.ipynb              # Main analysis notebook
├── csv_files/
│   ├── merged_data.csv           # Combined trading + sentiment data
│   └── summary_statistics.csv    # Aggregated metrics by sentiment
├── outputs/
│   ├── profit_vs_sentiment.png   # Profitability analysis chart
│   ├── volume_vs_sentiment.png   # Volume analysis chart
│   ├── buysell_vs_sentiment.png  # Buy/sell distribution chart
│   ├── pnl_distribution.png      # P&L distribution analysis
│   └── key_insights.txt          # Auto-generated insights
├── ds_report.pdf                 # Final analysis report
└── README.md                     # This file
```

## 📈 Key Datasets

1. **Hyperliquid Trading Data**
   - Historical transaction records
   - Columns: Account, Coin, Execution Price, Size USD/Tokens, Side, Timestamp IST, Closed PnL

2. **Fear & Greed Index**
   - Daily market sentiment classifications
   - Columns: Date, Value, Classification (Fear/Greed)

## 🔧 Technologies Used

- **Python 3.11+**
- **Pandas** - Data manipulation and analysis
- **Matplotlib & Seaborn** - Data visualization
- **Google Colab** - Development environment

## 🚀 How to Run

### Option 1: Google Colab (Recommended)
1. Open Google Colab
2. Upload the two CSV datasets:
   - `hyperliquid_trader_data.csv`
   - `fear_greed_index.csv`
3. Copy and paste the code from `notebook_1.ipynb`
4. Run all cells
5. Download generated files from `csv_files/` and `outputs/` folders

### Option 2: Local Environment
```bash
# Install required packages
pip install pandas matplotlib seaborn numpy

# Run the notebook
jupyter notebook notebook_1.ipynb
```

## 📊 Analysis Results

The analysis generates four main visualizations:

1. **Profit vs Sentiment** - Shows average profitability during Fear vs Greed periods
2. **Volume vs Sentiment** - Compares trading volume patterns by market emotion
3. **Buy/Sell Distribution** - Analyzes order type preferences in different sentiment periods
4. **P&L Distribution** - Examines profit/loss distributions across sentiment categories

## 🎯 Key Insights

Based on the comprehensive analysis of trading data across different market sentiment periods:

- **Profitability Paradox:** Traders achieve highest profitability during Extreme Greed periods ($67.89 avg) compared to Extreme Fear periods ($34.54 avg), suggesting momentum strategies outperform contrarian approaches
- **Volume Concentration:** Fear periods generate the highest trading volume ($483M total), indicating increased market activity during uncertainty
- **Position Sizing Patterns:** Traders take significantly larger positions during Fear periods ($7,816 avg trade size) compared to Extreme Greed periods ($3,112 avg), potentially amplifying losses during market downturns
- **Market Participation:** Consistent number of unique accounts (30-32) across all sentiment periods, suggesting the same traders adjust behavior rather than different participants entering/exiting

## 📋 Requirements

pandas>=1.5.0
matplotlib>=3.5.0
seaborn>=0.11.0
numpy>=1.21.0


## 🔍 Future Enhancements

 Add leverage analysis when data becomes available
 Incorporate additional sentiment indicators
 Implement machine learning models for predictive analysis
 Expand to multi-exchange comparison
 Add real-time sentiment tracking

## 📄 Report

Detailed findings and analysis are documented in `ds_report.pdf`, which includes:
 Methodology explanation
 Statistical analysis results
 Visual insights interpretation
 Trading strategy recommendations
 Limitations and future work

## 👤 Author

**Kavin M**  
Data Science Project - Web3 Trading Analysis  
August 2025

## 📞 Contact

For questions about this analysis or collaboration opportunities:
- Email: kavinm.official152@gmail.com
- GitHub: k_a_v_i_n_0_0_2
- LinkedIn: https://www.linkedin.com/in/kavin-m-54088832b/

---

**Note:** This project is for educational and research purposes. Trading decisions should not be based solely on this analysis. Always conduct your own research and consider multiple factors before making financial decisions.# Data-Science-Assignment
# data-science-intern
