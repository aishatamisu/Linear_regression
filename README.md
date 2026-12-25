# Linear_regression
House Price Prediction Using Linear Regression

Project Overview

This project focuses on predicting house prices using Linear Regression, a supervised Machine Learning algorithm.

The aim is to develop a model that learns the relationship between house characteristics and their selling prices. The model uses existing housing data to estimate the prices of houses based on their features.

Problem Statement

Determining the appropriate selling price of a house can be challenging because several factors influence property values.

This project addresses the problem by using Machine Learning to predict house prices based on features such as house area, number of bedrooms, bathrooms, floors, year built, location, condition and garage availability.

Dataset

- Dataset Name: House Price Prediction Dataset
- Source: Kaggle
- Number of Records: 2,000
- Original Number of Columns: 10
- Target Variable: Price

Dataset Features

Feature| Description
Area| Size of the house
Bedrooms| Number of bedrooms
Bathrooms| Number of bathrooms
Floors| Number of floors
YearBuilt| Year the house was built
Location| Location of the house
Condition| General condition of the house
Garage| Garage availability
Price| Selling price of the house

Technologies and Libraries Used

- Python
- Pandas – Data manipulation and analysis.
- NumPy – Numerical computations.
- Matplotlib – Data visualisation.
- Seaborn – Correlation matrix and statistical visualisation.
- Scikit-learn – Building, training and evaluating the Linear Regression model.

Project Workflow

1. Data Exploration

The dataset was loaded into a Pandas DataFrame and examined using:

- "head()" to display the first five rows.
- "tail()" to display the last five rows.
- "shape" to examine the dataset dimensions.
- "info()" to examine data types and missing values.
- "describe()" to generate descriptive statistics.

2. Data Preprocessing

The following preprocessing activities were performed:

- Removed the unnecessary ID column.
- Checked for missing values and duplicate records.
- Converted categorical variables (Location, Condition and Garage) into numerical values using One-Hot Encoding.
- Prepared the dataset for Machine Learning.

3. Data Visualisation

A correlation matrix was generated to examine the relationships between numerical features and house prices.

The analysis revealed that most numerical features had very weak linear correlations with the target variable.

4. Model Development

Linear Regression was selected as the Machine Learning algorithm.

The dataset was divided into:

- 80% training data (1,600 records).
- 20% testing data (400 records).

The model was trained using the training dataset and used to predict house prices in the testing dataset.

5. Model Evaluation

The model was evaluated using three regression metrics:

Evaluation Metric| Result
Mean Absolute Error (MAE)| 243,241.98

Mean Squared Error (MSE)| 78,321,466,146.03

Root Mean Squared Error (RMSE)| 279,859.73

The results indicate that the model produced considerable prediction errors.

6. Visualisation and Interpretation

The following visualisations were created:

- Correlation matrix to examine relationships between numerical variables.
- Actual vs Predicted House Prices plot to compare model predictions with actual prices.
- Regression plot to examine the relationship between house area and house price.

The visualisations showed that most predictions were far from the perfect prediction line, while the regression line for house area and price was almost flat.

Conclusion

This project demonstrated how Linear Regression can be applied to a real-world house price prediction problem.

Although the model was successfully developed and trained, its evaluation results indicated limited predictive accuracy.

The weak relationships between the available features and house prices may have contributed to the model's performance.

The project provided practical experience in data exploration, preprocessing, model development, evaluation and visualisation.

How to Run the Project

1. Clone this repository:
  
   git clone 

2. Install the required libraries:
  
   pip install pandas numpy matplotlib seaborn scikit-learn

3. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.

4. Upload the housing dataset.

5. Run the notebook cells sequentially to explore the data, train the model and evaluate its performance.

Author
Amisu Aishat

[Your Name]

Machine Learning Project – House Price Prediction using Linear Regression.
