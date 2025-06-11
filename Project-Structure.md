

# 🗂️ Project Structure

This section describes the overall directory layout of the **Stock Trend Prediction App** repository. It helps contributors and users navigate through the codebase efficiently.

---

## 📁 Directory Overview

```plaintext
stock-trend-prediction/
├── keras_model.h5          # Pre-trained LSTM model for predictions
├── app.py                  # Streamlit application script
├── requirements.txt        # Required Python dependencies
├── README.md               # Project introduction and documentation
├── output_graphs/          # Visual output of predictions and moving averages
│   ├── 100.png
│   ├── 100 and 200.png
│   └── Predicted.png
````

---

## 📌 Key Components

| File/Folder        | Description                                                            |
| ------------------ | ---------------------------------------------------------------------- |
| `app.py`           | Core Streamlit script that powers the web interface                    |
| `keras_model.h5`   | Pre-trained LSTM model used for making stock trend predictions         |
| `requirements.txt` | Lists all the necessary Python libraries needed to run the app         |
| `output_graphs/`   | Contains images showing MA-100, MA-200, and actual vs predicted trends |
| `README.md`        | Project overview, setup instructions, tech stack, and disclaimers      |


---

🔗 Next: [Getting Started](./Getting-Started) – Learn how to set up the environment and run the app locally.