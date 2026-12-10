# LoanWise AI – Loan Approval Prediction System

A Machine Learning-based project that predicts whether a loan application is likely to be approved or rejected based on applicant financial and personal information.

## Overview

LoanWise AI is a binary classification project developed using Python and Machine Learning. The project analyzes applicant details such as income, credit score, savings, debt-to-income ratio (DTI), employment status, and other factors to predict loan approval.

The project implements three Machine Learning algorithms and evaluates their performance using different classification metrics.

## Objectives

- Predict loan approval based on applicant information.
- Perform data cleaning and preprocessing.
- Analyze important patterns and relationships in the dataset.
- Implement and compare multiple Machine Learning algorithms.
- Evaluate model performance using classification metrics.

## Technologies & Libraries Used

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Environment:** Jupyter Notebook

## Machine Learning Algorithms

Three classification algorithms are implemented:

1. **Logistic Regression:** Used for binary classification to predict loan approval.
2. **K-Nearest Neighbors (KNN):** Predicts loan approval based on the nearest data points.
3. **Gaussian Naive Bayes:** Uses probability and Bayes' theorem for classification.

## Project Workflow

### 1. Data Preprocessing
- Loaded the dataset using Pandas.
- Handled missing numerical values using Mean Imputation.
- Handled missing categorical values using Mode Imputation.
- Removed the Applicant_ID column.
- Converted categorical variables into numerical format.

### 2. Exploratory Data Analysis (EDA)
- Analyzed loan approval distribution.
- Visualized categorical features.
- Studied applicant and co-applicant income distributions.
- Used boxplots to analyze outliers.
- Explored relationships between credit score and loan approval.
- Created a correlation heatmap.

### 3. Feature Engineering
- Created squared features for DTI Ratio and Credit Score.
- Analyzed the relationship between transformed features and loan approval.

### 4. Model Training
- Split the dataset into 80% training and 20% testing data.
- Applied StandardScaler for feature scaling.
- Trained three classification models.

### 5. Model Evaluation

Evaluated the models using:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix

## Project Structure

```text
LoanWise-AI/
│
├── loan_approval_data.csv
├── LoanWise_AI.ipynb
└── README.md
```

## Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Nanshi-Mehta/LoanWise-AI-Loan-Approval-Prediction-System.git
```

**2. Navigate to the project directory**

```bash
cd LoanWise-AI-Loan-Approval-Prediction-System
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

Open `LoanWise_AI.ipynb` and run the cells to explore the complete implementation.

## Key Learnings

Through this project, I gained practical experience in:

- Data preprocessing and handling missing values.
- Exploratory Data Analysis and data visualization.
- Categorical feature encoding.
- Feature scaling and feature engineering.
- Implementing classification algorithms.
- Evaluating and comparing Machine Learning models.

## Future Improvements

- Hyperparameter tuning to optimize model performance.
- Implement a user-friendly web interface using Streamlit.
- Add real-time loan approval predictions based on user inputs.
- Improve model performance through advanced feature selection and evaluation.

## Author

**Nanshi Mehta**

- GitHub: [Nanshi-Mehta](https://github.com/Nanshi-Mehta)

---

*LoanWise AI – Making loan approval prediction smarter with Machine Learning.*
