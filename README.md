# SMS Spam Detection using Machine Learning

## Project Overview

This project focuses on detecting whether an SMS message is **Ham (legitimate)** or **Spam** using Machine Learning and Natural Language Processing (NLP).

The project compares multiple machine learning models using TF-IDF features and selects the best-performing model based on evaluation metrics.

## Problem Statement

Spam messages are unwanted messages that may contain advertisements, fraudulent offers, or misleading information. Manually identifying spam messages can be difficult when dealing with a large number of messages.

The objective of this project is to develop a machine learning-based SMS classification system that can automatically classify messages as Ham or Spam.

## Objectives

- Preprocess SMS text data.
- Convert text into numerical features using TF-IDF.
- Train multiple machine learning classification models.
- Compare model performance using accuracy, precision, recall, and F1-score.
- Identify the best-performing model for SMS spam detection.
- Test the selected model on new SMS messages.

## Dataset

The project uses an SMS spam dataset containing two main categories:

- **Ham** – legitimate/normal messages
- **Spam** – unwanted or spam messages

The dataset contains **5,572 SMS messages**.

## Methodology

The project follows these steps:

1. Data Loading
2. Exploratory Data Analysis
3. Text Preprocessing
4. Train-Test Split
5. TF-IDF Feature Extraction
6. Model Training
7. Model Evaluation
8. Model Comparison
9. Final Model Selection
10. Testing on New SMS Messages

## Text Preprocessing

Basic text preprocessing was performed before feature extraction.

The preprocessing includes:

- Converting text to lowercase
- Removing unnecessary whitespace

## TF-IDF

TF-IDF (Term Frequency-Inverse Document Frequency) is used to convert SMS text into numerical feature vectors.

TF-IDF gives higher importance to words that are useful for distinguishing between different messages.

## Machine Learning Models

Four models were evaluated:

1. Logistic Regression
2. Multinomial Naive Bayes
3. Linear Support Vector Machine (SVM)
4. Neural Network (MLP)

## Model Performance

| Model | Accuracy | Spam Precision | Spam Recall | Spam F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 97.22% | 0.99 | 0.80 | 0.88 |
| Naive Bayes | 96.05% | 1.00 | 0.70 | 0.83 |
| **SVM** | **98.48%** | **0.99** | **0.90** | **0.94** |
| Neural Network | 98.39% | 0.98 | 0.90 | 0.94 |

## Best Model

Based on the evaluation results, **Linear SVM** achieved the highest accuracy of **98.48%**.

It also achieved:

- Spam Precision: **0.99**
- Spam Recall: **0.90**
- Spam F1-score: **0.94**

Therefore, Linear SVM was selected as the best-performing model for this dataset.

## Confusion Matrix

The SVM confusion matrix was:

| | Predicted Ham | Predicted Spam |
|---|---:|---:|
| Actual Ham | 964 | 2 |
| Actual Spam | 15 | 134 |

The model correctly classified 964 Ham messages and 134 Spam messages.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- TF-IDF
- Machine Learning
- Natural Language Processing (NLP)

## Project Structure

```text
SMS-Spam-Detection/
│
├── sms_spam_detection.ipynb
├── spam_model.pkl
├── tfidf_vectorizer.pkl
├── requirements.txt
└── README.md