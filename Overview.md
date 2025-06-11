# 🏁 Overview

The **Stock Trend Prediction App** is a web-based interface built using **Streamlit**, which allows users to visualize and forecast stock prices using a trained **LSTM (Long Short-Term Memory)** neural network.

It fetches historical stock data from **Alpha Vantage**, preprocesses it, and provides users with:

- 📊 Historical price trends
- 📈 100-day and 200-day moving average plots
- 🤖 Predicted stock prices based on a deep learning model

---

## 🎯 Project Objectives

The primary goal of this project is to demonstrate the application of deep learning models—specifically LSTM networks—for time series forecasting in the financial domain.

The app serves as:

- A practical **machine learning demonstration** for stock trend prediction  
- A **portfolio project** for students and ML enthusiasts  
- An **educational tool** to explore how LSTM models handle time-series data

> 🔍 Note: The application does not provide real-time trading functionality, and its predictions are **not suitable for financial decision-making**.

---

## 🔍 How It Works (High-Level Flow)

1. **User selects a stock ticker** (e.g., AAPL, TSLA, etc.)
2. **Alpha Vantage API** is queried for historical stock data
3. **100-day and 200-day moving averages** are calculated and plotted
4. Data is **scaled and shaped** for the LSTM model
5. The **pre-trained `keras_model.h5`** model generates predictions
6. Actual vs Predicted prices are plotted for comparison

---

## 🧠 About the Model

The LSTM model used in this project was:

- Trained offline on a sequence of historical stock closing prices
- Designed to learn **temporal patterns** over sliding windows of time
- Saved in `keras_model.h5` and **loaded at runtime** by the app

The training process is not part of this repository but can be recreated with similar LSTM architectures.

---

## 📈 Use Cases

While not intended for real-time investment, this project is ideal for:

- Understanding **sequence modeling**
- Practicing with **API integrations** and deployment pipelines
- **Exploring limitations** of AI in financial prediction

---

📘 Continue to the [Features](./Features) page to explore what the app can do.
