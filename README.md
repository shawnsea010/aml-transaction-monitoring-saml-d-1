# aml-transaction-monitoring-saml-d-1
# AML Transaction Monitoring: Alert Rules vs Machine Learning

A learning project on synthetic data, comparing rule-based alerts with a Random Forest.

**Dataset:** [SAML-D](https://www.kaggle.com/datasets/berkanoztas/synthetic-transaction-monitoring-dataset-aml) (about 9.5 million transactions)

## Steps
1. Load and explore the data
2. Build risk features
3. Test five alert rules
4. Train a Random Forest using a time-based split
5. Compare both at the same number of alerts

## Results (57,785 alerts each)
| | Rules | Model |
|---|---|---|
| Cases caught | 679 | 1,707 |
| Recall | 31.68% | 79.65% |
| Precision | 1.18% | 2.95% |

## Limitations
Synthetic data, untuned rules, limited features, no network analysis, not validated for real-world use.
