🌲 Forest Cover Type Classification
📌 Project Overview

This project is a machine learning pipeline for predicting forest cover types from cartographic variables.
The dataset consists of 581,000+ rows and 55 features, including elevation, slope, soil type, wilderness area, and more.

The task is a multi-class classification problem with 7 cover type classes.

📊 Dataset

Source: UCI Machine Learning Repository – Forest CoverType dataset.

Size: 581,012 rows × 55 columns.

Features:

10 continuous variables (e.g., Elevation, Slope, Distances).

44 binary variables (Wilderness Area & Soil Type).

Target: Cover_Type (1–7).

🛠️ Approach

Exploratory Data Analysis (EDA)

Checked class imbalance → Classes 1 & 2 frequent, 4–7 rare.

Examined skewness of continuous variables.

Verified data quality (no missing values, all integers).

Preprocessing

Scaled continuous features for linear models.

Left raw features for tree-based models.

Handled imbalance with class weights.

Modeling

Logistic Regression → baseline, struggled with imbalance.

Random Forest → strong out-of-the-box model, handled imbalance well.

XGBoost → tuned to outperform Random Forest.

📈 Results
Model	Accuracy	Macro F1
Logistic Regression	72%	52%
Random Forest (tuned)	95%	92%
XGBoost (tuned)	96%	94%

✅ Best Model: XGBoost with tuned hyperparameters (learning_rate=0.05, n_estimators=800, max_depth=10, min_child_weight=3).

🔑 Key Learnings

Accuracy alone is misleading on imbalanced datasets → Macro F1 provides a fairer metric.

Tree-based models (Random Forest, XGBoost) significantly outperform linear models in high-dimensional, imbalanced datasets.

Hyperparameter tuning (learning rate, tree depth, child weight) is critical to unlocking XGBoost’s full potential.

📂 Repository Structure
📁 forest-cover-classification
 ┣ 📄 Forest_Cover_Type_Classification.ipynb   # Full notebook
 ┣ 📄 README.md                                # Project documentation

🚀 How to Run

Clone repo:

git clone https://github.com/yourusername/forest-cover-classification.git


Open the notebook in Jupyter/Colab.

Run all cells to reproduce results.

🙌 Acknowledgments

Dataset: UCI Machine Learning Repository

Libraries: scikit-learn, XGBoost, pandas, matplotlib
