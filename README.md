# House Price Prediction using Machine Learning

## Overview
This project predicts house sale prices using the Ames Housing Dataset from Kaggle. The goal is to build a regression model that can accurately estimate house prices based on property features.

## Dataset
- Source: Kaggle House Prices Dataset
- Training Data: train.csv
- Test Data: test.csv
- Target Variable: SalePrice

## Data Preprocessing
- Handled missing values
- One-Hot Encoding for categorical features
- Outlier detection and removal
- Feature engineering and data cleaning

## Models Used
1. Linear Regression
2. Lasso Regression
3. Random Forest Regressor

## Results

| Model | R² Score |
|---------|---------:|
| Linear Regression | 0.89 |
| Lasso Regression | 0.90 |
| Random Forest | 0.899 |

Lasso Regression achieved the best performance and was used for final predictions.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

## Project Workflow
1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Missing Value Handling
4. Categorical Encoding
5. Feature Selection
6. Model Training
7. Model Evaluation
8. Test Set Prediction
9. Kaggle Submission

## Repository Structure

```text
├── train.csv
├── test.csv
├── submission.csv
├── house_price_pred.ipynb
├── README.md
```

## Future Improvements
- Ridge Regression
- Elastic Net
- XGBoost
- Hyperparameter Tuning
- Cross Validation

## Author
Sai Akshay

B.Tech AIML Student
Machine Learning & Full Stack Development Enthusiast
