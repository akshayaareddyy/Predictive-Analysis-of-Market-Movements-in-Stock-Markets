# Predictive Analysis of Market Movements in Stock Markets: Prediction of Trade Volumes using Stock and Interest Rate Data for the Stock Market in the US

## What the Project Completes 

Dynamic business environment and consequently dynamic market movements imply that traders cannot rely on an overview of market movement. Rather, a deeper interrogation of market movements, through data analytics is necessary to allow traders’ decision making to be dynamic enough to match the present dynamic business environment. The ability of market movements in informing on the confidence of the market in the shifts in stock values implies that predictive analysis of market movements has the potential enabling traders to make anticipatory and preemptive trades that would positively impact portfolios. 

## Project Workflow

### Logic

<img width="1483" height="862" alt="image" src="https://github.com/user-attachments/assets/b220d372-7702-4dac-ba4a-b7a9191a163c" />

### Data Pipeline

<img width="1266" height="864" alt="image" src="https://github.com/user-attachments/assets/a9d08b45-aada-4254-940d-d2e80082a911" />

## Data and Variables 

### Data

- Data for the project was collected from through the following approaches:
  -  API Data Access
  - Web scrapping 
- Under API Data access, data was extracted from the Alpha Vantage API while web scraping was employed for the following sources:
  - Yahoo Finance
  - Nasdaq Trader
  - FRED

### Variables

<img width="863" height="967" alt="image" src="https://github.com/user-attachments/assets/f0951541-339d-473f-a1b8-fbd2f105e630" />

## Software Requirements

- Language: Python
- Tool: Jupyter Notebook
- Packages:
  - numpy
  - requests
  - pandas
  - time
  - datetime
    - from datetime import datetime, timedelta
  - sklearn
    - from sklearn.model_selection import train_test_split
    - from sklearn.linear_model import LinearRegression
    - from sklearn.metrics import mean_squared_error, r2_score
    - from sklearn.preprocessing import StandardScaler
    - from sklearn.linear_model import Ridge
    - from sklearn.pipeline import Pipeline
    - from sklearn.model_selection import GridSearchCV
    - from sklearn.ensemble import RandomForestRegressor
    - from sklearn.model_selection import RandomizedSearchCV
    - from sklearn.ensemble import GradientBoostingRegressor

## Model Performance Results

<img width="1731" height="455" alt="image" src="https://github.com/user-attachments/assets/03df662f-7064-4c85-b9d0-fa3e297a4774" />




