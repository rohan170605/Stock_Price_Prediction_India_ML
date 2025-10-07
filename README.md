🧠 Stock Price Prediction using Machine Learning

This project demonstrates how Machine Learning (ML) can be applied to predict future stock prices using historical data.
It focuses on understanding trends, patterns, and volatility in the Indian stock market rather than giving exact price predictions — since stock movements depend on multiple real-world, unpredictable factors.

📊 Overview

Stock prices are influenced by demand-supply, news, investor sentiment, and macroeconomic factors — making precise prediction impossible.
However, with ML models like LSTM (Long Short-Term Memory), we can analyze past price movements to forecast possible future trends with reasonable accuracy.

In this project:

We used historical data from Yahoo Finance for Indian companies like Maruti Suzuki, Mahindra, Infosys, etc.

Built an LSTM-based neural network using TensorFlow and Keras.

Visualized and compared actual vs predicted prices.

Calculated Root Mean Square Error (RMSE) to measure performance.

⚙️ Tech Stack
Tool / Library	Purpose
Python	Programming Language
Pandas, NumPy	Data handling and preprocessing
Matplotlib, Seaborn	Data visualization
TensorFlow / Keras	Model building (LSTM Neural Network)
Scikit-learn	Data scaling and evaluation
Yahoo Finance (yfinance)	Stock data extraction
🧩 Model Explanation

LSTM (Long Short-Term Memory) is a type of Recurrent Neural Network (RNN) that remembers long-term dependencies in time-series data.

It helps the model understand past stock price patterns to predict the next possible value.

We trained the model for 10 epochs (training iterations) — balancing accuracy and efficiency.

📈 Results

The model can closely follow trend directions (upward or downward movements).

Example result:

RMSE = 55.42


For a stock like ₹3600, this means a 1.5% average error, which is acceptable for trend prediction.

Visualization: The graph shows Actual vs Predicted prices, where both curves align closely, proving the model’s learning capability.

🚀 How to Run

Clone this repository:
git clone https://github.com/rohan170605/Stock_Price_Prediction_ML.git
cd stock-price-prediction


Install dependencies:

pip install -r requirements.txt


Run the notebook or script:

python stock_prediction.py


Modify the stock symbol (e.g., MARUTI.NS, MAHINDRA.NS, INFY.NS) to predict any company.

📉 Limitations

The model predicts based only on historical data — it cannot account for news, policies, or market events.

Hence, it’s best used for educational and research purposes, not for live trading or financial advice.

🧠 Learnings

Data preprocessing and feature scaling are key in ML.

LSTMs are powerful for time-series but must be tuned carefully.

Stock markets are non-deterministic, so the goal is trend estimation, not exact prediction.

🏁 Conclusion

This project shows how Machine Learning can analyze financial data to understand patterns and movements in the stock market.
It demonstrates the power of data-driven forecasting and the importance of model evaluation and limitations in real-world applications.

🧾 Author

Rohan Singh Raghav
🎓 B.Tech in Automation & Robotics
📍 India
💼 Passionate about AI, ML, and Robotics