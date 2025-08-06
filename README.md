# House Price Prediction Model

## Overview
This project implements a machine learning model to predict house prices based on various features such as bedrooms, bathrooms, square footage, and location details.

## Dataset
The model uses a dataset with the following features:
- Bedrooms
- Bathrooms
- Square footage (living, lot, above, basement)
- Floors
- Waterfront status
- View rating
- Condition
- Year built
- Year renovated
- Location details (city, statezip)
- Month sold

## Data Preprocessing
- Date features are extracted and transformed
- Categorical variables are encoded using LabelEncoder
- Numerical features are standardized using StandardScaler
- Missing and zero values are handled

## Model
- Algorithm: Linear Regression
- Train/Test Split: 80/20
- Evaluation Metrics: MSE (Mean Squared Error) and R² Score

## Setup
1. Install required packages:
```python
pip install pandas scikit-learn
```

2. Place your data file (data.csv) in the project directory
3. Run the Jupyter notebook `price_prediction.ipynb`

## Project Structure
```
Price Prediction Model/
│   README.md
│   price_prediction.ipynb
│   data.csv
```
