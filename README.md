# 🩺 Diabetes Prediction Project

**Author:** Maximus | Diploma in CSE 2026

## Project Structure
```
Diabetes_Prediction_Project/
├── Diabetes_Prediction_Project.ipynb   ← Main ML notebook (run this)
├── diabetes_new_dataset.csv            ← Dataset (6,000 records)
├── diabetes_best_model.pkl             ← Saved best model + preprocessors
└── README.md                           ← This file
```

## Features
- **6 ML Algorithms**: Logistic Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVM
- **Full Preprocessing**: Median imputation for missing values, Label Encoding, Standard Scaling
- **Feature Engineering**: 3 new interaction features
- **Evaluation**: Accuracy, Precision, Recall, F1, ROC-AUC, 5-fold Cross-Validation
- **Visuals**: Confusion matrices, ROC curves, Feature importance heatmap
- **Hyperparameter Tuning**: GridSearchCV on best model
- **Model Persistence**: Saved with joblib (includes scaler + imputer)

## How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib notebook
jupyter notebook Diabetes_Prediction_Project.ipynb
```
