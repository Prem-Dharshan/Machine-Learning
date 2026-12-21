# Logistic regression

Logistic regression from scratch with gradient descent, and data preprocessing, on the Pima diabetes dataset.

## Notes

- `dummy.ipynb`: `logLoss` adds the `(1 - y) * log(1 - ŷ)` term instead of subtracting it, so the reported cost is not the log loss.
- Notebooks were run with outputs saved; not re-run here.

## Files

- [`logisitc_regression.ipynb`](logisitc_regression.ipynb): logistic regression class written from scratch, trained on the diabetes data
- [`data_preprocessing_methods.ipynb`](data_preprocessing_methods.ipynb): preprocessing and scikit-learn logistic regression with grid search
- [`dummy.ipynb`](dummy.ipynb): a second from-scratch version with ROC/AUC

## Data

- [`diabetes2.csv`](diabetes2.csv): Pima Indians diabetes data
