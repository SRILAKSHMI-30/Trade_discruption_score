# 🌍 Trade Disruption Score Analysis

## 📌 Project Overview  
This project analyzes **trade disruption scores** across countries using economic, trade, and policy indicators.  
The dataset includes GDP, exports, tariff rates, retaliation capacity, supply chain integration, and WTO dispute status.  
The goal is to **model and predict the disruption category** (Critical, High, Moderate, Low) using machine learning.

---

## 📂 Dataset  
**Source:** `trade_disruption_score_index.csv`  

### Key Columns:
- **Country, Region**  
- **Economic Indicators**: `gdp_2025_bn_usd`, `exports_to_us_2024_bn_usd`, `exports_to_china_2024_bn_usd`  
- **Trade Metrics**: `trade_openness_pct_gdp`, `us_tariff_rate_peak_2025_pct`  
- **Resilience Scores**: `retaliation_capacity_score`, `supply_chain_integration_score`  
- **Policy/Status**: `trade_diversion_position`, `wto_dispute_filed`, `us_framework_status`  
- **Target Variable**: `disruption_category`  

---

## 🔎 Step-by-Step Process  

### 1. Data Loading  
- Imported libraries: `numpy`, `pandas`, `matplotlib`, `scikit-learn`.  
- Loaded dataset into a DataFrame (`df`).  

### 2. Exploratory Data Analysis  
- Checked dataset columns.  
- Identified categorical vs. numerical features.  

### 3. Preprocessing  
- Applied **Label Encoding** to categorical columns (`country`, `region`, etc.).  
- Standardized numerical features using **StandardScaler**.  

### 4. Feature Selection  
- Defined `X_1` (features) by dropping `disruption_category`.  
- Defined `y` (target) as `disruption_category`.  

### 5. Train-Test Split  
- Split dataset into **train (80%)** and **test (20%)** sets.  

### 6. Model Training & Evaluation  
You tested multiple models to predict `disruption_category`:  

- **Linear Regression, Lasso, Ridge** → High error, negative R².  
- **Decision Tree Regressor** → Perfect fit (MAPE = 0, R² = 1.0), but overfitting.  
- **Random Forest Regressor** → Best performance (MAPE ~ 5.7%, R² ~ 0.96).  
- **Gradient Boosting (LightGBM)** → Warnings, weaker performance (MAPE ~ 31.8%, R² ~ -0.29).  
- **Support Vector Regressor (SVR)** → Moderate performance (MAPE ~ 27.3%, R² ~ 0.22).  
- **ElasticNet** → Higher error (MAPE ~ 38%, R² ~ -0.58).  

### 7. Hyperparameter Tuning  
- Used **RandomizedSearchCV** for parameter tuning.  
- Incorrect parameter setup for LightGBM caused warnings.  

---

## 📝 Summary  
- Built a **machine learning pipeline**: preprocessing → encoding → scaling → training → evaluation.  
- Tested multiple regression algorithms.  
- **Random Forest Regressor** gave the most reliable results with low error and high R².  
- Decision Tree overfit, linear models underperformed, LightGBM needed proper tuning.  

---

## 🔮 Future
- Try **classification models** since `disruption_category` is categorical.  
- Perform **feature importance analysis** to identify top drivers of disruption.  
- Use **cross-validation** for robust metrics.  
- Explore **ensemble methods** and proper hyperparameter tuning for LightGBM/SVR.

---

## 📜 License
This project is for **educational and research purposes only**.  
The dataset used in this project is sourced from **Kaggle** and belongs to its original contributors.  
