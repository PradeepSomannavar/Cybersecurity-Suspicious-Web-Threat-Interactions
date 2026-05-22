# Uber Trip Analysis and Forecasting

This project analyzes Uber pickup activity in New York City using 2014 raw trip data. It combines exploratory data analysis, geospatial visualization, hourly time-series aggregation, seasonal decomposition, and machine learning based demand forecasting.

The main work is contained in a Jupyter Notebook: [`Uber Trip Analysis/Uber_Trip_Analysis_and_Forecasting.ipynb`](Uber%20Trip%20Analysis/Uber_Trip_Analysis_and_Forecasting.ipynb).

## Project Highlights

- Loads and combines monthly Uber trip CSV files from April to September 2014.
- Cleans and parses pickup timestamps.
- Extracts useful time features such as hour, day of week, and month.
- Visualizes pickup volume by hour, weekday, and month.
- Plots pickup locations using latitude and longitude.
- Resamples trips into hourly counts for time-series modeling.
- Performs seasonal decomposition with a 24-hour seasonality period.
- Builds lagged features for supervised forecasting.
- Trains and evaluates an XGBoost regressor with time-series cross-validation.

## Repository Structure

```text
.
+-- README.md
`-- Uber Trip Analysis/
    |-- Uber_Trip_Analysis_and_Forecasting.ipynb
    |-- uber-raw-data-apr14.csv
    |-- uber-raw-data-may14.csv
    |-- uber-raw-data-jun14.csv
    |-- uber-raw-data-jul14.csv
    |-- uber-raw-data-aug14.csv
    `-- uber-raw-data-sep14.csv
```

## Dataset

The CSV files contain Uber pickup records with the following columns:

| Column | Description |
| --- | --- |
| `Date/Time` | Pickup timestamp |
| `Lat` | Pickup latitude |
| `Lon` | Pickup longitude |
| `Base` | Uber base code |

Included data files:

| File | Rows |
| --- | ---: |
| `uber-raw-data-apr14.csv` | 107,217 |
| `uber-raw-data-may14.csv` | 13,056 |
| `uber-raw-data-jun14.csv` | 12,580 |
| `uber-raw-data-jul14.csv` | 12,899 |
| `uber-raw-data-aug14.csv` | 12,999 |
| `uber-raw-data-sep14.csv` | 12,391 |

Total records included: 171,142.

## Tech Stack

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- XGBoost

## Setup

1. Clone the repository:

```bash
git clone <your-repository-url>
cd <your-repository-name>
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

On macOS or Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn xgboost jupyter
```

4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open:

```text
Uber Trip Analysis/Uber_Trip_Analysis_and_Forecasting.ipynb
```

Run the notebook cells from top to bottom.

## Analysis Workflow

1. Import libraries and helper functions.
2. Read all monthly CSV files.
3. Combine records into one DataFrame.
4. Convert `Date/Time` to a datetime field.
5. Create time-based features:
   - hour of day
   - day of week
   - month
6. Explore trip patterns with count plots.
7. Visualize pickup locations with latitude and longitude.
8. Convert pickups into an hourly trip-count time series.
9. Decompose the time series into observed, trend, seasonal, and residual components.
10. Create lagged features for forecasting.
11. Train and tune an XGBoost model using `TimeSeriesSplit`.
12. Evaluate predictions with Mean Absolute Percentage Error.

## Model Result

The notebook records the following XGBoost result:

```text
Best XGBoost params:
{
  "colsample_bytree": 0.8,
  "learning_rate": 0.1,
  "max_depth": 6,
  "n_estimators": 200,
  "subsample": 1.0
}

XGBoost MAPE: 16.57%
```

## Notes

- The notebook assumes the CSV files are in the same folder as the notebook.
- The forecasting task uses historical lagged hourly trip counts to predict future hourly demand.
- If you move the notebook or data files, update the file paths in the notebook before running it.

## License

No license has been added yet. Add one before public reuse if you want to define how others can use this project.
