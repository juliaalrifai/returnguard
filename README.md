# ReturnGuard | From Prediction to Business Decisions

Collaborative McGill Desautels Business Analytics project, November 2026.

## Overview
ReturnGuard combines machine learning, statistical analysis and economic decision optimization to identify online fashion purchases at risk of return and evaluate when preventive interventions may be worthwhile.

## Methodology
- ASOS GraphReturns research dataset: approximately 2.8 million purchase records, with approximately 1.8 million retained after preparation.
- Feature availability and leakage checks; eight logistic regression and LightGBM configurations.
- Five-fold customer-grouped cross-validation, feature ablation, probability calibration and later-period benchmarking.
- Multivariable logistic regression with customer-clustered standard errors and Benjamini–Hochberg correction for association analysis.

## Results
| Metric | Result |
|---|---:|
| Cross-validation AUC | 0.688 |
| Later-period benchmark AUC | 0.687 |
| Lowest-risk decile observed return rate | 22.8% |
| Highest-risk decile observed return rate | 79% |

## Economic decision framework
Intervene when return probability × intervention effectiveness × return cost exceeds intervention cost. We evaluated 100 economic scenarios. In an illustrative scenario, the economic decision rule produced 17.3 units of simulated net benefit per 100 purchases versus 13.4 for the maximum-F1 threshold. These are simulated results, not realized savings.

![Economic decision framework](returnguard_economics.png)

## My contributions
Contributed to data preparation, feature analysis, predictive modeling, evaluation, interpretation, business decision framing and final presentation as part of a team.

## Limitations
Feature availability requires validation; missing purchase timestamps limit historical features. The later-period benchmark was previously inspected, so independent validation and controlled intervention testing are needed. Associations do not establish causation.

## Files
- [Python notebook](ReturnGuard_Business_Threshold_Revised.ipynb)
- [HTML analysis export](ReturnGuard_Business_Threshold_Revised.html)

## Tools
Python, Pandas, NumPy, Scikit-learn, LightGBM, Statsmodels.

[Portfolio](https://juliaalrifai.github.io/)
