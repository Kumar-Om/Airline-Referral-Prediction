# ✈️ Airline Passenger Referral Prediction

## 📌 Project Overview
This project focuses on predicting whether a passenger referred by an existing customer will **book a flight** or not.  
The goal is to help airlines identify potential customers who are likely to book through referrals, enabling targeted **marketing campaigns**.  

---

## 📂 Dataset
- Airline review data from **2016–2019** (scraped in Spring 2019).  
- Contains both **multiple choice questions** (ratings for seat comfort, cabin service, food & beverages, entertainment, etc.) and **free-text responses**.  
- Objective: Predict whether a passenger would **recommend/refer** the airline to others.  

---

## ⚙️ Implementation Details
### 🔑 Methods Used
- Data Cleaning & Preprocessing  
- Feature Engineering (handling categorical & text data)  
- Classification Algorithms  
- Model Evaluation  

### 🛠️ Technologies
- Python  
- Jupyter Notebook  

### 📦 Python Packages
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- XGBoost  

---

## 🚀 Steps Followed
1. **Data Preprocessing** – Cleaned dataset, handled missing values, and encoded categorical features.  
2. **Feature Engineering** – Processed survey ratings and text responses to extract meaningful features.  
3. **Model Development** – Implemented multiple classification algorithms: Logistic Regression, Decision Tree, Random Forest, XGBoost.  
4. **Model Evaluation** – Compared accuracy, precision, recall, and F1-score across models.  

---

## 📊 Results
- The classification models provided useful insights for predicting **passenger referral behavior**.  
- Best performance achieved with **XGBoost classifier**.  

---

## 🔮 Future Improvements
- Incorporate **NLP techniques** for analyzing free-text reviews.  
- Apply **hyperparameter tuning** for better accuracy.  
- Expand dataset to include more airlines and years.  

---

## 💻 How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/airline-referral-prediction.git


2.Navigate into the folder:

cd airline-referral-prediction


3.Install dependencies:

pip install -r requirements.txt


4.Open the notebook:

jupyter notebook Airline_Passenger_Referral_Prediction_.ipynb


