# A Data-Centric Evaluation of Missing-Value Handling Methods

This repository contains the Jupyter Notebook, dataset file, and archived outputs for a bachelor’s thesis experiment evaluating how missing-value handling methods affect supervised classification performance on a Framingham-derived dataset.

The binary target is `TenYearCHD`. The experiment compares five data-handling conditions using Logistic Regression and Random Forest, with a shared five-fold validation design.

## Research question

The experiment examines how classification performance varies across five missing-value handling methods and whether the observed effect differs between two classifiers. The analysis reports multiple complementary performance metrics rather than treating accuracy alone as sufficient.

## Repository contents

```text
.
├── README.md
├── finalone.ipynb
├── framingham_heart_study.csv
└── old_results/
    ├── framingham_fold_metrics.csv
    ├── framingham_results_summary.csv
    └── framingham_predictions.csv
```

`old_results/` contains the CSV outputs from the completed thesis experiment. These are archived results for inspection and comparison; they are not required as input for running the notebook.

## Dataset

The notebook expects the dataset file to be named:

```
**Dataset:** [Framingham Heart Study](https://www.kaggle.com/datasets/noeyislearning/framingham-heart-study), uploaded by `noeyislearning` on Kaggle. The Kaggle page identifies the dataset license as [CC0 1.0 Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/).
```

Place it in the repository’s top-level directory, alongside `finalone.ipynb`. The dataset contains 4,240 records and 16 columns: 15 predictors and the binary outcome `TenYearCHD`.

The target variable is kept separate from the predictors and is not imputed. The analysis uses the dataset as provided; it does not claim that the file represents the complete original Framingham Heart Study cohort.

**Dataset provenance and terms:**  
- Original source: **[Insert the exact dataset source and citation]**
- Source URL: **[Insert the exact URL, if applicable]**
- License or redistribution terms: **[Insert the verified terms]**

Please retain the dataset’s required attribution and comply with its redistribution terms. Do not redistribute the dataset or derived prediction records unless the applicable terms and university requirements permit it.

## Experimental design

The notebook compares these five handling conditions:

1. Complete-case analysis
2. Mean imputation
3. Median imputation
4. K-nearest-neighbours (KNN) imputation
5. MissForest imputation

Each condition is evaluated with:

- Logistic Regression
- Random Forest

The notebook creates stratified five-fold splits from the 3,658 records with complete predictor data. The same held-out participants are used for validation across all handling conditions, allowing the conditions to be compared on a shared validation cohort.

The training data differ by condition: complete-case analysis uses only complete training records, while the imputation conditions retain incomplete non-validation records. Imputers and feature transformations are fitted on training data only, then applied to training and validation data. The target is not used as an imputation input.

The experiment therefore compares the specified procedures under a common validation cohort; it does not make the training datasets identical across conditions.

## Models and evaluation

The notebook uses fixed model configurations rather than tuning each handling condition separately:

- **Logistic Regression:** `max_iter = 2000`, `class_weight = "balanced"`
- **Random Forest:** 300 trees, `class_weight = "balanced"`, `random_state = 42`

The notebook evaluates each model using:

- Accuracy
- Balanced accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average precision

The seven metrics are calculated for each fold and summarized across the five folds using the mean and sample standard deviation. Probability-based metrics use the predicted probability for class 1; the other listed metrics use predicted class labels.

## Archived output files

The `old_results/` folder contains the outputs from the completed experiment:

### `framingham_fold_metrics.csv`

Contains 50 rows of fold-level metrics, excluding the header:

- 5 handling methods
- 5 folds per method
- 2 classifiers

This file provides the fold-level results underlying the summary statistics.

### `framingham_results_summary.csv`

Contains 10 rows of method–classifier summaries, excluding the header:

- 5 handling methods
- 2 classifiers

Each row reports the mean and sample standard deviation of the seven evaluation metrics across folds. This is the compact results table used for interpretation.

### `framingham_predictions.csv`

Contains 36,580 rows of participant-level out-of-fold predictions, excluding the header:

- 3,658 validation participants
- 10 method–classifier combinations

The file includes the handling method, classifier, fold, dataset row position, true class label, predicted class label, and predicted probability for class 1. The row position links each prediction to the corresponding record order in the dataset. These rows are repeated evaluations of participants across experimental conditions; they are not 36,580 unique participants.

## Software requirements

The notebook uses Python and the following main packages:

- NumPy
- pandas
- scikit-learn
- MissForest
- Jupyter Notebook or JupyterLab

MissForest is imported from the `missforest` Python package. The notebook specifies installation of version `4.2.3`. Install the packages in the Python environment used by your Jupyter kernel. For example:

```bash
python -m pip install numpy pandas scikit-learn jupyter
python -m pip install MissForest==4.2.3
```

For the most reproducible setup, use the same Python and package versions as the original experiment. Record the tested environment in a `requirements.txt` file or environment file before archiving the repository; the commands above do not pin every dependency version.

## Running the notebook

1. Clone or download this repository.
2. Confirm that `framingham_heart_study.csv` is in the repository’s top-level directory.
3. Create and activate a Python environment, then install the required packages.
4. Start Jupyter Notebook or JupyterLab from the repository directory.
5. Open `finalone.ipynb`, select the environment’s kernel, and run the notebook cells in order.

The full experiment runs five handling methods across five folds and two classifiers. MissForest may take longer than the simpler imputation methods.

The notebook writes newly generated CSV files to its current working directory using the filenames `framingham_fold_metrics.csv`, `framingham_predictions.csv`, and `framingham_results_summary.csv`. The archived files in `old_results/` are separate and are not overwritten by this default output behavior. If you change the notebook’s output paths, take care not to overwrite the archived results unintentionally.

## Scope and limitations

This experiment evaluates predictive performance for one Framingham-derived dataset, one binary target, five predefined data-handling conditions, two classifiers, and one fixed validation protocol. It does not establish causal relationships, clinical validity, or suitability for clinical decision-making. Its findings should not be assumed to generalize automatically to other datasets, target definitions, missingness patterns, or modelling choices.

## Citation

If you use or refer to this experiment, cite the thesis and dataset source:

- Thesis: **[Insert the final thesis citation once available]**
- Dataset: **[Insert the verified dataset citation]**
