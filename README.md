# Iris Flower Classification — Random Forest

**A complete supervised-learning walkthrough on the Iris dataset with scikit-learn — and an in-browser demo powered by the exported model.**

[Live demo](https://meligy45002.github.io/CodeAlpha_Iris-Flower-Classification-RandomForest/) · [Notebook](Iris_flower_classification.ipynb)

## Overview

Classifies iris flowers into **Setosa**, **Versicolor** or **Virginica** from four measurements (sepal length/width, petal length/width) using a 100-tree `RandomForestClassifier(random_state=1)`.

| Metric | Value |
| --- | --- |
| Test accuracy | **0.9556** (43 / 45 held-out flowers) |
| Split | 70 / 30 (`random_state=1`) |
| Per-class F1 | Setosa 1.00 · Versicolor 0.94 · Virginica 0.92 |
| Top features | Petal width (0.435) and petal length (0.413) |

## What the notebook does

1. Loads `sklearn.datasets.load_iris()` into a pandas DataFrame (150 samples, 4 numeric features, 3 classes).
2. Visualises feature relationships with a Seaborn pairplot coloured by species.
3. Splits 70/30 with a fixed random seed for reproducibility.
4. Trains a Random Forest (100 trees) and reports accuracy plus a per-class classification report.
5. Plots feature importances — petal dimensions carry nearly all the signal.

## Live demo

The [project page](https://meligy45002.github.io/CodeAlpha_Iris-Flower-Classification-RandomForest/) embeds the same trained model exported to JSON. Move the sliders (or load a Setosa / Virginica example) and the page walks all 100 decision trees locally in JavaScript to show class vote shares. No server or API key is involved.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Iris_flower_classification.ipynb
```

## Scope & limitations

Iris is a small, clean teaching dataset, so near-ceiling accuracy is expected and should not be compared with results on messy real-world data.

## Tech stack

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `scikit-learn` · Jupyter

## License

[MIT](LICENSE)
