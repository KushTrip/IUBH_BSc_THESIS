# A Data-Centric Evaluation of Missing-Value Handling Methods for Heart Disease Classification

**Degree:** B.Sc. Data Science  
**University:** IU International University of Applied Sciences (IU)  
**Author:** Kush Tripathi  
**Supervisor:** Dr Dina Deifallah  
**Thesis PDF:** To be added when the final version is ready.

This repository contains the experiment notebook and files for the bachelor’s thesis. The notebook’s experiment title is **“A Data-Centric Evaluation of Missing-Value Handling Methods for Heart Disease Classification.”**

## 1. Project overview

This experiment evaluates how five missing-value handling methods affect binary classification of the `TenYearCHD` outcome in a Kaggle-hosted, Framingham-derived dataset. It compares complete-case analysis, mean imputation, median imputation, K-nearest-neighbours (KNN) imputation, and MissForest using Logistic Regression and Random Forest.

The notebook uses stratified five-fold validation, with the same 3,658 complete-case participants held out across all conditions. Imputers and feature transformations are fitted on training data only. Results include seven performance measures, fold-level metrics, an aggregated summary, and participant-level out-of-fold predictions.

In the saved results, the missing-value handling methods produce relatively small differences within each classifier family; KNN and MissForest do not consistently outperform simpler methods. Logistic Regression has balanced accuracy between 0.671 and 0.672 and recall between 0.668 and 0.671. Random Forest has higher accuracy, between 0.847 and 0.849, but balanced accuracy between 0.511 and 0.514 and recall between 0.027 and 0.032. This illustrates why accuracy alone is not sufficient to describe performance on this imbalanced outcome.

## 2. Repository contents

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

The three files in `old_results/` are archived outputs from the author's completed experiment. When the the code is run new, it writes new output CSVs to this current working directory.

## 3. Dataset and source

The dataset was obtained from Kaggle:

[Framingham Heart Study dataset](https://www.kaggle.com/datasets/noeyislearning/framingham-heart-study)

The Kaggle page identifies its license as [CC0 1.0 Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/).

The dataset is already included in this repository and is also available from the Kaggle source above. The notebook expects the file to be named exactly:

```text
framingham_heart_study.csv
```

The notebook checks for this filename and reports the resolved path when it loads the file.

The dataset contains 4,240 rows and 16 columns: 15 predictors and the binary target `TenYearCHD`. The target is kept separate from the predictors and is not imputed. This project uses the Kaggle-hosted dataset; it does not claim that this file is the complete original Framingham Heart Study cohort.

## 4. Experimental design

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

## 5. Evaluation measures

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

## 6. Archived output files

### `framingham_fold_metrics.csv`

Contains 50 fold-level records, excluding the header: five handling methods × five folds × two classifiers. It contains the fold-level metric values used to calculate the summary statistics.

### `framingham_results_summary.csv`

Contains 10 method–classifier records, excluding the header: five handling methods × two classifiers. It reports the mean and sample standard deviation of each metric across folds.

### `framingham_predictions.csv`

Contains 36,580 out-of-fold prediction records, excluding the header: 3,658 held-out participants × 10 method–classifier combinations. Columns include the method, classifier, fold, dataset row position, true label, predicted label, and predicted probability for class 1.

These are repeated predictions for the same held-out participants across the experiment’s conditions, not 36,580 unique participants. `row_position` refers to the participant’s row position in the dataset.

## 7. Software and setup

The notebook was developed in **Visual Studio Code** using a **Python 3.13** environment.If not already installed, download and install Python 3.13. If you don't already have a preferred IDE or code editor, downloading and installing Visual Studio Code is highly recommended.

The notebook uses pandas and scikit-learn in earlier cells, before its package-installation cell. Therefore, these two packages must already be installed in your computer before running the notebook from the beginning.

If pandas or scikit-learn is not already installed, open Command Prompt and install the packages used in the earlier notebook cells:

```bash
pip install pandas scikit-learn
```

## 8. Running the notebook

1. Download the GitHub repository to your computer.
2. Open the downloaded project folder in Visual Studio Code or an IDE of your preference.
3. Open `missing-value_handling_methods_evaluation.ipynb`.
4. Select the **Python 3.13** kernel.
5. Run the notebook cells in order, from the beginning to the end. When you reach **Layer 4, Step 20**, the notebook installs MissForest 4.2.3, LightGBM, and tqdm. Allow that cell to finish, then continue running the remaining cells in order.

**Notice:** Executing the cell number ""25.Run the 10 condition experiment"" may take around 5-10 minutes given your computer's processsing speed.
The experiment evaluates five handling methods × five folds × two classifiers. The saved completion output reports 50 fold-metric rows, 10 method–classifier summaries, and 36,580 prediction rows. It also confirms that the three CSV files were saved.

The notebook saves new output files to its current working directory using these names:

```text
framingham_fold_metrics.csv
framingham_predictions.csv
framingham_results_summary.csv
```

The existing archived copies of the author of this experiment are in `old_results/`; the notebook’s save commands do not specify that subfolder.

## 9. Scope and limitations

The experiment is limited to one Kaggle-hosted Framingham-derived dataset, one binary target, five predefined missing-value handling conditions, two classifiers, and one five-fold validation protocol. It does not establish causal effects, clinical validity, or suitability for clinical decision-making. The results should not be assumed to generalize automatically to other datasets, outcomes, missingness patterns, or modelling choices.

## 10. Acknowledgments

This experiment uses the Kaggle-hosted dataset linked above and open-source Python packages, including pandas, scikit-learn, and MissForest. The thesis provides the academic discussion and citations for the methods and software used.

## 11. License

The Kaggle dataset page identifies the dataset as CC0 1.0. That dataset license is separate from the license for this repository’s notebook and code.

**Repository code license:** MIT
