# Diagnosing Breast Tumours with Penalized Logistic Regression

Can cell measurements from a biopsy image separate malignant from benign tumours, and which ones matter?

![L1 coefficient path: features enter the model one by one as the penalty weakens; the dashed line marks C chosen by cross-validation.](../assets/img/breast-cancer.png)

## Question
Can 30 measurements of cell nuclei, taken from an image of a fine-needle biopsy, tell a malignant tumour from a benign one, and which measurements matter? With 30 redundant features and only 569 tumours, I also asked how much L1 and L2 penalties help.

## Data
- Source: Breast Cancer Wisconsin (Diagnostic) dataset, Wolberg, Street & Mangasarian, University of Wisconsin, 1995: UCI Machine Learning Repository. Also distributed with scikit-learn.
- One row is one tumour.
- Size: 569 rows and 31 variables: 30 features (the mean, standard error and worst value of 10 nucleus properties such as radius, texture and concavity) and the diagnosis. 37.3% malignant; 21 feature pairs have a correlation above 0.9.

## Method
- Logistic regression without a penalty as a starting point, then with an L2 and an L1 penalty, because the features are highly redundant and the classes are almost separable.
- C chosen by 10-fold stratified cross-validation on log-loss, with scaling refitted inside each fold to avoid leakage; 75/25 stratified train/test split.
- The L1 coefficient path to see which features enter first, and a threshold analysis, because a missed cancer costs far more than a false alarm.

## Main result
Without a penalty the coefficients explode (up to 237) and test accuracy is 93.7%. With an L1 penalty the model classifies 96.5% of new tumours correctly (ROC AUC 0.997) using only 16 of the 30 measurements, led by nucleus size (radius) and shape (texture, concave points). Lowering the threshold to 0.3 cuts missed cancers in the test set from 4 to 1 with no extra false alarm.

## What I learned
How much regularization matters depends on the ratio of data to features: it was irrelevant with 377,000 flights but essential with 426 training tumours and 30 redundant features. The classification threshold is a decision about costs, not a statistical default.

## Files
| File | Contents |
|---|---|
| `breast_cancer.ipynb` | the full analysis; runs from top to bottom |
| `breast_cancer.csv` | the data |

Run it: `pip install -r ../requirements.txt`, then open the notebook and choose *Run All*.

*Independent project. Individual work. A statistics exercise, not a medical tool.*
