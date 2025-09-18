# Student_Score_Prediction
This project focuses on predicting students’ exam scores using machine learning techniques. The goal is to understand how different academic, personal, and social factors contribute to performance and to build models that can provide accurate score estimations.


📌 Project Overview

The dataset includes both numerical and categorical variables such as:

Study hours

Motivation level

Family income

Parental involvement

Peer influence

Access to resources

The goal is to analyze these factors, build predictive models, and evaluate their performance.

⚙️ Workflow

Data Exploration

Inspect dataset (shape, info, missing values)

Analyze distributions and correlations

Data Preprocessing

Handle missing values

Encode categorical variables

Scale features

Train/test split

Modeling

Linear Regression (baseline model)

Polynomial Regression (improved performance)

Experiments

Feature selection (removing low-impact features)

Interaction terms (e.g., Hours Studied × Motivation Level)

Evaluation

Mean Squared Error (MSE)

Mean Absolute Error (MAE)

R² Score

📊 Results

Linear Regression: Strong baseline for predicting exam scores.

Polynomial Regression & Feature Experiments: Improved accuracy in some scenarios.

Visualizations: Show clear relationships between study hours, motivation, and exam performance.

🛠️ Technologies Used

Python 3

Pandas, NumPy – Data handling

Matplotlib, Seaborn – Visualization

Scikit-learn – Machine learning models

🚀 How to Run

Clone the repository

git clone https://github.com/YourUsername/Student-Score-Prediction.git
cd Student-Score-Prediction


Install dependencies

pip install -r requirements.txt


Run the notebook

jupyter notebook Student_Score_Prediction.ipynb

📌 Future Improvements

Explore additional ML models (Random Forest, Gradient Boosting).

Perform hyperparameter tuning.

Deploy as a simple web app (Flask/Streamlit).

📜 License

This project is open-source and available under the MIT License.
