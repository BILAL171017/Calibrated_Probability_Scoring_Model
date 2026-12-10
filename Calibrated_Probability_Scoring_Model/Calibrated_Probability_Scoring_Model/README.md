# Calibrated Probability Scoring Model

## Objective
Build machine learning models that generate calibrated
probability predictions instead of only hard labels.

## Dataset
Breast Cancer Wisconsin Dataset (Scikit-learn).

## Models
- Logistic Regression
- Random Forest

## Calibration Techniques
- Platt Scaling (Sigmoid)
- Isotonic Regression

## Evaluation Metrics
- Accuracy
- Log Loss
- Brier Score
- ROC-AUC
- Expected Calibration Error (ECE)

## Best Test Results

Logistic Regression (Original):
- Accuracy: 97.37%
- Log Loss: 0.0789
- Brier Score: 0.0214
- ROC-AUC: 0.9954
- ECE: 0.0308

## Conclusion
Calibration improved some Random Forest probability
metrics, but did not improve every model.
Independent testing is essential.

## Disclaimer
Educational project only. Not intended for clinical diagnosis.