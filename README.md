# Deep Learning Final Project

This repository contains the code files for the Introduction to Deep Learning final project.

## Project Overview

In this project, three different deep learning models were implemented with Python:

1. Artificial Neural Network for tweet sentiment classification
2. Convolutional Neural Network for animal image classification
3. Autoencoder for animal image reconstruction

The main purpose of the project is to test different deep learning models on different data types. One application uses text data, and the other two applications use image data.

## Implemented Models

### 1. ANN - Tweet Sentiment Classification

The first notebook uses an Artificial Neural Network model on the Sentiment140 dataset.
The goal is to classify tweets as positive or negative.

Main steps:

* Dataset was downloaded from Kaggle.
* Only `target` and `text` columns were used.
* Positive label was converted from `4` to `1`.
* A balanced subset was created with 100,000 negative and 100,000 positive tweets.
* Tweet texts were cleaned with basic text preprocessing.
* TF-IDF vectorization was used to convert text data into numerical vectors.
* ANN model was trained for binary sentiment classification.

Dataset:
https://www.kaggle.com/datasets/kazanova/sentiment140

### 2. CNN - Animal Image Classification

The second notebook uses a Convolutional Neural Network model on the Animals-10 dataset.
The goal is to classify animal images into six classes.

Used classes:

* butterfly
* cat
* chicken
* dog
* elephant
* horse

Main steps:

* Dataset was downloaded from Kaggle.
* Six animal classes were selected from the original dataset.
* Images were resized to 128x128.
* Pixel values were normalized.
* CNN model was trained for multi-class image classification.
* Model performance was evaluated with accuracy, classification report and confusion matrix.

Dataset:
https://www.kaggle.com/datasets/alessiocorrado99/animals10

### 3. Autoencoder - Animal Image Reconstruction

The third notebook uses a CNN-based Autoencoder model on the same Animals-10 image dataset.
The goal is not classification, but image reconstruction.

Main steps:

* Same selected animal image data was used.
* Images were resized and normalized.
* Input image was also used as the output target.
* Encoder compressed the image into a latent representation.
* Decoder reconstructed the image from this compressed representation.
* Results were evaluated with reconstruction loss and original/reconstructed image comparisons.

## Files

| File                           | Description                                               |
| ------------------------------ | --------------------------------------------------------- |
| `01_ANN_Tweet.ipynb`           | ANN model for Sentiment140 tweet sentiment classification |
| `02_CNN_Animals.ipynb`         | CNN model for Animals-10 animal image classification      |
| `03_Autoencoder_Animals.ipynb` | Autoencoder model for animal image reconstruction         |
| `requirements.txt`             | Required Python libraries                                 |
| `.gitignore`                   | Ignored files and folders                                 |

## Datasets

Dataset files are not included in this repository because they are downloaded from Kaggle.

Used datasets:

* Sentiment140: https://www.kaggle.com/datasets/kazanova/sentiment140
* Animals-10: https://www.kaggle.com/datasets/alessiocorrado99/animals10

## Requirements

Main libraries used in this project:

* TensorFlow / Keras
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Kaggle API

Install requirements:

```bash
pip install -r requirements.txt
```

## Note

The project report is submitted separately as a PDF file. This repository only contains the source code and project notebooks.
