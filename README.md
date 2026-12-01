# Machine Learning Portfolio

Ten statistical-learning projects in Python, from linear regression to SVMs and gradient boosting.
Each folder holds a notebook with the full analysis (data cleaning → model → evaluation → interpretation) and the dataset it uses.

Coursework for *Machine Learning* at Universidad de Monterrey (UDEM), 2025.
Notebook text is in Spanish; code and results are self-explanatory.

## Projects

| # | Project | Dataset | Methods | Key result |
|---|---|---|---|---|
| 01 | [Linear regression from scratch](01-linear-regression) | World happiness vs. GDP | Closed-form OLS (β₀, β₁), RSS, SE, confidence intervals, checked against `statsmodels` | R² = 0.22 |
| 02 | [Multiple regression](02-multiple-regression) | NASA airfoil self-noise (1,503 obs.) | Multiple OLS, 70/30 split, RSE | R² = 0.51, all predictors significant |
| 03 | [Feature selection](03-feature-selection) | Red wine quality (1,599 obs., 11 features) | Forward & backward sequential feature selection (`mlxtend`) | Test R² = 0.37 with a reduced feature set |
| 04 | [Regression diagnostics](04-regression-diagnostics) | Student performance | One-hot encoding, Tukey outliers, correlation/multicollinearity analysis, interaction terms | Showed G2 ↔ G3 collinearity (r = 0.90) dominates the model |
| 05 | [Non-linear regression](05-nonlinear-regression) | Hand-in time vs. grade (432 obs.) | Polynomial, piecewise (segmented) regression, KNN regression (k = 5, 12, 20) | Compared models by RSE |
| 06 | [Liga MX – regression](06-liga-mx-regression) | Liga MX matches 2016–2023 | Forward selection, linear vs. polynomial regression | MSE 0.187 → 0.159 with polynomial terms |
| 07 | [Liga MX – logistic regression](07-logistic-regression) | Liga MX matches 2016–2023 | Logistic regression, 5-fold CV, threshold tuning, ROC | CV accuracy 77.3 %, AUC 0.86 |
| 08 | [Liga MX – LDA & decision trees](08-lda-decision-trees) | Liga MX matches 2016–2023 | GLM, LDA, decision tree with cost-complexity pruning | Accuracy 0.75, F1 0.79 |
| 09 | [SVM & multiple testing](09-svm-multiple-testing) | Khan gene expression (83 samples × 2,308 genes, 4 cancer types) | t-test, ANOVA, Bonferroni / Holm / Benjamini–Hochberg, SVM (linear, poly, RBF) | 94–100 % accuracy (discussed possible leakage) |
| 10 | [Kaggle: Spaceship Titanic](10-kaggle-spaceship-titanic) | Kaggle competition (8,693 passengers) | Imputation, logistic regression, LDA, pruned tree, Random Forest, XGBoost | **XGBoost 79.6 %** test accuracy |

## Highlights

<p align="center">
  <img src="assets/08-lda-decision-trees.png" width="48%" alt="Pruned decision tree predicting Liga MX home wins">
  <img src="assets/10-kaggle-spaceship-titanic.png" width="40%" alt="Random Forest confusion matrix on Spaceship Titanic">
</p>
<p align="center">
  <img src="assets/02-multiple-regression.png" width="44%" alt="Predicted vs. real sound pressure, airfoil dataset">
  <img src="assets/05-nonlinear-regression.png" width="44%" alt="Polynomial, segmented and KNN regression compared">
</p>

## Tech stack

Python · NumPy · pandas · scikit-learn · statsmodels · XGBoost · mlxtend · Matplotlib · seaborn · Jupyter

## How to run

```bash
git clone https://github.com/Nancycrack14/machine-learning-portfolio.git
cd machine-learning-portfolio
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open any notebook; each one reads its CSV from its own folder.
For project 10, download `train.csv` from the [Kaggle competition page](https://www.kaggle.com/competitions/spaceship-titanic/data) (Kaggle's rules do not allow redistributing the data) and put it in `10-kaggle-spaceship-titanic/`.

## Data sources

Happiness/GDP, NASA airfoil self-noise, wine quality and student performance are public UCI / open datasets provided as course material.
Khan gene expression comes from *An Introduction to Statistical Learning* (ISLR).
The Liga MX dataset holds public match results from 2016 to 2023.

## License

Code: [MIT](LICENSE). Datasets belong to their original authors.
