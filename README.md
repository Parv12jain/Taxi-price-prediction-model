🚕 Taxi Price Prediction | Machine Learning Project

⭐ If you like real-world ML projects, give this repo a star! ⭐

An end-to-end Machine Learning project that predicts taxi fares using trip details like distance, duration, traffic, time, and weather — built with clean ML engineering practices and saved as a production-ready .pkl pipeline.

🔥 Why this project stands out

✔ Real-world problem (not a toy dataset)
✔ Proper preprocessing pipeline (no data leakage)
✔ Feature engineering + model tuning
✔ Clean evaluation & comparison
✔ Deployment-ready model (.pkl)
✔ Interview & portfolio friendly

This project follows industry-level ML workflow, not just notebook experiments.

📌 Problem Statement

Taxi fares depend on multiple non-linear factors such as:

Traffic conditions

Time of day

Weather

Distance & duration

The goal is to build a robust regression model that can accurately predict the trip price given these inputs.

🧠 ML Task

Type: Regression

Target Variable: Trip_Price

📊 Dataset Overview
🔢 Numerical Features

Trip_Distance_km

Trip_Duration_Minutes

Passenger_Count

Base_Fare

Per_Km_Rate

Per_Minute_Rate

🏷️ Categorical Features

Time_of_Day → Morning, Afternoon, Evening, Night

Day_of_Week → Monday to Sunday

Traffic_Conditions → Low, Medium, High

Weather → Clear, Rainy, Foggy, Storm

🎯 Target: Taxi fare (Trip_Price in ₹)

🧹 Data Cleaning & Preprocessing
✔ Handling Missing Values

Rows with missing target values were removed

Feature missing values handled safely

✔ Preprocessing Pipeline (Best Practice)

StandardScaler → Numerical features

OneHotEncoder → Categorical features

Implemented using:

ColumnTransformer

Pipeline

🚫 No manual encoding
🚫 No feature mismatch during deployment

🔄 Train–Test Split

80% Training

20% Testing

Fixed random state for reproducibility

🤖 Models Implemented
1️⃣ Linear Regression (Baseline)

Used for comparison

Simple & interpretable

2️⃣ RandomForest Regressor (Final Model)

Captures non-linear relationships

Handles feature interactions

Strong real-world performance

🔍 Hyperparameter Tuning

To improve generalization and reduce overfitting:

RandomizedSearchCV

5-fold Cross-Validation

Tuned parameters:

n_estimators

max_depth

min_samples_split

min_samples_leaf

max_features

📈 Model Performance (Test Set)
Metric	Value
R² Score	~0.93
MAE	~₹6
RMSE	~₹12

📌 Explains ~93% variance in taxi fares
📌 Low real-world error → production-ready model

💾 Model Saving (Deployment-Ready)

The entire pipeline (preprocessing + model) is saved to avoid training-serving mismatch.

import pickle

with open("taxi_price_model.pkl", "wb") as f:
    pickle.dump(pipeline, f)


✅ Single .pkl file
✅ Safe for Streamlit / FastAPI
✅ No feature mismatch issues

📁 Project Structure
taxi-price-prediction/
│
├── Taxi_Price_Prediction.ipynb   # Training & experimentation
├── taxi_price_model.pkl          # Saved ML pipeline
├── README.md                     # Project documentation

🚀 Future Improvements

Streamlit web app

Live fare estimation UI

Surge pricing logic

Map-based distance calculation

Cloud deployment

🧠 Key Takeaways

Importance of ML pipelines

Avoiding data leakage

Model selection & tuning

Real-world deployment mindset

🌟 If you found this helpful

⭐ Star the repo

🍴 Fork it

🧠 Use it as a reference for ML projects

👨‍💻 Author

Parv jain
Data Science |Engineering Student | Machine Learning Enthusiast 

Focused on building real-world, production-ready ML systems 🚀
