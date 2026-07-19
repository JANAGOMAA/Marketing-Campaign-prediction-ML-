# Marketing Campaign Prediction — ML + Power BI

End-to-end analytics project on 2,240 customers: data cleaning and feature engineering, exploratory analysis, K-Means customer segmentation, and a supervised model that predicts who will respond to the next marketing campaign — visualized in an interactive Power BI dashboard.

![ML Insights Dashboard](Screenshot%202026-06-30%20133801.png)

## Business Problem

The company's last campaign had only a **15% acceptance rate**. Rather than targeting everyone, this project builds a model to identify which customers are actually worth targeting — reducing wasted contacts while catching as many real responders as possible.

## Dataset

2,240 customer records with demographics, purchase history across 6 product categories, purchase channels (web/catalog/store), and responses to 5 prior campaigns. Source: [Kaggle — Marketing Campaign dataset](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign).

## Workflow

**1. Data Cleaning & Feature Engineering**
- Filled 24 missing `Income` values with the median (robust to right-skewed income data)
- Converted `Dt_Customer` to datetime
- Engineered 7 new features: `Age`, `TotalChildren`, `TotalSpending`, `TotalPurchases`, `AvgSpendPerPurchase`, `CustomerTenure`, `TotalAcceptedCampaigns`

**2. Exploratory Data Analysis**
- Income and total spending are moderately correlated (r ≈ 0.66)
- Wine is the highest-spending product category; fruit the lowest
- Only ~14.9% of customers accepted the most recent campaign

**3. Customer Segmentation (K-Means, k=3, chosen via elbow method)**

| Cluster | Size | Segment | Avg Income | Avg Spending | Recency |
|---|---|---|---|---|---|
| 1 | 919 | High-Value | ~$72,762 | ~$1,213 | — |
| 0 | 668 | Active Low-Value | ~$37,371 | ~$181 | ~24 days |
| 2 | 653 | At-Risk | ~$38,561 | ~$187 | ~75 days |

**4. Campaign Response Prediction (supervised learning)**

Three classifiers trained on an 80/20 stratified split, features one-hot encoded, Logistic Regression additionally scaled:

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.88 | 0.70 | 0.31 | 0.43 |
| Decision Tree | 0.83 | 0.44 | 0.40 | 0.42 |
| **Random Forest** ✅ | **0.89** | **0.79** | 0.34 | **0.48** |

**Random Forest** was selected as the final model: highest accuracy and precision, meaning when it predicts a customer will respond, it's right ~79–86% of the time depending on the evaluation slice (see dashboard).

Top predictive features: `TotalSpending`, `Income`, `Recency` — behavior and value predict response far better than demographics like age.

**Class imbalance note:** all three models show high accuracy but low recall, a direct result of only ~15% of customers being positive responders. Threshold tuning, class weighting, or SMOTE would improve recall in a production setting.

## Dashboard

Built in Power BI, three pages:
1. **Customer Profile** — demographics, income distribution, education, age groups
2. **Purchase Behavior** — spending by channel and category, income vs. spending
3. **Campaign Performance** — model comparison, cluster characteristics, feature importance, targeting results

## Repo Structure

```
├── Marketing_project_1.ipynb   # full analysis notebook
├── data/
│   └── marketing_campaign.csv  # raw dataset (add locally, see below)
├── cleaned_data.xlsx           # cleaned + feature-engineered dataset
├── model_metrics.csv           # accuracy/precision/recall/F1 per model
├── confusion_matrix.csv        # Random Forest confusion matrix
├── feature_importance.csv      # Random Forest feature importances
├── marketing project.pbix      # Power BI dashboard
└── requirements.txt
```

## Running It

1. Clone the repo and install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign) and place it at `data/marketing_campaign.csv`.
3. Open `Marketing_project_1.ipynb` and run all cells.

## Tools

Python (pandas, scikit-learn, matplotlib, seaborn), Power BI.
