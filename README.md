# Exoplanet Hunting in Deep Space: ML-NASA

This repository contains a complete Machine Learning workflow for detecting exoplanets using light curve data, inspired by real-world challenges in deep space exploration.

dataset: https://www.kaggle.com/datasets/keplersmachines/kepler-labelled-time-series-data
(not included in repo because of size)

## Overview

The project demonstrates the end-to-end process of data preparation, feature engineering, model training, evaluation, and automation using a pipeline. 

## Project Steps
- **Data Loading & Exploration:** Import and inspect light curve data from CSV files.
- **Feature Engineering:** Extract statistical features (mean, variance, min, max, range, skewness) from raw light curves to improve model performance.
- **Class Distribution Analysis:** Diagnose class imbalance, a common issue in exoplanet hunting where true exoplanet signals are rare.
- **Model Comparison:** Train and evaluate multiple classifiers:
  - **Random Forest:** Ensemble tree-based model, robust to noise and useful for feature importance.
  - **LightGBM:** Gradient boosting framework optimized for speed and efficiency, handles large datasets well.
  - **XGBoost:** Powerful gradient boosting library, often achieves high accuracy in structured data tasks.
- **Pipeline Automation:** Use scikit-learn's Pipeline to automate preprocessing, training, and evaluation for reproducibility.
- **Evaluation Metrics:** Compare models using accuracy, F1-score, and ROC-AUC to assess performance, especially on imbalanced data.

## Libraries Used
- **pandas:** Data manipulation and analysis.
- **numpy:** Numerical operations.
- **matplotlib & seaborn:** Data visualization.
- **scikit-learn:** ML models, preprocessing, metrics, and pipeline automation.
- **lightgbm:** Efficient gradient boosting for classification.
- **xgboost:** Advanced gradient boosting for high-performance ML.

## Key Findings
- The dataset is highly imbalanced, reflecting the real-world rarity of exoplanet signals.
- Feature engineering is essential for extracting meaningful patterns from noisy light curve data.
- All models were able to distinguish exoplanets from non-exoplanets, but the minority class remains challenging.
- **LightGBM** and **XGBoost** generally achieved higher accuracy and ROC-AUC compared to Random Forest, but all models struggled with the minority class due to imbalance.
- The automated pipeline enables easy retraining and evaluation, supporting reproducibility and deployment.

## Scientific Context
Exoplanet hunting in deep space relies on detecting subtle changes in light curves caused by planets passing in front of stars. The process is complicated by noise, instrumental errors, and astrophysical phenomena. Machine Learning helps automate and improve the detection process, but careful handling of data imbalance and robust evaluation are crucial for reliable discovery.

