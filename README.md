# 🏦 Credit Risk Analysis - Banking Portfolio

## 📋 Project Overview
This project performs an end-to-end exploratory data analysis (EDA) and predictive modeling on a real-world credit risk dataset from Home Credit Group. The goal is to identify key risk factors associated with loan default and build a machine learning model to support credit decision-making.

> **Context:** This type of analysis is performed daily by risk and business intelligence teams in financial institutions to minimize non-performing loans and optimize credit portfolio quality.

---

## 🎯 Business Questions Answered
- What is the overall default rate in the portfolio?
- Which client profiles are most likely to default?
- What financial indicators best predict credit risk?
- Can we build a model to score applicants by risk level?

---

## 📊 Dataset
- **Source:** [Home Credit Default Risk - Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk/data)
- **Size:** 307,511 loan applications | 122 features
- **Target:** Binary (0 = Repaid, 1 = Defaulted)
- **Default Rate:** 8.07% (imbalanced dataset)

---

## 🔍 Key Findings

### Client Risk Profiles
| Risk Factor | High Risk | Low Risk |
|---|---|---|
| Age | 20-30 years (11.4%) | 60-70 years (4.9%) |
| Education | Lower Secondary (10.9%) | Academic Degree (1.8%) |
| Employment | 1-3 years (10.5%) | 10+ years (5.0%) |
| Family Status | Civil marriage (9.9%) | Married (7.6%) |
| Gender | Male (10.1%) | Female (7.0%) |
| Occupation | Low-skill Laborers (17.2%) | — |
| Contract Type | Cash Loans (8.35%) | Revolving Loans (5.48%) |

### Financial Indicators
- Clients with income between **$100k-$150k** show the highest default rate (8.6%)
- Clients earning **$500k+** show the lowest default rate (5.4%)
- **Credit-to-Income ratio** peaks around 2x for most applicants
- Defaulted clients tend to have **higher credit amounts relative to income**

---

## 🤖 Machine Learning Model

### Approach
- **Algorithm:** Random Forest Classifier
- **Imbalance Handling:** class_weight='balanced'
- **Missing Values:** Median imputation (robust to outliers in financial data)
- **Encoding:** Label Encoding for categorical variables
- **Split:** 80% train / 20% test (stratified)

### Results
| Metric | Score |
|---|---|
| AUC-ROC | 0.668 |
| Accuracy | 92% |
| Weighted F1 | 0.88 |

### Top 5 Predictors of Default
1. **Employment Duration** — longer employment = lower risk
2. **Client Age** — older clients = lower risk
3. **Education Level** — higher education = lower risk
4. **Goods Price** — proxy for loan purpose and client profile
5. **Credit Amount** — higher credit = higher exposure

> **Note on AUC-ROC:** A score of 0.668 is realistic for credit risk models using demographic data only. Production models at financial institutions typically achieve 0.65-0.75 with similar feature sets. Improvement paths include XGBoost, SMOTE oversampling, and incorporating bureau credit history data.

---

## 🛠️ Tech Stack
- **Python 3.9**
- **pandas** — data manipulation
- **matplotlib / seaborn** — data visualization
- **scikit-learn** — machine learning

---

## 📁 Project Structure
- `credit_risk_analysis.ipynb` — Main notebook
- `README.md` — Project documentation
- `01_initial_exploration.png` — EDA charts
- `02_client_profile_analysis.png` — Client profile analysis
- `03_financial_analysis.png` — Financial analysis
- `04_model_performance.png` — Model performance
- `05_executive_summary.png` — Executive summary dashboard

---

## 👤 Author
**Raphael V. Costa Oliveira**  
Data Analyst | Chemical Engineer  
📍 Orlando, Florida, USA  
🔗 [LinkedIn](https://www.linkedin.com/in/raphaelv-costa-oliveira-306176135)

---

## 🚀 How to Run
1. Clone this repository
2. Download the dataset from [Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk/data)
3. Place `application_train.csv` in the project folder
4. Open `credit_risk_analysis.ipynb` in Jupyter Notebook
5. Run all cells sequentially
