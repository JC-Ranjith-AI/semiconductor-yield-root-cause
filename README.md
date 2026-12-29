# Semiconductor Yield: Finding the Sensors Behind Failed Wafers

I used sensor data from a real chip factory to find which sensors separate passing wafers from failing ones, so a process engineer knows where to look first.

## Why I built it
In a fab, every failed wafer is lost yield and lost money. Each wafer has hundreds of sensor readings, and nobody can check all of them by hand. I study manufacturing, so I wanted a project that turns a messy sensor table into a short list of suspects an engineer can act on.

## Data
I used the [SECOM dataset](https://archive.ics.uci.edu/dataset/179/secom) from UCI (CC BY 4.0). It has 1,567 wafers and 590 sensor columns, plus a pass/fail result and a test date for each wafer. Only 104 wafers failed (about 1 in 15). The sensor names are hidden, so I call them sensor_001 to sensor_590 in file order.

What makes it hard: far more columns than failures, many blank readings, sensors that never change, and many sensors that move together.

## What I did
1. Loaded both files and stored them in a SQLite database: a `wafers` table and a long `readings` table (one row per wafer per sensor).
2. Wrote SQL queries to explore: pass/fail counts, weekly fail rate, blank readings per sensor, sensors that never change, and the pass vs fail gap for every sensor.
3. Split the wafers 75/25 into training and test sets, keeping the same fail rate in both.
4. Cleaned the sensors using training data only: dropped sensors that were more than half blank, dropped sensors that (almost) never change, filled blanks with the median, and dropped near-duplicates (correlation above 0.95). This took the data from 590 sensors down to [N] sensors.
5. Compared a baseline, an L1 logistic regression and a random forest with 5-fold cross-validation, judged on PR-AUC and ROC-AUC, not accuracy.
6. Tested whether a model on only the top 10 to 80 sensors does as well as one on all of them.
7. Picked an alarm level using example costs (a missed bad wafer vs one extra inspection), chosen on training data and checked once on the test set.
8. Ranked the sensors three ways (pass/fail gap, random forest importance, L1 weight) and kept the ones all three agree on. I also ran a Mann-Whitney test per sensor with a Benjamini-Hochberg correction, because testing hundreds of sensors makes some look important by luck.
9. Used a SQL window function (`NTILE`) to show the fail rate in each quarter of the top sensor's range.

## Results (test set: [N] wafers, [N] failed)
- Cleaning: 590 -> [N] (mostly blank removed) -> [N] (never change removed) -> [N] sensors (near-duplicates removed).
- Best model by cross-validation: [model], CV PR-AUC [x.xx]. Random guessing scores about 0.07.
- On the test set: PR-AUC [x.xx], ROC-AUC [x.xx].
- At the cost-based alarm level it caught [N] of [N] failed wafers while flagging [N] wafers for inspection.
- [N] sensors were in the top 20 of all three ranking methods. The strongest were [sensor], [sensor] and [sensor].
- In the top quarter of [sensor], [x]% of wafers failed, compared with [x]% in the bottom quarter.

## What I would tell the process engineer
These sensors are where I would start looking, but they are suspects, not proven causes. The data only shows that these readings go together with failures. To confirm a cause, the next step is to map each sensor to its tool and process step and check it with a controlled test.

## How to run
Open `secom_yield_root_cause.ipynb` in Google Colab and choose Runtime > Run all. The data downloads from UCI automatically. The notebook also saves `secom.db` (the SQLite database) and `sensor_ranking.csv`.

## Tools
Python, SQL (SQLite), pandas, NumPy, SciPy, scikit-learn, Matplotlib, seaborn

## Limits and next steps
The data covers a few months from one fab, and the sensor names are hidden, so I can't link a sensor to a real process step. With about 100 failures, scores move a lot between folds. Next I want to try a time-based split (train on older wafers, test on newer ones), use SHAP to explain single wafers, and look at whether failures cluster after certain events.
