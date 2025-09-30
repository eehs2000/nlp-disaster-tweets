# NLP Disaster Tweets Classification

Kaggle competition project: classify tweets as disaster-related (1) or not (0).

## What I Did

1. **Baseline**: Logistic Regression + TF-IDF (~79% accuracy)
2. **Deep Learning**: Compared 4 RNN models (LSTM, Bi-LSTM, GRU, Bi-GRU)
3. **Hyperparameter Tuning**: Tested different embedding dimensions
4. **Result**: Best model ~80-82% accuracy

## Dataset

- **Competition**: [Natural Language Processing with Disaster Tweets](https://www.kaggle.com/competitions/nlp-getting-started) (Kaggle)
- **Train**: 7,613 tweets
- **Test**: 3,263 tweets

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook nlp_disaster_tweets.ipynb
```
