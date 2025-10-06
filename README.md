# Algo_Trading
The project demonstrates how algorithmic trading strategies can be developed using technical indicators and backtesting techniques within TradingView. It aims to optimize entry/exit signals, improve risk–reward ratios, and evaluate profitability metrics under different market regime
# 📈 KAMA Slope + ADX Adaptive Trading Strategy

This repository contains the implementation of the **KAMA Slope + ADX Adaptive Strategy**, developed as part of the IM24010 Algorithmic Trading project.  
The strategy intelligently adapts between **trending** and **sideways** market regimes using **Kaufman’s Adaptive Moving Average (KAMA)** slope and combines it with **ADX** and **Bollinger Bands** for robust trade execution.

---

## 🧩 Strategy Overview

The core idea behind this strategy is **regime detection** — identifying whether the market is trending or ranging — and adapting trading logic accordingly.

- **Trending markets:** Use **ADX-filtered breakout entries**.  
- **Sideways markets:** Use **Bollinger Band mean reversion entries**.  

The daily **KAMA slope** acts as a regime filter:
- If the slope is small → market is sideways  
- If the slope is large → market is trending  

This dynamic behavior allows the strategy to perform well across various market conditions.

---

## ⚙️ Key Components

| Component | Description |
|------------|-------------|
| **KAMA (Kaufman Adaptive Moving Average)** | Detects trend direction and slope for regime classification. |
| **ADX (Average Directional Index)** | Filters strong trends for breakout entries. |
| **Bollinger Bands** | Used for mean reversion entries in sideways markets. |
| **ATR (Average True Range)** | Defines dynamic stop-loss and take-profit levels. |

---

## 📜 Strategy Logic

### 🔹 Regime Detection (Daily)
- Computes **KAMA slope** on daily timeframe.  
- If slope < threshold → sideways regime.  
- Else → trending regime.

### 🔹 Entry Rules
- **Sideways:**  
  - Buy when price crosses **below lower Bollinger Band**.  
  - Sell when price crosses **above upper Bollinger Band**.  

- **Trending:**  
  - If **ADX > 25**, buy on **breakout of recent highs**.  
  - If **ADX > 25**, short on **breakdown of recent lows**.

### 🔹 Exit Rules
- Stop-loss = 2 × ATR  
- Take-profit = 4 × ATR  
- Automatically managed with `strategy.exit()` for both long and short trades.

---

## 🖥️ How to Run

1. Open [TradingView](https://www.tradingview.com/).  
2. Go to the **Pine Editor** (bottom panel).  
3. Copy and paste the code from `CodeofPineScript.txt`.  
4. Click **Add to Chart**.  
5. Go to **Strategy Tester** to see:
   - Net profit  
   - Win rate  
   - Maximum drawdown  
   - Equity curve  

---

## ⚙️ Adjustable Parameters

| Parameter | Default | Description |
|------------|----------|-------------|
| `kamaLenDaily` | 11 | KAMA smoothing length for regime detection |
| `adxThreshold` | 25 | ADX filter threshold for trend strength |
| `trendLookback` | 5 | Lookback period for breakout detection |
| `bbLength` | 20 | Bollinger Band period |
| `bbStd` | 2.0 | Standard deviation for Bollinger Bands |
| `atrLength` | 14 | ATR period for exit calculation |
| `slMult` | 2.0 | Stop-loss multiplier |
| `tpMult` | 4.0 | Take-profit multiplier |

---

## 📊 Outputs and Visuals

- **KAMA Daily Line** → Yellow  
- **ADX Value** → Orange  
- **Bollinger Bands** → Red / Green / Gray  
- **Trade Entries/Exits** → Shown automatically by TradingView strategy engine  

---

## 🔬 Observations (Typical Results)
- Performs well in adaptive regimes (both trend & range).  
- Avoids whipsaws during weak trends.  
- Uses volatility-based exits (ATR) for realistic performance.  

---

## 🚀 Future Enhancements
- Add **position sizing** based on volatility or equity.  
- Use **Supertrend** instead of ATR for adaptive exits.  
- Integrate **risk filters** like RSI or volume-based confirmation.  
- Deploy via broker APIs (e.g., Zerodha, Fyers) using Python.  

---

## 👨‍💻 Author
**Pranay Srivastava**  
IM24010 — Algorithmic Trading Project  

---

## 🧾 Files
| File | Description |
|------|--------------|
| `CodeofPineScript.txt` | Pine Script strategy source code |
| `IM24010_AlgoPresentation.pptx` | Project presentation explaining design, results, and analysis |

