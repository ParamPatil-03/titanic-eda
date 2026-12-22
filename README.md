# Titanic Survival Prediction

An introductory machine learning project in three stages.

## Notebooks
| Notebook | What it does |
|---|---|
| `titanic_eda.ipynb` | Explores the data with statistics and charts |
| `titanic_preprocessing.ipynb` | Handles missing values, encodes, scales and splits |
| `titanic_models.ipynb` | Trains and compares two models |

## Results (test set)
| Metric | Logistic Regression | Random Forest |
|---|---|---|
| Accuracy | 0.799 | 0.799 |
| Precision | 0.780 | 0.851 |
| Recall | 0.667 | 0.580 |
| F1 score | 0.719 | 0.690 |
| ROC-AUC | 0.839 | 0.830 |

Logistic Regression was chosen for its better recall and simplicity. The difference is small.

## Model tuning
Notebook: `titanic_tuning.ipynb`

| Version | Test accuracy | F1 score |
|---|---|---|
| Baseline | 0.799 | 0.719 |
| GridSearchCV only | 0.788 | 0.698 |
| Title feature only | 0.832 | 0.776 |
| Both (final) | 0.838 | 0.782 |

## How to run
Open a notebook in Google Colab and select **Runtime → Run all**.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn

## Author
[Param Patil](https://github.com/ParamPatil-03)
