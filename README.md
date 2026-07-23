# Uber Fare Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts the fare amount of Uber rides based on trip details such as pickup location, drop-off location, passenger count, and date/time information.

The project includes complete data preprocessing, exploratory data analysis, outlier detection, correlation analysis, implementation of multiple regression models, and performance comparison.

---

## 🎯 Objectives

- Preprocess the Uber Fare dataset
- Detect and remove outliers
- Analyze feature correlations
- Train Linear Regression and Random Forest Regression models
- Evaluate model performance using various regression metrics
- Compare the accuracy of both models

---

## 📂 Dataset

**Dataset:** Uber Fares Dataset

https://www.kaggle.com/datasets/yasserh/uber-fares-dataset

The dataset contains:

- pickup_datetime
- pickup_longitude
- pickup_latitude
- dropoff_longitude
- dropoff_latitude
- passenger_count
- fare_amount

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📁 Project Structure

```
Uber-Fare-Prediction/
│
├── ml(p1).ipynb
├── README.md
├── uber.csv
└── requirements.txt
```

---

## ⚙️ Project Workflow

### 1. Data Preprocessing

- Loaded dataset
- Checked dataset information
- Removed missing values
- Removed duplicate records
- Converted datetime column
- Extracted useful date and time features
- Prepared dataset for machine learning

---

### 2. Outlier Detection

Outliers were detected using:

- Boxplots
- Interquartile Range (IQR)

Extreme values in:

- Fare Amount
- Passenger Count

were removed to improve model performance.

---

### 3. Correlation Analysis

Correlation matrix was generated using a heatmap to understand relationships between variables.

Important correlated features were identified before model training.

---

### 4. Model Building

Two regression models were implemented:

### Linear Regression

- Simple baseline model
- Fast training
- Easy interpretation

### Random Forest Regression

- Ensemble learning method
- Handles nonlinear relationships
- Provides better prediction accuracy

---

## 📊 Model Evaluation

The following metrics were used:

- R² Score
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

The performance of both models was compared to identify the better predictor.

---

## 📈 Results

Typically,

| Model | Performance |
|--------|-------------|
| Linear Regression | Good baseline performance |
| Random Forest Regression | Higher accuracy with lower prediction error |

Random Forest Regression generally performs better because it captures complex nonlinear relationships within the data.

---

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/Uber-Fare-Prediction.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Notebook

```bash
jupyter notebook
```

Open:

```
ml(p1).ipynb
```

Run all cells sequentially.

---

## 📦 Requirements

```
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

## 📚 Machine Learning Pipeline

```
Dataset
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Outlier Detection
   │
   ▼
Correlation Analysis
   │
   ▼
Train-Test Split
   │
   ▼
Linear Regression
   │
   ▼
Random Forest Regression
   │
   ▼
Model Evaluation
   │
   ▼
Performance Comparison
```

---

## 📌 Learning Outcomes

- Data preprocessing techniques
- Handling missing values
- Outlier detection using IQR
- Correlation analysis
- Feature engineering
- Linear Regression implementation
- Random Forest Regression implementation
- Regression model evaluation
- Performance comparison using statistical metrics

---

## 👩‍💻 Author

**Vaishali Tamboli**

Bachelor of Engineering (Computer Engineering)

Interested in:
- Data Science
- Machine Learning
- Artificial Intelligence
- Python Development

---
