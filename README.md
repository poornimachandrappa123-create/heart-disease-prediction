# Heart Disease Prediction

Predicts whether a patient has heart disease from 13 health measurements, using machine learning.

## Project overview
- **Data:** 180 patients, 13 features (age, chest pain type, blood pressure, cholesterol, thallium test result and others)
- **Problem type:** binary classification
- **Notebook:** `Heart_Disease_Prediction.ipynb` (data analysis, preparation, modeling, comparison, hospital suggestions, challenges report)

## What I did
- Exploratory data analysis with charts and findings
- Encoded categorical features and used a stratified train/test split
- Compared 6 models with 5-fold cross-validation and tuned the best two
- Focused on recall, because missing a sick patient is the worst error

## Results (unseen test set of 36 patients)
- Tuned Random Forest: accuracy 0.917, recall 1.00, ROC-AUC 0.953
- Small test set, so these scores are approximate

## Tools
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn

## Data
The dataset was provided by my training institute and is not included in this repository.
