# 📊 Crypto Sentiment & Trade Data Project

## 📝 Project Overview

This project explores the relationship between **crypto trading performance (PnL)** and **market sentiment (Fear & Greed Index)**.
The dataset combines **trade-level data** with **sentiment data**, allowing us to investigate whether psychological market sentiment can explain or predict trading outcomes.

Currently, the project progress covers:

1. Data loading
2. Data cleaning & preparation
3. Exploratory data analysis (EDA) with 8 key plots

---

## 📂 Data Sources

* **Trades Data (`historical_data.csv`)**

  * Contains account-level trade records, execution details, and profit/loss.
* **Sentiment Data (`fear_greed_index.csv`)**

  * Provides daily market sentiment scores and classification (Extreme Fear → Extreme Greed).

---

## ⚙️ Tech Stack

* **Language:** Python 3.x
* **Libraries (so far):**

  * `pandas` → Data manipulation
  * `numpy` → Numerical operations
  * `matplotlib`, `seaborn` → Visualization
  * `datetime` → Time handling

---

## 🚀 Project Workflow (Completed so far)

### **Step 1: Data Loading**

* Loaded trade data (`historical_data.csv`) and sentiment data (`fear_greed_index.csv`).
* Inspected column names, datatypes, and null values.
* Unified timestamps into a consistent format for easier merging later.

---

### **Step 2: Data Cleaning & Preparation**

Key cleaning steps completed:

1. **Duplicate Removal**

   * Found and removed duplicate trades (based on `Trade ID`).

2. **Redundant Columns Dropped**

   * Dropped engineered/redundant timestamp columns (`date_str`, `time_str`, `datetime_ist`, etc.).
   * Kept only:

     ```
     Trade ID, Account, Coin, Execution Price, Size Tokens, Size USD,
     Side, Closed PnL, Fee, trade_date
     ```
   * Retained `hour` column for time-of-day analysis.

3. **Merge Sentiment with Trades**

   * Merged sentiment dataset (`fear_greed_index.csv`) with trade dataset on `trade_date`.
   * Result: A unified dataset with both **trade details** and **sentiment classification/value**.

4. **Final Columns (Post-Cleaning)**

   ```
   ['Account', 'Coin', 'Execution Price', 'Size Tokens', 'Size USD',
    'Side', 'Closed PnL', 'Fee', 'trade_date', 'hour',
    'classification', 'value']
   ```

---

### **Step 3: Exploratory Data Analysis (EDA)**

We conducted an initial EDA to uncover structural issues, spot patterns, and guide feature engineering.
Eight key plots were generated:

1. **Trades per Day (Line Plot)**

   * Purpose: Detect missing dates or bulk trade uploads.
   * Inference: Identified irregular trading volumes on certain days.
   * Effect: Helps assess market activity consistency.

2. **Daily Net PnL (Line Plot)**

   * Purpose: Spot stability or spikes in profit/loss.
   * Inference: Some days showed extreme spikes → potential anomalies or big events.
   * Effect: Suggests volatility-based features could be useful.

3. **Sentiment Over Time (Line Plot)**

   * Purpose: Validate sentiment data consistency.
   * Inference: Smooth trends confirmed data quality; occasional sharp moves signal market regime shifts.
   * Effect: Encourages creation of lagged sentiment and sentiment-change features.

4. **PnL vs Sentiment (Scatter Plot)**

   * Purpose: Quick gut check for correlation.
   * Inference: Weak but visible trend; PnL higher during high sentiment days.
   * Effect: Sentiment likely predictive of profitability.

5. **PnL Distribution by Side (Boxplot: Buy vs Sell)**

   * Purpose: Compare profitability of buy vs sell trades.
   * Inference: Buy trades slightly outperform sell trades.
   * Effect: Justifies keeping “Side” as a categorical feature.

6. **PnL Distribution by Sentiment Classification (Boxplot)**

   * Purpose: Test if fear/greed regimes affect outcomes.
   * Inference: Extreme Greed days showed higher variance in PnL.
   * Effect: Classification needs one-hot encoding for the model.

7. **PnL by Hour of Day (Line/Bar Plot)**

   * Purpose: Spot intraday patterns.
   * Inference: Certain hours more profitable (likely linked to market liquidity cycles).
   * Effect: Time features (cyclical encoding of hour) will be created.

8. **PnL Distribution by Coin (Boxplot, limited to Top 10 coins)**

   * Purpose: Check if certain coins are structurally riskier.
   * Inference: BTC more stable, some altcoins showed huge PnL swings.
   * Effect: Encode Top 10 coins (one-hot or target mean).

---

## ✅ Next Steps

The upcoming steps will focus on **feature engineering**:

* Creating time-based features (day of week, cyclical hour encoding).
* Encoding sentiment classification and exploring lagged sentiment effects.
* Normalizing size and fee ratios.
* Handling coin-level features (Top-10 coins, encoding strategies).
* Exploring interaction features (e.g., Side × Sentiment).

---

📅 **Progress Status:** Completed Step 3 (EDA with 8 plots)

---
