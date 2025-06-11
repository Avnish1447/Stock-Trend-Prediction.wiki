# ⚙️ Features

The **Stock Trend Prediction App** is equipped with a set of features tailored to provide a comprehensive experience for stock data visualization and forecasting using deep learning.

---

## 🔢 1. Stock Data Fetching

- Uses the **Alpha Vantage TIME_SERIES_DAILY API** to fetch historical stock data.
- Supports any valid **NYSE/NASDAQ ticker symbol** (e.g., `AAPL`, `GOOGL`, `MSFT`, etc.).
- Implements retry logic and error handling to manage API rate limits.

---

## 📊 2. Interactive Visualizations

The app offers intuitive visual plots that help users understand stock trends:

- **Raw Closing Price**: Historical stock prices plotted over time.
- **Moving Averages**:
  - `100-day` moving average
  - `200-day` moving average
- **Predicted vs Actual**: Displays model predictions alongside real stock values (only visible when run locally).

All plots are dynamically generated using `matplotlib` and rendered interactively within the Streamlit interface.

---

## 🧠 3. Deep Learning-Based Forecasting

- Integrates a pre-trained **LSTM (Long Short-Term Memory)** model built with TensorFlow/Keras.
- The model uses a **sequence-to-one** approach:
  - Inputs: 100 consecutive days of closing prices
  - Output: Predicted closing price for the next day
- The model was trained offline and saved as `keras_model.h5`.

---

## ⚙️ 4. Data Pipeline (Under the Hood)

Behind the scenes, the app performs:

- **Data Preprocessing**:
  - Extracts relevant closing prices
  - Scales values between 0 and 1 using `MinMaxScaler`
  - Converts data to LSTM-compatible format using sliding windows

- **Model Prediction**:
  - Loads the trained `.h5` model
  - Applies prediction to the latest sequence
  - Inverse transforms predicted values to actual price scale

---

## 💡 5. Educational Value

This app is purpose-built for **learning and demonstration**. It highlights:

- How to use LSTM for time series forecasting
- How to deploy ML models using **Streamlit**
- How to work with external APIs like **Alpha Vantage**
- How to visualize stock trends meaningfully

---

## 🔒 6. Disclaimers & Limitations

⚠️ **Note:** The app does **not** provide financial advice or real-time trading signals. Model predictions are based solely on historical data and may be inaccurate.

To learn more about its limitations, see the [Disclaimer & Limitations](./Disclaimer-&-Limitations) page.

---

📘 Continue to the [Tech Stack](./Tech-Stack) page to view tools and libraries used in the project.
