# Classification Workbench

**A Colab notebook that takes a CSV file, prepares the data, and compares six classification models, including logistic regression.** Made as a task for the Codeveda internship.

`Python` `scikit-learn` `pandas` `Matplotlib` `Google Colab`

## What it does

1. Reads an uploaded CSV file and reports column types and missing values.
2. Fills missing values, encodes text columns and finds the target column.
3. Trains the models and compares them with cross-validation.
4. Plots the results and names the best model.

It also has helpers for feature importance, correlations and data-quality reports, and can handle regression targets.

## Result on the Iris dataset

150 flowers, 3 species. These are the scores saved in the notebook.

| Model | Test accuracy | F1 | Cross-validation accuracy |
|---|:-:|:-:|:-:|
| **SVM** | **0.967** | **0.967** | 0.967 ± 0.031 |
| Logistic regression | 0.933 | 0.933 | 0.958 ± 0.026 |
| K-nearest neighbours | 0.933 | 0.933 | 0.967 ± 0.031 |
| Gradient boosting | 0.900 | 0.900 | 0.967 ± 0.017 |
| Random forest | 0.900 | 0.900 | 0.950 ± 0.017 |

![Bar chart of test accuracy for the six models](images/model-accuracy.png)

Iris is small and easy, and the test set is only a fraction of it, so the differences between the models are within noise.

## Run it

Open [`finalregressionmodelcodeveda3.ipynb`](finalregressionmodelcodeveda3.ipynb) in Google Colab, run the cell, answer `y`, and upload a CSV file. The upload step uses Colab, so it does not work in plain Jupyter.
