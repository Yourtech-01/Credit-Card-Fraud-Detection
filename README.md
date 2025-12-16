# Credit Card Fraud Detection using Machine Learning

##  Project Description
This project focuses on detecting fraudulent credit card transactions using machine learning.
Due to the highly imbalanced nature of the dataset, special techniques were used to ensure accurate fraud detection.

## Dataset
- Source: Kaggle Credit Card Fraud Detection Dataset
- Transactions: 284,807
- Fraudulent transactions: 492
- Target column: Class (0 = Normal, 1 = Fraud)

## Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Google Colab

## Machine Learning Models
- Logistic Regression (with class balancing)
- Random Forest Classifier

## Evaluation Metrics
- Precision
- Recall
- F1-score
- Accuracy
- Confusion Matrix

## Results Visualization
### Class Distribution
![Class Distribution](images/class_distribution.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

## Conclusion
Random Forest performed better in identifying fraudulent transactions while handling data imbalance.
This model can be further enhanced using advanced techniques like SMOTE and XGBoost.


