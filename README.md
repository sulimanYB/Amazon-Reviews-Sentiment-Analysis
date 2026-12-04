# Amazon Reviews Sentiment Analysis

## Overview

This project uses natural language processing (NLP) and logistic regression to classify Amazon customer reviews as positive or negative.

## Dataset

The dataset contains 10,000 customer reviews with two columns:

- `review`: Customer review text.
- `score`: Sentiment label (0 = negative, 1 = positive).

The dataset is approximately balanced between the two sentiment classes.

## Methodology

- Exploratory data analysis and word cloud visualisation.
- Review length feature engineering.
- Stratified 80/20 train-test split.
- TF-IDF feature extraction using unigrams and bigrams.
- Numerical feature scaling using StandardScaler.
- Logistic regression with five-fold cross-validation and hyperparameter tuning.

Feature transformation and classification are combined in a scikit-learn pipeline to prevent data leakage during cross-validation.

## Results

| Metric | Score |
|---|---:|
| Cross-validation accuracy | 86.85% |
| Test accuracy | 85.80% |
| Macro precision | 0.8580 |
| Macro recall | 0.8579 |
| Macro F1-score | 0.8579 |
| ROC-AUC | 0.9296 |

The model achieved similar performance across both sentiment classes.

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

### ROC Curve

![ROC Curve](images/roc_curve.png)

## Repository Structure

```text
Amazon-Reviews-Sentiment-Analysis/
├── data/
│   └── amazon_reviews_sample.csv
├── notebooks/
│   └── amazon_sentiment_analysis.ipynb
├── images/
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation

Create and activate a Conda environment:

```bash
conda create -n amazon-sentiment python=3.11 -y
conda activate amazon-sentiment
pip install -r requirements.txt
```

Open and run `notebooks/amazon_sentiment_analysis.ipynb`.

## Technologies

Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn and WordCloud.