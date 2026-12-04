# Employee-Turnover-Prediction
Developed a Machine Learning model to predict employee turnover using EDA, K-Means Clustering, SMOTE, and K-Fold Cross-Validation, providing insights and targeted employee retention strategies.


# Employee Turnover Prediction – Portobello Tech

## Project Overview

This project focuses on predicting employee turnover at Portobello Tech using Machine Learning techniques. The objective is to identify employees who are likely to leave the organization by analyzing factors such as job satisfaction, performance evaluation, workload, salary level, number of projects, and years spent in the company.

The project uses Exploratory Data Analysis (EDA), employee clustering, SMOTE, and machine learning classification algorithms to understand employee turnover patterns and develop effective employee retention strategies.

## Business Problem

Portobello Tech aims to reduce employee turnover by identifying employees who may leave the organization.

The HR department maintains employee-related information, including work experience, satisfaction levels, performance evaluations, working hours, promotions, and salary levels.

The goal is to analyze historical employee data, predict potential employee turnover, and provide actionable recommendations to improve employee satisfaction and retention.

## Project Objectives

1. Perform data quality checks and identify missing values.
2. Conduct Exploratory Data Analysis (EDA) to understand the major factors contributing to employee turnover.
3. Apply clustering techniques to employees who left the organization based on satisfaction and performance evaluation.
4. Handle class imbalance using the SMOTE (Synthetic Minority Over-sampling Technique).
5. Implement K-Fold Cross-Validation for reliable model training and evaluation.
6. Compare machine learning models, identify the best-performing model, and justify the evaluation metrics.
7. Recommend targeted employee retention strategies based on the analysis.

## Tools and Technologies

- **Programming Language:** Python
- **Libraries:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Class Imbalance Handling:** Imbalanced-learn (SMOTE)
- **Clustering:** K-Means Clustering
- **Model Evaluation:** Classification Report, Confusion Matrix, Precision, Recall, F1-Score, ROC-AUC
- **Environment:** Jupyter Notebook

## Dataset Description

The dataset contains employee-related information that helps identify patterns associated with employee turnover.

Important attributes include:

- **Satisfaction Level:** Employee satisfaction score.
- **Last Evaluation:** Employee's latest performance evaluation score.
- **Number of Projects:** Total projects handled by the employee.
- **Average Monthly Hours:** Average working hours per month.
- **Time Spent in Company:** Number of years spent in the organization.
- **Work Accidents:** Whether the employee experienced a workplace accident.
- **Promotion in Last 5 Years:** Whether the employee received a promotion.
- **Department:** Employee's department.
- **Salary:** Employee's salary category.
- **Left:** Indicates whether the employee left the organization.

## Analysis Performed

### 1. Data Quality Checks
- Loaded the employee dataset using Pandas.
- Checked dataset dimensions and data types.
- Identified missing and duplicate values.
- Examined data consistency and quality.
- Prepared the dataset for further analysis.

### 2. Exploratory Data Analysis (EDA)
- Analyzed employee turnover distribution.
- Studied the relationship between satisfaction and employee turnover.
- Examined the impact of workload and working hours.
- Evaluated the influence of salary and promotions.
- Identified important factors associated with employee attrition.
- Visualized patterns using charts, graphs, and correlation heatmaps.

### 3. Employee Clustering
- Selected employees who left the organization.
- Used satisfaction level and last evaluation scores for clustering.
- Applied K-Means Clustering.
- Identified different employee groups based on satisfaction and performance.
- Visualized employee clusters to understand turnover patterns.

### 4. Handling Class Imbalance Using SMOTE
- Examined the distribution of employees who stayed and left.
- Identified class imbalance in the target variable.
- Applied SMOTE to balance the training dataset.
- Improved the model's ability to identify employees likely to leave.

### 5. K-Fold Cross-Validation
- Applied K-Fold Cross-Validation to evaluate model stability.
- Trained machine learning models using multiple data splits.
- Compared performance across different folds.
- Evaluated model generalization and consistency.

### 6. Machine Learning Model Development
- Built classification models to predict employee turnover.
- Compared different machine learning algorithms.
- Evaluated models using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - ROC-AUC
  - Confusion Matrix
- Selected the best-performing model based on evaluation results.

### 7. Employee Retention Strategies
- Recommended workload management for employees experiencing excessive working hours.
- Suggested career development and promotion opportunities.
- Proposed salary improvement strategies where appropriate.
- Encouraged employee engagement and satisfaction programs.
- Recommended targeted retention initiatives for employees identified as potentially at risk.

## Machine Learning Concepts Used

| Concept | Application |
|---|---|
| Data Preprocessing | Cleaning and preparing employee data |
| Exploratory Data Analysis | Identifying turnover patterns |
| K-Means Clustering | Grouping employees based on satisfaction and evaluation |
| SMOTE | Handling class imbalance |
| K-Fold Cross-Validation | Evaluating model stability |
| Classification Algorithms | Predicting employee turnover |
| Model Evaluation | Comparing model performance |

## Key Business Insights

The analysis aims to identify:

- Factors most strongly associated with employee turnover.
- Employee groups with different satisfaction and evaluation patterns.
- The relationship between workload and employee attrition.
- The influence of salary, promotions, and job satisfaction.
- Employees who may benefit from targeted retention initiatives.

## Business Recommendations

Based on the analysis, Portobello Tech can consider:

1. **Employee Engagement:** Conduct regular employee satisfaction surveys.
2. **Workload Management:** Monitor excessive working hours and distribute projects effectively.
3. **Career Development:** Provide training, mentorship, and promotion opportunities.
4. **Compensation Review:** Evaluate salary structures to support employee retention.
5. **Targeted Retention:** Use model predictions to identify employees who may need additional support.
6. **Performance Management:** Encourage constructive feedback and recognition programs.

## Conclusion

This project demonstrates the application of Machine Learning techniques to predict employee turnover and support HR decision-making. By combining Exploratory Data Analysis, K-Means Clustering, SMOTE, and K-Fold Cross-Validation, the project aims to identify important turnover patterns and develop reliable predictive models.

The resulting insights can help Portobello Tech improve employee satisfaction, implement targeted retention strategies, and reduce employee turnover through data-driven HR management.

## Author

**Project:** Employee Turnover Prediction – Portobello Tech  
**Domain:** Machine Learning and HR Analytics  
**Technology:** Python
