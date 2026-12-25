Student Performance Prediction Using Linear Regression

Project Overview

This project focuses on predicting students' examination scores using Linear Regression, a supervised Machine Learning algorithm.

The aim is to develop a model that learns the relationship between students' academic activities, lifestyle factors and examination performance. The model uses existing student data to estimate examination scores based on selected features.

Problem Statement

Students' examination performance can be influenced by several factors, including study habits, attendance, sleep patterns, internet usage, assignment completion and previous academic performance.

This project addresses the problem by developing a Machine Learning model that predicts students' examination scores using these factors.

Dataset

- Dataset Name: Student Performance Dataset
- Source: Kaggle
- Number of Records: 10,000
- Number of Columns: 8
- Target Variable: exam_score

Dataset Features

Feature| Description
study_hours| Number of hours spent studying
attendance| Student's attendance
sleep_hours| Number of hours spent sleeping
internet_usage| Time spent using the internet
assignments_completed| Number of completed assignments
previous_score| Student's previous academic score
exam_score| Student's examination score
placement_status| Student's placement outcome

Technologies and Libraries Used

- Python
- Pandas – Data manipulation and analysis.
- NumPy – Numerical computations.
- Matplotlib – Data visualisation.
- Seaborn – Statistical data visualisation.
- Scikit-learn – Building, training and evaluating the Linear Regression model.

Project Workflow

1. Data Exploration

The dataset was loaded into a Pandas DataFrame and examined using:

- "head()" to display the first five records.
- "shape" to examine the dataset dimensions.
- "info()" to examine data types and missing values.
- "describe()" to generate descriptive statistics.
- "corr()" to examine relationships between numerical variables.

2. Data Preprocessing

The following preprocessing activities were performed:

- Checked for missing values.
- Checked for duplicate records.
- Examined the categorical placement_status column.
- Selected six numerical features as independent variables.
- Selected exam_score as the target variable.
- Excluded placement_status because the project focuses on predicting examination scores.

The dataset contained no missing values or duplicate records.

3. Data Visualisation

The following visualisations were created:

- Correlation heatmap to examine relationships between numerical variables.
- Histogram to understand the distribution of examination scores.
- Regression plot to examine the relationship between study hours and examination scores.

The correlation analysis showed that study hours had the strongest positive relationship with examination scores, with a correlation coefficient of 0.562528.

4. Model Development

Linear Regression was selected as the Machine Learning algorithm.

The independent variables used were:

- Study hours
- Attendance
- Sleep hours
- Internet usage
- Assignments completed
- Previous score

The dataset was divided into:

- 80% training data (8,000 records).
- 20% testing data (2,000 records).

The model was trained using the training dataset and used to predict examination scores in the testing dataset.

5. Model Evaluation

The model was evaluated using four performance metrics:

Evaluation Metric| Result
Mean Absolute Error (MAE)| 6.92
Mean Squared Error (MSE)| 77.32
Root Mean Squared Error (RMSE)| 8.79
R-squared| 0.6634

The R-squared result indicates that the model explains approximately 66.34% of the variation in students' examination scores.

6. Visualisation and Interpretation

The following visualisations were used to assess the model:

- Actual vs Predicted Scores: Compared actual examination scores with the model's predictions.
- Study Hours vs Exam Scores: Examined the relationship between study hours and examination performance.
- Actual vs Predicted Scores for 50 Students: Compared actual and predicted scores for a sample of 50 students.

The visualisations showed that the predicted scores generally followed the pattern of actual examination scores, although some prediction errors remained.

Conclusion

This project demonstrated how Linear Regression can be applied to predict students' examination scores using academic and lifestyle-related factors.

The model achieved an R-squared value of 0.6634, explaining approximately 66.34% of the variation in examination scores.

The results suggest that the selected features provide useful information for predicting student performance. However, the model still produces some prediction errors, and further improvements may be possible through additional relevant features and model refinement.


Machine Learning Project – Student Performance Prediction using Linear Regression.
