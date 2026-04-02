# Classification-of-Research-Experience
To predict whether a graduate school applicant has research experience based on their academic profile (GRE, SOP, etc.).
Balanced Splitting: Used caTools to create a 60/40 train/test split, ensuring the Research variable was distributed proportionally in both sets.
Feature Engineering: Tested three iterations of Logistic Regression (glm). I eventually refined the model to focus on GRE.Score and SOP as the most significant predictors.
Baseline Comparison: Calculated a baseline accuracy of 55% (always predicting the majority class) to ensure the model provides actual value.

Model Evaluation & Thresholding

I performed a Sensitivity Analysis by testing different classification thresholds:

 0.60 Threshold: Calculated accuracy, True Positives (67), and True Negatives (61).

0.75 Threshold: Adjusted the threshold to prioritize precision, resulting in a different accuracy profile.

Advanced Visualization (ROC Curve)

The project concludes with an ROC (Receiver Operating Characteristic) Curve using the ROCR library. This curve visualizes the trade-off between the True Positive Rate and False Positive Rate across all possible thresholds. The "Colorize" feature shows where the specific thresholds (like 0.6 or 0.75) fall along that curve
