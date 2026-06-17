# Support Vector Machines (SVM) & Support Vector Regression (SVR)

This folder contains notebooks dedicated to high-dimensional optimization models that use maximum-margin boundaries for both classification and regression tasks.

## 📂 Included Notebooks

* **`svm_hinge_loss.ipynb`**: Implementation of Support Vector Classifiers focusing on structural risk minimization via Hinge Loss maximization.
* **`svm_lagrange_based.ipynb`**: Solving the fundamental dual optimization problem of SVMs using Lagrange multipliers.
* **`svr_hinge_loss.ipynb`**: Adapting maximum-margin boundaries to continuous targets utilizing an $\epsilon$-insensitive tube.
* **`svr_lagrange_based.ipynb`**: Dual formulation and mathematical optimization of Support Vector Regression.

## 📐 Core Concepts Covered
* Hard vs. Soft Margins (handling slack variables with parameter $C$)
* The Kernel Trick (Linear, Polynomial, RBF kernels)
* Lagrangian Duality and Support Vector identification