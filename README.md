# Fake News Detection

## Overview
This repository contains a Flask-based fake news detection web app built with a machine learning model. It predicts whether a news article is authentic or fake using text-based features and a pre-trained classifier.

## Project Goal
The goal is to build a proof-of-concept system that can distinguish fake news from real news using a supervised learning approach and a simple web interface.

## What’s included
- `app.py` — Flask application entrypoint
- `templates/index.html` — web UI for entering text and displaying predictions
- `models/model.pkl` — trained classification model
- `models/tfidfvect.pkl` — TF-IDF vectorizer used to transform text input
- `dataset/train.csv` and `dataset/test.csv` — sample training and evaluation data
- `Fake_News_Detection.ipynb` — notebook for data exploration, preprocessing, and model training
- `requirements.txt` — Python dependencies

## Approach
- Load labeled news articles from the dataset
- Preprocess and vectorize text data using TF-IDF
- Train multiple classification models for comparison
- Select the best-performing model for the final app
- Serve predictions through a Flask web interface

## Model details
The project tests several classifiers and uses the best candidate model to make predictions. The final model is saved as `models/model.pkl`, and the associated TF-IDF vectorizer is saved as `models/tfidfvect.pkl`.

## Setup
1. Clone the repository
2. Open a terminal in the project directory
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Run the app
1. Start the Flask app:
   ```bash
   python app.py
   ```
2. Open your browser and visit:
   ```
   http://127.0.0.1:5000/
   ```
3. Enter a news article or headline and submit to see the fake/real prediction.

## Notes
- This project is a learning example and should not be used for production-level fake news detection.
- The model is trained on a limited historical dataset, so predictions may be inaccurate for new or complex content.
- Real-world deployment would require ongoing retraining with fresh data and stronger validation.

## Explore further
- Use `Fake_News_Detection.ipynb` to review preprocessing, feature engineering, modeling, and evaluation steps
- Experiment with different classifiers, feature sets, and text cleaning rules

## Disclaimer
Predictions from this model are not guaranteed to be accurate and may be wrong for current or unseen news items. Use the output as a demonstration rather than a definitive judgment.