Amazon Alexa Sentiment Analysis

Overview

    This project performs sentiment analysis on Amazon Alexa customer reviews using machine learning models. It includes data preprocessing, exploratory data analysis (EDA), feature extraction, model training, evaluation, and visualization.

    We compare multiple classifiers such as Random Forest, Decision Tree, and XGBoost, and choose the best performing model for deployment.

Dataset

     Source: Provided TSV file (amazon_alexa.tsv) containing verified reviews, ratings, feedback, and product variation.

Columns:

     verified_reviews – Text of customer reviews

     rating – Numeric rating (1–5)

     feedback – Binary sentiment label (0 = negative, 1 = positive)

     variation – Product variation

     Missing values: Dropped during preprocessing.

Requirements

    Python 3.x

Libraries:

     pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, wordcloud, nltk, pickle


Setup

    Mount Google Drive in Colab
    Load datase
    Data Preprocessin
    Exploratory Data Analysis (EDA)
    Feature Extraction
    Train-Test Split

Models and Evaluation

       1. Random Forest Classifier
       2. XGBoost Classifier
       3. Decision Tree Classifier

Key Observations

       Positive reviews dominate (~91.87%), negative reviews ~8.13%.

       Reviews with rating ≤2 generally have negative feedback; rating ≥3 is mostly positive.

      XGBoost provides better generalization with minimal overfitting.

Future Work

     Use TF-IDF or word embeddings for feature extraction.

      Handle class imbalance using oversampling/undersampling.

     Deploy as a web app using Flask or Streamlit for live sentiment predictions.
