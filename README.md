# 💳 Fraud Detection System using Machine Learning

A Machine Learning project that detects **fraudulent credit card transactions** using multiple ML models and provides an interactive prediction interface using **Streamlit**.

The system analyzes transaction features such as **transaction amount, category, customer location, and merchant location** to determine whether a transaction is **fraudulent or legitimate**.

---

## 🚀 Live Demo

<p align="center">
  <a href="https://fraud-transaction-detection-system.streamlit.app/" target="_blank">
    <img src="https://img.shields.io/badge/Open%20Live%20App-Streamlit-red?style=for-the-badge&logo=streamlit">
  </a>
</p>

---

# 🧠 Machine Learning Pipeline

This project follows a complete machine learning workflow:

* Data Collection
* Data Cleaning
* Feature Engineering
* Encoding Categorical Variables
* Handling Imbalanced Dataset
* Model Training
* Model Evaluation
* Model Selection
* Model Deployment using Streamlit

---

# 📊 Dataset

The dataset contains credit card transaction records.

Files used:

```
fraudTrain.csv
fraudTest.csv
```

### Dataset Size

| Dataset | Rows      | Columns |
| ------- | --------- | ------- |
| Train   | 1,296,675 | 23      |
| Test    | 555,719   | 23      |

---

# ⚙️ Features Used

Important features used by the model:

* Transaction Amount (`amt`)
* Transaction Category (`category`)
* Customer Latitude (`lat`)
* Customer Longitude (`long`)
* Merchant Latitude (`merch_lat`)
* Merchant Longitude (`merch_long`)

### Target Variable

```
is_fraud
```

* **0 → Legitimate Transaction**
* **1 → Fraudulent Transaction**

---

# 🤖 Models Used

Multiple machine learning models were trained and evaluated:

### Logistic Regression

Baseline model for classification.

### Random Forest

Ensemble tree-based model used to improve performance.

### XGBoost (Final Model)

Gradient boosting model that achieved the best performance.

XGBoost was selected as the **final deployed model**.

---

# 📈 Model Evaluation Metrics

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

Since fraud detection datasets are highly **imbalanced**, **Recall and F1 Score** were important metrics.

---

# 🖥️ Streamlit Web Application

The trained model is deployed using **Streamlit** to allow users to test transactions interactively.

Users can enter:

* Transaction Amount
* Transaction Category
* Customer Location
* Merchant Location

The system predicts whether the transaction is:

```
Legitimate Transaction
or
Fraudulent Transaction
```

---

# 📁 Project Structure

```
fraud-detection-project

├── fraudTrain.csv
├── fraudTest.csv
├── fraud_model.pkl
├── encoder.pkl
├── model_columns.pkl

├── model.ipynb
├── streamlit_app.py

├── requirements.txt
├── README.md
```

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Streamlit
* Joblib

---

# ▶️ Run Locally

### Clone Repository

```
 git clone https://github.com/sagarjain2205/Fraud-transaction-detection-system.git
```

### Install Dependencies

```
pip install -r requirements.txt
```

### Run Streamlit App

```
streamlit run streamlit_app.py
```

---

# 🌐 Deployment

The project can be deployed using:

* Streamlit Cloud
* Render
* HuggingFace Spaces

Recommended platform: **Streamlit Cloud**

---

# 🎯 Future Improvements

* Real-time transaction simulation
* Feature importance visualization
* Fraud probability score
* Interactive analytics dashboard

---

# 👨‍💻 Author

**Sagar Jain**

Machine Learning & AI Projects

GitHub
https://github.com/sagarjain2205

---

⭐ If you like this project, consider giving it a **star ⭐ on GitHub**.
