# DAV Lab Programs

A collection of Data Analytics and Visualization lab notebooks. The original exercises in this repository already cover NumPy/Pandas, EDA, plotting, data processing, outliers, feature engineering, and clustering. This update adds three algorithm topics that were not represented in those notebooks: decision-tree classification, logistic regression, and linear regression.

## Setup

Use Python 3.10 or newer. Install the packages listed in [`requirements.txt`](requirements.txt), then launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Run a notebook from top to bottom. Some of the existing notebooks read local CSV files that are not included; review each notebook's first data-loading cell and provide the required file or update its path.

## Newly added notebooks

- `decision_tree_breast_cancer.ipynb` uses scikit-learn's built-in Wisconsin breast-cancer dataset to demonstrate a stratified train/test split, a shallow decision tree, classification metrics, a confusion matrix, and feature importance. It is an educational example, not a diagnostic tool.
- `logistic_regression_synthetic_health.ipynb` demonstrates feature scaling, logistic regression, classification metrics, ROC/AUC, and coefficients using explicitly synthetic data. Its labels have no health or clinical meaning.
- `linear_regression_diabetes.ipynb` compares simple and multiple linear regression using scikit-learn's built-in diabetes dataset. Its target is a disease-progression measure, not glucose.

These additions are original implementations. Similar EDA, missing-value, feature-scaling, outlier, Iris-visualization, and clustering examples were not added because those concepts are already represented in the existing notebooks.

## Existing notebooks

The notebooks already in this repository remain unchanged: `week1_np&pd_ci024.ipynb`, `week2_EDAop_ci024.ipynb`, `week3_DAVplots_ci024.ipynb`, `week4_Pdprocessing_ci024.ipynb`, `week5_outliers_CI024.ipynb`, `feature_engineering.ipynb`, `hirerarchial_xlustering.ipynb`, and `k_means_clustering.ipynb`. The included `custom_customer_data.csv` is used by the customer-data K-means notebook.
