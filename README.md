# 📊 Sales Effectiveness – Lead Category Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on improving sales effectiveness by predicting the potential of sales leads using Machine Learning techniques.

The project is based on **FicZon Inc.**, an IT solutions provider experiencing a decline in sales due to increasing market competition. Since sales performance depends heavily on lead quality, manually categorizing leads can be time-consuming and inefficient.

To address this problem, Machine Learning classification models are developed to categorize leads into:

- **High Potential** – Leads with a higher possibility of conversion.
- **Low Potential** – Leads with a lower possibility of conversion.

The objective is to help sales teams prioritize promising leads, reduce manual effort, and make data-driven decisions.

## 🎯 Project Objectives

- Analyze sales lead data to identify patterns and trends.
- Perform Exploratory Data Analysis (EDA) to understand lead characteristics.
- Handle missing values and prepare data for Machine Learning.
- Build classification models to predict lead categories.
- Compare model performance using evaluation metrics.
- Identify important features influencing lead categorization.
- Provide actionable business insights to improve sales effectiveness.

## 📂 Dataset Information

| Description | Details |
|---|---|
| Client | FicZon Inc. |
| Dataset Source | MySQL Database |
| Database | project_sales |
| Table | data |
| Total Records | 7,422 |
| Total Columns | 9 |
| Problem Type | Binary Classification |
| Target Variable | Lead_Category |

The target variable `Lead_Category` is derived from the existing `Status` column.

## 🛠️ Technologies & Libraries Used

**Programming Language**
- Python

**Data Manipulation**
- Pandas
- NumPy

**Data Visualization**
- Matplotlib
- Seaborn

**Machine Learning**
- Scikit-learn

**Database Connectivity**
- MySQL
- mysql-connector-python

**Development Environment**
- Jupyter Notebook

## 🔄 Project Workflow

1. **Database Connectivity:** Connected to the MySQL database and retrieved sales lead data.

2. **Data Understanding:** Examined dataset dimensions, data types, statistical summaries, missing values, and duplicate records.

3. **Data Cleaning:** Handled missing values, checked inconsistencies, and prepared the dataset for analysis.

4. **Target Variable Creation:** Created `Lead_Category` from the `Status` column to classify leads into High Potential and Low Potential.

5. **Exploratory Data Analysis (EDA):** Analyzed lead distribution across sources, locations, sales agents, delivery modes, and other available attributes.

6. **Feature Engineering:** Grouped rare categorical values to reduce high-cardinality issues and prepared relevant features.

7. **Data Preprocessing:** Applied label encoding, one-hot encoding, train-test splitting, and feature scaling where required.

8. **Model Building:** Developed multiple Machine Learning classification models.

9. **Hyperparameter Tuning:** Used GridSearchCV to optimize Random Forest parameters.

10. **Model Evaluation:** Compared models using Accuracy, Precision, Recall, F1-Score, ROC-AUC, and confusion matrix analysis.

11. **Business Insights:** Identified important factors influencing lead quality and explored how predictions can support sales teams.

## 🤖 Machine Learning Algorithms Implemented

The following classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbours (KNN)
5. Gradient Boosting Classifier

**Additional Model Improvements:**
- Random Forest Hyperparameter Tuning using GridSearchCV.
- Soft Voting Ensemble combining Random Forest, Gradient Boosting, and Decision Tree.
- Feature Selection using SelectFromModel.
- Stratified 5-Fold Cross-Validation for model validation.
- Overfitting analysis using training and testing performance.

## 📈 Model Evaluation Metrics

The models were evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall correct predictions. |
| Precision | Measures how many predicted positive leads are actually positive. |
| Recall | Measures how many actual positive leads are correctly identified. |
| F1-Score | Balances Precision and Recall. |
| Confusion Matrix | Shows correct and incorrect classifications. |
| ROC-AUC | Measures the model's ability to distinguish between the two lead categories. |

## 💡 Key Business Insights

- **Lead Prioritization:** Machine Learning predictions can help sales agents focus on High Potential leads.

- **Channel Effectiveness:** Lead sources and delivery modes provide useful information about lead quality.

- **Sales Agent Performance:** Sales agent-related patterns can contribute to understanding differences in lead outcomes.

- **Location-Based Analysis:** Geographic patterns can help identify variations in lead quality.

- **Improved Sales Efficiency:** Automated lead categorization can reduce manual assessment and support faster decision-making.

## ⚠️ Challenges Faced

- Handling missing values across multiple columns.
- Creating the target variable from the existing Status column.
- Managing high-cardinality categorical features.
- Avoiding target leakage during feature preparation.
- Handling class imbalance during classification.
- Preventing overfitting through model regularization and validation.
- Maintaining secure database credential handling.

## 🚀 Future Improvements

- Deploy the best-performing model using Flask or FastAPI.
- Develop a simple interface for predicting lead categories.
- Integrate predictions into a sales management workflow.
- Monitor model performance and data drift.
- Retrain the model periodically using new lead data.
- Validate lead categorization rules with the sales team.

## 📁 Project Structure

```text
PRCL-0019-Sales-Effectiveness/
│
├── PRCL_0019_Sales_Effectiveness.ipynb
│
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/ReddyLeelaGude/PRCL-0019-Sales-Effectiveness-Lead-Category-Prediction-Using-Machine-Learning.git
```

**2. Navigate to the project directory**

```bash
cd PRCL-0019-Sales-Effectiveness-Lead-Category-Prediction-Using-Machine-Learning
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn mysql-connector-python
```

**4. Run the Jupyter Notebook**

```bash
jupyter notebook
```

Open `PRCL_0019_Sales_Effectiveness.ipynb` and execute the cells.

**Note:** Running the complete notebook requires access to the project's MySQL database and valid database credentials. Credentials should be entered securely at runtime and should never be committed to GitHub.

## 👩‍💻 Author

**Gude Reddy Leela**

B.Tech – Computer Science and Engineering (Data Science)

GitHub: [ReddyLeelaGude](https://github.com/ReddyLeelaGude)

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.
