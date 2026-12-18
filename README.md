# LOgistic_Regression
Logistic regression on Goggle Colab useing python.
Insurance Claim Prediction using Logistic Regression

A classification project that predicts whether a motor insurance policyholder will make a claim, using Logistic Regression in Python (Google Colab).

**Name:** Abul Kalam Azad
**Enrollment No.:** 250120310245
**Program:** MBA, Bhawanipur Global Campus

---

## Problem Statement

Given details about a driver and a vehicle, predict whether a claim will be made on the policy.

- **Type:** Binary classification
- **Target column:** `claim_made` (Yes = 1, No = 0)
- **Model:** Logistic Regression (scikit-learn)

## Repository Contents

| File | Description |
|---|---|
| `Abul_Azad_250120310245_Logistic_Regresion.ipynb` | Jupyter/Colab notebook with data cleaning, EDA, model training and evaluation |
| `abul_logistic_regression.xlsx` | Dataset (2000 rows, 7 columns) |
| `README.md` | Project description |

## Dataset

| Column | Description |
|---|---|
| `policy_id` | Unique policy identifier (dropped before modelling) |
| `driver_age` | Age of the driver |
| `vehicle_age` | Age of the vehicle in years |
| `previous_claims` | Number of claims made earlier |
| `annual_km` | Kilometres driven per year |
| `vehicle_type` | Car, Bike or Truck |
| `claim_made` | Target: whether a claim was made (Yes/No) |

## Workflow

**1. Data cleaning**
- Removed 18 duplicate rows
- Standardised `vehicle_type` spellings (for example `car`, `CAR`, ` Car` all became `Car`)
- Replaced invalid values with missing values: `driver_age` outside 18 to 100 and `previous_claims` outside 0 to 15
- Filled missing numeric values with the median and missing `vehicle_type` values with the mode
- Dropped `policy_id` and converted the target `claim_made` from Yes/No to 1/0

**2. Exploratory data analysis**
- Class distribution of the target
- Previous claims vs claim made (box plot)
- Correlation heatmap

**3. Preprocessing**
- One-hot encoding of `vehicle_type` (`drop_first=True`)
- 80/20 train-test split (`random_state=42`, stratified on the target)
- Feature scaling with `StandardScaler` (fitted on training data only)

**4. Modelling and evaluation**
- Trained `LogisticRegression` on the training set
- Evaluated on the test set using accuracy and a classification report
- Compared actual vs predicted values
- Predicted claims for new custom inputs

## Results

On the 20% test set (397 records):

| Metric | Value |
|---|---|
| Accuracy | 0.96 |
| Precision (claim = 1) | 0.96 |
| Recall (claim = 1) | 0.92 |

## How to Run

1. Open [Google Colab](https://colab.research.google.com) and upload `Abul_Azad_250120310245_Logistic_Regresion.ipynb` (File > Upload notebook).
2. Upload `abul_logistic_regression.xlsx` to the Colab session (Files panel on the left > Upload).
3. Run all cells (Runtime > Run all).

The notebook reads the dataset from `/content/abul_logistic_regression.xlsx`, which is where Colab places uploaded files.

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

