# Diabetes Classification Using Machine Learning

An individual machine-learning project completed during my Data Science internship at Dexterity Global. The project compares Logistic Regression and Random Forest models for classifying diabetes outcomes from clinical measurements.

> **Important:** This is an educational machine-learning project, not a medical diagnostic tool. Its results are not clinical validation and must not be used to make healthcare decisions.

## Project overview

- **Problem:** Binary classification of diabetes outcome.
- **Dataset:** 768 records and 9 columns.
- **Target:** `Outcome` (1 = positive class, 0 = negative class).
- **Models:** Logistic Regression and Random Forest.
- **Evaluation:** Accuracy, precision, recall and F1-score.

## Dataset features

The dataset includes Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age and Outcome.

The notebook handles zero values in selected medical measurement columns (Glucose, BloodPressure, SkinThickness, Insulin and BMI) by replacing them with the respective column means.

## Tools and libraries

- Python
- Jupyter Notebook
- Pandas and NumPy
- scikit-learn

## Workflow

1. Load the CSV dataset and inspect its structure.
2. Explore the data and check column information.
3. Replace zero values in selected measurement columns with their column means.
4. Separate the features (`X`) from the target (`y`).
5. Split the data into training and testing sets using an 80:20 split (`random_state=42`).
6. Fit `StandardScaler` on the training features and use it to transform both training and testing features.
7. Train Logistic Regression and Random Forest classifiers.
8. Compare the models using accuracy, precision, recall and F1-score.

## Model evaluation

The following values are taken from the executed notebook output.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 75.32% | 66.67% | 61.82% | 64.15% |
| Random Forest | 75.32% | 65.45% | 65.45% | 65.45% |

Both models achieved the same accuracy on this test split. Logistic Regression had higher precision, while Random Forest had higher recall and F1-score in this experiment.

## How to run the project

1. Clone or download this repository.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `diabetes.ipynb` in Jupyter Notebook.
4. Make sure `diabetes.csv` is in the same project folder.
5. Run the notebook cells from top to bottom.

## Repository contents

- `diabetes.ipynb` — notebook containing data preparation, model training and evaluation.
- `diabetes.csv` — dataset used by the notebook.
- `diabetes.pdf` — project report.
- `requirements.txt` — Python package dependencies.
- `.gitignore` — excludes common local and generated files from Git.

## My contribution

I completed this as an individual project with guidance from my internship trainer and by referring to learning resources. My work included data exploration, data cleaning and preprocessing, train-test splitting, feature scaling, implementing the two classifiers, evaluating their performance and comparing the results.

## Key learnings

- Cleaning and preprocessing tabular data.
- Preparing training and testing datasets.
- Applying feature scaling without fitting the scaler on the test data.
- Training and comparing classification models.
- Interpreting accuracy, precision, recall and F1-score.
- Troubleshooting implementation issues.

## Author

**Mellam Lahari**

- GitHub: [lahari-365](https://github.com/lahari-365)
- LinkedIn: [lahari-mellam](https://www.linkedin.com/in/lahari-mellam)
- Internship: Data Science — Dexterity Global
