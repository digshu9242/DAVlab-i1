# DAV Lab Programs

This repository contains all the programs and notebooks I have completed for my Data Analytics and Visualization (DAV) lab. Each notebook records a lab exercise and demonstrates the Python techniques I practiced.

## Notebooks

- `week1_np&pd_ci024.ipynb` — introductory NumPy arrays and Pandas dataframes, including indexing, slicing, and basic calculations.
- `week2_EDAop_ci024.ipynb` — exploratory data analysis with Pandas: inspecting a dataset, calculating summaries, checking missing values and duplicates, filtering, sorting, grouping, combining, and merging data.
- `week3_DAVplots_ci024.ipynb` — data visualizations, including distribution and relationship plots using Iris data.
- `week4_Pdprocessing_ci024.ipynb` — data processing practice: filling missing values and encoding categorical columns.
- `week5_outliers_CI024.ipynb` — detecting and treating outliers with boxplots, the IQR method, and z-scores.
- `feature_engineering.ipynb` — normalizing and standardizing features, applying PCA, and visualizing the transformed data.
- `hirerarchial_xlustering.ipynb` — hierarchical clustering with standardized features, a dendrogram, cluster assignments, and cluster summaries.
- `k_means_clustering.ipynb` — K-means clustering on customer data, using the elbow method to help choose the number of clusters.
- `decision_tree_breast_cancer.ipynb` — training and evaluating a decision-tree classifier with scikit-learn's built-in breast-cancer dataset.
- `logistic_regression_synthetic_health.ipynb` — a logistic-regression classification exercise using simulated data. The data is synthetic and is not for health or clinical use.
- `linear_regression_diabetes.ipynb` — comparing simple and multiple linear regression using scikit-learn's built-in diabetes dataset.

## Supporting files

- `custom_customer_data.csv` — the sample customer dataset used by `k_means_clustering.ipynb`.
- `requirements.txt` — Python packages used by the notebooks.

## Running the notebooks

Install the dependencies and start Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Some notebooks expect additional CSV files that are not included here, or contain file paths from the computer where they were created. Before running those notebooks, check the first data-loading cells and provide the required dataset or update its path.
