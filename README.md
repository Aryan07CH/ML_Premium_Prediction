<div align="center">

# 🩺 Health Insurance Premium Predictor

### Machine Learning • Age-Based Model Selection • Interactive Predictions

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-Regression-189A52?style=for-the-badge" alt="XGBoost">
</p>

**Predict estimated health insurance premiums from applicant, lifestyle, financial and medical-history information.**

[Overview](#-project-overview) · [Workflow](#-how-it-works) · [Models](#-model-experiments) · [Run locally](#-run-the-application) · [Author](#-author)

</div>

---

## 📌 Project Overview

The **Health Insurance Premium Predictor** is a machine learning application that estimates an applicant's annual health insurance premium using information such as age, income, insurance plan, BMI category, smoking status, employment status, region and medical history.

The project brings together:

- Exploratory Data Analysis (EDA) and data cleaning
- Feature engineering, including a normalized medical-history risk score
- Age-based dataset segmentation
- Regression model experimentation and evaluation
- A Streamlit interface for interactive premium predictions

> **Core idea:** Applicants are divided into two age segments, and the application selects the corresponding trained model and scaler when generating a prediction.

## ✨ Project Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🧹 Data preparation
- Missing-value and duplicate checks
- Invalid-value handling
- Income outlier threshold analysis
- Categorical data preparation

</td>
<td width="50%" valign="top">

### 🧬 Feature engineering
- Medical-history risk scoring
- Categorical encoding
- Feature selection analysis
- MinMax scaling

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Machine learning
- Linear Regression
- Ridge Regression
- XGBoost Regressor
- RandomizedSearchCV

</td>
<td width="50%" valign="top">

### 🖥️ Interactive application
- Streamlit input form
- Age-based model selection
- Separate model/scaler artifacts
- Instant prediction display

</td>
</tr>
</table>

## 🔄 How It Works

```mermaid
flowchart TD
    A["📊 premiums.xlsx"] --> B["Data cleaning & EDA"]
    B --> C["Feature engineering"]
    C --> D["Age-based segmentation"]
    D --> E{"Applicant age"}
    E -->|"Age ≤ 25"| F["Young dataset"]
    E -->|"Age > 25"| G["Rest dataset"]
    F --> H["Young model + scaler"]
    G --> I["Rest model + scaler"]
    H --> J["Streamlit prediction app"]
    I --> J
    J --> K["💰 Estimated annual premium"]
```

### Age-based model selection

| Applicant age | Segment | Model artifact | Scaler artifact |
|:---:|---|---|---|
| **25 or below** | Young | `model_young.joblib` | `scaler_young.joblib` |
| **Above 25** | Rest | `model_rest.joblib` | `scaler_rest.joblib` |

The prediction helper uses the same age threshold to select the scaler and prediction model.

## 📂 Dataset

The original `premiums.xlsx` dataset contains **50,000 records** and 13 columns.

| Feature | Description |
|---|---|
| `Age` | Applicant's age |
| `Gender` | Applicant gender |
| `Region` | Applicant's region |
| `Marital_status` | Marital status |
| `Number Of Dependants` | Number of dependants |
| `BMI_Category` | BMI category |
| `Smoking_Status` | Smoking category |
| `Employment_Status` | Employment category |
| `Income_Level` | Income band |
| `Income_Lakhs` | Annual income in lakhs |
| `Medical History` | Reported medical history |
| `Insurance_Plan` | Bronze, Silver or Gold |
| `Annual_Premium_Amount` | **Prediction target** |

### Dataset variants

| File | Purpose |
|---|---|
| `premiums.xlsx` | Original dataset |
| `premiums_young.xlsx` | Applicants aged 25 or below |
| `premiums_rest.xlsx` | Applicants above 25 |
| `premiums_young_with_gr.xlsx` | Young-group data with the additional `Genetical_Risk` feature |

## 🧪 Data Preparation & Feature Engineering

The notebooks explore the data with summary statistics, histograms, box plots, count plots, cross-tabulations and correlation analysis.

### Data preparation steps

1. Standardize column names.
2. Check for and remove rows with missing values.
3. Check for and remove duplicate records.
4. Convert negative dependant counts to absolute values.
5. Filter invalid age values above 100.
6. Apply a 99.9th-percentile threshold when handling extreme `Income_Lakhs` values.
7. Standardize inconsistent smoking-status labels.
8. Inspect numerical distributions and potential outliers.

### 🧬 Medical-history risk score

The prediction helper maps conditions to risk weights, sums the applicable scores, and normalizes the result to a 0–1 range.

| Medical condition | Risk score |
|---|:---:|
| Diabetes | 6 |
| Heart disease | 8 |
| High blood pressure | 6 |
| Thyroid | 5 |
| No disease / None | 0 |

The resulting feature is named `normalized_risk_score`.

### Other preprocessing

- **Categorical encoding:** One-hot encoding for nominal categories.
- **Insurance plan mapping:** Bronze = 1, Silver = 2, Gold = 3.
- **Income level:** Ordered numeric mapping during model preparation.
- **Scaling:** MinMaxScaler for selected numerical/ordinal columns.
- **Feature analysis:** Correlation and Variance Inflation Factor (VIF) analysis.

<details>
<summary><strong>About skewness and distribution analysis</strong></summary>

The uploaded notebooks include histogram and box-plot based distribution inspection. The code reviewed does not show an explicit skewness calculation or a Log, Box-Cox, or Yeo-Johnson transformation. This README therefore documents the distribution inspection and outlier handling that are present, without claiming an unverified skewness-correction step.

</details>

## 🤖 Model Experiments

The notebooks experiment with the following regression approaches:

| Algorithm | Experiment |
|---|---|
| Linear Regression | Baseline regression and young-segment model |
| Ridge Regression | Regularized linear regression |
| XGBoost Regressor | Tree-based regression |
| RandomizedSearchCV | Hyperparameter search for XGBoost |

The training notebooks use a **70/30 train-test split** with `random_state=10`. The XGBoost search explores estimator count, learning rate and maximum tree depth using 3-fold cross-validation.

### 📈 Results recorded in the notebooks

| Experiment | R² score | RMSE |
|---|---:|---:|
| Young — Linear Regression (`with_gr`) | **0.9887** | 292.80 |
| Young — XGBoost baseline (`with_gr`) | 0.9877 | 305.85 |
| Rest — XGBoost baseline (`with_gr`) | **0.9948** | 493.81 |

The rest-group XGBoost search reports a best cross-validation R² of approximately **0.9971**.

<details>
<summary><strong>Best XGBoost search parameters reported for the rest group</strong></summary>

```python
{
    "n_estimators": 50,
    "max_depth": 5,
    "learning_rate": 0.1
}
```

</details>

> **How to read these results:** R² and RMSE above are notebook experiment outputs. The cross-validation score is not the same as a held-out test score. Results are tied to the specific notebook experiments and should not be interpreted as a guarantee of performance on new or real-world data.

## 🖥️ Streamlit Application

The user interface is built with **Streamlit** in `main.py`.

### Inputs

| Input group | Fields |
|---|---|
| Personal | Age, gender, marital status, region |
| Financial | Income in lakhs, employment status |
| Insurance | Insurance plan, number of dependants |
| Health & lifestyle | BMI category, smoking status, medical history, genetical risk |

### Prediction flow

1. The user enters applicant details in the Streamlit form.
2. `main.py` passes the values to `prediction_helper.py`.
3. The helper encodes categorical values and calculates the normalized medical risk score.
4. The age-appropriate scaler transforms the selected input columns.
5. The age-appropriate model generates the prediction.
6. Streamlit displays the estimated health insurance cost.

## 🗂️ Repository Structure

The Python helper loads model files from the `artifacts/` directory. Keep these paths consistent when arranging the repository.

```text
ML_Premium_Prediction/
│
├── main.py
├── prediction_helper.py
├── requirements.txt
├── README.md
│
├── artifacts/
│   ├── model_young.joblib
│   ├── model_rest.joblib
│   ├── scaler_young.joblib
│   └── scaler_rest.joblib
│
├── data/
│   ├── premiums.xlsx
│   ├── premiums_young.xlsx
│   ├── premiums_rest.xlsx
│   └── premiums_young_with_gr.xlsx
│
└── notebooks/
    ├── data_segmentation.ipynb
    ├── ml_premium_prediction.ipynb
    ├── ml_premium_prediction_young.ipynb
    ├── ml_premium_prediction_rest.ipynb
    ├── ml_premium_prediction_young_with_gr.ipynb
    └── ml_premium_prediction_rest_with_gr.ipynb
```

*Adjust this example to match the actual folder layout in your GitHub repository.*

## 🚀 Run the Application

### 1. Clone the repository

```bash
git clone https://github.com/Aryan07CH/ML_Premium_Prediction.git
cd ML_Premium_Prediction
```

If your repository has a different name, replace the URL and directory accordingly.

### 2. Create a virtual environment

```bash
python -m venv venv
```

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify model artifacts

Make sure the following files are present inside `artifacts/`:

```text
model_young.joblib
model_rest.joblib
scaler_young.joblib
scaler_rest.joblib
```

### 5. Launch Streamlit

```bash
streamlit run main.py
```

Open the local URL shown in your terminal to use the application.

## 📦 Dependencies

The supplied `requirements.txt` pins these packages:

| Package | Version |
|---|---:|
| scikit-learn | 1.6.1 |
| Streamlit | 1.43.2 |
| XGBoost | 3.0.0 |
| Joblib | 1.4.2 |
| Pandas | 2.2.3 |
| NumPy | 2.2.4 |

> **Compatibility note:** Serialized scikit-learn and XGBoost models can be version-sensitive. Use compatible package versions when loading the saved artifacts.

## 🔭 Future Improvements

- Add explicit skewness measurement and evaluate transformations where justified by the data.
- Compare models consistently using the same held-out test split.
- Report MAE, RMSE and R² for both age segments.
- Use a reproducible preprocessing pipeline to align training and inference transformations.
- Add automated input validation and prediction tests.
- Deploy the Streamlit application.

## ⚠️ Limitations

- Predictions depend on the quality and coverage of the training dataset.
- The output is an estimate, not an official insurance quotation.
- The repository contains multiple experimental notebook variants; reported metrics belong to the specific experiments shown above.
- Model artifacts may require compatible dependency versions.

## 👨‍💻 Author

<div align="center">

### Aryan Chogale

[![GitHub](https://img.shields.io/badge/GitHub-Aryan07CH-181717?style=for-the-badge&logo=github)](https://github.com/Aryan07CH)

**If you find this project interesting, consider giving the repository a ⭐**

</div>
