# 🌾 Crop Price Prediction and Forecasting in Bangladesh

This project demonstrates how **Machine Learning (ML)** and **Time Series Forecasting** can be used to predict crop prices in Bangladesh. By leveraging historical price data (1998–2025), we explore multiple regression models and the **Facebook Prophet** library for long-term forecasting.

---

## 📌 Overview
Accurate crop price prediction is vital for **farmers, traders, and policymakers** to make informed decisions. Traditional statistical methods often fail to capture the **complex, nonlinear patterns** in agricultural price data.  
Our solution integrates:
- Supervised ML regression models
- Time-series forecasting with Prophet
- Feature engineering for better pattern recognition

---

## 📊 Dataset
- **Source:** Historical crop price data (Bangladesh, 1998–2025)  
- **Shape:** ~45,949 rows × 14 columns  
- **Key Columns:**
  - `price_date` → date of record  
  - `price` → crop price  
  - `commodity` → crop type (rice, wheat, lentils, etc.)  
  - Metadata: location, unit, etc.

---

## ⚙️ Methods
### 🔹 Data Preprocessing
- Cleaned and standardized commodity names  
- Converted dates into time-based features (year, month, weekday)  
- Handled missing/null values  
- One-hot/label encoding for categorical features  

### 🔹 Machine Learning Models
We implemented and compared **six regression models**:
1. Linear Regression  
2. AdaBoost Regressor  
3. K-Nearest Neighbors (KNN)  
4. Support Vector Regressor (SVR)  
5. Random Forest Regressor  
6. XGBoost Regressor  

### 🔹 Time Series Forecasting
- Used **Facebook Prophet** to forecast crop prices up to **365 days ahead**  
- Captured seasonality, trends, and long-term patterns  
- Separate models trained for rice, wheat, and lentils  

---

## 📈 Results
- **Linear Regression** → Best performing model (R² = 0.95, RMSE = 44.65)  
- **SVM (SVR)** → Strong performance (R² = 0.92, RMSE = 8.12)  
- **AdaBoost** → Least effective (R² = 0.83, RMSE = 140.96)  
- Prophet produced **long-term forecasts (1 year ahead)** with seasonal insights  

### Example Visualizations
- Actual vs Predicted prices for all models  
- Model comparison by RMSE & R²  
- Prophet forecasts for rice, wheat, lentils  

---

