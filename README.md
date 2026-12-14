# SmartShield

A notebook-based machine-learning exercise exploring credit-card transaction fraud classification.

The notebook uses a labelled transaction dataset, examines the imbalance between legitimate and fraudulent transactions, balances the classes through random under-sampling, and trains a logistic regression baseline.

## Notebook workflow

1. Load the transaction dataset into a pandas DataFrame.
2. Inspect columns, missing values, and class distribution.
3. Separate legitimate and fraudulent transactions.
4. Randomly under-sample legitimate transactions to match the fraud class.
5. Split the balanced sample into stratified training and test sets.
6. Train a scikit-learn Logistic Regression model.
7. Evaluate the baseline using accuracy.

## Technology

- Python
- pandas and NumPy
- scikit-learn
- Jupyter / Google Colab

## Run in Google Colab

1. Open [SmartShield.ipynb](./SmartShield.ipynb) in Google Colab.
2. Upload the dataset as `creditcard.csv` to the Colab runtime.
3. Run the notebook cells in order.

The notebook currently reads the dataset from `/content/creditcard.csv`. The dataset itself is not included in this repository.

## Current baseline and limitations

The saved notebook output reports **94.29% test accuracy** on a 35-row test split created after under-sampling. This is an educational baseline only. It should not be interpreted as evidence of production-ready fraud detection.

Important limitations in the current notebook:

- Under-sampling discards most legitimate transactions, so the training sample is very small.
- Accuracy alone is not sufficient for fraud detection; precision, recall, F1, confusion matrix, and PR-AUC should also be evaluated.
- The saved training output includes a Logistic Regression convergence warning.
- The notebook does not currently include a reproducible dataset acquisition step, a complete preprocessing pipeline, or cross-validation.
- A model trained on a balanced sample does not directly reflect the real-world prevalence of fraud.

## Possible next improvements

- Record the dataset source and version.
- Handle missing values explicitly and use a reproducible preprocessing pipeline.
- Compare class weighting with under-sampling and other imbalance-aware approaches.
- Report precision, recall, F1, confusion matrix, and PR-AUC.
- Use cross-validation and preserve a realistic, untouched test distribution.

This repository is a learning experiment, not a financial product or production fraud-detection service.