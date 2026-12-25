# CNN and Transfer Learning

Vegetable image classification using a custom five-layer CNN, ResNet18 and MobileNetV2. Compares data augmentation, feature freezing, fine-tuning and model evaluation.

[Open notebook](experiment.ipynb)

## Data

Vegetable Images dataset used in coursework. Supply a local root with train, validation and test subfolders; set VEGETABLE_DATA_DIR. Data and weights are not redistributed here.

## Evaluation notes

Original notebook-reported validation accuracy: custom CNN 98.93%, ResNet18 100%, MobileNetV2 100%. Original reported Kaggle scores: 0.980, 0.997 and 0.997 respectively. These are historical results, not independently verified or rerun. Perfect validation scores warrant a dataset-overlap check.
