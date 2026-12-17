# Bank Marketing Dataset – Exploratory Data Analysis (EDA)

## Cogniza Mini Project 4

**Presented by:** Vishal Vijay  
**Project Domain:** Data Analytics  
**Project Type:** Exploratory Data Analysis (EDA)

---

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Bank Marketing Dataset.

The main objective is to analyse customer demographics, financial behaviour, previous marketing campaigns, subscription patterns, and economic indicators to identify the factors associated with customers subscribing to a bank term deposit.

Python-based data analysis and visualization techniques are used to understand patterns and generate meaningful business insights.

## 2. Dataset Information

- **Dataset Name:** Bank Additional Full
- **Source:** UCI Machine Learning Repository
- **Original Records:** 41,188
- **Features:** 20 input features
- **Target Variable:** `y`
- **Target Categories:** `yes` and `no`

The dataset contains customer information, banking details, marketing campaign information, and economic indicators.

## 3. Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## 4. Project Workflow

### Section A – Data Understanding and Preprocessing
- Dataset loading and inspection
- Dataset structure and data types
- Unique value analysis
- Missing value analysis
- Unknown value analysis
- Duplicate record identification and removal
- Descriptive statistics
- Outlier detection using IQR

### Section B – Demographics and Customer Segmentation
- Customer age distribution
- Job category analysis
- Marital status and education analysis
- Average age by job category
- Age distribution by marital status
- Job and marital status relationship

### Section C – Financial Behaviour and Banking Relationships
- Default, housing loan, and personal loan analysis
- Financial status by job category
- Financial status by education
- Age comparison by loan status
- Combined job, education, and housing loan analysis

### Section D – Marketing Campaign and Subscription Analysis
- Campaign contact statistics
- Campaign attempts versus subscription
- Call duration analysis
- Contact type versus subscription
- Previous campaign outcome analysis
- Monthly subscription patterns
- Day-of-week subscription analysis
- Age group subscription analysis

### Section E – Economic Indicators and Correlation
- Economic indicator statistics
- Economic indicators by subscription outcome
- Correlation analysis
- Correlation heatmap

### Section F – Advanced Analysis and Statistical Testing
- Euribor interest rate range analysis
- Employment variation rate range analysis
- Chi-square statistical test
- Independent samples t-test

## 5. Key Findings

- The dataset contains customer demographic and banking information useful for marketing analysis.
- Most customers were contacted a small number of times during the campaign.
- Customers who subscribed generally had longer call durations.
- Cellular contact showed a higher subscription rate than telephone contact.
- Previous successful campaign outcomes were associated with higher subscription rates.
- Subscription rates varied across months and age groups.
- Economic indicators showed relationships with subscription outcomes.
- Statistical tests identified significant relationships between contact type and subscription, and differences in call duration between subscription groups.

## 6. Business Insights

- Banks can study customer segments to improve marketing strategies.
- Previous campaign success can help identify promising customer groups.
- Contact strategies should be evaluated using subscription rates.
- Economic conditions should be considered when planning marketing campaigns.
- Statistical analysis can help support data-driven marketing decisions.

## 7. Project Files

| File | Description |
|---|---|
| `Bank_Marketing_EDA_Mini_Project_4.ipynb` | Complete Jupyter Notebook with code, analysis, and visualizations |
| `bank-additional-full.csv` | Original Bank Marketing dataset |
| `requirements.txt` | Python library dependencies |

## 8. How to Run the Project

1. Clone or download this repository.
2. Open Google Colab or Jupyter Notebook.
3. Upload the dataset file.
4. Open `Bank_Marketing_EDA_Mini_Project_4.ipynb`.
5. Install the required libraries if necessary.
6. Run the notebook cells sequentially.

## 9. Conclusion

This project demonstrates the use of Exploratory Data Analysis, data preprocessing, statistical analysis, and visualization techniques to understand bank marketing campaign performance.

The findings provide useful insights into customer behaviour and factors associated with term deposit subscriptions.

---

**Project completed as part of Cogniza Mini Project 4.**
