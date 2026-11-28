# House Price Prediction — Advanced Regression Techniques

## Project Overview

An advanced machine learning regression system for predicting residential property prices using the Ames Housing dataset.

Originally developed as a  Machine Learning assignment, the project evolved through seven model generations, incorporating advanced statistical regression, gradient boosting, feature engineering, residual correction, and ensemble learning.

## Kaggle Achievement

- **Competition:** House Prices – Advanced Regression Techniques
- **Achieved Leaderboard Rank:** #147
- **Best Public Score:** 0.11149
- **Initial Score:** 0.12079
- **Overall Error Reduction:** 7.70%
- **Total Submissions:** 10
- **Final Model:** V7

![Kaggle Leaderboard Achievement](images/kaggle_final_result.png)

## Model Performance

| Version | Public Kaggle Score |
|---|---:|
| V1 | 0.12079 |
| V2 | 0.12038 |
| V3 | 0.12771 |
| V4 | 0.11904 |
| V5 | 0.11289 |
| V6 | 0.11270 |
| V7 | **0.11149** |

## Machine Learning Techniques

- Exploratory Data Analysis
- Missing Value Handling
- Domain-Specific Feature Engineering
- Linear Regression
- Polynomial Regression
- Ridge Regression
- Lasso Regression
- ElasticNet Regression
- CatBoost
- XGBoost
- LightGBM
- Kernel-Based Regression
- Robust Hedonic Regression
- Cross-Fitted Residual Correction
- Comparable-Property Valuation
- Ensemble Learning

## Final Model Architecture

The V7 prediction system uses a specialized ensemble for normal property sales:

- 70% V6 Residual-Corrected Ensemble
- 15% Robust Hedonic Regression
- 15% Area-Adjusted XGBoost

For non-normal sales, the system preserves the V6 prediction strategy.

All final ensemble predictions are combined in logarithmic price space.

## Model Validation

The final model was evaluated using multiple five-fold cross-validation configurations.

| Validation Seed | V6 | V7 |
|---|---:|---:|
| 42 | 0.119670 | 0.118959 |
| 137 | 0.108092 | 0.107266 |
| 2026 | 0.111781 | 0.110967 |
| 31415 | 0.108372 | 0.107886 |
| 7853 | 0.109271 | 0.108551 |

The final four-seed averaged out-of-fold Log RMSE was **0.108519**.

Local validation scores and public Kaggle leaderboard scores are reported separately.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- CatBoost
- XGBoost
- LightGBM
- Jupyter Notebook
- Google Colab

## Dataset

The dataset contains:

- 1,460 training observations
- 1,459 testing observations
- 79 explanatory variables
- SalePrice as the regression target

Dataset source: [Kaggle House Prices Competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

Download the original competition dataset from Kaggle and place it in the local data directory.

## Installation and Usage

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open `House_Price_Prediction_V7_Final.ipynb` using Jupyter Notebook or Google Colab.

Ensure the required datasets are available and execute the notebook sequentially.

## Research and Experimentation

The project investigates regularization, nonlinear regression, comparable-property matching, residual correction, feature transformations, and specialized ensemble strategies.

The final V7 optimization round recorded 366 experimental evaluations across 91 configurations.

## Limitations

The validation configurations reuse the same underlying labeled dataset. Therefore, cross-validation performance does not guarantee identical performance on unseen data.

## Conclusion

This project demonstrates the complete machine learning workflow, from foundational regression techniques to advanced ensemble optimization, achieving a public Kaggle score of 0.11149 and leaderboard rank #147.