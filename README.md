# Used Car Price Prediction Using Random Forest

## 1. Project Overview

The used car market in India is highly dynamic, and determining the right selling price can be challenging. Car prices depend on several factors, including brand, model, vehicle age, kilometers driven, mileage, engine capacity, fuel type, and transmission.

This project uses Machine Learning to predict the estimated selling price of used cars based on their specifications. A **Random Forest Regressor** is developed and optimized to provide reliable price predictions.

## 2. Problem Statement

Sellers and buyers often struggle to determine a fair market price for a used vehicle. Overpricing can reduce the chances of selling a car, while underpricing can result in financial loss.

The objective of this project is to build a regression model that estimates used car selling prices using historical vehicle data and helps make the pricing process more data-driven.

## 3. Project Objectives

- Analyze used car data through Exploratory Data Analysis (EDA).
- Identify important factors affecting used car prices.
- Clean and preprocess the dataset.
- Apply suitable encoding techniques to categorical features.
- Build a Random Forest Regression model.
- Optimize model performance using hyperparameter tuning.
- Evaluate predictions using regression metrics.
- Develop a reusable function for predicting prices of individual cars.

## 4. Dataset Description

The dataset contains information about used cars, including:

| Feature | Description |
|---|---|
| `car_name` | Full name of the car |
| `brand` | Car manufacturer |
| `model` | Specific car model |
| `vehicle_age` | Age of the vehicle |
| `km_driven` | Total kilometers driven |
| `seller_type` | Type of seller |
| `fuel_type` | Fuel used by the vehicle |
| `transmission_type` | Manual or automatic |
| `mileage` | Fuel efficiency |
| `engine` | Engine capacity (CC) |
| `max_power` | Maximum engine power (BHP) |
| `seats` | Seating capacity |
| `selling_price` | Target variable (price in INR) |

## 5. Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine Learning and model evaluation
- **Jupyter Notebook / Google Colab** – Development environment
- **Joblib** – Model and artifact persistence

## 6. Project Workflow

The project follows these major steps:

1. **Data Loading:** Importing the dataset and required Python libraries.
2. **Exploratory Data Analysis:** Understanding data distributions, relationships, correlations, and patterns.
3. **Data Preprocessing:** Handling duplicate records, correcting anomalous values, and preparing numerical and categorical features.
4. **Feature Engineering:** Applying Target Encoding to brand and model, One-Hot Encoding to categorical variables, and scaling numerical features.
5. **Model Development:** Training a baseline Random Forest Regressor.
6. **Hyperparameter Tuning:** Using RandomizedSearchCV with cross-validation to identify better model parameters.
7. **Model Evaluation:** Comparing model performance using RMSE, MAE, R² Score, and MAPE.
8. **Model Explainability:** Using feature importance, permutation importance, and Partial Dependence Plots.
9. **Price Prediction:** Creating a reusable prediction function for individual vehicle details.
10. **Model Saving:** Saving the trained model and preprocessing artifacts for future use.

## 7. Machine Learning Algorithm

### Random Forest Regressor

Random Forest is an ensemble learning algorithm that combines multiple decision trees to produce a prediction. It is suitable for regression problems and can capture complex, non-linear relationships between vehicle features and selling prices.

Hyperparameter tuning is performed using **RandomizedSearchCV** to improve model performance.

## 8. Model Performance

The final tuned Random Forest model achieved the following results:

| Evaluation Metric | Training Set | Testing Set |
|---|---:|---:|
| RMSE | ₹164,730.92 | ₹237,762.10 |
| MAE | ₹53,167.96 | ₹93,805.13 |
| R² Score | 0.9680 | 0.9070 |
| MAPE | 7.57% | 12.75% |

The test R² score of **0.9070** indicates that the model explains approximately **90.7% of the variation** in the target variable.

## 9. Price Prediction

A reusable function named `predict_car_price()` is developed to predict the estimated selling price of an individual used car.

The function:

- Accepts vehicle details as input.
- Cleans numerical values containing units.
- Applies the required encoding techniques.
- Aligns input features with the training dataset.
- Uses the trained Random Forest model to generate a price estimate.

The predicted selling price is returned in Indian Rupees (₹).

## 10. Model Artifacts

The trained model and preprocessing components are saved for reuse:

- `car_price_model.pkl`
- `scaler.pkl`
- `brand_mapping.pkl`
- `model_mapping.pkl`
- `training_columns.pkl`
- `global_mean_price.pkl`

These artifacts help maintain consistency between training and prediction.

## 11. Future Improvements

- Use a larger and more recent used car dataset.
- Include additional vehicle specifications and market-related features.
- Experiment with other regression algorithms.
- Further optimize model performance.
- Develop a web application for interactive price prediction.

## 12. Conclusion

This project demonstrates how Machine Learning can be used to estimate used car selling prices based on vehicle specifications. Through data preprocessing, exploratory analysis, feature engineering, and Random Forest model optimization, the project develops a predictive model with promising evaluation results.

The reusable prediction function and saved model artifacts make the solution suitable for further development into a practical used car price estimation application.
