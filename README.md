# 📊 Machine Learning Mini-Projects

A small collection of supervised machine-learning projects built with Python and
scikit-learn. Each notebook walks through a complete workflow — loading data,
exploration, preprocessing, model training, evaluation, and visualization.

---

## 📓 Projects

### 1. Random Forest — Breast Cancer Classification
**File:** [`random_forest_project.ipynb`](random_forest_project.ipynb)

Builds a Random Forest classifier on the scikit-learn breast-cancer dataset to predict
whether a tumor is malignant or benign.

- Exploratory data analysis (class balance, correlation heatmap)
- Train/test split and model training
- Evaluation: accuracy, precision, recall, F1, confusion matrix, ROC/AUC curve
- Hyperparameter tuning with `GridSearchCV`
- Feature-importance ranking

> 🔹 Uses the built-in `load_breast_cancer` dataset — **no data download needed**.

### 2. Linear & Logistic Regression
**File:** [`logistic_and_linear_regression_project.ipynb`](logistic_and_linear_regression_project.ipynb)

Two classic regression tasks in one notebook:
- **Linear Regression** — predicts students' math scores (Students Performance dataset).
  Evaluated with MSE, RMSE, and R².
- **Logistic Regression** — predicts passenger survival (Titanic dataset).
  Evaluated with accuracy, precision, recall, F1, and a confusion matrix.

> 🔹 This notebook reads two CSV files. Download them from Kaggle and place them
> in this folder before running:
> - `StudentsPerformance.csv` — [Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
> - `Titanic-Dataset.csv` — [Titanic](https://www.kaggle.com/datasets/yasserh/titanic-dataset)

---

## 🛠️ Tech Stack
Python · scikit-learn · pandas · NumPy · Matplotlib · seaborn · Jupyter

---

## 🚀 How to Run
```bash
# (Recommended) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

pip install -r requirements.txt
jupyter notebook
```
Then open either `.ipynb` file and run the cells top to bottom.
