# 🎬 Sprint 17 Project — IMDB Movie Review Sentiment Analysis (Natural Language Processing)

---

## 🧠 Project Overview

In this project, I worked as a Data Scientist for **Film Junky Union**, a community dedicated to classic movie enthusiasts.

The objective was to develop a machine learning system capable of automatically classifying movie reviews as **positive** or **negative** based on their textual content. Using a labeled dataset of IMDB movie reviews, multiple Natural Language Processing (NLP) techniques and classification models were evaluated to identify the most effective approach for sentiment analysis.

The project required achieving a minimum **F1-score of 0.85** on the test dataset.

---

## 🎯 Project Objectives

* Load and explore the IMDB review dataset.
* Perform exploratory data analysis (EDA).
* Analyze class balance between positive and negative reviews.
* Preprocess text data for machine learning.
* Convert text into numerical representations.
* Train and evaluate multiple classification models.
* Compare model performance using F1-score and other classification metrics.
* Test models on custom-written movie reviews.
* Identify strengths and weaknesses of each approach.

---

## 📁 Dataset Description

**File:** `imdb_reviews.tsv`

The dataset contains movie reviews from IMDB along with sentiment labels.

### Features

| Column  | Description                    |
| ------- | ------------------------------ |
| review  | Movie review text              |
| ds_part | Dataset partition (train/test) |

### Target Variable

| Column | Description                                  |
| ------ | -------------------------------------------- |
| pos    | Sentiment label (1 = Positive, 0 = Negative) |

---

## 🧩 Project Workflow

### Step 1 — Data Preparation

* Loaded the dataset.
* Inspected dataset structure and data types.
* Checked for missing values and duplicates.
* Verified train and test partitions.
* Prepared data for text processing.

---

## 📊 Exploratory Data Analysis

Performed analysis on:

* Distribution of positive and negative reviews.
* Review length distribution.
* Class balance.
* Frequency of sentiment labels.
* Dataset composition across train and test partitions.

### Key Findings

* The dataset was relatively balanced between positive and negative reviews.
* Review lengths varied significantly.
* No major class imbalance issues were detected.

---

## 📝 Text Preprocessing

To prepare textual data for machine learning:

### Cleaning Operations

* Converted text to lowercase.
* Removed punctuation.
* Removed special characters.
* Tokenized text.
* Removed stop words when appropriate.

### Feature Extraction

Text was transformed into numerical representations using:

* Bag of Words (BoW)
* TF-IDF Vectorization

Optional experiments included:

* Word Embeddings
* BERT Embeddings (subset testing)

---

## 🤖 Models Evaluated

At least three classification models were trained and compared.

### 1. Logistic Regression

Advantages:

* Strong baseline for text classification.
* Fast training and inference.
* Highly effective with TF-IDF features.

---

### 2. Random Forest Classifier

Advantages:

* Captures nonlinear relationships.
* Provides feature importance analysis.

---

### 3. Gradient Boosting Classifier

Advantages:

* Strong predictive performance.
* Effective on high-dimensional feature spaces.

---

### Additional Models (Optional)

Depending on implementation:

* LightGBM
* CatBoost
* XGBoost
* BERT-based Classification

---

## 📊 Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score

### Primary Metric

**F1-Score**

The project requirement was:

✅ **F1 ≥ 0.85**

F1-score was selected because it balances precision and recall, making it particularly useful for sentiment classification tasks.

---

## 🔍 Model Comparison

Each model was evaluated on:

* Training data
* Test data
* Custom-written movie reviews

Performance differences were analyzed to understand:

* Generalization ability
* Sensitivity to language variations
* Handling of ambiguous reviews
* Strengths and weaknesses of each algorithm

---

## 🎭 Custom Review Testing

Several custom movie reviews were created and classified using all trained models.

Example review types included:

* Clearly positive reviews
* Clearly negative reviews
* Mixed sentiment reviews
* Sarcastic or ambiguous reviews

The results provided additional insight into model robustness beyond standard evaluation metrics.

---

## 💡 Business Impact

An automated sentiment analysis system can help Film Junky Union:

* Categorize reviews efficiently.
* Improve content moderation.
* Identify community sentiment trends.
* Enhance user experience.
* Reduce manual review processing efforts.

Such systems are widely used in entertainment platforms, social media monitoring, and customer feedback analysis.

---

## 🧰 Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* NLTK
* Scikit-Learn
* TF-IDF Vectorizer
* LightGBM
* CatBoost
* XGBoost
* Transformers (Optional)
* Jupyter Notebook

---

## 📚 Machine Learning Concepts Applied

* Natural Language Processing (NLP)
* Text Classification
* Sentiment Analysis
* Feature Engineering
* TF-IDF Vectorization
* Bag of Words
* Logistic Regression
* Ensemble Learning
* Gradient Boosting
* Model Evaluation
* F1-Score Optimization

---

## 👤 Author

**Jonathan Peña**
