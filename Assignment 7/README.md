# Assignment 7

Deep Learning Lab Assignment 7.

# Transfer Learning using AlexNet, VGG16, ResNet50 and EfficientNetB0

## Project Overview

This project implements and compares four deep learning models for flower image classification.

The models used are:
- AlexNet
- VGG16
- ResNet50
- EfficientNetB0

The project uses transfer learning with pretrained ImageNet weights for VGG16, ResNet50 and EfficientNetB0. AlexNet is implemented and trained from scratch.

## Problem Statement

Implement transfer learning using pre-trained AlexNet, VGG-16, ResNet50 and EfficientNetB0 models for image classification and compare their performance.

## Objectives

- Understand transfer learning.
- Load and preprocess image datasets.
- Implement AlexNet architecture.
- Use pretrained VGG16, ResNet50 and EfficientNetB0.
- Train models for image classification.
- Compare model performance using validation accuracy and loss.

## Dataset

Dataset: Flower Photos Dataset

Source:
https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz

The dataset contains five flower categories:
- Daisy
- Dandelion
- Roses
- Sunflowers
- Tulips

## Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib

## Models Implemented

### 1. AlexNet
A convolutional neural network architecture used for image classification.

### 2. VGG16
A pretrained CNN model that uses multiple convolutional layers to extract image features.

### 3. ResNet50
A deep residual network that uses skip connections to improve training of deep neural networks.

### 4. EfficientNetB0
An efficient convolutional neural network that balances network depth, width and image resolution.

## Methodology

1. Dataset loading
2. Image preprocessing
3. Image resizing to 224 × 224
4. Training and validation split (80:20)
5. Model building
6. Transfer learning
7. Model training
8. Model evaluation
9. Performance comparison

## Evaluation Metrics

- Validation Accuracy
- Validation Loss

## Results

The performance of all four models is compared using validation accuracy and validation loss.

The best-performing model is selected based on validation accuracy after execution.

## How to Run

1. Download the notebook from the repository.
2. Open Google Colab.
3. Upload the notebook.
4. Enable GPU through Runtime settings for faster training.
5. Select Runtime → Run all.
6. Observe the training results and comparison graphs.

## Output

- Model training results
- Validation accuracy comparison graph
- Validation accuracy across epochs
- Training vs validation accuracy graphs
- Best model identification

## Author

Name: [Your Name]

Department: CSE-AI

Subject: Deep Learning

Practical No.: 7
