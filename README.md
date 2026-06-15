# 🍽️ Baladji Fast Food Sales Analytics & Forecasting

## 📌 Project Overview

This project presents an end-to-end data analytics and forecasting study conducted on historical sales data from **Baladji Fast Food**. The objective was to transform raw transactional data into actionable business insights, identify key performance drivers, forecast future sales, and design an interactive dashboard to support managerial decision-making.

The project follows a complete data science workflow, from business understanding to predictive modeling and business recommendations.

---

## 🎯 Business Objectives

The analysis aimed to answer the following key business questions:

* What is the total revenue generated during the observed period?
* Which products generate the highest revenue?
* Which product categories are the most attractive?
* What payment methods are preferred by customers?
* Which sales representatives perform best?
* During which periods of the day are sales highest?
* How have sales evolved over time?
* What can be expected in the next 7 days?
* What recommendations can improve restaurant performance?

---

## 📊 Dataset Description

The dataset contains historical restaurant transaction records, including information such as:

* Transaction date
* Product purchased
* Product category
* Revenue generated
* Payment method
* Sales representative
* Time of transaction

---

## 🛠️ Methodology

### 1. Business Understanding

Definition of business objectives and key performance indicators (KPIs).

### 2. Data Preparation

* Data inspection
* Missing value handling
* Data type conversion
* Feature engineering

### 3. Exploratory Data Analysis (EDA)

Analysis of:

* Revenue trends
* Product performance
* Category performance
* Payment methods
* Sales representatives
* Time-of-day sales patterns

### 4. Forecasting Models

Several forecasting approaches were evaluated:

#### Prophet

* Trend decomposition
* Seasonality modeling
* Baseline forecasting model

#### XGBoost

* Machine Learning-based forecasting
* Hyperparameter optimization
* Feature-based predictions

#### GRU (Gated Recurrent Unit)

* Deep Learning sequence modeling
* Temporal pattern learning

### 5. Model Comparison

Different forecasting approaches were compared to identify the most suitable model for future sales prediction.

---

## 📈 Key Insights

Key findings from the analysis include:

* Identification of the best-selling products.
* Identification of the most profitable product categories.
* Analysis of customer payment preferences.
* Discovery of peak sales periods during the day.
* Evaluation of sales representative performance.
* Understanding of sales trends over time.

---

## 🔮 Forecasting

The forecasting phase aimed to estimate future restaurant revenue and support:

* Inventory planning
* Workforce allocation
* Marketing campaigns
* Operational decision-making

Predictions were generated for the upcoming business period and compared across multiple models.

---

## 📊 Dashboard

An interactive Tableau dashboard was developed to monitor:

### KPIs

* Total Revenue
* Number of Orders
* Average Basket Size

### Visualizations

* Revenue Trend
* Revenue by Product
* Revenue by Category
* Revenue by Payment Method
* Revenue by Sales Representative
* Revenue by Time of Day

---

## 💡 Business Recommendations

Based on the analysis:

* Focus marketing efforts on top-performing products.
* Strengthen inventory planning for high-demand items.
* Leverage peak sales periods through targeted promotions.
* Encourage the adoption of preferred payment methods.
* Use forecasting results to optimize operational planning.

---

## 🧰 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Prophet
* XGBoost
* TensorFlow / Keras
* Tableau
* Jupyter Notebook

---

## 📁 Repository Structure

```text
baladji-sales-analytics/
│
├── notebooks/
├── dashboard/
├── images/
├── data/
├── README.md
└── requirements.txt
```

---

## 🚀 Author

**Jacques-Elie Appia**

Data Science | Machine Learning | Business Analytics

Passionate about transforming data into actionable business insights and building data-driven solutions that create measurable impact.
