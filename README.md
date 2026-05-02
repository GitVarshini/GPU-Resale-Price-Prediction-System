# GPU Resale Price Prediction System 🚀

## 📌 Project Overview

The GPU Resale Price Prediction System is a machine learning-based application designed to estimate the resale value of graphics cards using their technical specifications. The system leverages ensemble learning techniques and provides real-time predictions through a web-based interface.

---

## 👩‍💻 Team Members

* Ms. Amudala Venkata Valli Sri Varshini
* Ms. Javvadhi Chetana
* Ms. Datla Lakshmi Aishwarya

---

## 🎯 Objective

To build an end-to-end machine learning pipeline that accurately predicts GPU resale prices using performance-based features rather than relying solely on brand or age.

---

## ⚙️ Our Development Process

### 1. Problem Identification

We identified that GPU resale pricing is highly volatile and inconsistent across platforms. Manual estimation is inefficient and often inaccurate.

---

### 2. Data Collection

* Scraped and compiled GPU specifications from:

  * TechPowerUp
  * E-commerce platforms (e.g., Flipkart)
* Combined multiple sources into a structured dataset

---

### 3. Data Preprocessing

* Handled missing values using **median imputation**
* Converted categorical data using **one-hot encoding**
* Performed **EDA (Exploratory Data Analysis)** to understand feature relationships
* Normalized and cleaned the dataset

---

### 4. Model Development

We implemented and compared multiple regression models:

* Linear Regression (baseline)
* Random Forest Regressor
* XGBoost Regressor

---

### 5. Hyperparameter Tuning

* Used **GridSearchCV** to optimize:

  * Number of estimators
  * Tree depth
  * Learning rate
* Selected best-performing configurations based on evaluation metrics

---

### 6. Model Evaluation

Models were evaluated using:

* R² Score (accuracy)
* RMSE (error measurement)
* MAE (average prediction error)

👉 XGBoost performed the best with highest accuracy and lowest error.

---

### 7. Experiment Tracking (MLflow)

* Logged each training run with parameters and metrics
* Stored model artifacts (.pkl files)
* Compared models visually to select the final version

---

### 8. Backend Development

* Built using **FastAPI**
* Created REST API endpoint:

  * Accepts GPU specifications (JSON)
  * Returns predicted resale price

---

### 9. Frontend Development

* Developed using:

  * HTML, CSS, Bootstrap
  * JavaScript for validation
* Features:

  * Responsive design
  * Structured input form
  * Real-time prediction display

---

### 10. Client-Side Validation

Implemented JavaScript validation to ensure:

* Valid numeric inputs
* Required fields are filled
* Values remain within realistic ranges

---

### 11. Integration & Testing

* Connected frontend with FastAPI backend
* Tested:

  * API responses
  * Prediction accuracy
  * UI responsiveness
* Fixed bugs and improved user experience

---

### 12. Deployment (Local)

* Backend served using **Uvicorn**
* Model loaded using **Joblib/Pickle**
* Application tested on localhost

---

## 🧠 Key Insights

* VRAM, Bus Width, and Shaders are major price drivers
* Brand has less influence than performance specs
* Ensemble models outperform linear models

---

## 🛠️ Tech Stack

* Python, Scikit-learn, XGBoost
* Pandas, NumPy
* MLflow
* FastAPI
* HTML, CSS, Bootstrap, JavaScript

---
## 📸 Output Screenshots
<img width="1884" height="755" alt="Screenshot 2026-05-02 001121" src="https://github.com/user-attachments/assets/bc4464e8-3ca7-43ef-9708-9ef1d83b97ac" />
<img width="1888" height="906" alt="Screenshot 2026-05-02 001230" src="https://github.com/user-attachments/assets/ca73aef6-3903-478d-97a5-f9c75197460b" />


## 🚀 Future Enhancements

* Add image-based condition analysis (Computer Vision)
* Expand to CPUs and other hardware
* Integrate real-time price scraping
* Deploy as a mobile/web application

---

## 📌 Conclusion

This project demonstrates how machine learning can bring transparency and efficiency to the GPU resale market by providing accurate, data-driven price predictions.

---
