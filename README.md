# 🏥 Healthcare Fraud Detection using Machine Learning

## 📌 Project Overview

Healthcare fraud is a major issue that causes financial losses and affects the efficiency of healthcare systems.
This project uses machine learning techniques to detect fraudulent healthcare claims based on historical data.

The system compares multiple models to identify the best-performing approach for fraud detection.

---

## 🎯 Objectives

* Detect fraudulent healthcare claims using ML techniques
* Handle imbalanced datasets effectively
* Compare supervised and unsupervised models
* Identify the best model for fraud detection

---

## 📊 Dataset

* Source: https://www.kaggle.com/datasets/nudratabbas/healthcare-fraud-detection-dataset
* Type: Healthcare / Insurance Claims Dataset

### Features:

* Claim Amount
* Number of Claims
* Patient Age
* Provider Information
* Diagnosis / Procedure Codes
* Fraud Label (0 = Legit, 1 = Fraud)

---

## ⚙️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* XGBoost

---

## 📁 Project Structure

```id="p2k9qa"
healthcare-fraud-detection/
│
├── data/
├── notebooks/
│   └── fraud_detection.ipynb
├── requirements.txt
└── README.md
```

---

## 🤖 Models Used

* Isolation Forest (Unsupervised Learning)
* Random Forest (Supervised Learning)
* XGBoost (Advanced Gradient Boosting)

---

## 📈 Model Results

| Model            | Accuracy | F1 Score (Fraud Class) |
| ---------------- | -------- | ---------------------- | 
| Isolation Forest | **91%**  | **0.32**               | 
| Random Forest    | **95%**  | **0.77**               | 
| XGBoost          | **99%**  | **0.94**               | 

---

## 🧠 Key Insights

### 🔹 Isolation Forest

* Performs poorly for fraud detection in this dataset
* Low recall (0.26) means most fraud cases are missed
* Not ideal for supervised fraud classification

### 🔹 Random Forest

* Strong baseline model
* Good fraud detection (recall = 0.91)
* Slightly higher false positives

### 🔹 XGBoost (Best Model)

* Best overall performance
* Highest accuracy (99%)
* Best balance between precision and recall
* Most reliable for fraud detection

---

## 📊 Key Observations

* Accuracy alone is not enough for fraud detection
* F1-score for fraud class is more important
* XGBoost handles class imbalance best
* Supervised models outperform unsupervised methods

---

## 🔮 Future Improvements

* Hyperparameter tuning for XGBoost
* Add explainable AI (SHAP / LIME)
* Deploy model as API
* Improve feature engineering

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash id="clone2"
git clone https://github.com/ananthugopal/healthcare-fraud-detection.git
cd healthcare-fraud-detection
```

### 2. Install dependencies

```bash id="install2"
pip install -r requirements.txt
```

### 3. Run notebook

```bash id="run2"
jupyter notebook
```

---

## 📜 License

This project is licensed under the MIT License.

---

## 👤 Author

Your Name
GitHub: https://github.com/ananthugopal

