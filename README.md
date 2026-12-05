# 🛒 Walmart – Predictive Marketing Analytics

### Machine Learning | Business Intelligence | Marketing Analytics

An end-to-end data analytics project combining customer behaviour analysis, predictive modelling and Power BI visualization to support email marketing campaign decisions.

---

## 🎯 Business Objective

The project addresses two business questions:

1. Which customers are most likely to make a purchase?
2. How much are these customers expected to spend if they purchase?

The objective is to combine both predictions to identify a targeted audience for an email marketing campaign and support commercial decision-making.

---

## 🛠️ Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-168F77?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logoColor=black)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 📊 Dataset

The academic dataset contains 70,000 customer records, including information about:

- Demographic characteristics.
- Household income and composition.
- Historical purchasing behaviour.
- Customer loyalty and membership.
- Preferred sales channels.
- Product category preferences.
- Email marketing engagement.
- Campaign characteristics and promotional offers.

### Target Variables

| Variable | Objective | Model Type |
|---|---|---|
| compra | Predict purchase probability | Classification |
| gasto_medio_usd | Estimate spending conditional on purchase | Regression |

The original purchase rate is 14.89%, indicating a significant class imbalance.

---

## 🔍 Exploratory Data Analysis

The exploratory analysis includes:

- Descriptive statistics.
- Univariate and bivariate analysis.
- Histograms and boxplots.
- Outlier identification.
- Correlation analysis.
- Customer behaviour analysis.
- Target variable analysis.

### Key Insights

- Customers make approximately 10 purchases per year.
- Average annual historical spending is $511.42.
- Average historical transaction value is $49.93.
- Average email open rate is 36%.
- Average email click rate is 8%.
- Historical transaction value has a strong positive correlation with customer spending (0.78).

Potential outliers were retained because they may represent legitimate customer behaviour.

The observed correlations describe associations and do not establish causal relationships.

---

## 🤖 Machine Learning Methodology

The analytical process includes:

1. Exploratory data analysis.
2. Preparation of numerical and categorical variables.
3. Training and test dataset separation.
4. Classification model development.
5. Class imbalance treatment.
6. Model comparison and optimization.
7. Probability calibration.
8. Classification threshold selection.
9. Regression model development.
10. Integration of both predictive models.
11. Customer target selection.
12. Power BI dashboard development.

---

## 1️⃣ Classification – Purchase Probability

The classification model estimates the probability of each customer making a purchase.

### Final Selected Model

Calibrated Logistic Regression.

### Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 76.11% |
| ROC-AUC | 0.7145 |
| Precision | 30.46% |
| Recall | 47.12% |
| Classification threshold | 20% |

The selected threshold reflects a balance between identifying potential buyers and limiting the number of customers targeted by the campaign.

Accuracy alone is insufficient to evaluate this model because of the imbalance between buyers and non-buyers.

---

## 2️⃣ Regression – Estimated Customer Spending

The regression model estimates how much a customer is expected to spend if a purchase occurs.

The regression analysis is conducted using customers with observed purchases.

### Model Comparison

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Multiple Linear Regression | $14.52 | $22.52 | 0.6666 |
| Decision Tree | $15.67 | $25.87 | 0.5599 |
| Random Forest | $15.12 | $24.24 | 0.6137 |
| XGBoost | $14.41 | $22.63 | 0.6631 |

### Final Selected Model

Multiple Linear Regression.

Although XGBoost achieves a slightly lower MAE, Multiple Linear Regression obtains a better RMSE and R².

Following the principle of parsimony (Occam's Razor), the simpler model was selected because the additional complexity of XGBoost did not provide a meaningful overall improvement.

The selected model explains approximately 66.66% of the observed variability in spending in the evaluated sample.

The average absolute prediction error is $14.52, indicating that there is still room for improvement.

---

## 🔗 Integration of Predictive Models

Both models are combined to generate:

- Individual purchase probability.
- Estimated customer spending conditional on purchase.
- Campaign target selection.

Customers with an estimated purchase probability of at least 20% are selected for the proposed campaign.

---

## 📊 Campaign Targeting Results

| KPI | Result |
|---|---:|
| Total customers | 70,000 |
| Selected customers | 16,273 |
| Target audience percentage | 23.25% |
| Overall historical purchase rate | 14.89% |
| Average estimated purchase probability of selected customers | 31.44% |
| Average estimated spending if purchase occurs | $51.71 |

The proposed campaign concentrates marketing efforts on approximately one quarter of the customer database.

The selected audience has an estimated average purchase probability more than twice the overall historical purchase rate.

However, this comparison does not represent a measured increase in actual campaign conversions.

---

## 🖥️ Power BI Dashboard

![Walmart Predictive Marketing Dashboard](walmart_dashboard.png)

The final dashboard translates the predictive results into a business intelligence tool for marketing decision-making.

### Dashboard Features

- Customer and campaign KPIs.
- Target audience distribution.
- Customer ranking by purchase probability.
- Estimated customer spending.
- Purchase probability by sales channel.
- Estimated spending by product category.

### Estimated Spending by Product Category

| Product Category | Estimated Spending |
|---|---:|
| Electronics | $91.49 |
| Home & DIY | $59.42 |
| Toys & Leisure | $48.50 |
| Food & Essentials | $44.52 |
| Fashion | $43.92 |
| Health & Beauty | $32.61 |

Electronics has the highest estimated spending, while online customers show the highest average purchase probability among the analysed sales channels.

---

## 💡 Business Recommendations

- Concentrate campaign resources on the selected customer audience.
- Explore targeted digital marketing strategies.
- Consider product-specific campaigns.
- Monitor actual conversion rates after implementation.
- Evaluate campaign costs, revenue and profitability.
- Compare campaign results with an appropriate control group.

---

## ⚠️ Limitations

- Purchase probabilities are estimates, not guaranteed purchases.
- Estimated spending does not necessarily translate into profitability.
- The spending model was trained using customers with observed purchases.
- Additional data would be required to confirm model generalization.
- The test dataset was used for model comparison and selection.
- Predictions for the full customer database are not an independent validation of model performance.
- Campaign profitability and causal impact have not been established.

Further validation and real campaign results would be required before operational implementation.

---

## 📂 Project Files

| File | Description |
|---|---|
| [Python Notebook](walmart_predictive_marketing.ipynb) | Exploratory analysis, Machine Learning, model evaluation and predictions |
| [Power BI Dashboard](wallmart_pbi.pbix) | Interactive business intelligence report |
| [Dashboard Preview](walmart_dashboard.png) | Visual representation of the final dashboard |

The notebook includes saved analytical outputs. Re-execution requires access to the authorized original dataset.

---

## 🎓 Project Context

Academic case study developed during the Data Analytics Bootcamp at Neoland.

This project demonstrates the integration of exploratory data analysis, Machine Learning, predictive analytics, Business Intelligence and commercial decision-making.

It is an educational case study, not a professional engagement with Walmart.

---

## 👩‍💻 Author

**Isabel Pardo Morales**

Data Analyst | Business Intelligence | Finance & Business Analytics

[GitHub Profile](https://github.com/isabelpardomorales)

