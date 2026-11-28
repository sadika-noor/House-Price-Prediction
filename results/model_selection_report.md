# V7 model selection report

## Decision
V7 is supported for the final submission, but an improvement on Kaggle is not guaranteed. The confirmed public V6 score is 0.11270 (user screenshot). V7's local scores are not public leaderboard results.

## Audit
All six original inputs and the three notebooks (68, 38, 42 cells), experiment tables and OOF/submission diagnostic CSVs were inspected; the actual filenames use numbered suffixes. V6 combines four V4 models, a 10% robust ridge replacement, and cross-fitted Student-kernel correction estimated from clean ElasticNet residuals. Cached V6 component predictions reproduce the uploaded submission to a maximum absolute dollar difference of 1.34e-09. This is reconstruction from saved component predictions, not retraining all historical V6 estimators. V7 independently re-executed the correction and matched the V6 split scores. The new confirmation split trained all V6 models anew. The residual correction is a proxy based on ElasticNet, not true ensemble residuals. V4/V6 treat some unknown categories as absence; historical tuning reused labels and random seeds, so fresh splits are not external validation. All primary validation observations are retained. No Id used as a feature; no external target data.

## Selection protocol
Development seeds 42, 137, 2026, 31415; require mean paired seed gain >= 0.00025, at least three of four improvements, mean normal-sale gain >= 0.00025 and no split regression exceeding 0.0005. Select highest mean seed gain among eligible models. Locked before seed 7853 confirmation. Accept only if pooled and normal-sale RMSE improve on 7853. Confirmation uses previously reused labels and is not an independent test set. Use the original four-seed test ensemble (not confirmation predictions) to preserve comparison and rare-sale outputs.

## Experiments
91 configurations across 4 development seeds and 2 locked confirmation evaluations, 366 logged rows. The new hedonic model uses weighted effective living space, log land area, quality-condition-age terms, ordinal quality scores, fold-fitted standardization and one-hot encoding, robust IRLS ridge (alpha 7). Offset XGBoost predicts log price less 0.72 × log effective area and adds the offset back. It uses 600 trees, depth 3, learning rate 0.035, min child weight 5, subsample 0.85, colsample 0.75, lambda 5. Evaluated residual boosting, quality-adjusted offsets, local linear regression, expanded similarity kernels, adaptive shrinkage, correction scaling and base weights. Many flexible alternatives lost stability. Locked candidate: ordinary hedonic plus offset area 0.3. On Normal sales, 70% V6 + 15% hedonic + 15% offset XGBoost in log space; non-normal sales remain V6. In the data, 1,198 training and 1,204 test properties are Normal.

## Actual validation
| protocol                             |       V6 |       V7 |   improvement |   V6_normal |   V7_normal |
|:-------------------------------------|---------:|---------:|--------------:|------------:|------------:|
| 42                                   | 0.119670 | 0.118959 |      0.000711 |    0.088753 |    0.087580 |
| 137                                  | 0.108092 | 0.107266 |      0.000826 |    0.087846 |    0.086604 |
| 2026                                 | 0.111781 | 0.110967 |      0.000814 |    0.088700 |    0.087445 |
| 31415                                | 0.108372 | 0.107886 |      0.000486 |    0.087100 |    0.086362 |
| 7853 confirmation (locked candidate) | 0.109271 | 0.108551 |      0.000720 |    0.086832 |    0.085725 |
| four-seed averaged OOF               | 0.109084 | 0.108519 |      0.000565 |    0.086963 |    0.086097 |

Paired descriptive bootstrap 95% interval for four-seed averaged OOF RMSE gain: [0.000169, 0.001006]. Resamples houses rather than treating repeated folds as independent; conditional on fitted predictions and adaptive model selection, not an unbiased confidence interval for future score.

## Submission integrity
All 1,459 IDs ordered correctly, finite strictly positive prices, correct columns. Median absolute prediction change 0.401%; maximum absolute change 5.560%. Non-normal changes are zero up to floating-point rounding; the previous rare-transaction correction is protected.

## Limitations and unfinished work
No independent held-out external data; prior iterations used all training labels. The baseline is cached for development seeds and retrained on confirmation; the historical notebook is not fully rerun. The exported notebook is syntax checked, core workflow was actually executed, end-to-end notebook execution is not claimed. Larger Optuna search, full nested tuning of every hyperparameter, repeated 10-fold CV, target encoding, full-data refits, modern pretrained model provenance, and advanced distribution adaptation remain unfinished. The new candidate has small absolute gains and no guarantee of breaking 0.110. No test prices used.

## Reproduce
Upload train, test, sample submission, data description, V4 and V6 submissions into Colab. Run all cells, preferably on CPU. The notebook calculates the V6 reference, executes V7 and applies the locked selection protocol, saves outputs in v7_outputs. Exact prediction reproducibility can vary across library versions.
