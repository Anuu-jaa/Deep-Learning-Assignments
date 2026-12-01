Assignment 4
# LSTM-Based Time-Series Forecasting

## Aim
To develop an LSTM-based model for time-series forecasting using weather data.

## Problem Statement
Develop an LSTM model to predict future temperatures using historical weather data.

## Dataset
- **Dataset:** Seattle Weather Dataset
- **Source:** [Seattle Weather Dataset](https://raw.githubusercontent.com/plotly/datasets/master/2016-weather-data-seattle.csv)
- **Target Feature:** Mean Temperature (°C)
- **Total Records:** 24,381
- **Input Sequence:** Previous 7 days

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

## Implementation Steps
1. Import the required libraries.
2. Load the Seattle weather dataset.
3. Convert the Date column into datetime format.
4. Sort the records by date.
5. Select the Mean Temperature column.
6. Remove missing values.
7. Normalize temperature values using MinMaxScaler.
8. Create sequences using the previous 7 days to predict the next day.
9. Split the dataset into 80% training and 20% testing data.
10. Reshape the data for the LSTM model.
11. Build an LSTM model using LSTM, Dropout, and Dense layers.
12. Compile the model using Adam optimizer and Mean Squared Error loss.
13. Train the model for 20 epochs.
14. Predict temperatures for the test dataset.
15. Evaluate the model using MAE and RMSE.
16. Predict the next day's temperature.

## Model Architecture
- LSTM Layer: 50 units
- Dropout Layer: 0.2
- LSTM Layer: 50 units
- Dropout Layer: 0.2
- Dense Layer: 1 output unit

## Evaluation Metrics

| Metric | Obtained Value |
|---|---:|
| MAE | 1.5551 |
| RMSE | 1.9785 |

## Final Prediction
The model predicted the next day's mean temperature as **2.46 °C** in the recorded execution.

## Output
The practical generates:
- Daily mean temperature graph.
- LSTM model architecture summary.
- Training and validation loss graph.
- Actual vs. predicted temperature graph.
- MAE and RMSE evaluation results.
- Next-day temperature prediction.

## Conclusion
The LSTM model was successfully implemented for weather time-series forecasting. It learned patterns from the previous seven days of temperature data and predicted future temperatures. The model's performance was evaluated using MAE and RMSE.
