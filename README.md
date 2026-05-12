# Task 3: Sentiment Analysis using Transformers

## Project Overview
This project implements a Sentiment Analysis pipeline using a pre-trained **DistilBERT** model from HuggingFace. It classifies text reviews into **Positive** and **Negative** sentiments with high accuracy.

## Performance Metrics
- **Model:** `distilbert-base-uncased-finetuned-sst-2-english`
- **Overall Accuracy:** 100%
- **F1-Score:** 1.00

## Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

## Key Insights
- The model correctly identified all positive and negative sentiments in the sample dataset.
- Using pre-trained transformers significantly reduces the need for large training datasets.
- The pipeline is efficient enough to run in real-time on standard CPU/GPU environments.
