# alpha_insurance_risk_analaysis3
week 3 
# 📊 Insurance Risk and Profitability Analysis

## 🎯 Project Goal
The primary objective of this project is to develop a foundational understanding of the provided insurance claims data, assess its quality, and uncover initial patterns in **risk** and **profitability** through **Exploratory Data Analysis (EDA)** and **Statistical Thinking**.

## 📁 Repository Structure
* `data/`: Contains the raw and processed data files.
* `notebooks/`: Jypyter notebooks for EDA and modeling.
* `src/`: Python scripts for utility functions (if needed).
* `venv/`: Project's isolated Python environment (ignored by Git).
* `requirements.txt`: List of required Python packages.

## 🔑 Key Performance Indicators (KPIs)
* **Dev Environment Setup:** Successfully configured a reproducible Python virtual environment.
* **Proactivity to self-learn:** Sharing relevant resources and techniques.
* **EDA Techniques:** Employing comprehensive summarization, quality assessment, and multilevel analysis.
* **Statistical Understanding:** Utilizing suitable statistical distributions and plots to support insights.

## 📝 Guiding Questions for Analysis
1.  What is the overall **Loss Ratio** (TotalClaims / TotalPremium) for the portfolio? How does it vary by `Province`, `VehicleType`, and `Gender`?
2.  What are the distributions of key financial variables? Are there **outliers** in `TotalClaims` or `CustomValueEstimate`?
3.  Are there **temporal trends**? Did the claim frequency or severity change over the 18-month period?
4.  Which vehicle makes/models are associated with the **highest and lowest claim amounts**?

## 🛠️ Setup Instructions
1.  **Clone the repository:** `git clone [YOUR-REPO-URL]`
2.  **Activate environment:** `source venv/bin/activate` (or Windows equivalent)
3.  **Install dependencies:** `pip install -r requirements.txt`
4.  **Launch notebook:** `jupyter notebook notebooks/eda_analysis.ipynb`
