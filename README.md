# Data-Mining-Final-Project
# Predicting Diabetes from Health Survey Answers

Data Mining Final Project, CDC Diabetes Health Indicators (BRFSS 2015)

## Team

- Khurshitova Nazgul:  Modeling and results
 • The baseline model plus the other 4 models
 • Evaluation: accuracy, recall, ROC-AUC, confusion matrix
 • Comparing the models (Gradient Boosting wins with 79% recall and 0.82 ROC-AUC)
 • Checking the hypotheses and writing the conclusion
- Tanatar Aruzhan: Feature engineering and preparation
 • The 4 new features and why each one helps
 • Encoding, scaling and the train/test split
 • Handling the class imbalance
 • PCA or feature selection, if your notebook has it
- Yessentay Adilet: Data and EDA
 • Introduction, problem and hypotheses
 • Loading the dataset and describing it
 • Cleaning: missing values, duplicates, data types
 • The EDA charts and what they show



  
Course: Data Mining, KBTU, 2026

## Problem

Diabetes affects about 1 in 10 American adults, and many people do not know they have it. This project predicts whether a person has diabetes or prediabetes (`Diabetes_binary`: 0 = no, 1 = yes) using only 21 survey answers (blood pressure, BMI, age, general health, etc.), without a blood test. The goal is a screening tool: flag high-risk people so they can be sent for proper testing earlier.

Task type: binary classification. Because missing a sick person is worse than a false alarm, models are compared mainly by ROC-AUC, PR-AUC and recall, not accuracy.

## Dataset

- Name: CDC Diabetes Health Indicators (cleaned BRFSS 2015 survey, published by Alex Teboul)
- UCI: [https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators](https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators)
- Kaggle: https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset
- File used: `diabetes_binary_health_indicators_BRFSS2015.csv`
- 253,680 records, 21 features + 1 target (229,474 rows after duplicate removal)
- Class balance: about 14% diabetes before and 15.3% after duplicate removal
- No missing values

## Main results

Final model: Histogram Gradient Boosting (learning rate 0.05, 31 leaves per tree), chosen by 5-fold cross-validation on the training set.

| Metric (test set) | Value |
|---|---|
| ROC-AUC | 0.819 |
| PR-AUC | 0.446 |
| Recall (diabetes class) | 0.794 |
| Precision (diabetes class) | 0.316 |

Baseline (always "no diabetes"): accuracy 0.847, recall 0.000, ROC-AUC 0.500. The differences between the top models are small (Random Forest 0.817, Logistic Regression 0.813 test ROC-AUC).

## Setup

Requirements: Python [3.x], Jupyter Notebook or JupyterLab.

```
pip install pandas numpy matplotlib seaborn scipy "scikit-learn>=1.2" jupyter
pip install ucimlrepo        # optional: only needed if the CSV is not in the folder
```

`scikit-learn>=1.2` is required because `HistGradientBoostingClassifier` uses `class_weight`.

## File structure

```
.
├── README.md
├── Diabetes_Prediction_Final_Project.ipynb        # complete notebook: all parts
├── Diabetes_Part2_Persons1-2_Features.ipynb       # data preparation and features only
├── diabetes_binary_health_indicators_BRFSS2015.csv
├── [report file, e.g. Report.pdf]
└── [presentation file, e.g. Presentation.pptx]
```

## How to run (exact order)

1. Clone or download this repository and open a terminal in its folder.
2. Install the packages from the Setup section.
3. Make sure `diabetes_binary_health_indicators_BRFSS2015.csv` is in the same folder as the notebook. If it is missing, the first data cell downloads it from UCI (internet and `ucimlrepo` required).
4. Start Jupyter: `jupyter notebook`
5. Open `Diabetes_Prediction_Final_Project.ipynb` and choose Kernel, then Restart & Run All. It runs everything from data cleaning to the final evaluation and takes a few minutes on a normal laptop. A fixed random seed (42) makes results reproducible.
6. Optional: `Diabetes_Part2_Persons1-2_Features.ipynb` contains only the data preparation and feature-engineering part of the same analysis. It is not needed to reproduce the final results.

## Team contribution

| Member | Contribution |
|---|---|
| Khurshitova Nazgul |  [ part3/ slides/report parts] |
| Tanatar Aruzhan |   [ part2 / slides/report parts]|
| Yessentay Adilet |  [part1 / slides / report parts] |

## Limitations

Self-reported 2015 US survey data, and the target mixes prediabetes with diabetes. No blood-test features, so ROC-AUC plateaus near 0.82 for all models.
