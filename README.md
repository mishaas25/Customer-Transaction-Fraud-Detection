Customer Transaction Fraud Detection
Project Overview

This project focuses on identifying potentially suspicious credit card customer activity using Machine Learning and Rule-Based Monitoring techniques.

The project analyzes customer financial behaviour and applies a Decision Tree Classifier along with predefined monitoring rules to identify unusual activity.

Dataset
File Name: Customer_Data.csv
Total Records: 8,950
Total Features: 18
Data Type: Credit Card Customer Data
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook
Methodology
1. Data Preprocessing
Loaded and explored the customer dataset.
Handled missing values in CREDIT_LIMIT and MINIMUM_PAYMENTS.
Created a suspicious activity indicator.
2. Rule-Based Monitoring

Applied three monitoring rules:

High Credit Utilization (above 90%).
Frequent Cash Advances (more than 5 transactions).
Very High Purchases (top 5%).
3. Machine Learning Model
Decision Tree Classifier
70% Training Data
30% Testing Data
Random State: 42
4. Model Evaluation

The Decision Tree model achieved:

Metric	Result
Precision	63.53%
Recall	63.06%
F1-Score	63.30%
ROC-AUC	79.52%
5. Rule-Based Monitoring Results
Total alerts generated: 2,903
True Positive Rate: 80%
Average Cash Advance of suspicious cases: 5,829.50
High Cash Advance cases: 1,687
Key Findings
Rule-based monitoring identified more potentially suspicious cases but generated more alerts.
The Decision Tree model provided a structured way to classify normal and suspicious customers.
A hybrid approach combining Machine Learning and rule-based monitoring may improve monitoring effectiveness.
Conclusion

This project demonstrates how Machine Learning and rule-based techniques can support financial risk monitoring and help identify unusual credit card customer behaviour.

Note: The suspicious label is created using the top 10% of CASH_ADVANCE values. It is a proxy for suspicious activity, not a verified fraud label. Therefore, the model's results should not be interpreted as actual fraud-detection accuracy.

Author

Misha Hindocha
