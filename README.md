# Car Price Prediction Using Machine Learning

## 📖 Project Overview

This project aims to predict the selling price of used cars using Machine Learning techniques. By analyzing various factors such as vehicle age, mileage, fuel type, transmission type, and ownership history, the model estimates the market value of a car.

The project demonstrates the complete Machine Learning workflow, including data preprocessing, exploratory data analysis, feature engineering, model training, and performance evaluation.

## 🎯 Objectives

- Analyze factors affecting car prices.
- Perform data cleaning and preprocessing.
- Explore relationships between vehicle features and selling price.
- Build and train Machine Learning models for price prediction.
- Evaluate model performance using appropriate metrics.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Handled missing values.
- Removed duplicate records.
- Detected and treated outliers.
- Encoded categorical features.
- Performed feature scaling where necessary.
- Converted data into a machine-learning-ready format.

## 📊 Exploratory Data Analysis

The analysis includes:

- Distribution of car prices.
- Impact of vehicle age on selling price.
- Fuel type analysis.
- Transmission type comparison.
- Mileage and price relationship.
- Correlation analysis between features.
- Visualization using histograms, box plots, scatter plots, and heatmaps.

## 🤖 Machine Learning Models

The following steps were performed:

- Train-Test Split
- Feature Selection
- Model Training
- Model Evaluation
- Price Prediction

Possible algorithms:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## 📈 Model Evaluation

The model performance was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## 📂 Project Structure

```
Car_Price_Prediction_Using_Machine_Learning/
│
├── data/
│   └── car_data.csv
│
├── notebooks/
│   └── car_price_prediction.ipynb
│
├── models/
│   └── trained_model.pkl
│
├── images/
│   └── visualizations
│
└── README.md
```

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone <repository-link>
   ```

2. Install required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. Open the notebook in Jupyter Notebook or Google Colab.

4. Run all cells to reproduce the analysis and predictions.

## 🔑 Key Insights

- Car age significantly affects the selling price.
- Newer vehicles generally have higher market value.
- Mileage and fuel type influence pricing trends.
- Machine Learning models can accurately estimate car prices based on vehicle characteristics.

## 🏁 Conclusion

This project demonstrates how Machine Learning can be applied to predict car prices using historical vehicle data. The developed model helps estimate vehicle values and provides insights into the factors that influence car pricing.
