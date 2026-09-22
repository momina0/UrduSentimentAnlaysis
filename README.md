# Urdu Product-Review Sentiment Analysis

Sentiment classification for **Urdu** product reviews, a low-resource language with complex morphology.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Transformers](https://img.shields.io/badge/HF-Transformers-yellow) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)

## Approach
- Urdu-specific preprocessing with **LughaatNLP** (normalisation, stop-word removal, lemmatisation) and emoji handling
- A fine-tuned **DistilBERT** classifier
- Evaluation with a precision/recall/F1 report: **72% accuracy** on a ~2k-review test set

## Run
Open `urduSentimentAnalysisModel.ipynb` in Colab and upload `products_sentiment_urdu.csv.tar.gz` when prompted.
