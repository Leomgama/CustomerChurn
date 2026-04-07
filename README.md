# Customer Churn Prediction — B2B Office & Industrial Supply Distributor

This project predicts customer churn for a fictional office and industrial supply distributor operating in South Carolina. I combined transactional sales data with customer demographics to identify which customers are most likely to leave, and scored active customers by churn risk.

## Dataset

The dataset simulates a B2B distributor with three branches (Columbia, Charleston, Greenville) selling across five product categories: Office Supplies, Janitorial, Breakroom, IT Peripherals, and Safety Equipment.

| File | Description |
|------|-------------|
| `customers_sc.csv` | 544 customers with profile data (segment, industry, contract type, satisfaction score, support tickets, tenure) |
| `sales_2024_2025.csv` | 10,586 order records from active customers |
| `sales_churn_2024.csv` | 647 order records from churned customers |
| `products.csv` | 29-product reference catalog |

## Approach

1. **Feature Engineering** — aggregated sales by customer (total spend, order count, avg ticket, days since last purchase) and merged with customer profile features (segment, industry, contract type, satisfaction, support tickets, tenure).
2. **EDA** — explored churn distribution, churn rate by segment and contract type, satisfaction score patterns, and feature correlations.
3. **Modeling** — trained a Random Forest Classifier with 30 features after encoding categorical variables with one-hot encoding.
4. **Prediction** — scored 446 active customers into churn risk categories (Very Low, Low, Medium, High).

## Key Findings

- **Days since last purchase** is the strongest churn predictor (~20% feature importance).
- **Month-to-month contracts** churn at roughly 2x the rate of annual contracts.
- **Satisfaction scores** below 3.5 are strongly associated with churned customers.
- **Support ticket volume** is the 3rd most important feature — more issues means higher churn risk.

## Tools

- Python, Pandas, NumPy
- Scikit-learn (Random Forest, StandardScaler)
- Matplotlib, Seaborn

## How to Run

```bash
git clone https://github.com/Leomgama/CustomerChurn.git
cd CustomerChurn
pip install -r requirements.txt
jupyter notebook customers_churn.ipynb
```

## Author

Leonardo — [GitHub](https://github.com/Leomgama) · [LinkedIn](https://www.linkedin.com/in/leonardo-gama-a99648279/)
