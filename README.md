# Spotify User Churn Prediction

## Project Overview

This project aims to predict whether a Spotify user will churn (cancel their subscription) or remain active. By analyzing various user attributes and behavior, we can identify factors contributing to churn and help Spotify develop strategies to retain users.

## Dataset

The analysis uses the `spotify_churn_dataset.csv` dataset, which contains information about Spotify users.

**Features:**

*   `user_id`: Unique identifier for each user.
*   `gender`: User's gender (Male / Female / Other).
*   `age`: User's age.
*   `country`: User's location.
*   `subscription_type`: Type of Spotify subscription (Free / Premium / Family / Student).
*   `listening_time`: Minutes spent listening per day.
*   `songs_played_per_day`: Number of songs played daily.
*   `skip_rate`: Percentage of songs skipped.
*   `device_type`: Device used (Mobile / Desktop / Web).
*   `ads_listened_per_week`: Number of ads heard per week.
*   `offline_listening`: Binary indicator for offline listening (0 or 1).
*   `is_churned`: Target variable (0 for Active, 1 for Churned).

## Methodology

The project follows a standard machine learning workflow:

1.  **Data Loading and Exploration:** Loading the dataset and performing initial exploratory data analysis to understand the data distribution and identify potential issues.
2.  **Data Preprocessing:** Handling categorical variables using one-hot encoding and scaling numerical features.
3.  **Model Selection and Training:** Experimenting with various traditional machine learning models (Logistic Regression, K-Neighbors Classifier, SVC, Decision Tree, Random Forest, Gradient Boosting, AdaBoost, Bagging Classifier) and a deep learning model.
4.  **Hyperparameter Tuning:** Using Grid Search with cross-validation to find the best hyperparameters for the traditional models, focusing on metrics suitable for imbalanced datasets (like F1-score).
5.  **Model Evaluation:** Evaluating the performance of the models using appropriate metrics (accuracy, precision, recall, F1-score) on unseen test data.
6.  **Addressing Overfitting:** Implementing techniques like dropout in the deep learning model to improve generalization.

## Key Findings

*(Based on your analysis, you can add specific findings here. For example:)*

*   Initial analysis revealed that features like `listening_time`, `songs_played_per_per_day`, `skip_rate`, and `age` are important indicators of user churn.
*   Class imbalance exists in the dataset, with more active users than churned users, which needs to be considered during model evaluation.
*   Traditional machine learning models like [Mention top performing traditional models based on F1/ROC AUC after tuning] showed promising results.
*   The initial deep learning model exhibited overfitting, and while dropout helped, further tuning is required for optimal performance.

## Getting Started

To run this analysis locally or in a Colab environment:

1.  Clone this repository:
2.    git clone https://github.com/Sheral18/SpotifyChurnAnalysis
