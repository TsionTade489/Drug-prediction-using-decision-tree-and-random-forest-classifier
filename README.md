# Drug Prediction Using Decision Tree and Random Forest

## Project Overview

This project develops machine learning models to predict the most appropriate drug for a patient based on demographic and clinical characteristics.

The study explores and compares the performance of Decision Tree and Random Forest classifiers while analyzing the impact of different splitting criteria (Gini Index and Entropy) on classification performance.

The project follows a complete machine learning workflow including data preprocessing, exploratory data analysis (EDA), feature analysis, model training, evaluation, and comparison.

---

## Dataset

The dataset contains information about patients and the drug prescribed to them.

### Features

- Age
- Sex
- Blood Pressure (BP)
- Cholesterol Level
- Sodium-to-Potassium Ratio (Na_to_K)

### Target Variable

- Drug Type

The objective is to predict the correct drug category using the available patient information.

---

## Project Workflow

### 1. Data Exploration

The dataset was inspected using:

- Data shape analysis
- Data type inspection
- Statistical summaries
- Correlation analysis

### 2. Exploratory Data Analysis (EDA)

Several visualizations were created to better understand the data:

- Histograms
- Scatter plots
- Pair plots
- Correlation heatmaps
- Class distribution plots

These visualizations helped identify important patterns and relationships between variables.

### 3. Data Preprocessing

Categorical variables were converted into numerical values to make them suitable for machine learning algorithms.

Features and target variables were separated before splitting the dataset into training and testing sets.

### 4. Model Development

Three classification models were developed and evaluated:

#### Decision Tree (Gini Index)

A Decision Tree classifier using the Gini impurity criterion.

#### Decision Tree (Entropy)

A Decision Tree classifier using Information Gain (Entropy).

#### Random Forest

An ensemble learning model consisting of multiple decision trees to improve generalization and reduce overfitting.

---

## Models Compared

| Model | Description |
|---------|---------|
| Decision Tree (Gini) | Uses Gini impurity to select splits |
| Decision Tree (Entropy) | Uses Information Gain (Entropy) to select splits |
| Random Forest | Ensemble of multiple decision trees |

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy Score
- Confusion Matrix
- Train/Test Performance Comparison

These metrics were used to assess classification performance and model generalization.

---

## Results

| Model | Accuracy |
|---------|---------|
| Decision Tree (Gini) | 90.0% |
| Decision Tree (Entropy) | 90.0% |
| Random Forest | 97.5% |

### Key Findings

- Both Gini and Entropy produced similar performance on this dataset.
- Random Forest achieved the highest accuracy.
- Ensemble learning improved predictive performance compared to a single Decision Tree.
- The Sodium-to-Potassium ratio (Na_to_K) showed a strong relationship with the target variable and was one of the most influential predictors.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-Learn
- Jupyter Notebook

---

## Project Structure

```
Drug-Prediction/
│
├── Drug_Prediction.ipynb
├── drug200.csv
├── README.md
└── requirements.txt
```

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/drug-prediction.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Drug_Prediction.ipynb
```

and run all cells.

---

## Future Improvements

- Hyperparameter tuning using GridSearchCV
- Cross-validation for more robust evaluation
- Feature importance analysis
- Model deployment using Streamlit
- Comparison with additional classification algorithms such as Logistic Regression, SVM, and XGBoost

---

## Author

**Tsion Tadesse**

AI Engineer | Data & Web Engineering Graduate Student

Focused on Machine Learning, Data Science, Explainable AI, and Predictive Analytics.