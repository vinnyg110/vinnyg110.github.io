# Predicting Flight Delays with Logistic Regression

Can we tell whether a US flight will be delayed using only its schedule?

![Odds ratios from the full model, each holding all other features fixed (log scale; above 1 = more likely to be delayed).](../assets/img/flight-delays.png)

## Question
Using only what is known when a flight is scheduled (airline, departure and arrival airport, day of the week, departure time and flight length), can we predict whether it will be delayed, and which of these factors matter most?

## Data
- Source: OpenML dataset 1169 “airlines” (Bifet & Ikonomovska), built from the American Statistical Association’s 2009 Data Expo flight records: openml.org/d/1169. Downloaded 21 November 2026.
- One row is one scheduled domestic US flight on one day.
- Size: 539,383 rows and 8 variables: 6 features, a flight number (dropped as an identifier) and the target Delay (1 = delayed). 44.5% of flights were delayed.
- Cleaning: 217,000 rows that looked like duplicates were kept, because they are the same flight on different weeks, often with different outcomes. After dummy coding, the model has 55 columns.

## Method
- Logistic regression, because the target is yes/no and its coefficients become odds ratios that say how much each factor changes the odds of a delay.
- A simple two-feature model (departure hour and Southwest Airlines), with standard errors, z-tests and a prediction worked out by hand, then a full model with all features.
- 70/30 stratified train/test split; features standardized on the training set only.
- L2 regularization with C = 0.01, 1 and 100, plus a wider grid, and a comparison of classification thresholds 0.5, 0.4 and 0.3.

## Main result
The full model is right on 63.9% of test flights, against 55.5% for always predicting “not delayed” (ROC AUC 0.686). Airline and departure time matter most: each hour later raises the odds of delay by about 7%, and Southwest flights have 4 times the odds of the reference airline. Lowering the threshold to 0.4 catches 69% of delays instead of 47%, for 1.6 points of accuracy. With 377,000 training flights, regularization changes almost nothing.

## What I learned
With hundreds of thousands of rows, the penalty is almost irrelevant and every effect is “significant”, so the size of an effect matters more than its p-value. A modest accuracy often points to missing information (weather, the aircraft’s previous flight) rather than a bad model. I also learned to check rows that look like duplicates before deleting them.

## Files
| File | Contents |
|---|---|
| `flight_delays.ipynb` | the full analysis; runs from top to bottom |
| `airlines.csv` | the data |

Run it: `pip install -r ../requirements.txt`, then open the notebook and choose *Run All*.

*Course project: Homework 2, SDS 307 Modern Regression Analysis, SDU University, improved after feedback. Individual work.*
