📉 Telco Customer Churn Prediction (Supervised Classification)
🚀 Project Overview
This project focuses on developing a robust classification model to identify telecommunications customers who are at a high risk of churning (canceling their service). The model provides the company with a critical early warning system, allowing for proactive, targeted retention strategies before the customer is lost.

💡 Key Business Challenge
The primary business objective was to minimize revenue loss due to customer attrition. The project prioritized maximizing the model’s F1-Score and Recall on the positive (Churn) class, which is vital for ensuring high-risk customers are identified for intervention.

🛠️ Skills and Technologies
Core Concepts: Supervised Classification, Model Comparison, Handling Missing Data, One-Hot Encoding

Models Compared: Logistic Regression, Decision Tree, Random Forest, Support Vector Machines (SVM), K-Nearest Neighbors

Libraries: Python, Pandas, Scikit-learn (sklearn), NumPy

Dataset: Telco Customer Churn Dataset (from Kaggle)

📊 Methodology and Modeling
Data Preprocessing: The customerID column was dropped. Missing values in TotalCharges were imputed using the median to maintain data integrity.

Feature Engineering: Categorical features (such as contract type, payment method, and service subscriptions) were converted to a numerical format using One-Hot Encoding (pd.get_dummies).

Model Selection: Five different classification algorithms were trained and evaluated on the test set. Logistic Regression was selected as the final model due to its optimal balance of predictive performance and model stability.

Evaluation: Performance was thoroughly assessed using the Classification Report, focusing on Recall to measure the model's ability to catch potential churners.

✨ Project Results
The Logistic Regression model demonstrated the strongest predictive capabilities across the evaluated algorithms, proving its suitability for a production environment:

Metric

Result (Logistic Regression)

Accuracy

0.82

Recall (Churn Class)

0.55

F1 Score

0.62

The high Accuracy (82%) confirms the model's overall reliability, while the F1-Score of 0.62 demonstrates the effectiveness of the model in balancing precision and recall for the critical churn class.

📂 Repository Structure
Telco_Churn_Prediction.ipynb: The main notebook containing all data cleaning, feature engineering, modeling, and evaluation steps.

Customer-churn.csv: The dataset used for the project.

README.md: Project documentation.