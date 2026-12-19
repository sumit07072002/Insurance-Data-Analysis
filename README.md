# Insurance-Data-Analysis
This project focuses on analyzing a Insurance dataset using python libraries to uncover insights related to pricing, trends, demand, claims , and affordability.
Insurance Data Analysis Case Study
End-to-end exploratory data analysis and feature engineering on insurance policy, payment, claims, and medical checkup data. The goal is to understand drivers of customer churn, claim risk, and payment behavior to support retention, pricing, and underwriting decisions.

Problem Statement
An insurance company wants to:

Identify factors that drive customer churn
Understand claim severity and payment patterns
Assess health-related risk indicators
Create engineered features for future predictive modeling
Derive actionable business insights for retention and pricing strategies
Datasets
Dataset	Description	Key Columns
customer_policies.csv	Policy and customer attributes + churn label	Policy ID, Premium, Deductible, Policy Type, Churn, Premium Increase (%)
payments.csv	Payment transactions	Policy ID, Payment Amount, Payment Method, Missed Payment
claims.csv	Claim records	Policy ID, Claim Amount, Claim Status, Year
medical_checkups.csv	Health checkup data	Policy ID, BMI, Blood Pressure, Diabetes Risk
Project Structure
.
├── notebooks/                  # Analysis notebooks by stage
├── data/                       # Raw CSV files
├── outputs/                    # Charts and intermediate results
├── Insurance_Data_Analysis_Project_Summary.pdf
└── README.md
Analysis Pipeline
Sampling & Data Extraction
Stratified sampling on payment method, unique policy extraction, consistency validation.

Univariate Analysis
Distributions, skewness, missing values, outlier detection (IQR), visualizations.

Bivariate Analysis & Data Cleaning
Correlations, quintile/decile analysis, merges, median imputation, outlier removal, z-score standardization.

Advanced Bivariate Analysis
Premium deciles vs churn, policy type impact, multi-variable heatmaps, time trends, premium increase sensitivity.

Feature Engineering
Aggregated metrics, financial ratios, business flags, log transformations, rolling averages, and growth rates.

Key Insights
Strongest churn drivers: Previous Year Claims (corr ≈ 0.43), Previous Year Missed Payments (≈ 0.33), and Premium Increase % (≈ 0.23).
Pricing sensitivity: Churn rate rises steadily with premium increase bins, reaching ~93% in the highest bin.
Claim outliers: Valid high-severity claims exist; they significantly affect averages but are relatively rare.
Missed payments: Do not meaningfully increase average claim amounts.
Health factors: BMI shows little differentiation across diabetes risk categories in this dataset.
Data quality: ~5–7% missing values in key fields; median imputation is appropriate due to high skewness.
Actionable segments: High previous claims + high premium increases + high claim-to-premium ratios identify customers for targeted retention.
Engineered Features
total_claims, total_payments, missed_payment_rate
claim_to_premium_ratio, payment_to_premium_ratio
high_deductible_flag, high_churn_risk_flag
log_premium, log_claim_amount (using np.log1p)
Rolling 3-year average claim amount
Year-over-year premium growth
How to Run
# Install dependencies
pip install pandas numpy matplotlib seaborn scipy

# Place the four CSV files in the data/ folder
# Run the notebooks in order (Stage 1 → Stage 5)
Business Recommendations
Limit large premium increases, especially for customers with prior claims or missed payments.
Prioritize outreach to high-churn-risk segments identified by decile flags and previous claim history.
Use claim-to-premium and payment-to-premium ratios as inputs for risk scoring.
Treat extreme claim amounts as valid high-severity events rather than pure data errors.
Tools & Libraries
Python (pandas, NumPy)
Visualization: matplotlib, seaborn
Statistics: SciPy
Interview Talking Points (STAR)
Situation: Insurance company needed to understand churn drivers and claim risk across multiple datasets.
Task: Perform end-to-end analysis and feature engineering to support retention and pricing decisions.
Action: Stratified sampling, full univariate/bivariate analysis, data cleaning, advanced segmentation, and creation of business-ready features.
Result: Identified clear churn drivers (prior claims, missed payments, premium increases) and delivered a feature set ready for modeling plus actionable segment flags.
