<div align="center">
  <img src="docs/project-cover.svg" alt="Supervised Classification project cover" width="100%">
</div>

# Supervised Classification

**Data science coursework | Model comparison with Python and scikit-learn**

An educational experiment comparing five supervised classifiers on a loan-default dataset. The notebook walks through data preparation, training, holdout evaluation and a visual comparison of model performance.

## What the notebook implements

| Stage | Implementation |
| --- | --- |
| Exploratory analysis | Dataset overview, class distribution and numeric correlation heatmap |
| Preparation | Missing-value handling, categorical encoding, stratified 80/20 train/test split |
| Training | Standard scaling fitted on the training features, then five classifiers |
| Evaluation | Accuracy, precision, recall, F1-score, classification reports and confusion matrices |
| Comparison | Ranked performance table and grouped bar chart |

**Models:** K-Nearest Neighbors, Logistic Regression, Decision Tree, Support Vector Machine and Random Forest.

## Experiment workflow

```mermaid
flowchart TD
    A[Loan-default workbook] --> B[Exploration and preprocessing]
    B --> C[Stratified train/test split]
    C --> D[Scale train and test features]
    D --> E[Train five classifiers]
    E --> F[Holdout predictions]
    F --> G[Metrics, confusion matrices and comparison]
```

## Repository contents

| File | Role |
| --- | --- |
| [Assignment_09.ipynb](Assignment_09.ipynb) | Full experiment, including saved notebook outputs |
| `5_Loan_Default.xlsx` | Workbook read by the notebook (sheet: Loan Default) |

## Run locally

Use a Python 3 environment and open a terminal in the repository directory.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
jupyter notebook Assignment_09.ipynb
```

Select a Python kernel with these dependencies and run cells in order. Keep the workbook beside the notebook. The split uses `random_state=42`.

## Scope and validation

The notebook is an educational holdout experiment, not a production credit decision system. Imputation and encoding are performed before the split; a stricter evaluation would fit all preprocessing within training folds and use cross-validation. Saved outputs are retained as historical coursework evidence. The notebook was reviewed, not re-executed for this documentation update; no new benchmark or test result is claimed.

## Author

[Ayaz Ahmad](https://github.com/Ayazahmad01)
