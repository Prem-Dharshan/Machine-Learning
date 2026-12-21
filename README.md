# Machine Learning

Machine-learning exercises in Python: exploring data with pandas and Matplotlib, correlation and linear regression, probability distributions, gradient descent, logistic regression and KNN written from scratch, a classification pipeline (KNN, naive Bayes, SVM, decision trees with SMOTE, grid search and PCA) a clustering pipeline (k-means, agglomerative, DBSCAN, spectral, Gaussian mixtures), a warehouse robot-scheduling study with ant colony optimisation and reinforcement learning, and notebooks written while following published tutorials. Each folder holds one topic: the exercise sheet where there was one, the tasks typed out, my notebooks or scripts, the data, and notes.

## Index

| # | Topic | Tasks | Answered here | Folder |
|---|---|---|---|---|
| 1 | [Exploring data with pandas and Matplotlib](01_pandas_and_plots/) | 12 | 12 | [`01_pandas_and_plots/`](01_pandas_and_plots/) |
| 2 | [Correlation and linear regression](02_correlation_and_linear_regression/) | 3 | 3 | [`02_correlation_and_linear_regression/`](02_correlation_and_linear_regression/) |
| 3 | [Probability distributions](03_probability_distributions/) | 8 | 8 | [`03_probability_distributions/`](03_probability_distributions/) |
| 4 | [Gradient descent](04_gradient_descent/) | 3 | 1 | [`04_gradient_descent/`](04_gradient_descent/) |
| 5 | [Logistic regression](05_logistic_regression/) | – | – | [`05_logistic_regression/`](05_logistic_regression/) |
| 6 | [k-nearest neighbours](06_knn/) | – | – | [`06_knn/`](06_knn/) |
| 7 | [Lab test 1: gradient descent and logistic regression](07_lab_test_1/) | – | – | [`07_lab_test_1/`](07_lab_test_1/) |
| 8 | [Lab test 2: classification](08_lab_test_2_classification/) | – | – | [`08_lab_test_2_classification/`](08_lab_test_2_classification/) |
| 9 | [Lab exam: clustering](09_lab_exam_clustering/) | – | – | [`09_lab_exam_clustering/`](09_lab_exam_clustering/) |
| 10 | [Warehouse robot scheduling (RMFS)](10_warehouse_robot_scheduling/) | – | – | [`10_warehouse_robot_scheduling/`](10_warehouse_robot_scheduling/) |
| 11 | [Tutorial follow-along notebooks](11_tutorial_notebooks/) | – | – | [`11_tutorial_notebooks/`](11_tutorial_notebooks/) |

26 worksheet tasks in 4 topics; 24 have an answer in this repository. Folders without tasks hold lab-test and practice work.

## How to run

Python 3 with the packages in [`requirements.txt`](requirements.txt) (`pip install -r requirements.txt`), then open the notebooks in Jupyter, or run the scripts from their own folder (`python final.py`). Most notebooks were saved with their outputs, so they can be read without running them. Some Colab notebooks read data from Google Drive paths; point them at the CSV in the same folder.

Status in the folder indexes says whether a notebook was saved with outputs. Nothing was re-run for this repository. Bugs found are noted beside the task; the code is left as written.

## Repository layout

- `NN_topic/`: one folder per topic, each with its own `README.md` (index, tasks, answers, files, notes).
- [`CREDITS.md`](CREDITS.md), [`THIRD_PARTY.md`](THIRD_PARTY.md): who made the material that is not mine.

<!-- licence:start -->
## Licence
- **Authorship:** Written and developed by the author.
- **Licence:** [GPL-3.0-only](LICENSE). Copyright © 2024 Prem Dharshan D. “Prem Dharshan D™”, “DPD™” and “EWhizard™” are unregistered trademarks of Prem Dharshan D.
- Details: [`NOTICE.md`](NOTICE.md)
<!-- licence:end -->
