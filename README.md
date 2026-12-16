# FUTURE_DS_03 – Bank Marketing Campaign Analysis

## Data Science & Analytics Internship | Future Interns

### Project Overview

This project focuses on analysing the UCI Bank Marketing dataset to understand customer responses to marketing campaigns and identify factors influencing term-deposit subscriptions.

The analysis explores customer demographics, contact methods, campaign frequency, previous campaign outcomes and economic indicators. Machine learning models were developed to evaluate subscription prediction, and an interactive dashboard was created using Microsoft Power BI to present key findings.

### Project Objectives

- Analyse customer responses to bank marketing campaigns.
- Identify patterns in successful and unsuccessful subscriptions.
- Examine conversion rates across customer demographics.
- Evaluate the relationship between campaign contact frequency and subscription outcomes.
- Compare machine learning classification models.
- Develop an interactive Power BI dashboard.
- Generate meaningful business insights and recommendations.

### Dataset Description

**Dataset:** UCI Bank Marketing – Bank Additional Full Dataset

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing)

| Attribute | Details |
|---|---|
| Original records | 41,188 |
| Records after cleaning | 41,176 |
| Original columns | 21 |
| Duplicate records removed | 12 |
| Target variable | `y` |
| Target classes | Yes / No |

The dataset contains customer demographic information, campaign contact details, previous campaign outcomes and economic indicators.

### Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab
- Microsoft Power BI
- DAX

### Data Preparation

The following preprocessing steps were performed:

1. Inspected dataset structure and data types.
2. Identified and removed 12 duplicate records.
3. Replaced `unknown` categorical values with `Not Specified`.
4. Checked missing values and data consistency.
5. Performed exploratory data analysis.
6. Created additional features, including age groups, campaign groups and previous campaign indicators.
7. Excluded call duration from predictive modelling to avoid data leakage, since it is only known after a call.

**Final cleaned dataset:** 41,176 records and 21 original columns, with additional engineered features used during analysis.

### Exploratory Data Analysis

The analysis examined:

- Overall subscription distribution.
- Conversion rates by job and education.
- Contact method performance.
- Campaign contact frequency.
- Previous campaign outcomes.
- Monthly campaign performance.
- Age-group conversion rates.
- Economic indicators and their relationships.

### Machine Learning Models

Two classification algorithms were implemented and evaluated using an 80:20 stratified train-test split.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 82.88% | 86.56% |
| Subscription Precision | 36% | 43% |
| Subscription Recall | 65% | 63% |
| Subscription F1-score | 46% | 51% |

**Selected Model: Random Forest**

Random Forest achieved higher accuracy, precision and F1-score. Logistic Regression achieved slightly higher recall for the subscription class.

Both models were trained without the `duration` feature to avoid data leakage.

### Power BI Dashboard

An interactive dashboard was developed to present campaign performance and customer conversion insights.

**Key Performance Indicators:**
- Total Customers: 41,176
- Successful Subscriptions: 4,639
- Overall Conversion Rate: 11.27%
- Unsuccessful Subscriptions: 36,537

**Dashboard Visualisations:**
- Subscription Outcome Distribution
- Conversion by Contact Method
- Age-wise Subscription Conversion
- Campaign Frequency vs Conversion
- Previous Campaign Outcome Analysis
- Monthly Campaign Conversion Trends

**Interactive Filters:**
- Campaign Month
- Contact Method

### Key Business Insights

1. **Overall Conversion:** Approximately 11.27% of contacted customers subscribed to the term deposit.

2. **Contact Method:** Cellular contacts recorded a higher conversion rate (14.74%) compared with telephone contacts (5.23%).

3. **Campaign Frequency:** Conversion rates generally decreased as the number of contacts during the current campaign increased.

4. **Previous Campaign Outcome:** Customers with a successful previous campaign outcome showed a substantially higher subscription rate (65.11%).

5. **Age Groups:** Conversion rates varied across age groups. The 65+ category showed a high observed conversion rate, which should be interpreted with consideration of its sample size.

6. **Monthly Performance:** Campaign response rates varied across months, indicating differences in observed campaign performance over time.

### Business Recommendations

- Prioritise effective communication channels based on observed conversion performance.
- Avoid excessive repeated customer contact.
- Consider previous campaign outcomes when planning future campaigns.
- Develop targeted campaign strategies for different customer segments.
- Monitor monthly conversion patterns to support campaign planning.
- Use predictive analytics to assist campaign targeting while evaluating precision and recall.

### Project Limitations

- The dataset contains contacted customers and subscription outcomes, not a complete website visitor-to-customer funnel.
- It does not provide explicit marketing traffic-source attribution.
- The analysis identifies associations and does not establish causation.
- Some customer categories contain relatively few records.
- Model performance may vary with different data and classification thresholds.

### Future Scope

- Hyperparameter tuning and advanced model evaluation.
- Feature importance and explainable machine learning.
- Campaign response prediction using additional algorithms.
- Improved customer segmentation.
- Integration of updated campaign data for ongoing monitoring.

### Project Deliverables

- Cleaned Bank Marketing dataset.
- Python data analysis and machine learning workflow.
- Interactive Power BI dashboard.
- Detailed project report.

### Conclusion

This project demonstrates the application of data analytics, machine learning and business intelligence to understand bank marketing campaign performance.

Through data preparation, exploratory analysis, model comparison and dashboard development, meaningful patterns in customer responses and subscription conversion were identified.

The project provided practical experience in transforming raw data into actionable business insights.

---

**Internship:** Future Interns – Data Science & Analytics Internship  
**Project:** Task 3 – Bank Marketing Campaign Analysis  
**Prepared by:** Yaramala Jahanavi
