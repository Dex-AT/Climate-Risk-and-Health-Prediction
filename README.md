# Group 29: Climate-Sensitive Mortality Prediction

A machine learning project that predicts whether a death in Uganda is climate-sensitive, using each person's age, gender, location, date of death, and daily weather readings.

Built as a capstone project for the Incubator Hub Data Science and Machine Learning programme (Cohort 1).

## Project Overview

Accurate predictions could help public health officers identify the groups most at risk and plan medical services and community alerts during extreme weather.

**Target variable:** `is_climate_sensitive` (1 = climate-sensitive, 0 = not climate-sensitive)

## Data

| File | Rows | Description |
|------|------|-------------|
| `Train (1).csv` | 3,146 | Training data with the target variable |
| `Test.csv` | 1,030 | Test data without the target variable |

Neither file has missing values or duplicate rows.

## Approach

1. **Data quality checks:** Confirmed shapes, data types, missing values, and duplicates.
2. **Exploratory data analysis:** Examined how age, temperature, zone, gender, and location relate to the outcome.
3. **Feature engineering:** Created month and year of death, a wet/dry season flag, age bands, and a daily temperature range.
4. **Preprocessing:** One-hot encoded categorical features, scaled numeric features, and held out 20% of the training data for validation.
5. **Model comparison:** Trained Logistic Regression, Random Forest, and Gradient Boosting models.
6. **Tuning:** Tuned the regularisation strength of the best model (Logistic Regression) with 5-fold cross-validation.
7. **Interpretation:** Used permutation importance to identify which features the final model relies on.
8. **Final predictions:** Retrained the model on all training data and predicted the test set.

## Results

Validation set performance of the three models:

| Model | Accuracy | Macro F1 | ROC-AUC |
|-------|----------|----------|---------|
| **Logistic Regression** | **0.765** | **0.724** | **0.835** |
| Random Forest | 0.719 | 0.681 | 0.811 |
| Gradient Boosting | 0.738 | 0.703 | 0.812 |

The final model is Logistic Regression with C = 1.

**Key findings:**
- Age is the strongest signal. About 83% of deaths under age 5 were climate-sensitive, compared with about 29% of deaths over 60.
- Year of death was the second most important feature. The reason is not yet established.
- Weather variables alone were a weak signal. Average temperature was nearly the same for both outcome groups.

## Repository Structure

```
.
├── Climate-Risk-and-Health-Prediction.ipynb   # Full analysis notebook
├── Train (1).csv                    # Training data
├── Test.csv                         # Test data
├── Submission.csv                   # Predictions for the test set
└── README.md
```

## Getting Started

### Requirements

- Python 3.9 or newer
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Running the Analysis

1. Clone the repository or download the files.
2. Make sure `Train (1).csv` and `Test.csv` are in the same folder as the notebook.
3. Open `Climate-Risk-and-Health-Prediction.ipynb` in Jupyter and run all cells from top to bottom.

Running the final cell creates `Submission.csv` in the same folder.

## Limitations

- At 76.5% validation accuracy, roughly one in four predictions is wrong.
- The wet and dry season feature uses assumed rainy months for Uganda, not measured rainfall.
- The data has no wind, humidity, or air quality readings, so heat-related health stress is only partly captured.
- Location features may not generalise to areas outside the mapped region.
- The Logistic Regression reached its iteration limit during tuning, so the results should be read as close but not fully converged.

## Team

Group 29, Incubator Hub Data Science and Machine Learning (Cohort 1)

- [Full name]
- [Full name]
- [Full name]
