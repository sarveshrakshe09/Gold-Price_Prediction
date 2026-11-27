# 🪙 Explainable Gold Price Predictor (USD & INR)

A beginner-friendly data science project built in Python (Google Colab) that predicts future gold rates in both **US Dollars ($)** and **Indian Rupees (₹)**. 

Unlike traditional "black-box" models, this project explains the **"why"** behind price movements using key global economic indicators.

---

## 🚀 Features

- **Live Financial Data Integration:** Automatically pulls historical market data from Yahoo Finance (`yfinance`) for Gold, Silver, Crude Oil, and the S&P 500.
- **Dual Currency Output:** Predicts gold prices in both **USD (per 10g)** and **INR (per 10g)**.
- **Interactive Inputs:** Pauses execution to let users enter custom or live market values for instant, on-demand predictions.
- **Human-Readable Explanations:** Breaks down feature importance to show how much weight Silver, Oil, and Stocks carry in each prediction.
- **Visual Analytics:** Generates side-by-side comparison graphs illustrating actual vs. AI-predicted prices.

---

## 🧠 Why These Economic Factors?

To keep the model transparent and grounded in real-world economics, predictions are driven by three core indicators:

| Indicator | Ticker | Economic Role |
| :--- | :--- | :--- |
| **Silver** | `SLV` | Moves hand-in-hand with gold as a precious metal and safe-haven asset. |
| **S&P 500** | `^GSPC` | Represents broader stock market health and investor risk appetite. |
| **Crude Oil** | `USO` | Acts as a primary indicator for global inflation and energy costs. |

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Environment:** Google Colab / Jupyter Notebook
- **Libraries:** `yfinance`, `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

---

## ⚙️ Getting Started

### Prerequisites
No local installation is required—just a Google account to access **Google Colab**.

### How to Run
1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the `.ipynb` notebook file from this repository (or copy-paste the code into a new cell).
3. Run the cells (`Shift + Enter`) to fetch live data and train the model.
4. Enter your custom market metrics when prompted in the console to view the AI price predictions and explanations.

---

## ⚠️ Disclaimer
*This project is built for educational and data science learning purposes only. Financial markets are inherently volatile—do not use these predictions as financial or investment advice.*
