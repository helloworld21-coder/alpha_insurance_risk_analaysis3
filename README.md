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
# Task 1: Exploratory Data Analysis (EDA) & Loss Ratio Analysis

## Overview
This project focuses on analyzing insurance data to understand the patterns in claims, premiums, and loss ratios. The analysis includes:

- Loss ratios by province
- Monthly loss ratio trends
- Average total claims by vehicle make
- Identification of months with the highest loss ratios
- Overall loss ratio for the dataset

## Dataset
The dataset contains the following key columns:

- `Province`: Province of the policyholder
- `YearMonth`: Year and month of the policy
- `Make`: Vehicle manufacturer
- `TotalPremium`: Total premium collected
- `TotalClaims`: Total claims paid
- `PoliciesCount`: Number of policies
- `ClaimsCount`: Number of claims

## EDA & Key Findings

### 1. Loss Ratio by Province
| Province          | Loss Ratio |
|------------------|------------|
| Gauteng           | 1.23       |
| KwaZulu-Natal     | 1.08       |
| ...               | ...        |

### 2. Monthly Loss Ratio Trends
| YearMonth | Loss Ratio |
|-----------|------------|
| 2013-10   | 0.00       |
| 2013-11   | 2.35       |
| ...       | ...        |

### 3. Average Total Claims by Vehicle Make
| Make   | Avg Total Claims |
|--------|-----------------|
| SUZUKI | 420             |
| JMC    | 190             |
| ...    | ...             |

### 4. Overall Loss Ratio
The overall loss ratio (TotalClaims / TotalPremium) is:


### 5. Months with Highest Loss Ratio
| YearMonth  | Policies Count | Total Premium | Total Claims | Claims Count | Loss Ratio | Claim Frequency | Claim Severity |
|------------|----------------|---------------|--------------|--------------|------------|----------------|----------------|
| 2014-03-01 | 264            | 98577.19      | 322785       | 12           | 3.274      | 0.045          | 26898.75       |
| 2013-11-01 | 78             | 21307.47      | 50585.08     | 2            | 2.374      | 0.025          | 25292.54       |
| 2014-12-01 | 3478           | 3859253       | 6237473      | 206          | 1.616      | 0.059          | 30278.99       |
| 2015-04-01 | 5468           | 6500269       | 9076825      | 340          | 1.396      | 0.062          | 26696.54       |
| 2014-05-01 | 659            | 375911.7      | 518042.7     | 28           | 1.378      | 0.042          | 18501.53       |

## Conclusion
- Gauteng has the highest loss ratio among provinces.
- Certain months, like March 2014 and November 2013, had unusually high loss ratios.
- SUZUKI has the highest average claims among vehicle makes.
- The overall loss ratio slightly exceeds 1, indicating claims slightly exceed premiums collected.

## How to Run
1. Load the dataset into a pandas DataFrame.
2. Perform preprocessing (convert dates, handle missing values if any).
3. Compute loss ratios:
   ```python
   df['loss_ratio'] = df['TotalClaims'] / df['TotalPremium']



