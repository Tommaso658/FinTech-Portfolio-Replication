# FinTech Final Project — Portfolio Replication Strategy

This repository contains the **Final Project** for the *FinTech* course at Politecnico di Milano.  
The goal is to implement a **rule-based portfolio replication** approach combining machine learning, statistical modeling, and risk-based allocation.

---

## 📄 Files in this repository

- **`FINAL PROJECT.pdf`** — Full report with methodology, results, and discussion.
- **`final_project.ipynb`** — Jupyter Notebook containing data analysis, model training, and performance evaluation.
- **`WebApp_Group07_Fintech.py`** — Streamlit web application for interactive Hierarchical Risk Parity portfolio building.  
  Live demo: [Streamlit App](https://webappgroup07fintech.streamlit.app)
- **`Dataset3_PortfolioReplicaStrategyErrataCorrige.xlsx`** — Dataset of weekly financial data (2007–2021), including equity, bond, commodity indices, and futures.

---

## 🛠 Models Implemented
- **Elastic Net** regression for portfolio weight estimation  
- **Ridge regression** on monthly data for low-turnover replication  
- **Kalman Filter** for dynamic weight tracking  
- **Hierarchical Risk Parity (HRP)** allocation  
- **GARCH** volatility forecasting for risk-adjusted hedging  

---

## ▶️ How to Run

### 1. Setup environment
```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -U pip
pip install numpy pandas matplotlib scipy scikit-learn streamlit jupyter arch

