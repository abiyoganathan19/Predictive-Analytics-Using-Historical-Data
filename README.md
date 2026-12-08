# 📊 Predictive Analytics Using Historical Data

## 📌 Project Overview

This project focuses on analysing historical sales data and predicting future sales trends using Python and Machine Learning.

The main objective is to develop a predictive model that identifies sales patterns and forecasts future sales based on historical information.

## 🎯 Objectives

- Analyse historical sales data.
- Clean and preprocess the dataset.
- Visualize sales trends using graphs.
- Develop a machine learning prediction model.
- Forecast future sales.
- Evaluate model performance.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## 📁 Dataset Description

This project uses a sample historical sales dataset containing 60 daily records.

| Column | Description |
|---|---|
| Date | Sales transaction date |
| Units_Sold | Number of products sold |
| Unit_Price | Price per product |
| Total_Sales | Total revenue |
| Day_Number | Numerical day feature |

**Note:** The dataset is synthetically generated for educational and demonstration purposes.

## ⚙️ Project Workflow

1. Dataset Collection
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Training and Testing Data Split
6. Linear Regression Model Development
7. Future Sales Forecasting
8. Model Evaluation

## 🤖 Machine Learning Model

**Algorithm:** Linear Regression

**Input Features:**
- Day_Number
- Seasonal_Feature

**Target Variable:** Total_Sales

**Training and Testing Split:**
- 80% Training Data
- 20% Testing Data

The dataset is split chronologically to preserve the order of historical records.

## 📈 Model Evaluation Results

The improved Linear Regression model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 196.43 |
| Mean Squared Error (MSE) | 48,975.85 |
| Root Mean Squared Error (RMSE) | 221.30 |
| R² Score | 0.503 |

## 📊 Key Features

- Historical sales trend analysis
- Daily units sold visualization
- Actual vs Predicted Sales comparison
- Improved Linear Regression model
- Seven-day future sales forecasting
- Model performance evaluation
- Exporting prediction results to CSV

## 📂 Project Structure

```text
Predictive-Analytics-Using-Historical-Data/
│
├── Predictive_Analytics_Project/
│   ├── Cleaned_Sales_Dataset.csv
│   ├── Future_Sales_Forecast.csv
│   ├── Model_Evaluation.csv
│   └── Sales_Prediction_Model.pkl
│
├── Sales_Prediction_Project.ipynb
├── simple_historical_sales_dataset.csv
└── README.md
```

## ▶️ How to Run the Project

1. Download or clone this repository.
2. Open Google Colab.
3. Upload `Sales_Prediction_Project.ipynb`.
4. Upload the historical sales CSV dataset.
5. Execute the notebook cells sequentially.
6. View the analysis, model evaluation and future sales predictions.

## 📝 Conclusion

This project demonstrates how historical sales data can be analysed and used to forecast future sales using machine learning techniques.

Through this project, practical knowledge was gained in Python programming, data preprocessing, exploratory data analysis, machine learning model development, data visualization and predictive analytics.

## 👩‍💻 Internship Project

**Task:** Predictive Analytics Using Historical Data

**Organization:** Trainex Internship

**Project Domain:** Data Analytics and Machine Learning

---

⭐ Thank you for visiting this project repository!
