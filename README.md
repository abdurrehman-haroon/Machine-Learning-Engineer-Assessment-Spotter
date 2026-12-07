# Freight Rate Prediction — Spotter ML Engineer Assessment

Predict `posted_rate` for truckload freight from lane, equipment, weight, date and market signals.

**Report:** [`report.pdf`](report.pdf) covers the data findings, cleaning, validation and data split approach, model results and the December chart.

## Project layout

```
data/                    train_test.csv, validation.csv, template + December inputs
notebooks/solution.ipynb full pipeline: EDA, cleaning, features, validation, model, predictions
score.py                 provided scorer (validates files, draws December chart)
report.pdf               written report (validation, split approach, December chart)
validation_predictions.csv  predictions for the 12,000 validation loads
docs/                    original assessment brief + Claude Code session transcript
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

## AI assistance

I used **Claude Code** (an AI coding assistant) during this assessment. The decisions (what to check, how to clean, which features and model to keep or drop) were made and reviewed by me, and the notebook comments are my own notes.

The full working session is included for transparency: [`docs/claude_session_transcript.md`](docs/claude_session_transcript.md).
It covers my messages and Claude's replies, with tool calls summarised and long outputs truncated. Private details (emails, accounts, download links) are redacted.
