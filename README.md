# Freight Rate Prediction — Spotter ML Engineer Assessment

Predict `posted_rate` for truckload freight from lane, equipment, weight, date and market signals.

## Project layout

```
data/                    train_test.csv, validation.csv, template + December inputs
notebooks/solution.ipynb full pipeline: EDA, cleaning, features, validation, model, predictions
score.py                 provided scorer (validates files, draws December chart)
docs/                    original assessment brief
```

## Setup

Requires Python 3.10+.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

1. Open `notebooks/solution.ipynb` and run all cells. It writes `validation_predictions.csv` (project root) and fills `data/december_chart_inputs.csv`.
2. Run the scorer from the project root:

```bash
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```

The scorer writes `scorer_results/candidate_december.png`.
