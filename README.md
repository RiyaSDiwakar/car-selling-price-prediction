# Car Selling Price Prediction using Machine Learning

## Project Overview
This project focuses on predicting the selling price of a car using
machine learning techniques. The model estimates car prices based on
various features such as fuel type, car age, showroom price,
kilometers driven, seller type, transmission type, and number of
previous owners.

## Problem Statement
To build a machine learning regression model that can predict the
approximate selling price of a car using historical car data and
vehicle attributes.

## Dataset
The dataset contains information about used cars, including:
- Selling Price
- Present Price
- Kilometers Driven
- Fuel Type
- Seller Type
- Transmission
- Number of Owners
- Year of Manufacture

## Approach
- Loaded and explored the dataset using Pandas
- Cleaned the data and removed irrelevant columns
- Converted categorical features into numerical values
- Created a new feature (car age) from the year column
- Split the data into training and testing sets
- Trained a Random Forest Regression model
- Evaluated the model using Mean Squared Error (MSE) and R² score
- Predicted selling prices for new car inputs
- Saved the trained model for future use

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn

## Result
The trained model is able to predict car selling prices with good
accuracy and demonstrates how machine learning can be used for
real-world price estimation problems.

## Conclusion
This project helped in understanding the complete machine learning
workflow including data preprocessing, feature engineering, model
training, evaluation, and prediction.
