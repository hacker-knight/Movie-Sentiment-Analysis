
# 🎬 Movie Sentiment Analysis

This project performs sentiment analysis on IMDB movie reviews using natural language processing and machine learning techniques. The aim is to classify movie reviews as either **positive** or **negative** based on their textual content.

## 📌 Overview

This notebook demonstrates the complete pipeline for text classification including:
- Data preprocessing and cleaning
- Feature extraction using TF-IDF
- Model training using logistic regression
- Evaluation of model performance
- Predictions on custom input text

## 📂 Dataset

The dataset used is the **IMDB Movie Reviews** dataset, which includes 50,000 reviews labeled as either `positive` or `negative`. It is available through `tensorflow_datasets`.

```python
import tensorflow_datasets as tfds
```

- 25,000 training samples
- 25,000 test samples

## ⚙️ Tech Stack

- Python
- Scikit-learn
- TensorFlow Datasets
- NLTK (for stopword removal and tokenization)
- Pandas & NumPy
- Matplotlib & Seaborn (for visualization)

## 🔍 Preprocessing Steps

- Removed HTML tags
- Lowercased all text
- Removed punctuation and stopwords
- Tokenized and lemmatized the text

## 🧠 Model Used

- **Logistic Regression**
- Features extracted using `TfidfVectorizer`

## 📊 Evaluation Metrics

- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-Score)

## ✅ Results

- Achieved **~87% accuracy** on the test dataset.
- The model shows good generalization on unseen reviews.

## 💬 Example Prediction

```python
review = "The movie was absolutely fantastic and heartwarming."
# Output: Positive

review = "It was a boring and poorly made film."
# Output: Negative
```

## 📈 Future Improvements

- Use of deep learning models like LSTM or BERT
- Deployment using Flask or Streamlit
- Hyperparameter tuning
- Integration with real-time review platforms