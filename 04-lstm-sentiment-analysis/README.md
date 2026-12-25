# Custom LSTM for Sentiment Analysis

IMDB sentiment classification using FastText embeddings and manually implemented LSTM gates, compared with a PyTorch LSTM baseline. Explores sequence padding, model evaluation and overfitting.

[Open notebook](experiment.ipynb)

## Data

Original coursework IMDB subset (CSV with review and sentiment columns); set IMDB_DATA_PATH. FastText vectors are downloaded by Gensim. Dataset and pretrained vectors are not redistributed.

## Evaluation notes

Historical notebook reports peak validation accuracy of 71.65% for the custom model and 69.35% for the built-in baseline, with different epoch budgets (50 vs 15). This is not a controlled comparison; both overfit. The portfolio revision fits vocabulary and sequence length on the training split only, and has not been rerun.
