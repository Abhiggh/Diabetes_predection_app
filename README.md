<h1 align="center">🩺 Diabetes Prediction App</h1>
<p align="center"> <a href="https://diabetes-predection-app.streamlit.app/"><strong>🚀 Launch App</strong></a></p>

A machine learning web application built with Streamlit that predicts whether a patient is at high or low risk of diabetes based on key health 
metrics.


🔍 Overview

This project uses a Logistic Regression model trained on the PIMA Indians Diabetes Dataset to predict diabetes risk. The user enters patient 
health data through a simple web interface, and the app returns an instant prediction.


🚀Features

- Clean and simple web UI built with Streamlit
- Real-time diabetes risk prediction
- Input validation with min/max ranges for each feature
- Data scaled using MinMaxScaler before prediction
- Pre-trained model loaded using Joblib


🔮 How the Model Works

- User enters 8 health parameters in the web interface
- Input is converted into a Pandas DataFrame
- Data is scaled using the pre-fitted MinMaxScaler
- Scaled input is passed to the Logistic Regression model
- Model predicts 1 (High Risk) or 0 (Low Risk)
- Result is displayed with a ✅ or ❌ on the screen

