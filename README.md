# Milwaukee Housing Price Prediction

**Authors:** Mosa Abduljalil and Abdul Ennin  
**Course:** Data Mining and Machine Learning, Marquette University

## Overview

This project examines how well historical sales, property characteristics,
and neighborhood location can predict residential sale prices in Milwaukee,
Wisconsin. The cleaned dataset contains 26,170 sales records from 2019 through
part of 2026.

## Results

We compared a median-price baseline, linear regression, a decision tree,
random forest, and XGBoost across three train/test splits.

| Evaluation split | Model with the lowest MAE | MAE | R² |
|---|---|---:|---:|
| Chronological | Linear regression | $37,024 | 0.759 |
| Random 80/20 | XGBoost | $32,523 | 0.765 |
| 80/20 stratified by sale year | Linear regression | $31,197 | 0.835 |

Mean absolute error (MAE) is the average difference, in dollars, between
predicted and actual sale prices. The chronological split is the most relevant
comparison for predicting later sales because it trains on earlier years and
tests on later years.

![Mean absolute error by model and evaluation split](figures/compareMAE.png)

## Run the project

1. From the repository folder, install the packages with
   `python -m pip install -r requirements.txt`.
2. Start JupyterLab with `jupyter lab` and open `modeling.ipynb`. The notebook
   reads `milwaukee_home_sales_cleaned.csv` and defaults to the stratified split.
3. To rebuild the cleaned dataset, run `preprocessing.ipynb` first. It
   expects eight annual CSVs under `data/PropertyValue/`.

## Data source

[City of Milwaukee Assessor’s Office](https://city.milwaukee.gov/assessor/data)
