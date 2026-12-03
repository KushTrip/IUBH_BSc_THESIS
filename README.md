# B.Sc. Data Science Thesis Experiment

**Thesis:** *A Data-Centric Evaluation of the Impact of Data Quality and Preprocessing on Supervised Machine Learning Performance*  
**University:** IU International University of Applied Sciences (IU)

This repository contains the Jupyter Notebook and supporting files for the experimental part of this bachelor’s thesis. The experiment evaluates how five missing-value handling methods affect binary classification of the `TenYearCHD` outcome in a Framingham-derived dataset.

## Repository contents

```text
.
├── README.md
├── missing-value_handling_methods_evaluation.ipynb
├── framingham_heart_study.csv
└── old_results/
    ├── framingham_fold_metrics.csv
    ├── framingham_results_summary.csv
    └── framingham_predictions.csv
```

The files in `old_results/` are archived outputs from the completed experiment. They are provided for inspection; the notebook does not read them as inputs.

## Dataset and attribution

The dataset was obtained from Kaggle:

[Framingham Heart Study dataset on Kaggle](https://www.kaggle.com/datasets/noeyislearning/framingham-heart-study)

The Kaggle page identifies the dataset license as [CC0 1.0 Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/). The dataset is used here as a Kaggle-hosted, Framingham-derived dataset; this repository does not claim that the file is the complete original Framingham Heart Study cohort.

The notebook expects the downloaded CSV to be named exactly:

```text
framingham_heart_study.csv
```

Place it in the same working folder as the notebook. The dataset contains 4,240 rows and 16 columns: 15 predictors and the binary target `TenYearCHD`. The target is kept separate from the predictors and is not imputed.

The dataset’s CC0 status is separate from the license for the notebook and other code in this repository. Please refer to the repository’s `LICENSE` file, if present, for the code license.

## Experimental design

The notebook compares five missing-value handling conditions:

1. Complete-case analysis
2. Mean imputation
3. Median imputation
4. K-nearest-neighbours (KNN) imputation
5. MissForest imputation

Each condition is evaluated with two classifiers: Logistic Regression and Random Forest.

The notebook creates stratified five-fold validation splits from the 3,658 participants with complete predictor data. The same held-out participants are used across all handling conditions. Complete-case training uses only the remaining complete records; the imputation conditions retain incomplete non-validation records. Imputers and feature transformations are fitted using training data only, then applied to the training and validation data.

The results therefore compare the specified handling procedures on a shared validation cohort. The training sample sizes are not identical between complete-case analysis and the imputation methods.

## Evaluation measures

The notebook calculates these seven metrics for each fold:

- Accuracy
- Balanced accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average precision

The summary file reports the mean and sample standard deviation across the five folds for each method–classifier combination. ROC-AUC and average precision use predicted probabilities for class 1; the other listed measures use predicted class labels.

## Archived output files

### `framingham_fold_metrics.csv`

Contains 50 fold-level records, excluding the header: five methods × five folds × two classifiers. This file contains the individual fold metrics used to calculate the summary statistics.

### `framingham_results_summary.csv`

Contains 10 method–classifier records, excluding the header: five methods × two classifiers. It reports the mean and sample standard deviation of each evaluation metric across folds.

### `framingham_predictions.csv`

Contains 36,580 out-of-fold prediction records, excluding the header: 3,658 validation participants × 10 method–classifier combinations. Columns include the method, classifier, fold, dataset row position, true label, predicted label, and predicted probability for class 1.

These are repeated predictions for the same validation participants across experimental conditions—not 36,580 unique participants. The `row_position` column relates a prediction to the corresponding row order in the dataset.

## Software and installation

The notebook was run in a Python 3.13 environment. For the closest reproduction, use Python 3.13 and install packages into the same environment selected as the notebook’s Jupyter kernel.

The notebook uses Python packages including:

- NumPy
- pandas
- scikit-learn
- MissForest
- LightGBM
- tqdm
- Jupyter and the IPython kernel

The notebook includes a setup cell that installs the MissForest package and its additional dependencies:

```python
%pip install "MissForest==4.2.3" lightgbm tqdm
```

Run that cell in the notebook before the MissForest import cell. `%pip` is intentional: it installs into the Python environment used by the active notebook kernel. After installing or changing packages, restart the kernel and run the notebook cells from the beginning.

### Creating an environment on Windows

From PowerShell in the repository folder:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install numpy pandas scikit-learn jupyter ipykernel "MissForest==4.2.3" lightgbm tqdm
.\.venv\Scripts\python.exe -m ipykernel install --user --name framingham-thesis --display-name "Python (Framingham thesis)"
```

In VS Code, install the **Python** and **Jupyter** extensions if they are not already installed. Open the notebook, select the kernel named **Python (Framingham thesis)**, and run the cells in order. The selected kernel must be the same environment where the packages were installed.

The notebook’s saved installation output records Python 3.13, MissForest 4.2.3, LightGBM 4.7.0, tqdm 4.70.1, NumPy 2.3.3, and SciPy 1.16.2. Exact versions for every dependency, including pandas and scikit-learn, were not recorded; therefore, this repository does not claim a fully version-locked software environment.

## Troubleshooting

### `FileNotFoundError` for the dataset

Check that the CSV is named exactly `framingham_heart_study.csv` and is in the notebook’s working folder. The notebook prints the resolved dataset path; use that output to check which folder it is searching.

### `ModuleNotFoundError` for `missforest`, LightGBM, or `tqdm`

Run the notebook’s installation cell:

```python
%pip install "MissForest==4.2.3" lightgbm tqdm
```

Then restart the notebook kernel and run the cells again. In VS Code, confirm that the selected notebook kernel is the same environment into which the packages were installed. Installing packages into one Python interpreter and running the notebook with another is a common cause of this error.

### The experiment takes time to run

The notebook evaluates five handling methods across five folds and two classifiers. MissForest is more computationally intensive than the simple statistical imputers, so a longer runtime is expected.

## Running the experiment

1. Download or clone this repository.
2. Put `framingham_heart_study.csv` beside `missing-value_handling_methods_evaluation.ipynb`.
3. Install the software dependencies and select the matching Python kernel.
4. Run the notebook cells in order.

The notebook writes the three generated CSV files to its current working directory. The archived copies in `old_results/` are separate; rerunning the notebook does not target that subfolder.

## Scope and limitations

This experiment evaluates one Kaggle-hosted Framingham-derived dataset, one binary target, five predefined missing-value handling conditions, two classifiers, and one five-fold validation protocol. It does not establish causal effects, clinical validity, or suitability for clinical decision-making. Results should not be assumed to generalize automatically to other datasets, target definitions, missingness patterns, or modelling choices.
