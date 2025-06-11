# 🔐 Privacy & Security

This page outlines how the **Stock Trend Prediction App** handles user data, API interactions, and deployment concerns. The app has been designed with responsible educational use in mind and does not engage in data collection or persistent tracking.

---

## 🔒 What Data Is Handled?

The application processes:

- ✅ **User input**: A stock ticker symbol (e.g., AAPL, TSLA)
- ✅ **API response**: Historical stock data retrieved from the [Alpha Vantage API](https://www.alphavantage.co/)

It does **not** require or collect:

- ❌ Personal identifiable information (PII)
- ❌ Account logins, emails, or credentials
- ❌ Persistent cookies or session tokens

---

## 🌐 API Usage & Safety

- All financial data is fetched in real-time using the **Alpha Vantage API**.
- You must provide a valid API key (`demo` keys are rate-limited).
- API calls are made securely through the `requests` library over HTTPS.
- API keys are **not hardcoded in the public repo** and must be managed securely.

---

## 🛡️ Local vs Deployed Behavior

| Behavior              | Local Instance ✅ | Streamlit Cloud ❗ |
|----------------------|------------------|-------------------|
| Predicted vs Actual  | ✅ Visible        | ❌ Often disabled due to rendering issues or API rate limits |
| API Throttling Risk  | ❌ Minimal        | ⚠️ High (due to multiple users triggering API calls simultaneously) |
| Logs / Traces        | Stored locally   | May be visible in shared logs (non-sensitive only) |

---

## 📘 Summary

- ✅ No user data is stored or logged
- ✅ All data processed is transient and stock-related
- ✅ API calls are secure but subject to rate limits
- ⚠️ Output may vary between local and deployed versions
- ❌ Not suitable for sensitive environments or commercial usage

---

> 📌 Reminder: This project is **strictly for educational purposes** and **should not be used for actual trading or investment analysis**.

🔗 Next: [Disclaimer & Limitations](./Disclaimer-&-Limitations)
