<div align="center">🩺 Health Insurance Premium Predictor
A machine learning application for estimating health insurance premiums
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-189A52?style=for-the-badge" alt="XGBoost">
</p>
Overview · Workflow · Results · Installation
</div>📌 Overview
The Health Insurance Premium Predictor estimates an applicant's annual health insurance premium using personal, financial, lifestyle and medical-history information.

The project includes data analysis and preprocessing, medical-history risk scoring, age-based dataset segmentation, regression model experiments, and a Streamlit interface for interactive predictions.
✨ Key Features
- Exploratory Data Analysis (EDA) and data cleaning
- Feature engineering with a normalized medical-history risk score
- Separate prediction models for two age groups
- Regression experiments using Linear Regression, Ridge and XGBoost
- Feature scaling and categorical encoding
- Interactive premium prediction using Streamlit
🔄 Workflow
```mermaid
flowchart TD
    A["Premium Dataset"] --> B["Data Cleaning & EDA"]
    B --> C["Feature Engineering"]
    C --> D["Age-Based Segmentation"]
    D --> E{"Applicant Age"}
    E -->|"≤ 25"| F["Young Model + Scaler"]
    E -->|"> 25"| G["Rest Model + Scaler"]
    F --> H["Streamlit Application"]
    G --> H
    H --> I["Predicted Annual Premium"]
```
Age group	Model artifact	Scaler artifact
Age ≤ 25	model_young.joblib	scaler_young.joblib
Age > 25	model_rest.joblib	scaler_rest.joblib


📊 Dataset
The original premiums.xlsx dataset contains 50,000 records and 13 columns.
Feature group	Fields
Personal	Age, Gender, Region, Marital Status
Financial	Income Level, Income in Lakhs
Insurance	Insurance Plan, Number of Dependants
Health & lifestyle	BMI Category, Smoking Status, Medical History
Target	Annual_Premium_Amount


🧪 Data Preparation & Feature Engineering
The notebooks cover:
- Missing-value and duplicate checks
- Handling invalid age and dependant values
- Income outlier analysis using a 99.9th-percentile threshold
- Standardization of inconsistent smoking-status labels
- Categorical encoding and MinMax scaling
- Correlation and Variance Inflation Factor (VIF) analysis
Medical-history risk score
Medical conditions are assigned risk weights and combined into a normalized score (normalized_risk_score).
Condition	Score
Diabetes	6
Heart disease	8
High blood pressure	6
Thyroid	5
No disease / None	0


Distribution note: The notebooks include histogram and box-plot analysis. The reviewed code does not show an explicit skewness calculation or Log, Box-Cox, or Yeo-Johnson transformation, so no such transformation is claimed here.

🤖 Model Results
The notebooks experiment with Linear Regression, Ridge Regression and XGBoost Regressor. The training workflow uses a 70/30 train-test split (random_state=10) and explores XGBoost hyperparameters with RandomizedSearchCV and 3-fold cross-validation.
Experiment	R² score	RMSE
Young — Linear Regression (with_gr)	0.9887	292.80
Young — XGBoost (with_gr)	0.9877	305.85
Rest — XGBoost (with_gr)	0.9948	493.81


The rest-group XGBoost search reports a best cross-validation R² of approximately 0.9971.

These are results recorded in the notebooks. Cross-validation and held-out test results are different measures; performance on new data may vary.
🖥️ Streamlit Application
The application is built with main.py. Users provide:
- Age, gender, marital status and region
- Income and number of dependants
- Insurance plan and employment status
- BMI category and smoking status
- Medical history and genetical risk
When Predict is selected, prediction_helper.py preprocesses the inputs, selects the age-specific scaler and model, and returns the estimated premium.
🗂️ Project Structure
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
│   └── premiums*.xlsx
│
└── notebooks/
    ├── data_segmentation.ipynb
    ├── ml_premium_prediction.ipynb
    ├── ml_premium_prediction_young.ipynb
    ├── ml_premium_prediction_rest.ipynb
    ├── ml_premium_prediction_young_with_gr.ipynb
    └── ml_premium_prediction_rest_with_gr.ipynb
Keep the model and scaler files inside artifacts/, as referenced by prediction_helper.py. Adjust the example data/notebook paths to match your repository.
🚀 Run Locally
1. Clone the repository
git clone https://github.com/Aryan07CH/ML_Premium_Prediction.git
cd ML_Premium_Prediction
2. Create and activate a virtual environment
python -m venv venv
Windows:
venv\Scripts\activate
macOS / Linux:
source venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Run the application
streamlit run main.py
Make sure the four model and scaler files are available in the artifacts/ directory before starting the app.
📦 Tech Stack
- Language: Python
- App: Streamlit
- Data processing: Pandas, NumPy
- Machine learning: Scikit-learn, XGBoost
- Model persistence: Joblib
- Development: Jupyter Notebook
🔭 Future Improvements
- Add explicit skewness measurement and evaluate suitable transformations.
- Compare models using consistent held-out test data.
- Add automated input validation and prediction tests.
- Deploy the Streamlit application.
👨‍💻 Author
Aryan Chogale

<div align="center">If you find this project useful, consider giving it a ⭐
</div>
