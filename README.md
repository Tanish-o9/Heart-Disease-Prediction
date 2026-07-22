# Heart-Disease-Prediction
Heart Disease Prediction is a machine learning-based healthcare application that predicts whether a person is at risk of developing heart disease based on various medical parameters such as age, blood pressure, cholesterol level, maximum heart rate, chest pain type, and other clinical attributes.
# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Overview

Heart Disease Prediction is a Machine Learning project that predicts whether a person is at risk of heart disease based on various medical attributes. The project uses the **Random Forest Classifier** along with **GridSearchCV** for hyperparameter tuning to improve prediction accuracy.

The objective of this project is to assist in the early detection of heart disease by analyzing patient health data and providing a prediction along with a risk percentage and basic health recommendations.

---

## 🚀 Features

* Data preprocessing and cleaning
* Duplicate and missing value handling
* Exploratory Data Analysis (EDA)
* One-Hot Encoding for categorical features
* Train-Test Split with Stratified Sampling
* Random Forest Classifier
* Hyperparameter Tuning using GridSearchCV
* Model Evaluation

  * Accuracy Score
  * Confusion Matrix
  * Classification Report
* Feature Importance Visualization
* Heart Disease Risk Percentage
* Risk Level Classification
* Basic Health Recommendations

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📂 Project Structure

```
Heart-Disease-Prediction/
│
├── Heart_Disease_Prediction.ipynb
├── heart.csv
├── heart_model.pkl          (Generated after training)
├── README.md
└── requirements.txt
```

---

## 📊 Dataset

The project uses the **Heart Disease Dataset**, which contains medical information such as:

* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* Resting ECG
* Maximum Heart Rate
* Exercise Induced Angina
* ST Depression (Oldpeak)
* Slope
* Thalassemia
* Number of Major Vessels
* Target (Heart Disease)

---

## ⚙️ Machine Learning Workflow

1. Import Libraries
2. Load Dataset
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Encoding
6. Train-Test Split
7. Train Random Forest Model
8. Hyperparameter Tuning using GridSearchCV
9. Model Evaluation
10. Feature Importance Analysis
11. Heart Disease Prediction
12. Risk Percentage Calculation
13. Health Recommendation

---

## 📈 Model Evaluation

The model is evaluated using:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

---

## ❤️ Risk Prediction

The trained model predicts the probability of heart disease and classifies it into three categories:

| Risk Percentage | Risk Level     |
| --------------: | -------------- |
|           0–34% | 🟢 Low Risk    |
|          35–69% | 🟡 Medium Risk |
|         70–100% | 🔴 High Risk   |

---

## 💡 Health Recommendations

Based on the prediction, the system provides simple health suggestions such as:

* Exercise regularly
* Maintain a balanced diet
* Reduce cholesterol intake
* Avoid smoking and excessive alcohol
* Monitor blood pressure
* Schedule regular medical checkups

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Heart-Disease-Prediction.git
```

### 2. Move to the project folder

```bash
cd Heart-Disease-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open

```
Heart_Disease_Prediction.ipynb
```

Run all cells to train the model and generate predictions.

---

## 📌 Future Improvements

* Streamlit Web Application
* User Authentication
* PDF Report Generation
* Real-time Patient Data Input
* Model Deployment on Cloud
* Integration with Hospital Management Systems

---

## 👨‍💻 Author

**Tanish Rajput**

B.Tech Student | Machine Learning & Full-Stack Developer

---

## 📜 License

This project is developed for **educational and academic purposes**. Feel free to use and modify it for learning.
