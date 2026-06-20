# 🏦 Fintech Fraud Detection & Risk Analytics Dashboard

## 📌 Overview
End-to-end fraud detection analysis on 284,807 real credit card transactions, combining SQL, Excel, Machine Learning, and Power BI to identify fraud patterns and predict fraudulent transactions.

---

##  Business Problem
- Which transaction patterns indicate fraud?
- What time of day is most vulnerable to fraud?
- Can we predict fraud before it happens?
- Which features matter most in identifying fraud?

---

## 📂 Dataset
- **Source** : Credit Card Fraud Detection Dataset (Kaggle)
- **Size** : 284,807 transactions
- **Fraud Rate** : 0.17% (492 fraud cases)
- **Features** : 28 anonymized features (V1-V28), Time, Amount, Class

---

##  Tools Used
| Tool | Purpose |
|---|---|
| Python (Pandas, Matplotlib, Seaborn) | Data Cleaning & EDA |
| SQL (SQLite) | Business Query Analysis |
| Excel | Pivot Tables & Charts |
| Scikit-learn | Machine Learning Models |
| Power BI | Interactive Dashboard |

---

##  Key Insights
- **0.17%** fraud rate — highly imbalanced dataset
- **2 AM** is the riskiest hour with 57 fraud cases
- **73%** of frauds are small amounts (under 100) — fraudsters avoid detection
- Fraud average amount (122.21) is higher than normal (88.29)
- **V17, V14, V12** are the strongest fraud predictors

---

## Machine Learning Results
| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| Logistic Regression | 99.92% | 83.95% | 69.39% | 75.98% |
| **Random Forest** | **99.96%** | **94.12%** | **81.63%** | **87.43%** |

✅ Random Forest selected as best model — catches 82% of frauds with minimal false alarms

---

## 💡 Business Recommendations
1. Increase fraud monitoring during **2 AM - 5 AM** window
2. Flag small repeated transactions for review (structuring pattern)
3. Deploy Random Forest model for real-time fraud screening
4. Focus monitoring systems on V17, V14, V12 patterns

---

## 📸 Dashboard Preview
![Dashboard](images/dashboard.png)

---

##  Project Structure
📁 fraud-detection-dashboard/

├── 📁 notebooks/   → Python EDA & ML models

├── 📁 dashboard/   → Power BI file

├── 📁 images/      → Dashboard screenshots

└── README.md

##  About Me
**Isha Gaur**
Aspiring Data Analyst | Open to Work

📧 ishagaur2004@gmail.com
💼 [Isha Gaur](https://www.linkedin.com/in/isha-gaur-25503025a)
