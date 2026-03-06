# Trader Performance vs Market Sentiment Analysis

## Overview

This project analyzes the relationship between **Bitcoin market sentiment (Fear & Greed Index)** and **trader behavior and performance** on the Hyperliquid trading platform.

The goal is to understand how market sentiment influences trading activity, profitability, and trader behavior. The analysis identifies patterns in trading outcomes under different sentiment conditions and proposes potential trading strategies based on these observations.

---

## Datasets

Two datasets were used for this analysis.

### 1. Bitcoin Fear & Greed Index Dataset

This dataset provides daily sentiment values that reflect the emotional state of the cryptocurrency market.

Columns include:

- **timestamp** – Unix timestamp of the record  
- **value** – Fear & Greed index score  
- **classification** – Market sentiment category (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)  
- **date** – Calendar date of the sentiment value  

---

### 2. Hyperliquid Historical Trader Dataset

This dataset contains transaction-level trading activity.

Important columns include:

- **Account** – Unique trader identifier  
- **Coin** – Cryptocurrency traded  
- **Execution Price** – Price at which the trade was executed  
- **Size Tokens / Size USD** – Trade size  
- **Side / Direction** – Trade direction (long or short)  
- **Closed PnL** – Realized profit or loss from the trade  
- **Timestamp IST** – Time of trade execution  

---

## Methodology

### Data Preparation

The following preprocessing steps were performed:

1. Loaded both datasets using **Pandas**
2. Checked dataset shapes, column names, and data types
3. Identified and removed rows containing missing values
4. Verified that no duplicate records were present
5. Converted timestamp columns into datetime format
6. Extracted daily dates from timestamps
7. Merged trader data with sentiment data using the **date** column

This allowed each trade to be associated with the market sentiment on the day it occurred.

---

### Feature Engineering

Several key metrics were created to analyze trader behavior:

- **Daily PnL per trader**
- **Win rate** (percentage of profitable trades)
- **Trade frequency per day**
- **Long vs Short trade ratio**
- **Trader exposure segmentation (High vs Low exposure)**

These metrics helped evaluate trader performance and behavior across different sentiment conditions.

---

## Analysis

### 1. Trader Profitability vs Market Sentiment

Average trader profit was analyzed across different market sentiment conditions.

**Observation**

Trader profitability varies significantly across sentiment conditions. The highest average profits appear during **Extreme Fear periods**, suggesting that traders may benefit from price rebounds during highly pessimistic market conditions.

This pattern indicates the possibility of **contrarian trading strategies**, where traders take positions when markets appear oversold.

---

### 2. Profit Distribution by Sentiment

A boxplot analysis was used to visualize the distribution of profits and losses under different sentiment conditions.

**Observation**

- Most trades cluster around small profit or loss values.
- Fear-driven markets show larger positive profit outliers.
- Greed markets show both large gains and losses, indicating higher volatility and risk.

---

### 3. Trader Segmentation

#### High vs Low Exposure Traders

Trades were segmented based on whether the trade size exceeded the median trade value.

**Observation**

The dataset contains nearly equal numbers of high-exposure and low-exposure trades, allowing comparison between traders taking larger versus smaller positions.

---

#### Frequent vs Infrequent Traders

Trading frequency was calculated by counting the number of trades executed by each account.

**Observation**

Some traders execute thousands of trades while others trade far less frequently. This suggests the presence of **high-frequency traders as well as occasional traders**, indicating diverse trading strategies.

---

## Key Insights

1. Trader profitability varies significantly across market sentiment conditions.
2. Fear-driven markets appear to provide larger profit opportunities due to higher volatility.
3. Trading behavior and performance differ across trader segments such as high-exposure traders and frequent traders.

---

## Strategy Recommendations

### Strategy 1 – Risk Reduction During Greed Markets

During **Greed and Extreme Greed market conditions**, markets may become overly optimistic and prone to sudden corrections.

Recommendation:

Reduce leverage and position sizes during highly optimistic market conditions to protect against downside risk.

---

### Strategy 2 – Opportunistic Trading During Fear Markets

Fear-driven markets often produce temporary price dislocations.

Recommendation:

Use **contrarian trading strategies during Fear periods** to capitalize on oversold conditions and potential price rebounds.

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Google Colab  

---

## How to Run the Project

1. Clone the repository
