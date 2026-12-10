# Power Plant Energy Output Prediction — Project Report

## 1. The Problem

A power plant's electricity output changes with the weather around it. Instead of relying only on estimates, we trained Machine Learning models to **predict the plant's net energy output (in MW) from 4 sensor readings**.

## 2. Dataset

**UCI Combined Cycle Power Plant dataset** — hourly averages collected over 6 years (2006–2011) while the plant ran at full load.

| Column | Meaning | Unit | Role |
|---|---|---|---|
| AT | Ambient Temperature | °C | Feature |
| V  | Exhaust Vacuum | cm Hg | Feature |
| AP | Ambient Pressure | mbar | Feature |
| RH | Relative Humidity | % | Feature |
| **PE** | **Net electrical energy output** | **MW** | **Target** |

- 9,568 rows, 4 numeric features, 1 numeric target.
- The Excel file has 5 sheets, but they are the same data shuffled 5 times, so only `Sheet1` was used.

## 3. Data Cleaning

| Check | Result | Action |
|---|---|---|
| Missing values | 0 | Nothing to do |
| Duplicate rows | 41 | Removed → **9,527 rows** left |
| Outliers (IQR rule) | 91 in AP, 13 in RH | **Kept**: they are real, physically normal readings (e.g. humidity near 100%) |
| Data types | All numeric (float) | Nothing to do |

![Boxplots](figures/01_boxplots.png)

## 4. Pre-processing

Kept simple on purpose:

1. Split the data into features (AT, V, AP, RH) and target (PE).
2. **Train/test split: 80% / 20%** → 7,621 training rows, 1,906 test rows (`random_state=42`).
3. **StandardScaler**: every feature scaled to mean 0, std 1. It was fitted on the training set only, so no information from the test set leaks into training.

No feature engineering was done: there are only 4 clean numeric features.

## 5. Models (simplest → most complex)

| # | Model | Settings |
|---|---|---|
| 1 | Linear Regression | default |
| 2 | Decision Tree | max_depth = 10 |
| 3 | Random Forest | 200 trees |
| 4 | Gradient Boosting | 300 trees |
| 5 | Neural Network (MLP) | 2 hidden layers (64, 32), early stopping |

## 6. Results (test set)

This is a **regression** problem (we predict a number), so we measure error, not classification accuracy:

- **MAE**: average error in MW (lower is better)
- **RMSE**: like MAE but punishes big errors more (lower is better)
- **R²**: share of the variation in output the model explains (1.0 = perfect)
- **Accuracy (%)** = 100 − MAPE: how close predictions are to the real value, on average

| Model | MAE (MW) | RMSE (MW) | R² | Accuracy (%) |
|---|---|---|---|---|
| Linear Regression | 3.62 | 4.59 | 0.928 | 99.20 |
| Decision Tree | 3.02 | 4.33 | 0.936 | 99.33 |
| **Random Forest** | **2.42** | **3.45** | **0.960** | **99.47** |
| Gradient Boosting | 2.72 | 3.69 | 0.954 | 99.40 |
| Neural Network | 3.45 | 4.40 | 0.934 | 99.24 |

![Model comparison](figures/02_model_comparison.png)

### Best model: Random Forest

- **R² = 0.960**: it explains 96% of the variation in energy output.
- **Average error = 2.42 MW** on outputs between 420 and 496 MW.
- **Accuracy = 99.47%**.

Note: the Accuracy (%) values are all above 99% because the output is always a large number (420–496 MW), so a few MW of error is a small percentage. **R² and MAE are the better metrics for comparing the models.**

![Best model predictions](figures/03_best_model_predictions.png)

Most points lie on the red "perfect prediction" line, and most errors are within ±5 MW.

### Feature importance (Random Forest)

| Feature | Importance |
|---|---|
| AT (Temperature) | 0.901 |
| V (Exhaust Vacuum) | 0.062 |
| AP (Pressure) | 0.019 |
| RH (Humidity) | 0.018 |

![Feature importance](figures/04_feature_importance.png)

Temperature alone drives about 90% of the model's decisions.

## 7. Conclusion

- The data was already clean; only 41 duplicate rows were removed.
- Ambient temperature is by far the most important factor: higher temperature → lower energy output.
- Even the simplest model (Linear Regression, R² = 0.928) works well, so the relationship is mostly linear.
- **Random Forest is the best model** (R² = 0.960, MAE = 2.42 MW, Accuracy = 99.47%). Tree ensembles beat the single tree and the neural network on this data.
- Example: for AT = 25 °C, V = 60 cm Hg, AP = 1012 mbar, RH = 70%, the model predicts **444.24 MW**.

## 8. Project Files

Each step is a separate notebook. Run them in order: each one saves its output for the next one.

| Notebook | Step | Input | Output |
|---|---|---|---|
| `01_data_cleaning.ipynb` | Data Cleaning | `data/Folds5x2_pp.xlsx` | `data/cleaned_data.csv` |
| `02_preprocessing.ipynb` | Pre-processing | `data/cleaned_data.csv` | `data/processed/` + `models/scaler.joblib` |
| `03_model_training.ipynb` | Model Training | `data/processed/` | trained models in `models/` |
| `04_evaluation.ipynb` | Metrics & Comparison | `data/processed/` + `models/` | `results/metrics.csv` + plots in `figures/` |

Other files: `figures/` (all plots in this report), `requirements.txt` (Python libraries needed).

**Reference:** Pınar Tüfekci, *Prediction of full load electrical power output of a base load operated combined cycle power plant using machine learning methods*, International Journal of Electrical Power & Energy Systems, Vol. 60, 2014, pp. 126–140.
