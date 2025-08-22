# 🏦 Task 1: Term Deposit Subscription Prediction (Bank Marketing)

## 🎯 Objective
The goal of this task is to **predict whether a bank customer will subscribe to a term deposit** as a result of a marketing campaign.  
This project is part of the **Data Science & AI/ML Engineering Internship at DevelopersHub Corporation**.

---

## 📊 Dataset
- **Source**: [UCI Machine Learning Repository - Bank Marketing Dataset](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing)  
- **File Used**: `bank-additional-full.csv`  
- Contains information about customers contacted during a marketing campaign.  

---

## ⚙️ Steps Performed
1. **Data Loading & Exploration**  
   - Loaded dataset from UCI repository  
   - Explored features, checked missing values  

2. **Data Preprocessing**  
   - Encoded categorical features using `LabelEncoder`  
   - Split dataset into `Train` and `Test`  

3. **Model Training**  
   - **Logistic Regression**  
   - **Random Forest Classifier**  

4. **Model Evaluation**  
   - Confusion Matrix  
   - Classification Report (Precision, Recall, F1-Score)  
   - ROC Curve  

5. **Explainable AI (XAI)**  
   - Used **SHAP** to explain at least 5 model predictions  
   - Visualized feature contributions  

---

## 🛠️ Tools & Libraries
- **Python 3**
- **Google Colab / Jupyter Notebook**
- Libraries:  
  - `pandas`, `numpy`  
  - `matplotlib`, `seaborn`  
  - `scikit-learn`  
  - `shap` (for Explainable AI)  

---

## 🚀 How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/your-username/bank-marketing-prediction.git
   cd bank-marketing-prediction
