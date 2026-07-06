# regdiag real-world demo

`california_housing_demo.ipynb` runs [`regdiag`](https://pypi.org/project/regdiag/)
against a real dataset (scikit-learn's California Housing, ~20,640 rows) instead of
a synthetic toy example. It walks through:

1. Fitting `sklearn.linear_model.LinearRegression` and diagnosing it with
   `regdiag.diagnose()` — real heteroscedasticity, VIF, and Cook's-distance output.
2. Fitting the same data with `statsmodels.OLS` to show the dual-backend support.
3. Fitting a `RandomForestRegressor` to show the generic (black-box) fallback mode,
   including `regdiag` refusing to compute VIF/leverage for it.
4. Using the diagnostics to motivate comparing the linear model against the random
   forest on held-out RMSE.

This folder is self-contained (its own `requirements.txt`) and doesn't depend on
anything else in the repo, so it can be moved/copied elsewhere independently.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook california_housing_demo.ipynb
```
