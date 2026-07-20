# Medical Insurance Cost Prediction using Multiple Linear Regression

## 📌 Objective

The objective of this project is to develop a **Multiple Linear Regression** model to predict medical insurance charges based on customer demographic and health-related information. The model analyzes various factors affecting insurance costs and estimates the medical charges for new customers.

---

## 📂 Dataset

**Dataset:** Medical Cost Personal Insurance Dataset

**Kaggle Link:**
https://www.kaggle.com/datasets/mirichoi0218/insurance

> Note: The dataset is not included in this repository. Please download it from the Kaggle link above.

---

## 🛠 Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 📊 Features Used

The following features were used to train the Multiple Linear Regression model:

- Age
- Sex
- BMI
- Children
- Smoker
- Region

### Target Variable

- Charges

---

## 🔄 Methodology

1. Loaded the dataset using Pandas.
2. Explored and understood the dataset.
3. Checked for missing values.
4. Encoded categorical variables using Label Encoding.
5. Selected independent and dependent variables.
6. Split the dataset into 80% training and 20% testing.
7. Trained a Multiple Linear Regression model.
8. Predicted insurance charges for the test dataset.
9. Evaluated the model using regression metrics.
10. Visualized Actual vs Predicted insurance charges.

---

## 📈 Model Evaluation

| Metric | Value |
|---------|-------|
| Mean Absolute Error (MAE) | **4186.51** |
| Mean Squared Error (MSE) | **33,635,210.43** |
| R² Score | **0.7833** |
| Model Accuracy (R² × 100) | **78.33%** |

---

## 📉 Visualization

The project includes an **Actual vs Predicted Charges** scatter plot to compare the model predictions with the actual insurance charges.

---

## 🔍 Observations

- The Multiple Linear Regression model achieved an **R² score of 0.7833**, indicating that approximately **78.33%** of the variation in insurance charges is explained by the selected features.
- The Mean Absolute Error (MAE) of **4186.51** shows that the model's predictions differ from the actual insurance charges by about **4187 units** on average.
- Smoking status, BMI, and age have a significant impact on predicting insurance charges.

---

## ✅ Conclusion

This project successfully developed a Multiple Linear Regression model for predicting medical insurance charges using customer demographic and health-related features. After preprocessing the data and encoding categorical variables, the model achieved an R² score of **0.7833**, indicating good predictive performance. The evaluation metrics demonstrate that the model can reasonably estimate insurance charges, with smoking status, BMI, and age being among the most influential factors. However, Linear Regression assumes a linear relationship between variables and may not accurately capture complex nonlinear interactions. More advanced machine learning models such as Random Forest or XGBoost could further improve prediction accuracy.

---
