# 📈 Stock Market Analysis Project
### Analyzing RELIANCE | TCS | INFY (2023-2025)

---

## 🧾 Project Overview

This is a mini real-world **Data Analysis project** where I played the role of a **Data Analyst** working with Indian stock market data. The goal was to analyze stock trends, generate Buy/Sell signals, evaluate a simple strategy, and present insights visually.

---

## 🏢 Stocks Analyzed

| Stock | Symbol | Exchange |
|-------|--------|----------|
| Reliance Industries | RELIANCE.NS | NSE India |
| Tata Consultancy Services | TCS.NS | NSE India |
| Infosys | INFY.NS | NSE India |

**Time Period:** January 2023 — January 2025

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.12 | Main programming language |
| Jupyter Notebook | Development environment |
| yfinance | Download real stock data |
| pandas | Data cleaning and manipulation |
| numpy | Mathematical calculations |
| SQLite3 | Database storage and SQL queries |
| Tableau Public | Charts, Dashboard and Storytelling |

---

## 📂 Project Structure

```
Stock_Market_Analysis/
├── stock_analysis.ipynb    # Main Jupyter Notebook
├── stock_analysis.csv      # Exported data for Tableau
├── stock_data.db           # SQLite database
├── Charts_Dashboard.pdf    # Tableau visualizations
└── Report.pdf              # Short project report
```

---

## 🔄 Project Workflow

### Step 1 — Get & Clean Data
- Downloaded 2 years of real stock data using **yfinance**
- Checked for missing values using **pandas**
- Applied **dropna()** for clean data

### Step 2 — Explore the Data
- Studied closing price trends for all 3 stocks
- Compared how each stock moved over 2 years

### Step 3 — Feature Engineering
Created new columns from existing data:

| Feature | Meaning |
|---------|---------|
| MA20 | Average closing price of last 20 days (short term trend) |
| MA50 | Average closing price of last 50 days (long term trend) |
| Daily Return | % change in price compared to previous day |
| Volatility | How wildly the stock price jumps (20-day std deviation) |

### Step 4 — Build Strategy (Buy / Sell / Hold)
Simple **MA20 vs MA50 Crossover Strategy:**

```
MA20 > MA50  →  BUY  📈 (Recent avg higher = stock going UP)
MA20 < MA50  →  SELL 📉 (Recent avg lower = stock going DOWN)
No data yet  →  HOLD ⏸️ (First 49 days — MA50 not calculated)
```

### Step 5 — Evaluate Results
Compared **Strategy Returns** vs **Normal Holding** (assuming ₹10,000 investment):

| Stock | Normal Holding | Our Strategy | Result |
|-------|---------------|--------------|--------|
| RELIANCE | 1.03x (₹10,300) | 1.38x (₹13,800) | ✅ Strategy WON |
| TCS | 1.33x (₹13,300) | 1.17x (₹11,700) | ❌ Normal WON |
| INFY | 1.31x (₹13,100) | 1.45x (₹14,500) | ✅ Strategy WON |

**Strategy Success Rate: 67% (2 out of 3 stocks)**

### Step 6 — SQL Database
- Stored all stock data in **SQLite** database
- Created table: `stock_data`
- Ran queries to filter BUY and SELL signals

```sql
-- Select all data
SELECT * FROM stock_data;

-- Filter BUY signals
SELECT * FROM stock_data WHERE Signal = 'BUY';

-- Filter SELL signals
SELECT * FROM stock_data WHERE Signal = 'SELL';
```

### Step 7 — Visualization (Tableau)
Created the following charts in Tableau Public:
- 📊 Stock Closing Prices (2023-2025)
- 📈 MA20 vs MA50 Indicator (Individual stocks)
- 📈 Combined MA20 vs MA50 (All 3 stocks)
- 🟢🔴 Buy/Sell/Hold Signals Chart
- 💰 Strategy vs Normal Returns Comparison
- 🖥️ Interactive Dashboard
- 📖 Story with 5 slides

---

## 📊 Key Findings

- **TCS** was the best performing stock (₹3,000 → ₹4,200)
- **INFY** showed strong upward trend (₹1,200 → ₹1,900)
- **RELIANCE** remained relatively stable (₹1,000 → ₹1,500)
- Strategy worked for **2 out of 3 stocks**
- All 3 stocks spent **more days in BUY zone** than SELL zone

---

## 📉 Signal Count Results

| Stock | BUY Days | SELL Days | HOLD Days |
|-------|---------|-----------|-----------|
| RELIANCE | 228 | 214 | 49 |
| TCS | 276 | 166 | 49 |
| INFY | 277 | 165 | 49 |

---

## 🚀 How to Run This Project

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/stock-market-analysis.git
cd stock-market-analysis
```

### 2. Install Required Libraries
```bash
pip install yfinance pandas numpy matplotlib
```

### 3. Open Jupyter Notebook
```bash
jupyter notebook stock_analysis.ipynb
```

### 4. Run All Cells
> Click **Run All** to execute the complete analysis!

---

## 📌 Conclusion

This project successfully analyzed 3 Indian stocks using a simple Moving Average crossover strategy. The strategy gave better results than normal holding for RELIANCE and INFY. TCS was the only exception where simple holding was better. Overall this was a great hands-on experience in data analysis, strategy building, SQL, and data visualization.

---

## 👤 Author

**Devansh R. Rai**
- Interested in Data Science & Analytics
- Tools: Python | SQL | Tableau

---

⭐ **If you found this project helpful, please give it a star!**