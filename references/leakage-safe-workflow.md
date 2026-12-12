# Leakage-Safe MATLAB Workflow

Use this reference for new-subject prediction. For future visits in known subjects replace subject-disjoint validation with prespecified forward splits, checking the timing of all variables and outcomes.

## Data Intake

Require or infer:

- feature table or matrix paths
- target table path
- covariate table path, if any
- subject ID column in every table
- target column
- feature columns or feature matrix layout
- modality labels for multimodal analyses
- output directory

Always check:

- subject IDs match across feature, target, and covariate sources
- unique prediction keys (subject and, when relevant, visit or scan), with all linked rows grouped
- no label-feature misalignment
- NaN, Inf, constant, and near-zero variance features
- class counts and imbalance
- feature dimensionality relative to sample size

## Outer and Inner CV

For internal validation with tuning, use this sequence. For independent testing, tune on development data only, then freeze and evaluate once.

1. Set random seed.
2. Create feasible outer folds at the independent-unit level. Save original row indices and unit IDs. Check class counts and group overlap.
3. For each outer fold, split subjects before any data-driven operation.
4. Within the outer-training set, create inner folds preserving group boundaries and time order when applicable. Map indices back to original rows.
5. Use inner folds to tune preprocessing decisions, feature selection, models, and hyperparameters.
6. Fit the chosen pipeline on the complete outer-training set.
7. Transform the outer-test set only with parameters learned from the outer-training set.
8. Predict the outer-test set exactly once.
9. Save predictions, scores, selected features, parameters, and fold indices.
10. Report performance by repeat, or aggregate comparable out-of-fold scores for each prediction unit before scoring the ensemble. These estimands differ. Never count repeats as independent participants.

## Fold-Internal Preprocessing

Fit on training data only:

- imputation parameters
- scaling parameters
- covariate residualization coefficients
- ComBat/harmonization parameters
- PCA or dimensionality reduction bases
- feature-selection thresholds
- SMOTE/resampling operations

Resample training rows only. Apply other learned parameters to validation/test data. Never recompute parameters on validation/test data.

## Confound Control

Common covariates include age, sex, education, intracranial volume, site, scanner, head motion, framewise displacement, lesion volume, disease duration, and medication.

Within each inner training partition and again at outer refit (never use test-site data to estimate a new batch correction):

1. Center continuous covariates using training-set means.
2. Dummy-code categorical variables using training-set levels.
3. Fit residualization models on training subjects only.
4. Apply fitted covariate models to test subjects.
5. Save covariate names, coding rules, and residualization targets.

Do not residualize classification labels unless the design explicitly justifies it.

## Feature Selection

Acceptable methods, training-fold only:

- variance thresholding
- two-sample t tests for binary classification
- ANOVA or appropriate univariate tests for multiclass classification
- correlation screening for regression
- LASSO or Elastic Net selection
- CPM-style edge selection
- ReliefF when justified

Save selected features for every fold and compute selection frequency. Treat frequency as stability evidence, not as a confirmed mechanism.

## Permutation Testing

When claiming significance:

1. Establish exchangeability first. Permute independent units subject to any necessary blocks, preserving visit, family and site structure. Account for nuisance covariates with an appropriate null design. If no valid scheme exists, omit the p value. Recreate label-dependent stratification under each permutation unless a valid conditional design justifies fixed splits.
2. For internal model validation, re-run the entire nested CV pipeline for each permutation, including feature selection and tuning.
3. Compute the same primary metric for each permutation.
4. Report empirical p value as `(sum(null_metric >= observed_metric) + 1) / (n_permutations + 1)` for higher-is-better metrics, with the appropriate direction for error metrics.
5. Save the null distribution and plotting data.

## Classification Metrics

Choose applicable metrics and save the underlying predictions:

- accuracy
- balanced accuracy
- sensitivity
- specificity
- precision
- recall
- F1
- AUC, if scores are valid
- confusion matrix
- per-subject true label, predicted label, calibrated probability if available, and oriented decision score
- fold-wise and repeat-wise metrics
- repeat variability and, when supported, a confidence interval based on independent units

For multiclass tasks, add macro-F1 and class-wise metrics. Define whether AUC is one-vs-rest, macro, or micro averaged.

## Regression Metrics

Choose applicable metrics and save the underlying predictions:

- Pearson r
- Spearman r
- MAE
- RMSE
- R squared
- slope and intercept
- per-subject observed and predicted values
- fold-wise and repeat-wise metrics
- repeat variability and, when supported, a confidence interval based on independent units

For a participant-level ensemble plot use one held-out aggregate per participant. A bootstrap of frozen predictions describes conditional uncertainty and omits model refitting variability.

## Method checks

- [MRI leakage and subject dependence](https://www.nature.com/articles/s41467-024-46150-w)
- [Permutation restrictions for dependent observations](https://fsl.fmrib.ox.ac.uk/fsl/docs/statistics/palm/exchangeability_blocks.html)
