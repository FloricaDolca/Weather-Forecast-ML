# 🌦️ Weather Forecasting using Machine Learning

## 🧩 Overview
This project focuses on predicting **temperature (°C)** based on various weather-related features such as humidity, pressure, wind speed, and cloud cover.  
Several **machine learning regression models** are compared to determine which provides the most accurate temperature predictions.

---

## 📊 Dataset
The dataset used in this project originates from [Kaggle](https://www.kaggle.com/code/cardata/kanpur-weather-forecasting).
It contains hourly weather data with 24 features, including:
- `maxtempC`, `mintempC`, `cloudcover`, `humidity`, `tempC`, `sunHour`, `HeatIndexC`, `precipMM`, `pressure`, and `windspeedKmph`.

✅ For reproducibility, the dataset is also included in this repository under: **data/weather.csv**.

---

## ⚙️ Machine Learning Models Implemented
The following regression algorithms were tested:

- **Linear Regression**  
- **Decision Tree Regressor**  
- **Random Forest Regressor**  
- **Stochastic Gradient Descent (SGDRegressor)**  
- **XGBoost Regressor**  
- **K-Nearest Neighbors (KNN) Regressor**

---

## 📈 Model Performance Metrics
Each model was evaluated using:
- **Mean Absolute Error (MAE)**
- **Mean Squared Error (MSE)**
- **R² Score**

| Model                | MAE  | MSE  | R²   |
|----------------------|------|------|------|
| Linear Regression     | 1.19 | 2.41 | 0.97 |
| Decision Tree         | 0.56 | 1.05 | 0.99 |
| Random Forest         | 0.47 | 0.55 | 0.99 |
| SGD                   | 1.20 | 2.42 | 0.97 |
| XGBoost               | 0.61 | 0.91 | 0.99 |
| KNeighbors Regressor  | 0.66 | 0.90 | 0.99 |

🏆 **Best Model:** Random Forest Regressor  
It achieved the highest R² score and the lowest error values, making it the most accurate among all tested algorithms.

---

## 🧠 Workflow
1. **Data Loading & Cleaning**  
   - Parse datetime column  
   - Handle missing values (if any)  
2. **Exploratory Data Analysis (EDA)**  
   - Visualize trends and correlations  
3. **Feature Selection & Scaling**  
   - Use `MinMaxScaler` to normalize input features  
4. **Model Training & Evaluation**  
   - Split data (train/test/holdout)  
   - Train multiple ML regressors  
5. **Model Comparison**  
   - Evaluate MAE, MSE, R² metrics  
   - Visualize predictions vs actual values  

---

## 📦 Tech Stack & Requirements
To install all dependencies, run:
```bash
pip install -r requirements.txt
```
The **requirements.txt** file contains the following main packages:
- Python 3.x  
- NumPy, Pandas (data manipulation)  
- Matplotlib, Seaborn (data visualization)  
- Scikit-learn (machine learning models and evaluation metrics)  
- XGBoost (gradient boosting regression)  
- Jupyter Notebook (interactive development)

## 💾 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<FloricaDolca>/Weather-Forecast-ML.git
cd Weather-Forecast-ML

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter Notebook
jupyter notebook notebooks/Weather_Forecasting.ipynb

# 4. Run all cells to reproduce analysis, training, and visualizations
```
## 📚 Results & Conclusion

- **Random Forest** and **Decision Tree** models achieved the best accuracy **(R² ≈ 0.99)**.
- **Linear Regression** and **SGD Regressor** underperformed due to their linear nature.
- The models can be further improved by including time-based features or deep learning architectures for temporal forecasting.




