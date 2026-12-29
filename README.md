# Freight rate prediction

Predicts the price of 12,000 truck loads in November and December 2025 from 48,000 loads booked in January to October. On months it had not seen, the model is off by 1.3% per load on average. That leaves out the 1.4% of loads whose recorded price is clearly broken; with them included, the error is 3.6%.

## Files

| File | What it is |
|---|---|
| `freight_rate_model.ipynb` | Data checks, validation, the first model, what its errors showed, the improved model and the final predictions |
| `eda_and_feature_test.ipynb` | Exploration of the raw columns, and a test of what each feature adds |
| `validation_predictions.csv` | Final predictions: `load_id`, `predicted_rate` |
| `data/december_chart_inputs.csv` | December loads with `predicted_rate` filled in |
| `Freight_Rate_Report.pdf` | Report with the validation approach and the December chart |
| `score.py` | Spotter's checker, unchanged |

## Run it

1. Put Spotter's files in `data/` with these names: `train_test.csv`, `validation.csv`, `validation_predictions_template.csv`, `december_chart_inputs.csv`. The first three are not in this repository because they belong to Spotter.
2. Install the packages (tested with Python 3.12):

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

3. Run the notebook. It takes under a minute and writes both prediction files.

```bash
jupyter nbconvert --to notebook --execute --inplace freight_rate_model.ipynb
```

4. Check the files with Spotter's scorer:

```bash
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```
