# Chennai Air Quality Index Prediction using Linear Regression

Predicts AQI levels for Chennai using historical pollutant data from CPCB (2015-2020).

**Author:** Jerina S  
**Tools:** Python, Pandas, Scikit-learn, Matplotlib, Jupyter Notebook

## 📊 Project Overview
Built a Linear Regression model to predict Air Quality Index (AQI) based on PM2.5, PM10, NO2, SO2, CO, and O3 concentrations. The model helps understand key pollutant drivers and enables early warning for public health.

## 📁 Dataset
- **Source:** Central Pollution Control Board (CPCB), India
- **Period:** 2015-2020
- **Location:** Chennai, Tamil Nadu
- **Size:** ~1,800 daily records after cleaning
- **Features:** PM2.5, PM10, NO2, SO2, CO, O3

## 🔧 Methodology
1. **Data Cleaning:** Handled missing values using forward-fill, removed outliers beyond 3σ
2. **Feature Engineering:** Created `Month` and `Weekday` from date, checked multicollinearity with VIF
3. **Model Training:** 80/20 train-test split, Linear Regression with scikit-learn
4. **Evaluation:** R² Score, RMSE, MAE

## 📈 Results
| Metric | Score |
| --- | --- |
| **R² Score** | **0.524** |
| **RMSE** | **29.9** |
| **MAE** | **22.1** |

**Key Insight:** PM2.5 and PM10 are the strongest predictors of AQI. Model explains 52.4% of variance in AQI values.

## 🚀 How to Run
1. Clone repo: `git clone https://github.com/jerina-s/aqi-chennai-ml.git`
2. Install requirements: `pip install pandas scikit-learn matplotlib seaborn jupyter`
3. Open `Chennai_AQI_Prediction.ipynb` in Jupyter Notebook
4. Run all cells

## 📌 Future Work
- Test Random Forest and XGBoost for non-linear relationships
- Add weather data (humidity, temperature) to improve R²
- Deploy as Streamlit dashboard for real-time AQI prediction
