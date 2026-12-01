Assignment 3

# Practical 3: Forward Propagation and Backpropagation using TensorFlow/Keras

## Project Overview
This practical demonstrates forward propagation and backpropagation using a neural network implemented with TensorFlow/Keras. It also analyzes how different learning rates and numbers of epochs affect model performance.

## Problem Statement
Implement forward propagation and backpropagation using TensorFlow/Keras. Analyze the effect of different learning rates and the number of epochs on model performance.

## Objectives
- Understand forward propagation.
- Understand backpropagation.
- Implement a neural network using TensorFlow/Keras.
- Experiment with different learning rates.
- Analyze the effect of different epochs.
- Compare model accuracy.

## Dataset
Dataset: Fashion MNIST

The dataset contains 70,000 grayscale images of clothing items, divided into 10 categories.

## Technologies Used
- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib

## Model Architecture
- Input Layer: 784 features
- Hidden Layer 1: 128 neurons with ReLU
- Hidden Layer 2: 64 neurons with ReLU
- Output Layer: 10 neurons with Softmax

## Methodology
1. Import required libraries.
2. Load Fashion MNIST dataset.
3. Reshape and normalize image data.
4. Create a neural network model.
5. Compile the model using Adam optimizer.
6. Train models using different learning rates (0.1, 0.01, 0.001).
7. Compare model accuracy.
8. Train models using different epochs (5, 10, 20).
9. Evaluate the models.
10. Plot learning rate and epoch comparison graphs.

## Experiments
### Experiment 1: Learning Rate Comparison
Learning rates:
- 0.1
- 0.01
- 0.001

### Experiment 2: Epoch Comparison
Epoch values:
- 5
- 10
- 20

## Evaluation Metrics
- Test Accuracy
- Training Loss

## How to Run
1. Open Google Colab.
2. Upload the notebook.
3. Run all cells.
4. Observe the accuracy comparison tables and graphs.

## Output
- Learning rate comparison table
- Learning rate vs accuracy graph
- Epoch comparison table
- Epoch vs accuracy graph

## Author
Name: [Your Name]  
Department: CSE-AI  
Subject: Deep Learning  
Practical No.: 3
