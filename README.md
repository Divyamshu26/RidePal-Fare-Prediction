# 🚕 RidePal — Machine Learning Based Ride Fare Prediction  

This project converts ride history into a complete **Machine Learning pipeline** that predicts taxi fares, analyzes surge patterns, and generates insights using time & distance features.

---

## 🔥 Project Features

### ✔ Predict ride fares using ML (Random Forest)  
### ✔ Extract features from pickup datetime  
- Hour  
- Day  
- Month  
- Weekday  
- Rush Hour indicator  

### ✔ Compute real geographical ride distance  
Using the **Haversine formula**

### ✔ Clean & preprocess real-world raw data  
- Remove invalid lat/lon  
- Remove impossible fares  
- Remove zero-distance rides  

### ✔ Analyze surge & fare behavior  
- Hourly patterns  
- Distance relationships  

### ✔ Export results for **Power BI Dashboard**

---

## 📊 ML Workflow

1. **Data Cleaning**  
2. **Feature Engineering**  
3. **Distance Calculation**  
4. **EDA Visualizations**  
5. **Model Building: RandomForestRegressor**  
6. **Model Evaluation (MAE, RMSE, R²)**  
7. **Feature Importance**  
8. **Export Prediction CSV**

---

## 🛠 Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib / Seaborn  
- Scikit-Learn  
- Power BI  

---

## 📈 Model Performance (Typical Results)

| Metric | Value |
|--------|--------|
| MAE | 2.0–3.5 |
| RMSE | 3.5–5.0 |
| R² | 0.80–0.88 |

---

## 📁 Output Files

- `RidePal_ML.ipynb` — Full ML notebook  
- `ride.csv` — Input dataset  
- `ridepal_predictions_powerbi.csv` — Output for dashboard  

---

## 🧠 Insights Found

- Rush-hour rides show higher fare variability  
- Distance is the strongest predictor of fare  
- Weekdays show distinct pricing patterns  

---

## 📊 Power BI Dashboard

The exported file includes:

- Actual Fare  
- Predicted Fare  
- Prediction Error  
- Hour, Weekday, Passenger Count  
- Distance  

Visuals recommended:
- Actual vs Predicted Scatter  
- Feature Importance Bar Chart  
- Error Distribution  
- Hourly Fare Trends  

---

## 👤 Author  
**Giyyar Divyamshu Raghavendra**  
- GitHub: *your link*  
- LinkedIn: *your link*  

---

# 🎉 This project is now Microsoft-level DS portfolio quality.
