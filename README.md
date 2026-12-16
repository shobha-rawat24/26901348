# ML Laboratory Examination 2026

**Roll No.:** 26901348
**Programme:** M.Tech Artificial Intelligence, 2026 Batch
**Institute:** Dr B R Ambedkar National Institute of Technology Jalandhar

## Repository structure

```
26901348/
    easy.ipynb
    moderate.ipynb
    hard.ipynb
    README.md
    requirements.txt
```

## Questions attempted

| Notebook | Question | Dataset | Task |
|---|---|---|---|
| easy.ipynb | Q1 (Easy) | DS04 Housing Prices | Multiple OLS to predict price from area, stories and bathrooms. Report test errors and coefficient signs. |
| moderate.ipynb | Q2 (Moderate) | DS11 Mall Customer Segmentation | K-Means on age, income, spending score and spending/income ratio. Compare scaled and unscaled data for k from 2 to 5 using silhouette score. |
| hard.ipynb | Q3 (Hard) | DS03 Advertising | Compare additive OLS with OLS using pairwise interactions by 3-fold CV. Plot holdout residuals and estimate sales for two allocations of the same total budget. |

## Dataset sources

| Question | Dataset | File | Link |
|---|---|---|---|
| Q1 | Housing Prices Dataset | Housing.csv | https://www.kaggle.com/datasets/yasserh/housing-prices-dataset |
| Q2 | Mall Customer Segmentation Data | Mall_Customers.csv | https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python |
| Q3 | Advertising | Advertising.csv | https://raw.githubusercontent.com/UCLSPP/datasets/master/data/Advertising.csv |

The datasets are not uploaded to this repository. Please download them from the links above.

## How to run

1. Install the requirements:

   ```
   pip install -r requirements.txt
   ```

2. Download the three CSV files from the links above and keep them in the same folder as the notebooks (`Housing.csv`, `Mall_Customers.csv`, `Advertising.csv`).

3. Start Jupyter and run each notebook from top to bottom:

   ```
   jupyter notebook
   ```

The notebooks were originally run on Kaggle. The executed outputs, charts and interpretations are saved in each notebook.

## Method followed in all notebooks

- Python with NumPy, Pandas, Matplotlib, Seaborn and Scikit-learn.
- Duplicates, missing values and invalid values were checked before modelling. None were found in any of the three datasets.
- Train/test split of 80:20 with `random_state=42`. Q1 and Q3 use the training data for model selection, and the test set is used only once for the final result.
- Q1 uses 5-fold cross-validation on the training data.
- Q2 is unsupervised, so there is no target and no test split. K-Means uses k-means++, `n_init=10` and `random_state=42` on the full feature data.
- Q3 uses `KFold(3, shuffle=True, random_state=42)` and selects the model by CV RMSE.
- Each notebook contains EDA (overview, missing values chart, univariate and bivariate plots, correlation heatmap), preprocessing decisions, model evaluation and a short interpretation.

## Main results

**Q1.** The fitted equation is price = 248,076 + 353.60 x area + 531,359 x stories + 1,334,082 x bathrooms. All three coefficients are positive. Test MAE is 1,170,655, test RMSE is 1,576,788 and test R2 is 0.508, compared with a baseline RMSE of 2,268,298 for the training mean.

**Q2.** Both the scaled and the unscaled runs select k = 5 by silhouette score (0.410 scaled, 0.444 unscaled). Without scaling, income and spending score dominate the distance, so the age and ratio features have very little effect. The ARI between the two clusterings is 0.574.

**Q3.** The interaction model has a lower CV RMSE than the additive model (1.00 against 1.66) and was selected. On the holdout set it gives RMSE 0.887 and R2 0.975, against RMSE 1.782 and R2 0.899 for the additive model. The sales estimates for the two budget allocations are model predictions only and are not causal effects.
