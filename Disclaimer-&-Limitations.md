# ⚠️ Disclaimer & Limitations

This application is intended **strictly for educational and research purposes**. It demonstrates time-series forecasting using LSTM models applied to financial market data. **It is not designed for real-world trading or investment decision-making.**

---

## ❗ Legal Disclaimer

- This project **does not provide investment advice**.
- The developer is **not a licensed financial advisor**.
- No warranty is provided for the accuracy or reliability of predictions.
- **Use of this app is entirely at your own risk.**

---

## 🔍 Model Limitations

Although the LSTM model offers trend prediction based on historical closing prices, it is constrained by:

- 🔹 The limited volume and granularity of training data
- 🔹 Lack of access to live, intraday, or tick-by-tick data
- 🔹 No awareness of:
  - Fundamental company metrics
  - Breaking news
  - Economic indicators
  - Sentiment analysis

> ⚠️ The model **cannot** predict market-moving events, earnings surprises, or macroeconomic shifts.

---

## 📉 Performance Caveats

- Trained on daily closing prices only
- Susceptible to **overfitting** and **drift** as market dynamics evolve
- No ensemble or multi-feature engineering applied
- Results may vary significantly depending on ticker symbol and date range

---

## 🔗 API Restrictions

The app uses [Alpha Vantage](https://www.alphavantage.co/) as its data source:

- Free API tier has a **rate limit** of 5 calls per minute and 500 per day
- Rapid or concurrent requests may cause:
  - Data fetch delays
  - Incomplete predictions
  - Application errors or unresponsive interface

---

## 🧠 Intended Use Cases

This app is built to:

- Demonstrate time-series prediction using LSTMs
- Visualize technical indicators like moving averages
- Serve as a starting point for portfolio or academic projects

It is **not** suitable for:

- Real-time trading bots
- Portfolio management systems
- Financial consulting platforms

---

## ✅ Summary

| Domain                | Status       |
|-----------------------|--------------|
| Financial advisory    | ❌ Not allowed |
| Educational use       | ✅ Allowed and encouraged |
| Commercial deployment | ❌ Prohibited |
| Data storage          | ❌ No personal data stored |
| API security          | ✅ Handled via HTTPS |

> 🚨 **Do NOT use this application to make real trading or investment decisions.** Any reliance on this software for financial gain may result in significant losses.

