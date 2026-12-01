# CS1090A — Section Notebooks (2026)

Section materials for **CS1090A: Introduction to Data Science** (Harvard, Fall 2026).

Instructors: Pavlos Protopapas, Kevin Rader · Preceptor: Chris Gumb

## Running these

**Cloning is the recommended path.** Sections that read local inputs need the `data/` folder beside the notebook, not just the notebook file. Other sections, including Section 8, generate data locally or use built-in datasets. Cloning also supplies the dependency files:

```bash
git clone --branch sec12-2026e https://github.com/Harvard-CS1090/2026-CS1090A-public
cd 2026-CS1090A-public/sec12
uv run jupyter lab
```

That is the whole setup — the same [uv](https://docs.astral.sh/uv/) you installed for HW0. `uv run` reads `pyproject.toml`, builds the environment the first time, and opens JupyterLab. Nothing to activate, nothing to install by hand.

If you'd rather do it the way HW0 Part 1 walked through, each section also ships a `requirements.txt`:

```bash
uv venv
uv pip install -r requirements.txt
source .venv/bin/activate     # Windows: .venv\Scripts\activate
jupyter lab
```

**Colab** is the one-click fallback — no local Python needed. The badge below opens the notebook. When a section needs local data or helper files, a setup cell fetches them; sections such as Section 8 do not need that fetch step.

**Do `File → Save a copy in Drive` before you start.** Opening from GitHub gives you a notebook you can type in and run straight away, but with nowhere to save it — close the tab and the work is gone. Saving a copy first gives you one that persists. Separately, the *files* Colab creates (your `data/` folder, anything you write to disk) are wiped when the session ends, so download anything you want to keep.

## Sections

### Section 1 — Web Scraping, Caching and Reproducibility

Fetch a page with `requests`, parse it with BeautifulSoup, cache it to disk, and pin a Wayback snapshot so the result still runs next year.

[Student](sec01/cs1090a_sec01_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec01/cs1090a_sec01_student.ipynb)

Supplemental: [mediawiki api](sec01/supplemental/mediawiki_api.ipynb)

### Section 2 — Pandas and Plotting

Build a DataFrame, give each column the right dtype, audit it for duplicates and implausible values, and plot it — including how to recognise a chart that runs without error and still misleads.

[Student](sec02/cs1090a_sec02_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec02/cs1090a_sec02_student.ipynb)

Supplemental: [advanced visualization](sec02/supplemental/advanced_visualization.ipynb) · [duckdb sql on files](sec02/supplemental/duckdb_sql_on_files.ipynb) · [matplotlib seaborn reference](sec02/supplemental/matplotlib_seaborn_reference.ipynb) · [pandas quickstart](sec02/supplemental/pandas_quickstart.ipynb) · [polars intro](sec02/supplemental/polars_intro.ipynb)

### Section 3 — Regression and One-Hot Encoding

Fit a straight line and k-nearest-neighbours through one predictor, read the slope in the units of the target, then one-hot encode a categorical column and watch a coefficient change sign when it is added — the same models run without error either way.

[Student](sec03/cs1090a_sec03_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec03/cs1090a_sec03_student.ipynb)

### Section 4 — Cross-validation and Model Selection

Fit polynomial models of rising degree, watch a single validation split crown a different winner each time it is redrawn, then build k-fold cross-validation by hand and use the spread across the folds to choose a degree — before opening the test set once, at the end.

[Student](sec04/cs1090a_sec04_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec04/cs1090a_sec04_student.ipynb)

### Section 5 — Bootstrap Uncertainty and Regularization

Fit a linear model with ten predictors to diabetes data and use the bootstrap to measure how much each coefficient changes from one resample of the patients to the next. Then add squared and interaction terms, see the training score rise while the validation score falls, and use cross-validation on the training rows to choose a ridge or lasso penalty.

[Student](sec05/cs1090a_sec05_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec05/cs1090a_sec05_student.ipynb)

### Section 6 — Missing Data and Principal Components

Delete body-mass values from the penguin data under three different rules, then compare complete-case analysis, mean imputation and regression imputation against the values that were deleted. Then run principal component analysis on the four measurements, see why the columns must be standardized first, and choose how many components to keep.

[Student](sec06/cs1090a_sec06_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec06/cs1090a_sec06_student.ipynb)

### Section 7 — Logistic Regression

Predict whether a breast tumor is malignant from measurements of its cell nuclei. A least-squares line fitted to the 0/1 outcome gives values below 0 and above 1, so fit logistic regression instead and read its slope as an odds ratio. Then draw the decision boundary for two predictors, curve it with polynomial terms and an L1 penalty, use permutation importance to find which of ten predictors the model relies on, and choose a classification threshold from out-of-fold predictions before using the test set once.

[Student](sec07/cs1090a_sec07_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec07/cs1090a_sec07_student.ipynb)

### Section 8 — Bayesian Inference

Use simulated heights to combine a normal prior and likelihood, compute the posterior mean and credible interval, and see how prior uncertainty and sample size change the result. Extend the same update to a regression slope. The full interval comparison, Beta-Bernoulli example, and Bayesian logistic regression are optional appendices, not additional live-section targets.

[Student](sec08/cs1090a_sec08_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec08/cs1090a_sec08_student.ipynb)

### Section 9 — Bayesian Logistic Regression, Sampling, and Hierarchical Models

Write the data-generating process for a logistic model of the breast tumor data and choose a prior for its slope with a prior predictive simulation. Sample the posterior with a Metropolis-Hastings sampler written by hand, check the chains with trace plots, R-hat and effective sample size, then fit the same model in PyMC and predict for new tumors. Finish with the eight schools hierarchical model and see how partial pooling shrinks each school's estimate. Hamiltonian Monte Carlo and the remaining extensions are optional appendices.

[Student](sec09/cs1090a_sec09_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec09/cs1090a_sec09_student.ipynb)

### Section 10 — Decision Trees

Build a decision tree by hand on twelve penguins: compute the Gini impurity of each candidate split, choose the best one, and write a function that repeats the search inside each region. Use the tree to classify penguins it has not seen, then fit the same tree with scikit-learn and see how its stopping conditions control its size. Finish by comparing a tree with logistic regression and k-nearest neighbors on the penguin species and looking at the errors each model makes. Cost-complexity pruning and regression trees are optional appendices.

[Student](sec10/cs1090a_sec10_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec10/cs1090a_sec10_student.ipynb)

### Section 11 — Random Forests: Imbalanced Classes, Tuning and Interpretation

Use a random forest to find the good wines in a data set where only one wine in five is rated good. See what accuracy hides when one class is rare, then compare four corrections (class weights, undersampling, oversampling and SMOTE) on predictions the forest did not train on, and see why resampling has to happen inside each training fold. Tune max_features with out-of-bag predictions and judge whether the differences are larger than the noise. Finish by asking what the forest learned, with MDI and out-of-fold permutation importance, and by explaining one missed wine with LIME. Class weights for a single tree, grid searches and bagging itself are optional appendices.

[Student](sec11/cs1090a_sec11_student.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec11/cs1090a_sec11_student.ipynb)

### Section 12 — Boosting: Gradient Boosting, AdaBoost and XGBoost

Build gradient boosting by hand, fitting regression stumps to the residuals of a noisy sine wave. Then fit AdaBoost by hand and follow the weights of individual points through three stumps. Use AdaBoostClassifier to classify spam emails, tune GradientBoostingRegressor on California housing, and fit and tune an XGBoost regressor. Deriving both algorithms from their loss functions, and bias and variance, are optional appendices.

[Student](sec12/cs1090a_sec12_student.ipynb) · [Solutions](sec12/cs1090a_sec12_solutions.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harvard-CS1090/2026-CS1090A-public/blob/sec12-2026e/sec12/cs1090a_sec12_student.ipynb)

## A note on the data files

Several notebooks read **recorded** HTTP responses and cached pages rather than fetching live. That is deliberate, not a workaround: a live request returns something different for every student and different again next year, and a classroom's worth of simultaneous requests is exactly what rate limits exist to stop. You still write and run real requests — see Section 1, Part 1.
