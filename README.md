# Machine Learning & Deep Learning

A collection of four academic experiments completed during my Computer Engineering studies at Hacettepe University. The projects cover classical machine learning, computer vision, transfer learning and sequence modeling with both custom implementations and established libraries.

## Projects

| Project | Methods | Tools |
| --- | --- | --- |
| [Perceptron & Fisher LDA](01-perceptron-and-fisher-lda/) | Binary classification, decision boundaries, linear discriminant projection | NumPy, Pandas |
| [Classification & Model Selection](02-classification-and-model-selection/) | SVM, softmax regression, decision trees, XGBoost, cross-validation | scikit-learn, XGBoost |
| [CNN & Transfer Learning](03-cnn-and-transfer-learning/) | Custom CNN, ResNet18, MobileNetV2, fine-tuning | PyTorch, torchvision |
| [LSTM Sentiment Analysis](04-lstm-sentiment-analysis/) | Custom LSTM gates, FastText embeddings, baseline comparison | PyTorch, NLTK, Gensim |

## Getting started

Create a Python virtual environment and install the dependencies:

```bash
python -m venv .venv
pip install -r requirements.txt
jupyter lab
```

Activate the environment before installing. Open each project's notebook from its own directory. The classical experiments fetch public UCI datasets. The vision and sentiment notebooks require the original datasets and pretrained model downloads; see the project READMEs. GPU acceleration is recommended for deep learning.

## Reproducibility and scope

These are coursework experiments, not production models. The portfolio revision removes submission-specific details and saved outputs, separates validation/test data for the Perceptron, uses fold-local scaling for softmax regression and builds the sentiment vocabulary on training data. It has been syntax-checked but not fully rerun. Historical results are explicitly labeled in the project READMEs. No coursework PDFs, datasets, credentials, personal identifiers or model checkpoints are included.

