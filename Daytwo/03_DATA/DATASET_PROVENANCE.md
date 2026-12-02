# Dataset provenance and caution

**Teaching dataset:** Fisher Iris flower measurements, bundled with scikit-learn via `load_iris(as_frame=True)`. The export has 150 observations, four original numeric variables and a derived text `species` label mapped from documented target names. Numeric measurements are unchanged. Source: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html. This scikit-learn version contains documented corrections relative to the UCI copy.

**Independent lab dataset:** scikit-learn `load_diabetes(as_frame=True, scaled=True)`, 442 rows, 10 already standardised baseline predictors and a quantitative disease progression target. Values are distributed as provided in the installed scikit-learn release, without instructional mutations. `s1`–`s6` are coded serum measurements; avoid interpreting their magnitudes as original clinical units. Documentation: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html.

Both are public educational/research datasets bundled with scikit-learn. Do not infer causation or use the exercise for clinical decisions. The teacher notebook and lab use deliberately different domains. The files are provided offline to avoid downloads during class.
