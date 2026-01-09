🌳 Task-03: Customer Purchase Prediction using Decision Tree
🎯 Objective

The objective of this task is to build a Decision Tree Classifier to predict whether a customer will purchase a product or service based on their demographic and behavioral data, and to understand the factors influencing customer decisions.

🏦 Dataset

Dataset Used: Bank Marketing Dataset (UCI Machine Learning Repository)

File: bank.csv

Description: The dataset contains customer demographic details, financial information, and marketing campaign data used to predict deposit subscription behavior.

🛠️ Tools & Technologies

🐍 Python

🧮 Pandas & NumPy

🌳 Scikit-learn

📊 Matplotlib / Seaborn (optional)

🧹 Data Preprocessing

The following preprocessing steps were performed:

Handled categorical variables using label encoding

Prepared numerical and categorical features for modeling

Separated input features and target variable

Split data into training and testing sets

🧠 Model Building

A Decision Tree Classifier was implemented with:

Entropy as the splitting criterion

Controlled tree depth to avoid overfitting

Training on labeled customer data

📈 Model Evaluation

The model performance was evaluated using:

Accuracy Score

Confusion Matrix

Precision, Recall, and F1-score

🔍 Key Insights

Campaign-related features such as call duration strongly influenced predictions

Customer financial status played an important role in purchase decisions

Decision Trees provided clear and interpretable decision rules

✅ Conclusion 🏁

This task demonstrates the practical application of supervised machine learning for customer behavior prediction. The Decision Tree model effectively learned patterns from real-world marketing data and provided valuable insights for targeted marketing strategies.
