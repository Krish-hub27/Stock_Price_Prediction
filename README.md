# Stock Price Prediction Analysis

This project explores time-series forecasting for stock market data, comparing machine learning models to identify patterns and predictive potential.

## Key Insights & Lessons Learned
* **Model Comparison:** While ensemble methods like XGBoost outperformed the LSTM, this discrepancy provided a valuable learning opportunity.
* **The LSTM Challenge:** I discovered that deep learning models like LSTMs can struggle with small, noisy financial datasets compared to feature-rich ensemble models.
* **Professional Validation:** This project utilizes a chronological train/test split, ensuring the model is evaluated on unseen future time steps, which is critical for preventing data leakage in time-series forecasting.

## Tech Stack
* **Languages:** Python
* **Libraries:** Scikit-Learn, XGBoost, Pandas, YFinance, Matplotlib
