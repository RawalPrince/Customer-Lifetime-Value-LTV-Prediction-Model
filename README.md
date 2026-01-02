# 📊 Customer Lifetime Value (LTV) Prediction Model

📌 Project Overview
Customer Lifetime Value (LTV) is a critical business metric that estimates the total revenue a customer is expected to generate over their relationship with a business.  
This project builds an **end-to-end machine learning model** to predict customer LTV using transactional retail data.

The project uses **RFM (Recency, Frequency, Monetary) analysis** and a **Random Forest regression model** to estimate LTV and segment customers into actionable value groups.

---

## 🎯 Project Objectives
- Transform transaction-level data into customer-level insights
- Engineer RFM features from purchase history
- Predict Customer Lifetime Value using machine learning
- Segment customers into Low, Medium, and High LTV groups
- Support data-driven marketing and retention strategies

---

## 🛠 Tools & Technologies
- **Python**
- **Pandas, NumPy**
- **Scikit-learn**
- **Matplotlib**
- **Jupyter Notebook**

---

## 📂 Dataset Description
The project uses a retail transactional dataset containing:
- `customer_id`
- `transaction_id`
- `transaction_date`
- `total_amount`
- Product and customer attributes

Each row represents a single customer transaction.

---

## 🔄 Project Workflow

### 1️⃣ Data Loading & Preprocessing
- Loaded cleaned retail transaction data
- Converted transaction dates to datetime format

### 2️⃣ Feature Engineering (RFM Analysis)
Customer-level features were created:
- **Recency**: Days since the most recent purchase
- **Frequency**: Number of transactions
- **Monetary**: Total amount spent by the customer

### 3️⃣ LTV Definition
- Since future transaction data was unavailable, **historical total spend** was used as a proxy for LTV
- This approach is widely accepted in transactional LTV modeling

### 4️⃣ Machine Learning Model
- Model used: **Random Forest Regressor**
- Input features: Recency, Frequency, Monetary
- Target variable: LTV
- Data split into training and testing sets (80/20)

### 5️⃣ Model Evaluation
The model was evaluated using:
- **MAE (Mean Absolute Error)**
- **RMSE (Root Mean Squared Error)**
- **R² Score**

### 6️⃣ Customer Segmentation
- Predicted LTV values were generated for all customers
- Customers were segmented into:
  - Low LTV
  - Medium LTV
  - High LTV  
- Quantile-based segmentation was applied for balanced grouping

---

## 📈 Key Insights
- Frequency and Monetary value are strong indicators of customer LTV
- A small group of customers contributes disproportionately to total value
- LTV segmentation enables targeted marketing and retention strategies

---

## 📤 Final Outputs
- **Jupyter Notebook**: `customer_ltv_prediction.ipynb`
- **CSV File**: `customer_ltv_predictions.csv` (includes predicted LTV and segments)
- Trained machine learning model and evaluation metrics

---

## ⚠️ Assumptions & Limitations
- LTV is approximated using historical spending due to lack of future data
- Model performance depends on transaction history quality
- External factors (marketing spend, churn behavior) are not included

---