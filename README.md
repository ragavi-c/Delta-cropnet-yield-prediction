# 🌾 DeltaCropNet: Time-Series Based Rice Yield Prediction

## 📌 Overview

DeltaCropNet is a deep learning framework developed to predict rice crop yields in delta regions using time-series data. The model combines weather parameters, NDVI (Normalized Difference Vegetation Index), and historical yield data to generate accurate forecasts.

The system leverages recurrent neural networks to capture temporal dependencies in agricultural data and improve prediction performance.

---

## 🚀 Highlights

* Achieved **97%+ prediction accuracy**
* Comparative study of GRU, LSTM, and RNN models
* Integration of satellite-derived NDVI and meteorological data
* Multi-stage prediction pipeline for improved reliability

---

## 🧠 Models Implemented

* Gated Recurrent Unit (GRU)
* Long Short-Term Memory (LSTM)
* Simple Recurrent Neural Network (RNN)

---

## ⚙️ Methodology

The project is divided into three major stages:

### 🔹 Phase 1: Weather Forecasting

Prediction of future weather parameters using historical data.

### 🔹 Phase 2: NDVI Prediction

NDVI values are estimated using predicted weather inputs.

### 🔹 Phase 3: Yield Prediction

Final crop yield is predicted using both forecasted weather data and NDVI values.

---

## 📊 Data Sources

* NASA POWER (weather data)
* Google Earth Engine (NDVI data)
* DAC datasets (crop production statistics)

---

## 🛠️ Tech Stack

* Python
* NumPy, Pandas
* TensorFlow / Keras
* Matplotlib, Seaborn

---

## 📈 Outcome

The model demonstrates the effectiveness of deep learning in agricultural forecasting and highlights how multi-source data integration can significantly improve crop yield prediction accuracy.

---

## 📎 Note

This project is intended for academic and research purposes and showcases the application of deep learning in precision agriculture.
