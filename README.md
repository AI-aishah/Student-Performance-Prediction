# Student Academic Performance Prediction Using Machine Learning

## 1. Project Overview

This project is developed for **CPCS433 — Machine Learning** at King Abdulaziz University.

The objective is to predict students' academic performance levels using machine learning classification techniques.

Two models are considered:
- Logistic Regression
- Random Forest

Both models use the UCI Student Performance Dataset and will be evaluated using consistent data preparation and evaluation procedures.

## 2. Dataset

**Source:** UCI Machine Learning Repository — Student Performance Dataset

**File:** `student-por.csv`

- Total records: 649 students
- Original attributes: 33
- Input features: 30
- Missing values: 0

The final grade (G3) is converted into three performance categories:

| Performance Level | G3 Range | Students |
|---|---|---|
| Low | 0–9 | 100 |
| Medium | 10–14 | 418 |
| High | 15–20 | 131 |

Previous period grades (G1 and G2) are excluded from the input features to investigate academic performance prediction without relying on previous grades.

## 3. Data Preprocessing

The following preprocessing steps are used:

1. Separate features and target.
2. Split the dataset into 80% training and 20% testing using stratified sampling.
3. Apply One-Hot Encoding to 17 categorical features.
4. Apply StandardScaler to 13 numerical features.
5. Use a pipeline to prevent data leakage during model training and cross-validation.

## 4. Machine Learning Models

### Logistic Regression

Logistic Regression is used as a multiclass classification baseline.

Hyperparameters are optimized using GridSearchCV with Stratified 5-Fold Cross-Validation and Macro F1-Score.

**Best Hyperparameters:**
- C: 1
- class_weight: balanced

**Evaluation Results:**

| Metric | Score |
|---|---:|
| Initial CV Accuracy | 59.35% |
| Initial CV Macro F1 | 42.69% |
| Best CV Macro F1 | 47.69% |
| Test Accuracy | 51.54% |
| Test Macro F1 | 51.20% |

The model achieved 85% recall for the Low performance class, although its precision for this class was 37%.

### Random Forest

Implementation and evaluation will be added after completion by the second team.

## 5. Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- Macro F1-Score
- Confusion Matrix

Macro F1-Score is emphasized because the dataset contains imbalanced performance classes.

## 6. Repository Structure

```text
Student-Performance-Prediction/
├── README.md
├── student-por.csv
└── notebooks/
    └── Logistic_Regression.ipynb
```

The Random Forest notebook will be added after implementation.

## 7. How to Run

1. Open `notebooks/Logistic_Regression.ipynb` in Google Colab.
2. Download `student-por.csv` from this repository.
3. Upload the dataset to the Colab session.
4. Ensure the dataset loading path matches the uploaded file location.
5. Select Runtime → Run all to execute the notebook.

Required Python libraries:

- pandas
- matplotlib
- scikit-learn
- joblib

## 8. Limitations

The experiment uses a relatively small dataset of 649 students.

The class distribution is imbalanced, with most students belonging to the Medium category.

The Logistic Regression model achieves relatively high recall for Low-performing students but has limited overall classification performance.

The results represent associations learned from the dataset and should not be interpreted as causal relationships.

## 9. Project Status

- [x] Dataset preparation and EDA
- [x] Logistic Regression implementation
- [x] Hyperparameter tuning
- [x] Logistic Regression evaluation
- [x] Coefficient analysis
- [ ] Random Forest implementation
- [ ] Model comparison
- [ ] Final IEEE paper and presentation

## 10. Dataset Reference

Cortez, P., and Silva, A. (2008). *Using Data Mining to Predict Secondary School Student Performance.* Proceedings of the 5th Future Business Technology Conference.
