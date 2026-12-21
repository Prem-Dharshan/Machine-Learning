# Lab test 2: classification

KNN, naive Bayes, SVM and decision trees on the Wisconsin breast-cancer data, with SMOTE, grid search and PCA.

## Files

- [`final.py`](final.py): the submitted program: preprocessing, SMOTE, grid-searched classifiers, ROC curves
- [`classification.py`](classification.py): an earlier version of the same pipeline
- [`classification_with_PCA.py`](classification_with_PCA.py): the pipeline with PCA before classification
- [`KNN.py`](KNN.py): KNN from scratch
- [`NBC.py`](NBC.py): Gaussian naive Bayes on Iris
- [`SVC.py`](SVC.py): SVM on Iris

## Data

- [`dataset/breast_cancer.csv`](dataset/breast_cancer.csv): Wisconsin breast-cancer data
- [`dataset/breast_cancer.xlsx`](dataset/breast_cancer.xlsx): the same data as a spreadsheet

## Run

- `python final.py` from this folder (reads `dataset/breast_cancer.csv`). Not run here (no Python ML packages on this machine).
