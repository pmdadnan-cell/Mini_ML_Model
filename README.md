# Mini ML Model: Iris Flower Classification

A small machine learning project that predicts the species of an Iris flower from its measurements, using a **Random Forest Classifier**.

## Type of learning

This is **supervised learning** (multi-class classification). The model learns from examples that already carry the correct species label, then predicts labels for new flowers.

## Dataset

The Iris dataset has 150 samples, 50 from each of three species.

| Column | Role |
|---|---|
| `sepallength` | Feature |
| `sepalwidth` | Feature |
| `petallength` | Feature |
| `petalwidth` | Feature |
| `class` | Target: `Iris-setosa`, `Iris-versicolor`, `Iris-virginica` |

## Train/test split

| Set | Samples | Share | Setosa | Versicolor | Virginica |
|---|---|---|---|---|---|
| Training | 129 | 86% | 49 | 34 | 46 |
| Testing | 21 | 14% | 1 | 16 | 4 |

The split is stored as two Excel files, `irisdata-train.xlsx` and `irisdata-test.xlsx`.

## Project structure

```
Mini_ML_Model/
├── Raw data/                        # Full dataset (irisdata.xlsx)
├── Splitting Train and Test data/   # Train and test files
├── Train a model/                   # Quick-Train-On_Iris.ipynb
└── Accuracy of model/               # Accuracy on Iris.ipynb
```

## Workflow

1. Start with the raw dataset.
2. Separate it into training and testing files.
3. Split each into features (`x`, first four columns) and target (`y`, last column).
4. Train `RandomForestClassifier()` with default settings on the training data.
5. Predict the species of the test samples.
6. Compare predictions with the actual labels to get the accuracy.

## Why Random Forest?

A Random Forest combines many decision trees and takes their combined decision. It suits this problem because:

- It handles multi-class classification directly.
- It is less prone to overfitting than a single decision tree.
- It needs no feature scaling.
- It can capture non-linear boundaries, such as those between versicolor and virginica.
- It works well with default settings and can report feature importance.

It is a strong choice here, though not proven to be the best: this project does not compare it with other classifiers such as Logistic Regression, KNN or SVM.

## Result

**Test accuracy: 95.24%** (20 of 21 samples correct)

The one error was an *Iris-virginica* sample predicted as *Iris-versicolor*.

The test set is small and mostly versicolor, so read this score with care. No `random_state` is set, so the result can change slightly between runs.

## How to run

```bash
git clone https://github.com/pmdadnan-cell/Mini_ML_Model.git
cd Mini_ML_Model
pip install pandas scikit-learn openpyxl notebook
jupyter notebook
```

Open `Accuracy of model/Accuracy on Iris.ipynb` and run all cells.

## Example prediction

```python
model.predict([[7.2, 3.0, 5.8, 1.6]])
# ['Iris-virginica']
```

## Possible improvements

- Use a stratified 80:20 split (120 train, 30 test) with `train_test_split`.
- Set `random_state` for repeatable results.
- Use cross-validation and compare other classifiers.
- Add a confusion matrix.
