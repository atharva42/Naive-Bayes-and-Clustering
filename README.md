# Naive Bayes for Sentiment Analysis & Document Clustering

Implementation of classical Natural Language Processing techniques for sentiment classification and unsupervised document clustering. Developed as part of the **Statistical Methods in AI (SMAI)** course during my **M.Tech in Computer Science**.

---

## Overview

This project investigates traditional machine learning approaches for text analytics using a product review dataset. It compares multiple Naive Bayes variants under different feature representations and explores semantic grouping of documents through clustering.

The assignment focuses on understanding the trade-offs between feature engineering techniques and probabilistic learning algorithms for NLP tasks.

---

## Features

* Text preprocessing
* Bag-of-Words representation
* TF-IDF feature extraction
* Multinomial Naive Bayes
* Bernoulli Naive Bayes
* Gaussian Naive Bayes
* K-Means clustering
* Classification report based evaluation

---

## Technical Workflow

```text
Product Reviews
       │
       ▼
Text Cleaning
       │
       ▼
Feature Engineering
(BoW / TF-IDF)
       │
 ┌─────┴─────────┐
 ▼               ▼
Naive Bayes    K-Means
Classification Clustering
       │
       ▼
Performance Analysis
```

---

## What I Implemented

* Built Bag-of-Words and TF-IDF feature pipelines.
* Trained and compared Multinomial, Bernoulli and Gaussian Naive Bayes classifiers.
* Evaluated precision, recall and F1-score using classification reports.
* Performed document clustering using K-Means on vectorized reviews.
* Analysed how different feature representations affect model performance.

---

## Technologies

* Python
* NumPy
* Pandas
* scikit-learn
* Matplotlib

---

## Repository

```text
Naive-Bayes-and-Clustering.ipynb
README.md
```

---

