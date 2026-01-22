🎓 Student Performance Indicator

End-to-End Machine Learning Project

📌 Project Overview

The Student Performance Indicator project analyzes how different factors affect students’ academic performance in Math, Reading, and Writing.

This is a complete end-to-end Machine Learning project, including:

Data analysis

Feature engineering

Model training & evaluation

Modular project structure

Deployment-ready Flask app

🎯 Problem Statement

To understand how a student’s academic performance is influenced by:

Gender

Race/Ethnicity

Parental level of education

Lunch type

Test preparation course

🧠 ML Project Life Cycle Followed

Understanding the problem statement

Data collection

Data validation & checks

Exploratory Data Analysis (EDA)

Feature engineering

Model training

Model selection

Deployment using Flask

📂 Dataset Information

Source: Kaggle
https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

Rows: 1000

Columns: 8

🧪 Tech Stack & Tools

Language: Python

Libraries:

NumPy

Pandas

Matplotlib

Seaborn

Scikit-Learn

CatBoost

Backend: Flask

Deployment: Heroku (via Procfile)

🗂️ Project Structure
MACHINE-LEARNING-PROJECT/
│
├── .ebextensions/        # Deployment configuration (AWS/Elastic Beanstalk)
├── .vscode/              # VS Code settings
│
├── artifacts/            # Saved models, preprocessors
├── catboost_info/        # CatBoost training logs
├── logs/                 # Application & training logs
│
├── notebook/             # Jupyter notebooks (EDA & experiments)
│
├── src/                  # Core ML pipeline
│   ├── components/       # Data ingestion, transformation, model trainer
│   ├── pipeline/         # Training & prediction pipelines
│   ├── exception.py      # Custom exception handling
│   ├── logger.py         # Logging configuration
│   └── utils.py          # Utility functions
│
├── templates/            # HTML files for Flask UI
│
├── app.py                # Flask application entry point
├── setup.py              # Project packaging
├── requirements.txt      # Dependencies
├── Procfile              # Heroku deployment config
├── .gitignore
└── README.md

⚙️ Data Checks Performed

✔ Missing value check

✔ Duplicate check

✔ Data type validation

✔ Unique value count

✔ Statistical summary

Result: Dataset is clean with no missing or duplicate values.

🧩 Feature Engineering

Total Score = Math + Reading + Writing

Average Score = Total Score / 3

📊 Exploratory Data Analysis (EDA)

EDA includes:

Score distributions (Histogram & KDE)

Gender-wise performance

Lunch & test preparation impact

Parental education analysis

Race/Ethnicity performance comparison

Outlier detection

Pair plots for correlation analysis

🔍 Key Insights

Female students perform better overall

Male students score higher in Math

Standard lunch significantly improves performance

Test preparation course boosts scores in all subjects

Group E students perform best, Group A lowest

Math is the weakest subject overall

Scores are positively correlated

🤖 Model Training

Multiple regression models were trained

CatBoost was used for handling categorical features efficiently

Best-performing model saved in artifacts/ directory

🌐 Web Application

Built using Flask

User inputs student details

Predicts expected performance score

Ready for cloud deployment

🚀 How to Run the Project
# Clone the repository
git clone <repo-url>

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the Flask app
python app.py

📈 Future Enhancements

Add more ML models

Improve UI using Bootstrap

Add model monitoring

Dockerize the application

CI/CD pipeline integration

👤 Author

Bhuwan Thapa
Machine Learning | Full Stack Java | Data Science Enthusiast