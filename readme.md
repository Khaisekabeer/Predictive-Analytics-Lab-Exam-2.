# Predictive Analytics Lab Exam-2

## Objective

The objective of this lab is to perform a classification task using a dataset with two features and a binary target variable. The goal is to explore the data, build a suitable model, visualize the decision boundary, and evaluate model performance.



## Dataset Description

The dataset consists of 1020 entries with the following features:

* Feature1: Continuous numerical variable
* Feature2: Continuous numerical variable
* Target: Binary categorical variable (Yes/No)

### Data Cleaning:

* Removed missing values in the target column (20 rows)
* Converted target values from Yes/No to 1/0
* Removed extreme outliers in Feature1

Final dataset size after cleaning: 999 records



## Exploratory Data Analysis (EDA)

* No missing values after preprocessing
* Feature1 ranges from 1.25 to 2.0
* Feature2 ranges from 400 to 640
* Target variable is imbalanced (more 0s than 1s)
* Scatter plot shows partial separation between classes
* Correlation between variables is relatively weak



## Model Used

Logistic Regression was used due to:

* Simplicity
* Efficiency for binary classification
* Ability to generate a linear decision boundary


## Decision Boundary

A decision boundary was plotted using the trained Logistic Regression model. It shows how the model separates the two classes based on Feature1 and Feature2.



## Model Evaluation

The model was evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report (Precision, Recall, F1-score)

The model performs reasonably well in distinguishing between the two classes.


## Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn



## How to Run

1. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Run the script:

```bash
python Data.py
```



## Conclusion

The Logistic Regression model successfully classified the dataset with acceptable performance. Data preprocessing and outlier removal improved model stability and visualization clarity.

```
