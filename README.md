# Student Performance Prediction

Predicting whether a student will pass or fail a maths course using machine learning.

## Steps
1. **Get data:** UCI Student Performance dataset (395 students)
2. **Transform:** created a pass column (G3 of 10 or more out of 20)
3. **Clean:** checked for missing values and duplicates (none found)
4. **Load:** selected 5 features and split the data 80/20
5. **Model:** Logistic Regression
6. **Predict:** tested with a new student

## Result
Accuracy: **87.34%** on 79 test students

Features: study time, past failures, absences and two earlier exam marks (G1, G2). The earlier marks make prediction much easier.

## Tools Used
Python, pandas, scikit-learn, Google Colab

## Data Source
https://archive.ics.uci.edu/dataset/320/student+performance
