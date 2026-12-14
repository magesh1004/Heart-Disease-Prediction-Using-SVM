# Heart Disease Prediction Using SVM

## Project Overview

This project uses Machine Learning to predict whether a person has heart disease based on medical attributes using the Support Vector Machine (SVM) algorithm.

The project uses Python and Scikit-learn to perform data preprocessing, feature scaling, model training, evaluation, and hyperparameter experimentation.

## Objectives

- Analyze heart disease data.
- Handle missing values.
- Convert the target variable into binary classification.
- Apply feature scaling using StandardScaler.
- Build a classification model using Support Vector Machine.
- Evaluate model performance using classification reports and a confusion matrix.
- Experiment with different SVM hyperparameters.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset

The project uses a heart disease dataset containing 303 records and 14 original columns.

After removing missing values, 297 records remain.

The target variable is converted into binary classification:

- 0 – No Heart Disease
- 1 – Heart Disease

The `num` column is used to create the binary target column.

## Project Workflow

1. Import the dataset using Pandas.
2. Explore the dataset and identify missing values.
3. Remove rows containing missing values.
4. Convert the target variable into binary classification.
5. Separate input features and target labels.
6. Apply feature scaling using StandardScaler.
7. Split the dataset into training and testing sets.
8. Train an SVM classifier with an RBF kernel.
9. Evaluate the model using classification metrics.
10. Visualize the confusion matrix.
11. Experiment with different C and gamma values.

## Model

**Algorithm:** Support Vector Machine (SVM)

**Kernel:** RBF (Radial Basis Function)

The RBF kernel helps the model learn nonlinear decision boundaries.

## Model Evaluation

The notebook explores the following evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

It also experiments with different hyperparameters:

- C = 0.1, 1.0, 10
- Gamma = scale, 0.01, 0.1

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Heart-Disease-Prediction-Using-SVM.git
```

### 2. Navigate to the project directory

```bash
cd Heart-Disease-Prediction-Using-SVM
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `SVM.ipynb` and run the cells.

Make sure the dataset file `heart_disease.csv` is available in the project directory.

## Future Improvements

- Improve model performance through cross-validation.
- Perform systematic hyperparameter tuning.
- Compare SVM with other classification algorithms.
- Build a simple web application for heart disease prediction.
- Improve preprocessing using Scikit-learn pipelines.

## Disclaimer

This project is developed for educational and machine learning practice purposes only. It is not intended for medical diagnosis or clinical decision-making.

## Author

Machine Learning Project – Heart Disease Prediction Using SVM