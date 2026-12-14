# Credit Card Fraud Detection

Detects fraudulent card transactions using Logistic Regression.

**Tools:** Python, Pandas, Scikit-learn, Matplotlib, Jupyter Notebook, VS Code

**Dataset:** [Credit Card Fraud Detection (Kaggle)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## Steps
1. Load and explore the data, remove duplicates
2. Split into 80% training and 20% testing
3. Scale the features and train Logistic Regression
4. Evaluate with precision, recall and a confusion matrix
5. Compare with class weighting for imbalanced data

## Results
Test set: 56,746 transactions, including 95 frauds.

| Model | Fraud precision | Fraud recall | F1 |
|---|---|---|---|
| Logistic Regression | 0.846 | 0.579 | 0.688 |
| With class weighting | 0.056 | 0.874 | 0.106 |

## Conclusion
Class weighting raised recall from 57.9% to 87.4%, but precision fell from 84.6% to 5.6%, causing many more false alarms. The model without weighting is better balanced. The right choice depends on the cost of missed fraud compared with false alarms.

## How to run
1. Install the libraries: `py -m pip install pandas scikit-learn matplotlib kagglehub ipykernel`
2. Open `fraud_detection.ipynb` in VS Code.
3. Select your Python kernel and click **Run All**.