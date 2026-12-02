# Predicting Hourly Temperature in Almaty with Regression

Building my own weather dataset from a public API and modelling Almaty’s hourly air temperature with linear, polynomial and time-cycle regression.

![Left: test error of the four models. Right: actual and predicted hourly temperature for two weeks of the test period.](../assets/img/weather-models.png)

## Question
How well can hourly air temperature in Almaty be estimated from other weather measurements taken at the same hour, and how much do non-linear terms and daily and yearly cycles add?

## Data
- Source: collected by me from the Open-Meteo Historical Weather API with Python requests, for Almaty (43.24° N, 76.89° E), 1 January 2024 to 31 December 2025, Almaty time.
- One row is one hour.
- Size: 17,544 rows and 27 columns: the timestamp plus 26 variables, including air temperature at 2 m, humidity, pressure, precipitation, snow, cloud cover, wind, and soil temperature and moisture at four depths. No missing values.

## Method
- Data collection: one request to the Open-Meteo API for 26 hourly variables; the JSON response turned into a pandas table and saved as a raw CSV.
- Cleaning and exploration: parsed timestamps, added time features, and explored distributions, monthly patterns and correlations to choose predictors.
- Chronological split: the first 80% of hours (Jan 2024 – 7 Aug 2025, 14,035 hours) for training and the last 20% (to 31 Dec 2025, 3,509 hours) for testing, so the model is always tested on later data than it learned from.
- Four OLS models (statsmodels), each adding one idea: (1) simple linear regression on soil temperature at 0–7 cm; (2) multiple regression adding humidity, pressure, wind speed and cloud cover, with variance inflation factors (all below 4) to check multicollinearity; (3) a squared soil-temperature term for curvature; (4) sine and cosine terms for the daily and yearly cycles.
- Evaluation on the test period with MAE, RMSE, R² and median absolute error, plus residual diagnostics.

## Main result
Every step improves the model on unseen data. Soil temperature alone already explains 91% of the variation (test RMSE 3.02 °C); the final model, with five weather predictors, a squared term and daily and yearly cycles, reaches test R² 0.950, MAE 1.84 °C and RMSE 2.30 °C, and half of its errors are below 1.6 °C. It follows the daily rise and fall closely but tends to overshoot some afternoon peaks.

## What I learned
Collecting my own data showed me how much work comes before modelling. I also learned to split time-series data chronologically instead of at random, so the test really is “the future”, and that adding structure step by step (more predictors, a curved term, daily and yearly cycles) makes it clear what each idea is worth. The model estimates temperature from measurements taken at the same hour; forecasting ahead would need only past values as predictors, which is my next step.

## Files
| File | Contents |
|---|---|
| `01_data_collection.ipynb` | downloads the data from the Open-Meteo API (needs internet) |
| `02_cleaning_eda.ipynb` | cleaning, time features and exploratory analysis |
| `03_modeling.ipynb` | the four regression models and their evaluation |
| `almaty_weather_raw_2024_2025.csv` | raw data as downloaded |
| `almaty_weather_cleaned_2024_2025.csv` | cleaned data with time features |

*Independent project. Individual work. Weather data by Open-Meteo.com (CC BY 4.0).*
