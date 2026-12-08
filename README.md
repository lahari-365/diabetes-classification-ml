# Diabetes Classification Using Machine Learning

## Project Overview
This project predicts the likelihood of diabetes using clinical diagnostic measurements. It was completed as an individual major project during my Data Science internship at Dexterity Global.

## Dataset
The dataset, `diabetes.csv`, contains 768 records and 9 columns.

- **Target variable:** `Outcome` (1 = Diabetic, 0 = Non-Diabetic)
- **Features include:** Glucose, Blood Pressure, BMI, Insulin, Age and other clinical measurements.

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas and NumPy
- Scikit-learn

## Methodology
1. Loaded and explored the dataset.
2. Identified invalid zero values in selected medical columns: Glucose, BloodPressure, SkinThickness, Insulin and BMI.
3. Replaced those zero values with the respective column means.
4. Separated input features and the target variable.
5. Split the data into 80% training and 20% testing sets.
6. Applied `StandardScaler` to the training and testing features.
7. Trained two classification models:
   - Logistic Regression
   - Random Forest Classifier
8. Evaluated both models using accuracy, precision, recall and F1-score.

## Model Evaluation Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 75.32% | 66.67% | 61.82% | 64.15% |
| Random Forest | 75.32% | 65.45% | 65.45% | 65.45% |

## Results and Comparison
- Both models achieved the same accuracy of **75.32%**.
- Logistic Regression achieved slightly higher precision (**66.67%**).
- Random Forest achieved higher recall (**65.45%**) and F1-score (**65.45%**).
- Therefore, Random Forest performed better on recall and F1-score in this experiment, while Logistic Regression had the higher precision.

These results describe this project's test-set evaluation; they should not be interpreted as clinical validation or as a diagnostic tool.

## My Contribution
I completed the project individually, with guidance from my internship trainer and by referring to tutorials and online learning resources. My work included:
- Dataset loading and exploration.
- Data cleaning and preprocessing.
- Handling invalid zero values.
- Train-test splitting and feature scaling.
- Implementing Logistic Regression and Random Forest.
- Calculating and comparing evaluation metrics.
- Troubleshooting implementation errors.

## Key Learnings
- Practical data cleaning and preprocessing.
- Implementing and comparing classification algorithms.
- Understanding accuracy, precision, recall and F1-score.
- Using evaluation results to compare model performance.
- Debugging errors during model development.

## Repository Files
- `diabetes.ipynb` — Jupyter Notebook containing the project implementation.
- `diabetes.csv` — Dataset.
- `diabetes.pdf` — Project report.
- `requirements.txt` — Python dependencies.

## Author
**Mellam Lahari**

- GitHub: [lahari-365](https://github.com/lahari-365)
- LinkedIn: [lahari-mellam](https://www.linkedin.com/in/lahari-mellam)
- Internship: Data Science, Dexterity Global
