# Air Quality Prediction using Multivariable LSTM

![Python](https://skillicons.dev/icons?i=python) ![TensorFlow](https://skillicons.dev/icons?i=tensorflow) ![Keras](https://skillicons.dev/icons?i=keras) ![NumPy](https://skillicons.dev/icons?i=numpy) ![Matplotlib](https://skillicons.dev/icons?i=matplotlib)

**Course:** Time Series Forecasting / Deep Learning  
**Target:** Air Quality (AT)  
**Year:** 2025  


## About This Project
This project focuses on predicting air quality conditions (AT) for a region using multivariable LSTM. The workflow includes Exploratory Data Analysis (EDA), preprocessing, building baseline and modified LSTM models, and evaluating model performance using MAE, MSE, and R².


## Dataset Features
The dataset contains hourly measurements of air quality variables including AT, and other environmental indicators.  

Important characteristics for EDA:
- Data distribution and trends over time  
- Correlation between features  
- Missing values and anomalies  
- Temporal patterns for multistep prediction


## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Investigated dataset distribution, trends, and feature correlations  
- Identified anomalies, missing data, and temporal patterns  
- Justified preprocessing steps based on EDA findings  

### 2. Data Preprocessing
- Split data into Train (80%), Validation (10%), and Test (10%)  
- Prepared input-output sequences: predict AT 1 hour ahead using previous 5 hours  
- Normalized/scaled features for LSTM training  

### 3. Baseline LSTM Model
- Hidden size: 10  
- Single-layer regressor with linear activation  
- Trained on prepared sequences for prediction  

### 4. Modified LSTM Model
- Improved architecture or tuned hyperparameters  
- Applied modifications such as additional layers, dropout, or increased hidden size  
- Trained modified model to compare performance with baseline  

### 5. Evaluation
- Evaluated baseline and modified models using:
  - **MAE** (Mean Absolute Error)  
  - **MSE** (Mean Squared Error)  
  - **R² Score**  
- Analyzed results and discussed improvement from baseline to modified model


## Technologies Used
- Python  
- TensorFlow & Keras  
- pandas & NumPy  
- Matplotlib & Seaborn  
- scikit-learn (for metrics & preprocessing)
