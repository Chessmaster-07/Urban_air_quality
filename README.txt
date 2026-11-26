URBAN AIR QUALITY PREDICTION - PROJECT FILES

1. Urban_Air_Quality_Prediction.ipynb
   Complete Google Colab-ready notebook with all 17 sections:
   EDA, data cleaning, 3 baseline models (Linear Regression, Random Forest, SVR),
   time-series feature engineering, sensor drift analysis, feature importance,
   and multi-horizon prediction study.

2. model_results.csv
   Metrics from the Time-Series Random Forest model on the
   chronological 80/20 test split of the UCI Air Quality Dataset.

   MAE : 0.2270
   RMSE: 0.3613
   R2  : 0.9203
   Train rows: 2916  |  Test rows: 730

HOW TO RUN:
-----------
1. Open Urban_Air_Quality_Prediction.ipynb in Google Colab
   (https://colab.research.google.com)
2. Upload AirQualityUCI.csv (or the ZIP) when prompted by Cell 2
3. Runtime -> Run all
4. All outputs, plots and metrics will be generated automatically.

Dataset:
UCI Air Quality Dataset (ID 387)
https://archive.ics.uci.edu/dataset/360/air+quality

Target:
CO(GT) - carbon monoxide concentration (mg/m3)

Main model - Time-Series Random Forest Regressor with:
- CO lag 1 hour
- CO lag 3 hours
- CO lag 6 hours
- CO lag 24 hours
- Previous 24-observation rolling average
- Hour / day-of-week / month calendar features
- Sensor and environment measurement features

Requirements:
Python 3.x (via Google Colab)
numpy, pandas, matplotlib, seaborn, scikit-learn
