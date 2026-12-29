# 📈 InflationCast

### Forecasting India's Consumer Price Inflation Using Machine Learning

InflationCast is an applied machine learning project that forecasts **next-month All-India Combined CPI year-on-year inflation (%)** using historical CPI and inflation dynamics.

The project focuses on building an explainable forecasting pipeline while avoiding one of the biggest problems in time-series machine learning: **future-data leakage**.

> **Note:** InflationCast is an academic forecasting project and is not an official MoSPI inflation forecast.

---

## 🎯 Project Objective

The objective is to predict:

**Next month's All-India Combined CPI YoY inflation (%)**

using only information that would have been available up to the current month.

The project demonstrates an end-to-end regression workflow including:

- Data validation
- Exploratory data analysis
- Time-series feature engineering
- Chronological train/test splitting
- Time-series cross-validation
- Multiple regression models
- Baseline comparison
- Model evaluation
- Feature interpretation
- Final one-month-ahead forecasting

---

## 📊 Dataset

The project uses monthly **All-India Combined General CPI** data compiled from official Indian government sources including **NSO / Ministry of Statistics & Programme Implementation (MoSPI)**.

Dataset period:

**January 2013 – December 2025**

Total observations:

**156 monthly records**

Year-on-year inflation is calculated as:

```text
Inflation(t) = (CPI(t) / CPI(t-12) - 1) × 100
```

The first 12 observations therefore do not contain YoY inflation values because twelve months of historical CPI are required.

### Data Sources

- NSO / Ministry of Statistics & Programme Implementation (MoSPI)
- eSankhyiki CPI Catalogue
- Government of India CPI publications and releases

---

## 🔍 Exploratory Data Analysis

The project explores:

- Historical All-India Combined CPI movement
- Year-on-year headline inflation
- Inflation distribution
- Potential economic outliers

Unusual inflation observations are **not automatically removed**.

Large movements may represent genuine economic shocks rather than incorrect data, so potential outliers are inspected and retained unless there is evidence of a data-quality problem.

---

## 🛠️ Feature Engineering

The model uses **12 time-aware features** derived only from information available at prediction time.

### Inflation Features

- Current inflation
- 1-month inflation lag
- 2-month inflation lag
- 3-month inflation lag
- 6-month inflation lag
- 12-month inflation lag

### Rolling Features

- 3-month rolling inflation average
- 6-month rolling inflation average

### Change Features

- One-month inflation change
- CPI month-over-month percentage change

### Seasonal Features

- Month sine transformation
- Month cosine transformation

The target variable is the **following calendar month's YoY inflation**.

After feature engineering, the modelling dataset contains:

**131 usable observations × 12 features**

---

## ⏳ Time-Series Validation

Random train-test splitting is inappropriate for this forecasting problem because it could allow future observations to influence training.

InflationCast therefore uses a **chronological split**.

### Training Period

**February 2015 – June 2024**

113 monthly observations

### Holdout Test Period

**July 2024 – December 2025**

18 monthly observations

The data are **never shuffled**.

A 5-fold `TimeSeriesSplit` is also applied only to the training period for time-aware cross-validation.

---

## 🤖 Models Compared

InflationCast evaluates four machine learning regression models:

### 1. Linear Regression

Standardized Linear Regression used as an interpretable regression model.

### 2. Ridge Regression

Regularized linear regression designed to reduce sensitivity to correlated predictors.

### 3. Random Forest Regressor

Ensemble tree-based regression model capable of modelling nonlinear relationships.

### 4. Gradient Boosting Regressor

Boosted regression model that sequentially improves prediction errors.

---

## 📏 Persistence Baseline

Machine learning models should not only be compared against each other.

InflationCast therefore includes a simple **persistence baseline**:

> Next month's inflation ≈ Current month's inflation

A machine learning model is considered useful only if it can improve upon this simple forecasting strategy.

---

## 📊 Evaluation Metrics

Models are evaluated using:

- **MAE — Mean Absolute Error**
- **MSE — Mean Squared Error**
- **RMSE — Root Mean Squared Error**
- **R² — Coefficient of Determination**
- **Time-Series Cross-Validation RMSE**

RMSE is used as the primary metric for selecting the best-performing machine learning model on the holdout period.

---

## 🏆 Best Model

Among the evaluated machine learning models:

