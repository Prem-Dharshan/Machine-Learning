# Gradient descent

Batch, stochastic and mini-batch gradient descent on f(x) = x² − 4x.

## Index

| # | Task | Answer | Status |
|---|---|---|---|
| 1 | Generate (X, Y) data with seed 3, plot it, implement gradient descent and plot cost over epochs for… | [`WS04_Answers_colab.ipynb`](WS04_Answers_colab.ipynb), [`WS04_Answers.ipynb`](WS04_Answers.ipynb) | Not run (no saved outputs; not run here) |
| 2 | Change the implementation to stochastic gradient descent. | – | not attempted |
| 3 | Change it to mini-batch gradient descent with batch size 5. | – | not attempted |

3 tasks; 1 have an answer in this folder.

## Notes

- Tasks 2 and 3 (stochastic and mini-batch) have no answer here.

## Tasks

### 1

Generate (X, Y) data with seed 3, plot it, implement gradient descent and plot cost over epochs for learning rates 0.1, 0.01 and 0.001.

**Answer:** [`WS04_Answers_colab.ipynb`](WS04_Answers_colab.ipynb), [`WS04_Answers.ipynb`](WS04_Answers.ipynb)

`WS04_Answers.ipynb` only generates and plots the data. In `WS04_Answers_colab.ipynb`, `gradient_descent` updates `W` in place (`W -= ...`), so each learning rate after the first starts from the previous run's weights instead of zeros.

### 2

Change the implementation to stochastic gradient descent.

**Answer:** Not attempted

### 3

Change it to mini-batch gradient descent with batch size 5.

**Answer:** Not attempted

## Files

- [`WS04_Answers.ipynb`](WS04_Answers.ipynb): data generation and plot only
- [`WS04_Answers_colab.ipynb`](WS04_Answers_colab.ipynb): Colab version with batch gradient descent (saved without outputs)
