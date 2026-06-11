# Amazon Customer Review Sentiment Analysis

## Project Overview
This project performs sentiment analysis on Amazon customer reviews using Natural Language Processing (NLP) and Machine Learning techniques. The objective is to automatically classify customer reviews as positive or negative based on review text.

## Dataset
- Dataset: Amazon Customer Reviews Dataset
- Features:
  - Review Text
  - Sentiment Label
- Target Variable:
  - Positive (1)
  - Negative (0)

## Project Workflow

### 1. Data Preprocessing
- Handling missing values
- Text cleaning
- Lowercasing
- Removing punctuation
- Removing stopwords
- Lemmatization

### 2. Exploratory Data Analysis (EDA)
- Sentiment distribution analysis
- Review length analysis
- Word frequency visualization
- Positive and Negative Word Clouds

### 3. Feature Engineering
- TF-IDF Vectorization
- Conversion of text data into numerical representations

### 4. Model Building
Implemented and compared:
- Logistic Regression
- Multinomial Naive Bayes
- Random Forest Classifier

### 5. Model Evaluation
Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- WordCloud
- Scikit-Learn

## Key Learnings
- Text preprocessing techniques for NLP
- Feature extraction using TF-IDF
- Classification model comparison
- Evaluation of machine learning models on textual data

## Future Improvements
- Hyperparameter tuning
- Deep learning models (LSTM, GRU)
- Transformer-based models (BERT)
- Deployment using Streamlit or Flask
