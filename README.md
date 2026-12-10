# 📊 Predictive Analytics – Sales Forecasting Using Historical Data

## 📌 Project Overview

This project focuses on **Predictive Analytics Using Historical Data**. It analyzes historical retail sales data, identifies sales trends, evaluates machine learning models, and forecasts future sales.

The project was developed using Python in Google Colab as part of an internship task.

## 🎯 Objectives

- Analyze historical retail sales data.
- Clean and preprocess datasets.
- Identify monthly and weekly sales trends.
- Build predictive models using Machine Learning.
- Evaluate model performance.
- Forecast future sales for the next four weeks.

## 📂 Dataset

**Dataset:** UCI Online Retail Dataset

The dataset contains historical online retail transactions, including product details, quantities, prices, invoice dates, and customer information.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## ⚙️ Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Linear Regression Model
6. Random Forest Regression Model
7. Model Evaluation
8. Baseline Model Comparison
9. Four-Week Sales Forecasting
10. Data Visualization

## 🤖 Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 307999.28 | 310794.13 | -0.2404 |
| Random Forest | 68766.59 | 87143.90 | -1.8751 |
| Previous Week Baseline | 49198.33 | 69455.10 | -0.8264 |
| Training Mean Baseline | 130000.90 | 139790.99 | -6.3985 |

**Observation:** The Previous Week Baseline achieved the lowest MAE and RMSE among the evaluated weekly forecasting approaches. The negative R² scores indicate that the tested models need further improvement.

## 📈 Project Visualizations

The project includes:

- Monthly Sales Trend
- Distribution of Sales
- Top 10 Products by Revenue
- Actual vs Predicted Monthly Sales
- Weekly Actual vs Predicted Sales
- Next Four Weeks Sales Forecast
- Final Sales Forecasting Dashboard

See the `Screenshots` folder or the screenshots ZIP file for visual results.

## 🔮 Future Forecasting

A four-week sales forecast was generated using the previous-week baseline approach.

The forecast provides a simple reference for future sales based on the latest observed weekly sales value.

## 📁 Repository Structure

```text
Predictive-Analytics-Sales-Forecasting/
│
├── Sales_Forecasting.ipynb
├── Predictive_Analytics_Project_Report.pdf
├── Predictive_Analytics_Screenshots.zip
└── README.md
```

## 🏁 Conclusion

This project demonstrates the application of predictive analytics, data preprocessing, exploratory data analysis, machine learning, model evaluation, and sales forecasting using Python.

It provided practical experience in working with historical datasets and developing data-driven forecasting solutions.

## 👨‍💻 Author

**Syed Rishwan**

Predictive Analytics Internship Project

**Environment:** Google Colab

**Language:** Python

---

⭐ If you find this project interesting, feel free to explore the notebook and visualizations!
