🧠 Fake Job Detection using Machine Learning
📘 Overview

With the increasing use of online job portals, fake job postings have become a significant threat, leading to scams and data theft. This project aims to detect fraudulent job advertisements using machine learning techniques.
We perform comparative analysis of Naive Bayes and Support Vector Machine (SVM) classifiers on a publicly available dataset to identify which model achieves the highest accuracy in classifying real and fake job listings.

🎯 Objective

To develop a machine learning model that classifies job postings as real or fake.

To compare the performance of Naive Bayes and SVM algorithms.

To contribute toward safer online job application systems by identifying fraudulent listings automatically.

⚙️ Methodology

Data Preprocessing

Handled missing values and removed redundant fields.

Combined key textual columns (title, description, company profile) into a single corpus.

Cleaned text data by removing punctuation, special characters, and stopwords.

Feature Extraction

Applied TF-IDF (Term Frequency–Inverse Document Frequency) to convert text into numerical vectors.

Model Training & Evaluation

Split dataset into 80% training and 20% testing.

Trained and evaluated two models:

Naive Bayes (NB) – simple, fast, and interpretable.

Support Vector Machine (SVM) – highly accurate for complex, high-dimensional data.

Performance measured using accuracy, precision, recall, F1-score, and confusion matrix.

📊 Results
Model	Accuracy	Remarks
Naive Bayes	~94%	Fast but less effective on complex data
SVM	98.4%	Superior performance with better precision and recall

Key Observations:

Real job posts typically contain more detailed descriptions.

Fake job posts often use vague or repetitive terms (e.g., “work from home”, “earn fast”).

Visualizations such as pie charts, bar graphs, and word clouds provide insight into class distributions and feature importance.
