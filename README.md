# credit-default-prediction
Predicting credit card default with scikit-learn: EDA, model comparison, tuning and a fairness check on the UCI Default of Credit Card Clients dataset (CMP6202 coursework)
Predicting Credit Card Default to Support Early Collections Action

CMP6202 Artificial Intelligence and Machine Learning, D2 coursework.

The aim is to predict which credit card customers will default on next month's payment, so a collections team can contact them early. It's a binary classification problem with only 22.1% defaulters.

Files
credit_default_analysis.ipynb - the full analysis, with all outputs and charts saved
Default_creditcards.xlsx - the dataset
README.md - this file
Dataset

Default of Credit Card Clients, UCI Machine Learning Repository (Yeh, 2009), CC BY 4.0. 30,000 customers of a bank in Taiwan, April to September 2005. https://doi.org/10.24432/C55S3H

What the notebook does
Steps	What happens
2-3.1	Setup, loading the data, checks for missing values, duplicates and undocumented codes
4-5	Rule-based fixes, then a stratified 80/20 train/test split
6	EDA on the training set only (Figures 1 to 6)
8-9	New features and a pre-processing Pipeline (so nothing leaks between folds)
10-11	Five models compared with stratified 5-fold cross-validation using F2, then class weights
12-13	Tuning with RandomizedSearchCV and choosing a decision threshold from out-of-fold predictions
14	One final test on the unseen test set
15-16	Fairness test without SEX, AGE and MARRIAGE, and permutation importance
Main result

The final model (tuned Gradient Boosting, threshold 0.35) reached an F2 of 0.640 and a ROC-AUC of 0.781 on the test set, catching 1,115 of 1,327 defaulters.

How to run
Open the notebook in Google Colab.
Upload Default_creditcards.xlsx to a Google Drive folder called CMP6202_Coursework (or change DATA_PATH in step 3).
Run all cells from the top. Step 2 asks for permission to access Google Drive.

Uses pandas, numpy, matplotlib, seaborn and scikit-learn, which are all already installed in Colab. The full run takes a few minutes, mostly the tuning in step 12.
