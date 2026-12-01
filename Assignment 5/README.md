# Assignment 5

Deep Learning Lab Assignment 5.

# Gold Price Forecasting using RNN, LSTM and GRU

## Project Overview

This project implements and compares three deep learning models: Recurrent Neural Network (RNN), Long Short-Term Memory (LSTM), and Gated Recurrent Unit (GRU) for gold price forecasting.

The project uses historical gold price data in INR to predict future prices based on previous observations.

The performance of all three models is compared using different evaluation metrics.

## Problem Statement

Implement and compare RNN, LSTM and GRU models for sequence classification and analyze their performance using appropriate evaluation metrics.

Note: The implemented experiment performs time-series regression (gold price forecasting).

## Objectives

- To understand RNN, LSTM and GRU architectures.
- To preprocess historical gold price data.
- To create sequences using previous 30 days of data.
- To implement and train three different deep learning models.
- To compare model performance using evaluation metrics.
- To visualize actual and predicted gold prices.

## Dataset

Dataset Name: Gold Price Dataset

Source: Kaggle

https://www.kaggle.com/datasets/rizkykiky/gold-price-dataset

File Used: Daily.csv

Features Used:
- Date
- INR (Gold Price in Indian Rupees)

## Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- KaggleHub

## Models Implemented

### 1. RNN
Recurrent Neural Network is used to learn patterns from sequential data.

### 2. LSTM
Long Short-Term Memory is a type of recurrent neural network that can learn long-term dependencies using memory cells and gates.

### 3. GRU
Gated Recurrent Unit is a recurrent neural network architecture that uses update and reset gates to learn sequential patterns.

## Methodology

1. Dataset loading
2. Data preprocessing
3. Data visualization
4. Data normalization
5. Sequence creation
6. Training and testing split (80:20)
7. Model building
8. Model training
9. Prediction
10. Performance evaluation

## Evaluation Metrics

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

## Results

The three models are compared based on their prediction errors and R² scores.

The model comparison results are generated after executing the Google Colab notebook.

## How to Run

1. Download the notebook from this repository.
2. Open Google Colab.
3. Upload the notebook.
4. Select Runtime → Run all.
5. Wait for the models to train.
6. Observe the graphs and evaluation results.

## Applications

- Time-series forecasting
- Financial data analysis
- Price trend analysis
- Sequential data prediction
