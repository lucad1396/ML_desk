# 🧠 ML Desk – Machine Learning Guides

A hands-on, example-driven collection of guides for solving **machine learning problems in Python**.  
This repository serves as both a personal reference and a practical guide for building **well-structured ML projects**, focusing on real-world workflows for **regression**, **classification**, and **model evaluation**.

Each notebook is designed to be **self-contained**, with explanations, visuals, and code that can be adapted to your own datasets.

## 📂 Contents

- `regression_guide.ipynb` – Practical guide to **regression problems**:
  - 🛠️ Feature engineering, preprocessing, and pipelines
  - 📈 Baseline linear models (Linear Regression, Ridge, Lasso) with regularization insights
  - 🌳 Tree-based models (Decision Tree, Random Forest, XGBoost)
  - 🔄 Cross-validation, hyperparameter tuning, and model selection
  - 📉 Model evaluation with residual analysis, confidence intervals, and multiple metrics (RMSE, MAE, R²)
  - 🧠 Model interpretability using feature importances, SHAP, and permutation importance
  - 📦 Saving and loading models for production use

- *(Coming soon)* `classification_guide.ipynb` – Building and evaluating **classification models**:
  - 🎯 Binary & multiclass classification
  - 📊 ROC-AUC, F1, confusion matrix
  - ⚖️ Handling imbalanced data (SMOTE, class weights)
  - 📏 Model calibration and threshold tuning

- *(Planned)* `decision_tree_guide.ipynb` – In-depth guide to **decision trees**
- *(Planned)* `clustering_guide.ipynb` – Introduction to **unsupervised learning**

- `datasets/`  
  Contains small, clean datasets used in the guides.

- `ml_utils.py` *(planned)*  
  Utility functions to be added for reuse across notebooks.

## 🛠️ Tools & Libraries

- scikit-learn
- XGBoost
- pandas, numpy
- matplotlib, seaborn
- SHAP, joblib

## 📌 Purpose

This repository is part of a larger portfolio showcasing applied machine learning skills,  
built during my transition from academic research (**PhD in Astronomy @ LMU**) to industry roles such as **data scientist**, **ML engineer**, and **quantitative researcher**.

It’s designed to:
- Mimic **real project workflows**
- Reinforce **repeatable ML practices**
- Serve as a **base for future case studies**

## 🧩 Related Repos

- [`data_desk`](https://github.com/lucad1396/data_desk) – Guides on data handling and visualization (Pandas, Seaborn, Plotly)
- *(In development)* `projects/` – Real-world case studies using end-to-end ML pipelines

---

💡 **Tip:** All notebooks can be run in **Jupyter Notebook** or **JupyterLab**, and each one uses a real dataset with source links included.

---

Feel free to explore, fork, or suggest improvements.