# Bitcoin Market Sentiment & Trader Performance Analysis

**A data-driven analysis exploring the relationship between Bitcoin market sentiment and trader performance on Hyperliquid.**

## 📊 Project Overview

This project investigates hidden patterns between trader performance metrics on Hyperliquid and Bitcoin's Fear & Greed Index (FGI). By analyzing ~211K individual trade executions across multiple accounts and coins, we uncover actionable insights that can drive smarter trading strategies.

**Key Questions:**

- Does market sentiment (Fear vs Greed) correlate with trader profitability?
- Which trading behaviors perform better during different sentiment phases?
- Can market sentiment be used as a leading indicator for trader success?

## 📁 Dataset Description

### 1. **Bitcoin Fear & Greed Index** (`fear_greed_index.csv`)

- Daily sentiment classification on a scale from "Extreme Fear" to "Extreme Greed"
- Derived from multiple on-chain and market indicators
- Used to contextualize market conditions during trade execution

### 2. **Hyperliquid Historical Trader Data** (`historical_data.csv`)

- ~211K individual trade executions
- Multiple trading accounts and cryptocurrency pairs
- Contains detailed trade metrics: entry/exit prices, PnL, execution timing, etc.

## 🔧 Requirements

- Python 3.8+
- See `requirements.txt` for all dependencies

### Installation

```bash
# Clone the repository
git clone https://github.com/YashR2317/Assignment.git
cd Assignment

# Install dependencies
pip install -r requirements.txt
```

## 📓 Notebook Structure

The analysis is organized in `analysis.ipynb` with the following sections:

1. **Setup & Data Loading** - Import libraries and load datasets
2. **Data Cleaning & Preprocessing** - Handle missing values, format conversions, and data validation
3. **Exploratory Data Analysis (EDA)** - Understand distributions, trends, and key statistics
4. **Sentiment Analysis** - Categorize market sentiment periods
5. **Performance Correlation Analysis** - Examine relationships between sentiment and trading outcomes
6. **Key Insights & Visualizations** - Present findings with charts and statistical summaries
7. **Recommendations** - Actionable trading strategy suggestions

## 🚀 Quick Start

1. **Open the Jupyter Notebook:**

   ```bash
   jupyter notebook analysis.ipynb
   ```

2. **Run all cells** to reproduce the complete analysis

3. **Explore visualizations** and interpret the statistical findings

## 📊 Key Insights

The analysis reveals:

- Trader behavior patterns across different market sentiment phases
- Statistical correlations between Fear & Greed Index and trading profitability
- Performance metrics breakdown by sentiment classification
- Distribution of successful vs unsuccessful trades in each sentiment regime

## 🛠️ Technologies Used

- **Data Processing:** pandas, numpy
- **Statistical Analysis:** scipy
- **Visualization:** matplotlib, seaborn
- **Notebook Environment:** Jupyter

## 📈 Visualizations Included

- Sentiment distribution over time
- Trader performance heatmaps by sentiment
- Profit/Loss distributions across sentiment phases
- Correlation matrices between key metrics
- Time-series analysis of trading activity

## 💡 Use Cases

- **Risk Management:** Adjust position sizing based on market sentiment
- **Strategy Development:** Optimize trading strategies for specific sentiment phases
- **Portfolio Analysis:** Understand how sentiment affects overall portfolio performance
- **Market Timing:** Use sentiment as a factor in entry/exit decisions

## 📝 Notes

- Data preprocessing handles outliers and missing values appropriately
- Statistical tests validate findings with p-values and confidence intervals
- Results are contextual and should be combined with other analysis methods
- Past performance does not guarantee future results

## 🤝 Contributing

Contributions are welcome! Please feel free to:

- Report issues or bugs
- Suggest improvements or additional analysis
- Submit pull requests with enhancements

## 📄 License

This project is open source. Please check the LICENSE file for details.

## 👤 Author

**Yash R**  
GitHub: [@YashR2317](https://github.com/YashR2317)

## ⚠️ Disclaimer

This analysis is for educational and research purposes only. It should not be considered as financial advice. Always conduct your own research and consult with financial professionals before making trading decisions.

---

**Last Updated:** July 2026  
**Data Source:** Hyperliquid & Fear & Greed Index API
