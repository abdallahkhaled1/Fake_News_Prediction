# 📰 Fake News Classification using Machine Learning

An end-to-end Machine Learning pipeline built using Python and Scikit-Learn to classify news articles as **Real** or **Fake**. This project leverages Natural Language Processing (NLP) techniques for text preprocessing and feature extraction.

---

## 📌 Project Overview

In the era of information overload, detecting misinformation is crucial. This repository contains a complete NLP workflow that preprocesses news data, converts text into numerical representations using **TF-IDF Vectorization**, and trains a **Logistic Regression** model to accurately detect fake news.

### 🔑 Key Features
* **Text Preprocessing:** Tokenization, stop-word removal, and stemming using `nltk.stem.PorterStemmer`.
* **Feature Extraction:** `TfidfVectorizer` to extract TF-IDF features from text data.
* **Classification:** Machine Learning model trained using Logistic Regression.
* **Evaluation:** Comprehensive performance metrics including Accuracy, Precision, Recall, and F1-Score.

---

## 📊 Dataset

The dataset used in this project consists of news articles with attributes such as:
* `id`: Unique identifier for each news article.
* `title`: Title of the article.
* `author`: Author of the article.
* `text`: The main content/body of the article.
* `label`: Class label (`1` for **Fake News**, `0` for **Real News**).

---

## 📈 Model Performance

The Logistic Regression model achieved the following performance on the test set:

* **Accuracy:** ~98%
* **Precision:** 0.98
* **Recall:** 0.98
* **F1-Score:** 0.98

---

## 🛠️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/fake-news-classification.git](https://github.com/YOUR_USERNAME/fake-news-classification.git)
   cd fake-news-classification
