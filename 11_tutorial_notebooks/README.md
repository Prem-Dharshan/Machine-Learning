# Tutorial follow-along notebooks

Notebooks written while following published tutorials and demos on logistic regression, k-means, spectral clustering and PCA. The tutorials are credited below and in [`../THIRD_PARTY.md`](../THIRD_PARTY.md); the code was typed and run by me while following them.

## Notes

- The notebooks read data from Google Drive paths. `KMC.ipynb`, `K_Means_Clustering.ipynb` and `SC.ipynb` use the plant data in [`../09_lab_exam_clustering/dataset/plant.csv`](../09_lab_exam_clustering/dataset/plant.csv); `Diabetes.ipynb` uses [`../05_logistic_regression/diabetes2.csv`](../05_logistic_regression/diabetes2.csv); `SC_demo.ipynb` uses [`../08_lab_test_2_classification/dataset/`](../08_lab_test_2_classification/dataset/). Point the paths at those files.
- `Malware.ipynb` needs the Kaggle *Malware Detection* dataset (18 MB, not included): https://www.kaggle.com/datasets/nsaravana/malware-detection

## Files

- [`Diabetes.ipynb`](Diabetes.ipynb): logistic regression on the Pima diabetes data, after Pragya Paudyal's Medium tutorial ([link](https://medium.com/@pragya_paudyal/diabetics-prediction-using-logistic-regression-in-python-e51b90630f2f)); heatmap after Bibor Szabo's Medium post
- [`pumpkins.ipynb`](pumpkins.ipynb): logistic regression on pumpkin colour, after the Microsoft *ML for Beginners* logistic-regression lesson
- [`Malware.ipynb`](Malware.ipynb): unfinished start (three code cells, never run) on the Kaggle malware-detection dataset (not included)
- [`KMC.ipynb`](KMC.ipynb): k-means and cluster evaluation, after Prashant Banerjee's Kaggle notebook *K-Means Clustering with Python* and a Comet *Heartbeat* article
- [`K_Means_Clustering.ipynb`](K_Means_Clustering.ipynb): an earlier, shorter k-means notebook after the same Kaggle notebook
- [`SC.ipynb`](SC.ipynb): spectral clustering, after Vipul Gandhi's Kaggle notebook and Tomer Nahshon's Medium article *Spectral clustering from scratch*
- [`KMC_demo.ipynb`](KMC_demo.ipynb): a three-cell k-means demo on generated blobs
- [`SC_demo.ipynb`](SC_demo.ipynb): spectral clustering demo on the breast-cancer data, worked before the lab exam
- [`clustering_template.ipynb`](clustering_template.ipynb): a clustering template prepared for the lab exam (data path left blank)
- [`Dimension_reduction.ipynb`](Dimension_reduction.ipynb): PCA on the Iris data loaded from the UCI repository

## Data

- [`US-pumpkins.csv`](US-pumpkins.csv): US pumpkin prices (USDA data, as distributed with Microsoft *ML for Beginners*, MIT licence)

## Run

- Open in Jupyter or Colab and fix the data paths. Not run here (no Python ML packages on this machine).
