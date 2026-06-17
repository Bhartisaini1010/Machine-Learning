# Unsupervised Learning & Instance-Based Learning

This directory focuses on extracting patterns, grouping hidden structures from unlabeled data distributions, and finding point proximities.

## 📂 Included Notebooks

* **`K_Means.ipynb`**: Partitioning data into $K$ distinct, non-overlapping clusters based on centroid proximity.
* **`Anomaly_detection (1).ipynb`**: Identifying novelties, outliers, or unusual data points within a dataset distribution.
* **`KNN.ipynb`**: Supervised classification/querying using local neighborhood votes.
* **`KNN_REGRESSION.ipynb`**: Predicting values based on the localized average of the nearest $K$ data points.

> 💡 **Note:** While *K-Nearest Neighbors (KNN)* is technically a supervised learning algorithm because it requires labeled training data to make predictions, it relies heavily on distance metrics (like Euclidean distance) closely associated with clustering fields.

## 🔍 Core Concepts Covered
* Distance Metrics (Euclidean, Manhattan, Minkowski)
* Elbow Method and Silhouette Analysis for finding optimal $K$
* Density and distribution estimation for anomaly thresholds