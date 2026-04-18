📧 Spam Email Detection using Machine Learning
📌 Project Overview

This project focuses on building a Machine Learning model to classify messages as Spam or Not Spam (Ham) using Natural Language Processing (NLP) techniques.

The system processes text messages, converts them into numerical form using TF-IDF vectorization, and applies Logistic Regression to accurately predict whether a message is spam.

This project was developed as part of an online internship assignment to demonstrate practical implementation of machine learning for real-world problems.

🎯 Objectives
Build a machine learning model to detect spam messages
Apply text preprocessing techniques
Convert text data into numerical features
Train and evaluate a classification model
Predict spam messages from new input text
🧠 Technologies Used
Python
Pandas
NumPy
Scikit-learn
TF-IDF Vectorization
Logistic Regression
Jupyter Notebook
📂 Dataset Information

The dataset used in this project contains labeled SMS/email messages classified as:

Spam → Unwanted promotional or malicious messages
Ham → Legitimate messages

Dataset Source:
SMS Spam Collection Dataset

Dataset Features:

label → Spam or Ham
message → Message content
⚙️ Project Workflow
Import Libraries
Load required Python libraries
Load Dataset
Read dataset using Pandas
Data Preprocessing
Convert labels:
Ham → 0
Spam → 1
Split Dataset
Train-Test split (80% training, 20% testing)
Feature Extraction
Apply TF-IDF Vectorization
Model Training
Use Logistic Regression
Model Evaluation
Calculate:
Accuracy Score
Classification Report
Prediction
Test model using sample email text
📊 Model Used
Logistic Regression

Logistic Regression is used for binary classification problems and performs well in text classification tasks.

Why Logistic Regression?

Simple and efficient
Works well with TF-IDF features
Provides good baseline performance
📈 Output Example

Example Input:

"You have won a free lottery. Click now to claim prize"

Example Output:

Spam
🧪 How to Run the Project
Step 1 — Clone Repository
git clone https://github.com/your-username/spam-email-detection.git
cd spam-email-detection
Step 2 — Install Dependencies
pip install pandas numpy scikit-learn
Step 3 — Run Notebook
jupyter notebook

Open:

Assignment_Intern.ipynb

Run all cells.
