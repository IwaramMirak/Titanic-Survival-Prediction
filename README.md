# Titanic Survival Prediction
A jupyter notebook project exploring the titanic passengers dataset and using machine learning classifications models to predict the passengers survival.

## Project Overview

The notebook walks through a typical supervised-learning workflow.

- Exploring the passenger data and examining relationships between features and survival.
- Preparing the data, including handling missing values and encoding categorical variables.
- Creating additional features, including age groups and fare categories.
- Training and comparing several classification models.
- Evaluating model performance using accuracy, confusion matrices, and ROC/AUC analysis.


## Models
The notebook experiments with the following classifiers:

- Logistic Regression
- K-Nearest Neighbors
- Support Vector Classifier (RBF kernel)
- Support Vector Classifier (linear kernel)
- Gaussian Naive Bayes
- Decision Tree
- Random Forest

## Best Result in This Notebook

The Random Forest model achieved the highest reported accuracy in the notebook: **82.68%** on its held-out test split.


## Project Files

```text
titanic-survival-prediction/
├── titanic_survival.ipynb
├── titanic.csv
├── README.md
└── requirements.txt
```

- `titanic_survival.ipynb` — data exploration, preprocessing, feature engineering, model training, and evaluation.
- `titanic.csv` — dataset used by the notebook.
- `requirements.txt` — Python packages used in the project.

## Run the Notebook

1. Clone or download this repository.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `titanic_survival.ipynb` and run the cells.

The notebook loads the dataset using `pd.read_csv("titanic.csv")`, so keep the CSV file in the same directory as the notebook.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Purpose
This project was created as a practical exercise in data analysis and machine learning classification, with an emphasis on exploring passenger data and comparing differenet prediction models.
