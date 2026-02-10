# Trader Performance vs Market Sentiment  
**Primetrade.ai – Data Science / Analytics Intern Round-0 Assignment**

---

## 📌 Objective
The objective of this project is to analyze how **Bitcoin market sentiment (Fear / Greed)** impacts **trader behavior and performance** on Hyperliquid.  
The goal is to uncover **data-driven patterns** that can inform **smarter trading strategies** under different market conditions.

---

## 📂 Datasets
This analysis uses two datasets provided in the assignment:

1. **Bitcoin Market Sentiment (Fear/Greed Index)**  
   - Columns: `date`, `classification`  
   - Classification includes regimes such as Fear, Extreme Fear, Greed, etc.

2. **Historical Trader Data (Hyperliquid)**  
   - Trade-level data including account, execution price, trade size, side, timestamps, PnL, and position information.

> **Note:** Raw datasets are not included in this repository.  
> Please download them from the links provided in the assignment email and place them in a local `data/` directory if you wish to run the notebook.

---

## 🧪 Methodology

### 1. Data Preparation
- Loaded and inspected both datasets
- Verified row/column counts and checked for missing values and duplicates
- Converted timestamps and aligned both datasets at a **daily level**
- Merged trader data with market sentiment using date as the join key

### 2. Feature Engineering
Key metrics were computed at a **daily, per-account level**, including:
- Daily PnL per trader
- Number of trades per day
- Average trade size (USD)
- Long / Short ratio
- Win indicator (profitable vs non-profitable day)
- Leverage proxy (constructed using trade size relative to starting position)

> Since explicit leverage was not available, a leverage proxy was used to capture relative risk-taking behavior.

---

## 📊 Analysis

The analysis addresses the following questions:

### Performance vs Sentiment
- Compared daily PnL distributions and win rates across Fear and Greed regimes
- Evaluated differences in average and median performance

### Behavioral Changes
- Analyzed changes in:
  - Trade frequency
  - Trade size
  - Leverage proxy
  - Directional bias (long/short)
- Assessed how traders adjust behavior based on market sentiment

### Trader Segmentation
Two trader segments were analyzed:
- **High vs Low Leverage traders**
- **Frequent vs Infrequent traders**

Performance and behavior were compared across sentiment regimes for each segment.

---

## 🔍 Key Insights
Some of the high-level insights from the analysis include:
- Trading performance differs across sentiment regimes, with Fear periods generally exhibiting lower returns and higher variability.
- Traders adjust behavior under different sentiment conditions, particularly in terms of trade frequency and risk exposure.
- High-leverage traders tend to underperform during Fear regimes, while frequent traders show relatively stronger performance during Greed regimes.

(All insights are supported by tables and visualizations within the notebook.)

---

## 🎯 Actionable Strategy Recommendations
Based on the findings, the following rules of thumb are proposed:

1. **Risk Management During Fear:**  
   High-leverage traders should reduce exposure during Fear regimes, as leverage amplifies downside risk in adverse market conditions.

2. **Scaling Activity During Greed:**  
   During Greed regimes, increasing trade frequency (rather than leverage) appears to be a more stable way to improve performance for active traders.

---

## 📁 Repository Structure
```text
├── notebook.ipynb        # Complete analysis with charts and explanations
├── README.md             # Project overview and methodology
├── requirements.txt      # Python dependencies
└── .gitignore

▶️ How to Run
Clone the repository
Install dependencies from requirements.txt
Download the datasets using the links provided in the assignment
Place datasets in a local data/ directory
Open and run notebook.ipynb

Notes :-
All charts and tables are rendered directly within the Jupyter Notebook for ease of review.
The notebook is structured to be read top-to-bottom without requiring code execution by the reviewer.