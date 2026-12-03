# A Data-Centric Evaluation of the Impact of Data Quality and Preprocessing on Supervised Machine Learning Performance

**Degree:** B.Sc. Data Science  
**University:** IU International University of Applied Sciences (IU)  
**Author:** Kush Tripathi  
**Supervisor:** Dr Dina Deifallah  
**Thesis PDF:** To be added when the final version is ready.

This repository contains the experiment notebook and files for the bachelor’s thesis. The notebook’s experiment title is **“A Data-Centric Evaluation of Missing-Value Handling Methods for Heart Disease Classification.”**

## Project overview

This experiment evaluates how five missing-value handling methods affect binary classification of the `TenYearCHD` outcome in a Kaggle-hosted, Framingham-derived dataset. It compares complete-case analysis, mean imputation, median imputation, K-nearest-neighbours (KNN) imputation, and MissForest using Logistic Regression and Random Forest.

The notebook uses stratified five-fold validation, with the same 3,658 complete-case participants held out across all conditions. Imputers and feature transformations are fitted on training data only. Results include seven performance measures, fold-level metrics, an aggregated summary, and participant-level out-of-fold predictions.

In the saved results, the missing-value handling methods produce relatively small differences within each classifier family; KNN and MissForest do not consistently outperform simpler methods. Logistic Regression has balanced accuracy between 0.668 and 0.672 and recall between 0.665 and 0.671. Random Forest has higher accuracy, between 0.847 and 0.850, but balanced accuracy between 0.509 and 0.512 and recall between 0.023 and 0.029. This illustrates why accuracy alone is not sufficient to describe performance on this imbalanced outcome.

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

The three files in `old_results/` are archived outputs from the completed experiment. The notebook does not read them as inputs; a new run writes output CSVs to its current working directory.

## Dataset and source

The dataset was obtained from Kaggle:

[Framingham Heart Study dataset](https://www.kaggle.com/datasets/noeyislearning/framingham-heart-study)

The Kaggle page identifies its license as [CC0 1.0 Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/).

The dataset is included in this repository and is also available from the Kaggle source above. The notebook expects the file to be named exactly:

```text
framingham_heart_study.csv
```

Place the dataset in the notebook’s working folder. The notebook checks for this filename and reports the resolved path when it loads the file.

The dataset contains 4,240 rows and 16 columns: 15 predictors and the binary target `TenYearCHD`. The target is kept separate from the predictors and is not imputed. This project uses the Kaggle-hosted dataset; it does not claim that this file is the complete original Framingham Heart Study cohort.

## Experimental design

The five handling conditions are:

1. Complete-case analysis
2. Mean imputation
3. Median imputation
4. K-nearest-neighbours (KNN) imputation
5. MissForest imputation

Each condition is evaluated using two classifiers:

- Logistic Regression
- Random Forest

The notebook first identifies 3,658 records with complete predictor data and creates shared stratified five-fold validation splits from these records. The same held-out participants are used for every handling condition.

For complete-case analysis, incomplete training records are excluded. For the imputation conditions, incomplete non-validation training records are retained. The imputers and the later scaling and encoding steps are fitted using training data only, then applied to training and validation data. The target is not included in the imputation process.

Consequently, the validation cohort is shared, but the training sample sizes differ between complete-case analysis and the imputation methods.

## Evaluation measures

The notebook calculates these seven metrics for every method, fold, and classifier:

- Accuracy
- Balanced accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average precision

Predicted class labels are used for accuracy, balanced accuracy, precision, recall, and F1-score. Predicted probabilities for class 1 are used for ROC-AUC and average precision.

The summary reports the mean and sample standard deviation across the five folds for each method–classifier combination.

## Archived output files

### `framingham_fold_metrics.csv`

Contains 50 fold-level records, excluding the header: five handling methods × five folds × two classifiers. It contains the fold-level metric values used to calculate the summary statistics.

### `framingham_results_summary.csv`

Contains 10 method–classifier records, excluding the header: five handling methods × two classifiers. It reports the mean and sample standard deviation of each metric across folds.

### `framingham_predictions.csv`

Contains 36,580 out-of-fold prediction records, excluding the header: 3,658 held-out participants × 10 method–classifier combinations. Columns include the method, classifier, fold, dataset row position, true label, predicted label, and predicted probability for class 1.

These are repeated predictions for the same held-out participants across the experiment’s conditions, not 36,580 unique participants. `row_position` refers to the participant’s row position in the dataset.

## Software and setup

The notebook metadata specifies a **Python 3** kernel. The saved output from the notebook’s package-installation cell shows it running in a Python 3.13 environment. The notebook does not pin every package to an exact version, so the environment is not fully version-locked.

The notebook imports `pandas` and `scikit-learn` before its MissForest installation cell. These packages must therefore already be available in the Python environment selected for the notebook. The notebook’s own installation cell is in Layer 4, step 20, and runs:

```python
%pip install "MissForest==4.2.3" lightgbm tqdm
```

Run that cell in the notebook. `%pip` installs packages into the environment used by the active Jupyter kernel. The saved output records MissForest 4.2.3, LightGBM 4.7.0, tqdm 4.70.1, NumPy 2.3.3, and SciPy 1.16.2. It reports that those packages were already installed in that environment.

**If `pandas` or `scikit-learn` is missing** from the selected kernel, the notebook’s Layer 4 installation cell will not fix that because it imports those libraries earlier. Install missing packages into the same active notebook kernel before running from the beginning:

```python
%pip install pandas scikit-learn
```

After installing packages, restart the kernel if prompted, then run the notebook cells from the beginning. In VS Code, confirm that the selected notebook kernel is the Python environment where the packages are installed.

No separate virtual environment or GPU setup is specified by the notebook.

## Running the notebook

1. Open `missing-value_handling_methods_evaluation.ipynb` in VS Code or another Jupyter-compatible environment.
2. Select a Python kernel that has the required packages installed.
3. Ensure `framingham_heart_study.csv` is in the notebook’s working folder.
4. Run the cells in order, from the beginning through the final Layer 4 completion checks.

The experiment evaluates five handling methods × five folds × two classifiers. The saved completion output reports 50 fold-metric rows, 10 method–classifier summaries, and 36,580 prediction rows. It also confirms that the three CSV files were saved.

The notebook saves new output files to its current working directory using these names:

```text
framingham_fold_metrics.csv
framingham_predictions.csv
framingham_results_summary.csv
```

The existing archived copies are in `old_results/`; the notebook’s save commands do not specify that subfolder.

## Scope and limitations

The experiment is limited to one Kaggle-hosted Framingham-derived dataset, one binary target, five predefined missing-value handling conditions, two classifiers, and one five-fold validation protocol. It does not establish causal effects, clinical validity, or suitability for clinical decision-making. The results should not be assumed to generalize automatically to other datasets, outcomes, missingness patterns, or modelling choices.

## Acknowledgments

This experiment uses the Kaggle-hosted dataset linked above and open-source Python packages, including pandas, scikit-learn, and MissForest. The thesis provides the academic discussion and citations for the methods and software used.

## License

The Kaggle dataset page identifies the dataset as CC0 1.0. That dataset license is separate from the license for this repository’s notebook and code.

**Repository code license:** No separate license for the notebook or code is specified here. Add a repository `LICENSE` file only after choosing the terms under which you want others to reuse your code.
