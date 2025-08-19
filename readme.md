# 🩺 Maternal Health Risk Prediction

This is my solution to the **Maternal Health Risk Prediction** problem.  
The goal is to predict whether a mother is at **Low Risk, Medium Risk, or High Risk** during pregnancy based on clinical features like blood pressure, sugar level, body temperature, and heart rate.

---

## 📂 Project Overview

✅ **Features Used**
- Age  
- SystolicBP  
- DiastolicBP  
- BloodSugar  
- BodyTemp  
- HeartRate  
- Additional engineered features for better separation  

---

## 🧠 Machine Learning Models Tested

| Model                | Accuracy   |
|-----------------------|------------|
| Logistic Regression   | ~88%       |
| Random Forest         | ~86%       |
| Naive Bayes           | ~82%       |
| K-Nearest Neighbors   | ~85%       |
| Decision Tree         | ~80%       |
| **XGBoost**           | **90%+**   |

✅ **Best Model Selected**: **XGBoost** (final)  
(Logistic Regression was used as a strong baseline.)

---

## ⚙️ Preprocessing Steps

- Handled missing values (median/mode imputation where needed)  
- Encoded categorical features (if any)  
- Scaled numerical features for Logistic Regression (`StandardScaler`)  
- Engineered features for better performance and class separation  
- Applied stratified split to preserve class distribution  

---

## 🧪 Evaluation

- **Train Accuracy**: ~92%  
- **Test Accuracy**: **90%+** (with XGBoost)  
- Balanced performance across `Low`, `Medium`, and `High` risk classes  
- Confusion matrix shows minimal misclassification between adjacent risk levels  

---

## 📦 Dependencies

- scikit-learn  
- xgboost  
- pandas  
- numpy  
- matplotlib  
- seaborn  

---

## 🙋‍♂️ Author

**Abid Ali Atif**  
Aspiring Data Scientist | 4th Semester CS Student
