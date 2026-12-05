# 🩺 Diabetes Prediction Using Machine Learning

### An Intelligent Healthcare Prediction System Using Machine Learning Algorithms

## 📌 Overview

Diabetes Prediction Using Machine Learning is a healthcare-focused machine learning project developed to predict the likelihood of diabetes based on patient health-related attributes.

The project applies data preprocessing, exploratory data analysis (EDA), feature engineering, statistical analysis, and multiple machine learning algorithms to identify patterns associated with diabetes.

It explores ensemble learning techniques to improve predictive performance and uses Explainable AI (SHAP) to understand the influence of different features on model predictions.

The primary goal is to demonstrate how machine learning can contribute to early diabetes risk assessment and data-driven healthcare research.

---

## 🎯 Project Objectives

- Develop a machine learning model for diabetes prediction.
- Analyze patient health data using statistical techniques.
- Perform Exploratory Data Analysis (EDA).
- Handle missing values, invalid observations, and outliers.
- Apply feature engineering and feature scaling.
- Train and compare multiple machine learning algorithms.
- Address class imbalance using SMOTE.
- Evaluate model performance using classification metrics.
- Apply Explainable AI techniques to interpret model predictions.

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and evaluation |
| LightGBM | Gradient boosting |
| Imbalanced-learn | Handling class imbalance using SMOTE |
| SHAP | Explainable Artificial Intelligence |
| Statsmodels | Statistical analysis |
| Google Colab | Development environment |

---

## 🤖 Machine Learning Algorithms

The project explores and compares multiple machine learning algorithms:

1. **Logistic Regression** – Used for binary classification.
2. **K-Nearest Neighbors (KNN)** – Predicts outcomes based on neighboring observations.
3. **Decision Tree** – Uses decision rules to classify data.
4. **Random Forest** – Combines multiple decision trees to improve prediction.
5. **Support Vector Machine (SVM)** – Identifies an optimal decision boundary.
6. **Gradient Boosting** – Builds an ensemble of sequentially trained models.
7. **LightGBM** – Uses an efficient gradient boosting framework.
8. **Soft Voting Ensemble** – Combines predictions from Random Forest, Gradient Boosting, and LightGBM.

---

## 📊 Dataset Description

The project uses a diabetes dataset containing patient health information.

The dataset includes the following attributes:

| Feature | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Skin fold thickness |
| Insulin | Insulin level |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes-related family history score |
| Age | Patient's age |
| Outcome | Diabetes classification (0 or 1) |

**Target Variable:**
- `0` – Non-Diabetic
- `1` – Diabetic

---

## ⚙️ Project Workflow

### 1. Data Collection
Loaded the diabetes dataset using Pandas for further analysis and model development.

### 2. Exploratory Data Analysis (EDA)
Performed statistical analysis and visualizations to understand:
- Feature distributions.
- Diabetes outcome distribution.
- Correlation between variables.
- Histograms and box plots.
- Relationships between health attributes.

### 3. Data Preprocessing
Applied preprocessing techniques to improve data quality:
- Handling missing values.
- Replacing invalid zero values with NaN.
- Median imputation.
- Removing features with excessive missing values in selected experiments.
- Outlier detection using Local Outlier Factor (LOF).

### 4. Feature Engineering
Created additional features to capture relationships between health attributes, including:
- Glucose × Age.
- BMI × Blood Pressure.
- Pregnancies / (Age + 1).
- BMI categorization.
- Glucose categorization.

### 5. Feature Encoding and Scaling
- Applied One-Hot Encoding to categorical features.
- Used RobustScaler and StandardScaler in different experiments.
- Prepared numerical features for machine learning models.

### 6. Model Training and Optimization
Trained multiple classification algorithms and explored hyperparameter tuning using GridSearchCV.

### 7. Handling Class Imbalance
Applied SMOTE (Synthetic Minority Over-sampling Technique) to balance the training data and improve minority-class representation.

### 8. Ensemble Learning
Developed a Soft Voting Ensemble combining:
- Random Forest
- Gradient Boosting
- LightGBM

### 9. Explainable AI
Integrated SHAP (SHapley Additive exPlanations) to analyze feature importance and understand how different input features influence predictions.

---

## 📈 Model Evaluation Metrics

The project uses multiple evaluation metrics to analyze model performance:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall correct predictions |
| Precision | Measures how many positive predictions are correct |
| Recall | Measures how many actual positive cases are identified |
| F1-Score | Balances precision and recall |
| Confusion Matrix | Shows correct and incorrect classifications |
| ROC-AUC | Measures the model's ability to distinguish between classes |

Additional experiments explore:
- Stratified Cross-Validation.
- ROC Curve.
- Precision-Recall Curve.
- Calibration Curve.
- Feature Importance.
- Execution Time vs Accuracy.

---

## 🔍 Explainable AI (SHAP)

The project incorporates SHAP to improve model interpretability.

SHAP helps identify:
- Which features contribute most to predictions.
- How individual features influence model output.
- The overall importance of different patient attributes.

This makes the prediction process more interpretable rather than treating the model as a complete black box.

---

## 📁 Project Structure

```text
Diabetes-Prediction-Using-Machine-Learning/
│
├── Diabetes_prediction_using_machine_learning.ipynb
│
├── diabetes.csv
│
├── README.md
│
└── requirements.txt
```

*Note: Include the dataset and requirements file in your repository if you are permitted to redistribute the dataset.*

---

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/diabetes-prediction-using-machine-learning.git
```

### Step 2: Navigate to the Project Directory

```bash
cd diabetes-prediction-using-machine-learning
```

### Step 3: Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn lightgbm imbalanced-learn shap statsmodels
```

### Step 4: Run the Notebook

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, upload the notebook to Google Colab.

### Step 5: Load the Dataset

Ensure that `diabetes.csv` is available at the expected location before executing the notebook.

---

## 🔮 Future Scope

The project can be extended through:

- Development of an interactive web application.
- Integration of real-time patient data.
- Further optimization of machine learning algorithms.
- Integration of additional healthcare datasets.
- Improved model explainability.
- Cloud-based deployment.
- Development of a user-friendly diabetes risk assessment platform.

---

## ⚠️ Disclaimer

This project is developed for educational and research purposes only.

The predictions generated by this system should not be considered a medical diagnosis or a substitute for professional healthcare advice.

---

## 👩‍💻 Author

**Sanjana Ganguli**

B.Tech Student | Machine Learning | Artificial Intelligence | Python



---

### ⭐ If you find this project interesting, consider giving the repository a star!
