# Loan Eligibility Prediction

### ENSF-611 Project
#### Group 9

### Members:
- Mark
- Salehin
- Raghavi

1. ******Who**: Fintech Company
2. **Why**: To determine whether an applicant is eligible for a loan based on their financial and demographic information. The goal is to develop a machine learning model that accurately predicts loan approval outcomes to support lending decisions and reduce default risk.
3. **How**: We used the Loan Eligibility Dataset to train and test the machine learning models. The dataset will undergo preprocessing, including handling missing values, encoding categorical variables etc. We will then split the dataset into training and testing sets, apply model training and hyperparameter tuning, and evaluate model performance. Visualization techniques will be used to interpret model results.
4. **What**:
   a. **Dataset**: Loan Eligibility Dataset
   b. **Models**: Binary Classification, Random Forest, SVC
   c. **Framework**: Data collection and understanding → Data preprocessing (cleaning, encoding, scaling) → Data splitting (train/test) → Model implementation and hyperparameter tuning → Model evaluation and validation → Result visualization and interpretation
   d. **Components**: Use the mode for categorical columns and the median for numerical columns ( to minimize the impact of outliers.Encode categorical variables using Label Encoding or One-Hot Encoding.Scale numerical features using StandardScaler or MinMaxScaler for better model convergence.Divide data into training (80%) and testing (20%) set.Train three models – Binary Classification, Random Forest, and Support Vector Classifier (SVC). Use GridSearchCV or RandomizedSearchCV to optimize key model parameters such as number of estimators, kernel type, and regularization strength.Evaluate models using accuracy, precision, recall, F1-score, and ROC-AUC score.Generate confusion matrices to visualize true and false predictions.Compare their performance on validation metrics. Visualize model performance comparisons using or heatmaps.

### Dataset Location:
● Kaggle: 
  ○ https://www.kaggle.com/datasets/vikasukani/loan-eligible-dataset
