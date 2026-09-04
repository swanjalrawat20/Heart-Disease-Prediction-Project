# ❤️ Heart Disease Prediction System

A **Machine Learning-based Heart Disease Prediction System** that predicts whether a patient is likely to have heart disease based on clinical and health-related attributes. The project covers the complete machine learning workflow, from **data preprocessing and feature engineering to model training, evaluation, and deployment using Streamlit**.

> **Note:** This project is intended for educational and predictive-modeling purposes only and should not be used as a substitute for professional medical diagnosis.

---

## 📌 Project Overview

Heart disease is one of the major health concerns worldwide. Early identification of potential risk can support further medical evaluation.

This project uses **Machine Learning classification techniques** to analyze patient-related data and predict the presence or absence of heart disease.

### Key Objectives

* Clean and preprocess the dataset
* Perform exploratory data analysis
* Identify important features and patterns
* Transform numerical and categorical variables
* Train a classification model
* Evaluate model performance
* Build an interactive prediction interface
* Deploy the trained model using Streamlit

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical computation
* **Scikit-learn** – Machine learning
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Streamlit** – Web application deployment
* **Joblib/Pickle** – Model serialization
* **Jupyter Notebook** – Model development and experimentation

---

## 🤖 Machine Learning Workflow

```text
Dataset
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Feature Engineering
   ↓
Data Preprocessing
   ↓
Train-Test Split
   ↓
Feature Transformation
   ↓
Logistic Regression Model
   ↓
Model Evaluation
   ↓
Model Serialization
   ↓
Streamlit Application
   ↓
Heart Disease Prediction
```

---

## 📊 Features

The model uses patient health and clinical information to generate predictions.

Depending on the dataset, the input features include attributes such as:

* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* Resting ECG
* Maximum Heart Rate
* Exercise-Induced Angina
* ST Depression
* Other relevant clinical attributes

---

## 🔧 Data Preprocessing

The project applies preprocessing techniques to prepare the dataset for machine learning.

### Numerical Features

* Missing-value handling
* Feature transformation
* Standardization using **StandardScaler**

### Categorical Features

* Missing-value handling
* Encoding of categorical variables

A **Scikit-learn Pipeline** and **ColumnTransformer** are used to organize the preprocessing and modeling workflow.

---

## 🧠 Machine Learning Model

### Logistic Regression

**Logistic Regression** is used as the primary classification algorithm to predict the target class.

The model estimates the probability of a patient belonging to a particular class and converts the probability into the final prediction.

The complete workflow combines preprocessing and classification into an end-to-end machine learning pipeline.

---

## 📈 Model Evaluation

The model can be evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

These metrics help understand how effectively the model distinguishes between patients with and without the predicted condition.

---

## 🌐 Streamlit Application

The trained model is integrated into an interactive **Streamlit web application**.

Users can enter patient-related information through the interface, and the application processes the inputs through the trained pipeline to generate a prediction.

### Application Flow

```text
User Input
    ↓
Input Validation
    ↓
Preprocessing Pipeline
    ↓
Trained ML Model
    ↓
Prediction
    ↓
Result Display
```

---

## 📁 Project Structure

```text
Heart-Disease-Prediction/
│
├── data/
│   └── heart_disease.csv
│
├── notebooks/
│   └── heart_disease_prediction.ipynb
│
├── models/
│   └── model.pkl
│
├── app/
│   └── app.py
│
├── requirements.txt
│
└── README.md
```

*Adjust the filenames/folders above to match your actual GitHub repository.*

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/heart-disease-prediction.git
```

### 2. Navigate to the Project

```bash
cd heart-disease-prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

Run the Streamlit application using:

```bash
streamlit run app.py
```

The application will open in your browser.

---

## 📋 Example Prediction

The user provides patient information such as:

```text
Age: 55
Sex: Male
Resting Blood Pressure: 140
Cholesterol: 240
Maximum Heart Rate: 150
...
```

The model processes the inputs and produces the corresponding prediction.

---

## 🚀 Future Improvements

* Improve model performance through hyperparameter tuning
* Compare Logistic Regression with Random Forest, XGBoost, and other classifiers
* Add feature-importance visualization
* Implement cross-validation
* Add probability-based risk visualization
* Improve Streamlit UI/UX
* Deploy the application online
* Add model monitoring and performance tracking

---

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

* Python for Data Science
* Data preprocessing
* Exploratory Data Analysis
* Feature engineering
* Classification algorithms
* Scikit-learn pipelines
* Model evaluation
* Data visualization
* Machine Learning deployment
* Streamlit application development

---

## ⚠️ Disclaimer

This project is created for **educational and machine learning demonstration purposes**. Predictions generated by the application should **not be considered medical advice or a diagnosis**. Any health-related decision should be made with guidance from a qualified healthcare professional.

---

## 👩‍💻 Author

**Swanjal Rawat**
B.Tech Computer Science & Engineering
**Data Science | Machine Learning | Generative AI**

GitHub: `[Your GitHub Profile]`
LinkedIn: `[Your LinkedIn Profile]`
