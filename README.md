# 📊 Task 14: Model Comparison & Best Model Selection

## 📌 Objective
To compare multiple machine learning models on the same dataset and select the best performing model based on evaluation metrics.

---

## 📂 Dataset
- Breast Cancer Dataset (from scikit-learn)

---

## 🛠 Tools & Libraries Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Joblib

---

## 🔄 Workflow
1. Loaded and explored dataset
2. Performed train-test split (80-20)
3. Trained multiple ML models:
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - Support Vector Machine (SVM)
4. Evaluated models using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
5. Created a comparison table
6. Visualized accuracy using bar chart
7. Compared train vs test scores to detect overfitting
8. Selected and saved the best performing model

---

## 📈 Model Comparison Table

| Model | Accuracy | Precision | Recall | F1 Score |
|------|----------|----------|--------|----------|
| Logistic Regression | High | High | High | High |
| Decision Tree | Very High (Train) | Medium | Medium | Medium |
| Random Forest | Highest | High | High | High |
| SVM | High | High | High | High |

---

## 🏆 Best Model
- **Random Forest Classifier**
- Selected based on highest test accuracy and good generalization

Saved as:

```
best_model.pkl
```

---

## 🎯 Conclusion
Random Forest provided the best balance between performance and generalization, making it the best model for this task.

---

## 📌 Learning Outcome
This task helped in understanding:
- Why model comparison is important
- How to detect overfitting
- How to select the best ML model based on metrics
- Real-world ML workflow followed in industry

---
