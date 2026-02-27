# Project Proposal

### Student names:
    Torstein Hauge Fossnes, Anders Bekkevard

### What’s the task (Tentative title):
    Stock Prediction from Sentiment Analysis of Tweets
        - Investigate whether sentiment extracted from finance-related tweets contains predictive signal for stock movement next day

### What methods / models will you use:
    Sentiment analysis:
        - Baselines: TF-IDF and Log Reg / TF-IDF and Naïve Bayes
        - Transformer: FinBERT
    Stock movement prediction: Log Reg / Random Forest

### What dataset(s) will you train / test on:
    Stock Tweets for Sentiment Analysis and Prediction
    https://www.kaggle.com/datasets/equinxx/stock-tweets-for-sentiment-analysis-and- prediction?select=stock_tweets.csv

### How will you evaluate your experiments:
    Use a time-based split, to simulate the model being able to be used to predict.
    Use metrics: Accuracy, F1 (up/down), ROC-AUC