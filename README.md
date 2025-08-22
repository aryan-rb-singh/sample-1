# 🔧 Predictive Maintenance of Centrifugal Pump

## 📌 Project Overview
This project focuses on **predictive maintenance of a centrifugal pump** by combining experimental data acquisition with machine learning.  
Sensors were deployed on a laboratory pump test-rig to capture critical operating parameters and predict potential failures in real time.

Developed at **IIT Roorkee (Jul 2024 – Present)**.

---

## 🎯 Objectives
- Monitor **pressure, temperature, and vibration** of a centrifugal pump using Arduino-based sensor integration.
- Detect **hydraulic and mechanical faults** by analyzing real-time operational data.
- Build **ML models** (XGBoost, ANN, LSTM) for **fault diagnosis and predictive maintenance**.
- Develop a **real-time dashboard** for visualization and **Remaining Useful Life (RUL) prediction**.

---

## ⚙️ Data Acquisition
- **Sensors Used**: Pressure sensor, Thermocouple (temperature), Vibration accelerometer.  
- **Interface**: Arduino Uno + Serial data logging to PC.  
- **Sampling**: Real-time continuous monitoring with time-stamped records.  

---

## 🧠 Machine Learning Approach
- **Feature Extraction**:  
  - Time-domain: Mean, RMS, Kurtosis, Skewness.  
  - Frequency-domain: FFT features capturing vibration spectrum.  

- **Models Trained**:  
  - `XGBoost` → Gradient boosted tree classifier for fast diagnosis.  
  - `ANN` → Dense neural network for feature-based learning.  
  - `LSTM` → Sequence model for temporal dependency in sensor data.  

- **Performance**: Achieved **93% accuracy** in fault classification.  

---

## 📊 Dashboard & Visualization
- Built a **live monitoring dashboard** for:  
  - Sensor data streams.  
  - Fault classification results.  
  - Real-time equipment health visualization.  

- **RUL Prediction Module**:  
  Currently under active development to estimate remaining useful life of the pump.  

---

## 🛠️ Tech Stack
- **Hardware**: Arduino Uno, Pressure sensor, Vibration sensor, Thermocouple.  
- **Software/Tools**: Python, NumPy, Pandas, scikit-learn, TensorFlow, Keras, XGBoost.  
- **Visualization**: Matplotlib, Plotly, Custom real-time dashboard (Flask/Streamlit).  

---

## 🚀 How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/aryan-rb-singh/predictive-maintenance-pump.git
   cd predictive-maintenance-pump
