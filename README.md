# Statistics-Statistical-Analysis-Hypothesis-Testing-Python

Project Overview

This project was completed as part of the Data Analyst Job Ready Boot Camp (Batch 2521). The objective of the project was to apply both descriptive and inferential statistical techniques using Python to analyze real-world datasets and make data-driven conclusions through hypothesis testing.

The project covers the complete statistical analysis workflow, including data exploration, distribution analysis, assumption checking, hypothesis testing, and interpretation of results.

🎯 Project Objectives
Apply descriptive statistics to summarize datasets.
Understand data distributions through visualizations.
Detect skewness and outliers using statistical methods.
Perform hypothesis testing using appropriate statistical tests.
Validate assumptions before conducting statistical tests.
Interpret statistical findings and communicate business insights.
📂 Datasets Used
1. Heart Disease Dataset

Used to perform:

One Sample T-Test
Independent Samples T-Test

Key variables:

trestbps (Resting Blood Pressure)
thalch (Maximum Heart Rate)
sex
2. Monthly Revenue Dataset

Used to evaluate the effectiveness of a marketing campaign.

Key variables:

before_campaign
after_campaign

Analysis:

Paired Samples T-Test
3. Iris Dataset (Seaborn)

Used to compare petal lengths across species.

Key variables:

species
petal_length

Analysis:

One-Way ANOVA
Tukey HSD Post Hoc Test
📈 Descriptive Statistics

The project includes:

Mean
Median
Mode
Variance
Standard Deviation
Percentiles
Quartiles
Interquartile Range (IQR)
Five Number Summary
Skewness Analysis
Outlier Detection
Visualizations
Histograms
Kernel Density Estimation (KDE)
Boxplots
Distribution Analysis
🧪 Hypothesis Testing Performed
Question 1: One Sample T-Test

Objective:
Determine whether the average resting blood pressure differs significantly from 130 mm Hg.

Result:
Failed to reject the null hypothesis.

Conclusion:
The average resting blood pressure was not significantly different from 130 mm Hg.

Question 2: Independent Samples T-Test

Objective:
Compare maximum heart rate (thalch) between male and female patients.

Result:
Failed to reject the null hypothesis.

Conclusion:
No statistically significant difference was found between male and female patients.

Question 3: Paired Samples T-Test

Objective:
Evaluate whether a marketing campaign increased store revenue.

Result:
Rejected the null hypothesis.

Conclusion:
The marketing campaign significantly increased average store revenue.

Question 4: One-Way ANOVA & Tukey HSD

Objective:
Determine whether petal length differs among Iris species.

Result:
Rejected the null hypothesis.

Conclusion:
Significant differences exist among species.

Tukey HSD Findings

Significant differences were found between:

Setosa vs Versicolor
Setosa vs Virginica
Versicolor vs Virginica
🛠️ Tools & Technologies
Python
Pandas
NumPy
SciPy
Matplotlib
Seaborn
Statsmodels
Jupyter Notebook
📊 Statistical Techniques Applied
Descriptive Statistics
Data Distribution Analysis
Normality Testing (Shapiro-Wilk Test)
One Sample T-Test
Independent Samples T-Test
Paired Samples T-Test
One-Way ANOVA
Tukey HSD Post Hoc Analysis
Outlier Detection using IQR Method
📚 Key Learning Outcomes
Understanding statistical distributions and variability
Applying appropriate hypothesis tests based on business scenarios
Checking assumptions before statistical testing
Interpreting p-values and significance levels
Communicating statistical findings in business-friendly language
Converting raw data into actionable insights

📌 Final Conclusion

This project demonstrates the practical application of statistical analysis techniques in healthcare, marketing, and research domains. Through descriptive statistics, hypothesis testing, ANOVA, and post-hoc analysis, the project highlights how statistical methods can be used to validate assumptions, test business questions, and support data-driven decision-making.
