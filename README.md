# 🌧️ Rainfall Data Analysis and Prediction using Python

## 📌 Project Overview

This project focuses on analyzing historical rainfall data and predicting future rainfall using machine learning techniques. It includes data cleaning, feature engineering, visualization, and a regression model.

---

## 🚀 Features

* Data Cleaning and Preprocessing
* Feature Engineering (Seasonal & Monthly Analysis)
* Data Visualization using graphs and charts
* Rainfall Categorization (Low, Medium, High)
* Machine Learning Model (Linear Regression)
* Prediction of Next Year's Rainfall

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📂 Dataset

The dataset contains rainfall data including:

* Monthly rainfall (Jan–Dec)
* Annual rainfall
* Subdivision-wise data
* Year-wise records

---

## ⚙️ Project Workflow

### 1️⃣ Data Cleaning

* Handling missing values
* Removing duplicates

### 2️⃣ Feature Engineering

* Created seasonal rainfall features:

  * Jan-Feb
  * Mar-May
  * Jun-Sep
  * Oct-Dec
* Calculated total rainfall
* Created rainfall categories

### 3️⃣ Data Visualization

* Top rainfall regions
* Yearly rainfall trends
* Distribution plots
* Heatmaps and correlation analysis

### 4️⃣ Machine Learning Model

* Linear Regression model used
* Feature scaling with MinMaxScaler
* Train-test split
* Model evaluation using:

  * Mean Squared Error (MSE)
  * R² Score

---

## 📊 Model Output

Example prediction:

```
Predicted Next Year Rainfall: <value>
```

---

## 📁 Project Structure

```
├── rainfall_analysis.py
├── dataset.csv
└── README.md
```

---

## ▶️ How to Run

1. Clone the repository

```
git clone https://github.com/your-username/your-repo-name.git
```

2. Install dependencies

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Run the script

```
python rainfall_analysis.py
```

---

## 📈 Results

* Identified rainfall patterns and trends
* Built a predictive model for next year rainfall
* Visual insights into seasonal and regional rainfall

---

## 👨‍💻 Author

Saikrupa pati

---

## ⭐ Future Improvements

* Use advanced models (Random Forest, XGBoost)
* Improve accuracy
* Add web dashboard using Streamlit or Flask
