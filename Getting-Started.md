# 🚀 Getting Started

This page will guide you through setting up and running the **Stock Trend Prediction App** on your local machine. The app uses a pre-trained LSTM model (`keras_model.h5`) and requires Python 3.10 or higher.

---

## 🖥️ 1. Clone the Repository

First, clone the repository to your local system using:

```bash
git clone https://github.com/Avnish1447/Stock-Trend-Prediction.git
cd Stock-Trend-Prediction
````

---

## 📃 2. Install Dependencies

All necessary packages are listed in the `requirements.txt` file. Install them using:

```bash
pip install -r requirements.txt
```

---

## 📁 3. Ensure Model is Present

✅ `keras_model.h5` is already included in the repository. Make sure it exists in the project root:

```plaintext
stock-trend-prediction/
├── app.py
├── keras_model.h5
├── ...
```

No training or separate download is required.

---

## ▶️ 4. Run the Application

Use Streamlit to launch the web app:

```bash
streamlit run app.py
```

This will start a local server, usually at:

```
http://localhost:8501
```

Open the link in your browser to begin exploring.

---

## 🧪 Test Prediction Flow

To verify everything is working:

1. Enter a valid stock ticker (e.g., `AAPL`, `GOOGL`)
2. Press **Enter**
3. You’ll see:

   * Historical price charts
   * Moving averages (100-day, 200-day)
   * Predicted vs actual price chart *(only available locally)*

---

## ⚠️ Warning

This application is for **educational purposes only**.
It is **not intended for financial or trading use**.
The developer assumes **no responsibility** for any investment decisions based on this tool.

---

🔗 Next: [Disclaimer & Limitations](./Disclaimer-&-Limitations)

