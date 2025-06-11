# 🛠️ Tech Stack

The **Stock Trend Prediction App** is built using a robust stack of Python libraries and third-party services, allowing seamless integration between machine learning, data handling, and UI deployment.

---

## 💻 Programming Language

| Technology | Description |
|------------|-------------|
| **Python 3.10+** | Core language used for model development, API integration, data processing, and deployment |

---

## 🧠 Machine Learning & Deep Learning

| Library | Role |
|--------|------|
| **TensorFlow / Keras** | Building and training the LSTM (Long Short-Term Memory) model |
| **scikit-learn** | Used for data normalization (MinMaxScaler) and preprocessing utilities |

---

## 📊 Data Processing & Visualization

| Library | Role |
|--------|------|
| **pandas** | Handling stock data as DataFrames for slicing, averaging, and cleaning |
| **NumPy** | Efficient numerical computations and matrix transformations |
| **matplotlib** | Generating line plots for closing prices, moving averages, and predictions |

---

## 🌐 Web Application Framework

| Tool | Purpose |
|------|---------|
| **Streamlit** | Lightweight, Python-based web framework for rapid UI development and deployment |

---

## 📡 API Integration

| Service | Function |
|---------|----------|
| **Alpha Vantage** | Fetches daily historical stock data through their `TIME_SERIES_DAILY` API |

> ℹ️ Note: The app uses a free Alpha Vantage API key (`GTFJMDMRP40HCBL8q`), which is rate-limited to **5 calls/min** and **500/day**.

---

## 🧩 External Hosting (Deployment)

| Platform | Usage |
|----------|-------|
| **Streamlit Community Cloud** | Used for hosting the deployed application at:  
[avnish-stock-trend-prediction.streamlit.app](https://avnish-stock-trend-prediction.streamlit.app/) |

---

🔗 Continue to [Project Structure](./Project-Structure) to explore the file organization of this app.
