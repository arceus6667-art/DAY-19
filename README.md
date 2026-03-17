🚀 Employee Churn Prediction using XGBoost

Predicting whether an employee will leave a company is a critical problem in HR analytics.
This project builds a Machine Learning model to identify employees at risk of leaving, helping organizations take proactive actions.

📌 Problem Statement

Employee attrition leads to increased costs, reduced productivity, and loss of talent.

The goal of this project is to:
✔ Analyze employee data
✔ Identify patterns behind attrition
✔ Build a predictive model to classify whether an employee will leave

📊 Exploratory Data Analysis (EDA)

Performed in-depth analysis to understand the dataset:

Histograms for distribution analysis

Scatter plots for relationships between variables

Boxplots for outlier detection

Heatmap for feature correlation

Barplots for categorical insights

⚙️ Model Building

Data Cleaning & Preprocessing

Label Encoding for categorical variables

Train-Test Split

Model Used: XGBoost Classifier

Hyperparameter Tuning using GridSearchCV / RandomizedSearchCV

📈 Model Evaluation

Accuracy Score

Classification Report

ROC-AUC Curve

Confusion Matrix

📊 Interactive Visualizations

ROC Curve using Plotly

Confusion Matrix Heatmap

Feature Importance Graph

🔍 Key Insights

Employees with lower tenure are more likely to leave

Salary and job role impact attrition

Certain departments show higher churn

Employee satisfaction plays a major role

🛠 Tech Stack

Python

Pandas

NumPy

Matplotlib

Seaborn

Plotly

XGBoost

Scikit-learn

📁 Project Structure
├── employee_churn_200k.csv
├── churn_model.ipynb
├── README.md
🚀 How to Run
pip install pandas numpy matplotlib seaborn plotly scikit-learn xgboost
jupyter notebook

Open the notebook and run all cells.

🎯 Future Improvements

SHAP explainability for deeper insights

Deployment using Streamlit

Real-time prediction system

Advanced feature engineering

🤝 Contributing

Contributions are welcome!
Feel free to fork the repo and improve the project.

⭐ Support

If you found this project helpful, consider giving it a ⭐

🔥 Part of my #50DaysOfMachineLearning challenge — building real-world ML projects daily.
