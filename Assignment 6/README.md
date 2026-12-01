Assignment 6

# CNN for Sugarcane Leaf Disease Classification

## Project Overview
This practical implements a Convolutional Neural Network (CNN) for image classification using a Sugarcane Leaf Disease dataset.

The model learns image features and classifies sugarcane leaf images into their respective disease categories.

## Problem Statement
Design and implement a Convolutional Neural Network (CNN) for image classification using sugarcane leaf disease images.

## Objectives
- Understand CNN architecture.
- Load and preprocess sugarcane leaf images.
- Resize and normalize images.
- Build a CNN model.
- Train the model for image classification.
- Evaluate training and validation performance.

## Dataset
Dataset: Sugarcane Leaf Disease Dataset

Source:
https://www.kaggle.com/datasets/sunilgautam/sugarcane-leaf-disease-dataset

Image Size: 128 × 128 pixels.

Dataset is divided into:
- Training Set: 80%
- Validation Set: 20%

## Technologies Used
- Python
- Google Colab
- TensorFlow/Keras
- KaggleHub
- NumPy
- Matplotlib

## Model Architecture
The CNN model consists of:
- Input Layer
- Rescaling Layer
- Convolutional Layers (Conv2D)
- MaxPooling Layers
- Dropout Layer
- Flatten Layer
- Dense Layers
- Output Layer

## Methodology
1. Import the required libraries.
2. Download the Sugarcane Leaf Disease dataset.
3. Load the dataset.
4. Resize images to 128 × 128.
5. Split data into training and validation sets.
6. Normalize image pixel values.
7. Build the CNN architecture.
8. Compile the model using Adam optimizer.
9. Train the model for 10 epochs.
10. Evaluate model performance.
11. Plot training and validation accuracy.
12. Plot training and validation loss.

## Evaluation Metrics
- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

## How to Run
1. Open Google Colab.
2. Upload the notebook.
3. Run all cells.
4. Wait for dataset download and model training.
5. Observe accuracy and loss graphs.

## Output
- Dataset download information
- Detected dataset classes
- CNN model architecture
- Training results
- Accuracy graph
- Loss graph

## Applications
- Plant disease identification
- Agricultural image analysis
- Crop monitoring
- Automated disease detection
