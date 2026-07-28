# Budapest Airbnb Price Prediction
End-to-end ML project to predict Airbnb prices in Budapest.

## Results
- Best Model: Linear Regression
- MAE: 23,701 HUF (~61 Euro)
- Most Important Features: longitude, latitude, availability_365

## How to use
```python
import joblib
import pandas as pd
model = joblib.load('budapest_price_model.pkl')
model.predict(your_data)