**Linear Regression achieved the lowest holdout RMSE.**

It also **outperformed the persistence baseline** on the test period.

This is an important result because a more complex model is not automatically a better forecasting model.

The project therefore selects the model based on measured out-of-sample performance rather than model complexity.

---

## 📈 Actual vs Predicted Inflation

The final evaluation compares:

- Actual next-month inflation
- Persistence baseline
- Linear Regression predictions

This makes it possible to visually inspect how closely the selected model tracks inflation movements during the unseen holdout period.

Residual plots and residual distributions are also examined to better understand forecasting errors.

---

## 🔎 Model Interpretation

Permutation importance is used to investigate which engineered features contribute most strongly to the selected model's predictive performance.

This provides additional interpretability rather than treating the forecasting model as a black box.

---

## 🔮 Final Forecast

After model selection, the best-performing model is retrained using all available labelled observations.

Using the latest available CPI information, InflationCast produced an academic forecast of:

### **January 2026 YoY Inflation: 1.62%**

> This value is an output of the academic model and should not be interpreted as an official government forecast or financial advice.

---

## ⚠️ Challenges & Solutions

### Time-Series Leakage

**Problem:** Random splitting could expose the model to future information.

**Solution:** Chronological train/test splitting and `TimeSeriesSplit`.

### CPI Base Revision

**Problem:** CPI series with different base years should not be mixed blindly.

**Solution:** The modelling dataset maintains an internally consistent historical **2012=100 series through December 2025**.

### Economic Outliers

**Problem:** Large inflation movements may appear statistically unusual.

**Solution:** Potential outliers are inspected but retained when they represent genuine economic observations.

### Limited Monthly Sample Size

**Problem:** Monthly macroeconomic datasets provide relatively few observations.

**Solution:** Model complexity is deliberately controlled and performance is compared against a simple persistence baseline.

---

## 🚧 Limitations

InflationCast currently relies mainly on historical CPI dynamics and seasonal information.

It does not directly observe future:

- Food-price shocks
- Fuel-price shocks
- Exchange-rate movements
- Monetary-policy changes
- Commodity shocks
- Other unexpected structural events

Historical relationships may also change over time.

The model should therefore be interpreted as a **one-month-ahead academic forecasting system rather than a causal economic model**.

---

## 🔭 Future Scope

Possible extensions include:

- Industrial Production (IIP)
- Policy interest rates
- Exchange-rate indicators
- Commodity and fuel-price indicators
- Additional officially published macroeconomic variables
- ARIMA and dedicated time-series forecasting models

Any additional variables should be carefully lagged according to their actual publication dates to prevent future-data leakage.

---

## 💻 Tech Stack

- **Python**
- **Pandas**
- **NumPy**
- **scikit-learn**
- **Matplotlib**
- **Jupyter Notebook**

### Machine Learning Techniques

- Linear Regression
- Ridge Regression
- Random Forest Regression
- Gradient Boosting Regression
- Feature Engineering
- Time-Series Cross-Validation
- Permutation Importance
- Regression Evaluation

---

## 📁 Project Structure

```text
InflationCast/
│
├── InflationCast.ipynb
├── India_CPI_Inflation_2013_2025.csv
├── InflationCast_model_comparison.csv
└── README.md
```

---

## ▶️ Running the Project

1. Clone the repository.
2. Install the required Python libraries.
3. Keep `India_CPI_Inflation_2013_2025.csv` beside the notebook or in the expected data directory.
4. Open `InflationCast.ipynb` using Jupyter Notebook or VS Code.
5. Run the notebook cells sequentially.

The notebook intentionally stops if the authentic CPI dataset is unavailable rather than silently generating synthetic data.

---

## 👥 Contributors

**Brij Nandan Rawat — Batch 10**  
**Suvansh Bansal — Batch 10**

Applied Machine Learning Capstone — Regression

---

## 📌 Key Takeaways

InflationCast demonstrates that a forecasting project is more than simply fitting a regression model.

The project emphasizes:

- Preventing data leakage
- Designing meaningful time-series features
- Comparing against a simple baseline
- Using genuine holdout data
- Evaluating multiple models objectively
- Interpreting predictions and errors
- Understanding the limitations of machine learning forecasts

The final workflow provides an explainable and reproducible example of applying machine learning to real Indian macroeconomic data.
