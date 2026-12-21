# VoltBike | E-commerce Return Prediction

An academic data science and machine learning project focused on identifying bicycle orders at risk of being returned before shipment.

## Business problem

VoltBike aims to reduce product returns and their associated logistics costs, estimated at €90 per return. The project explores how order information, customer browsing behaviour and sizing measurements can support early risk detection.

| Dataset indicator | Value |
|---|---:|
| Orders | 2,600 |
| Returned orders | 346 |
| Non-returned orders | 2,254 |
| Return rate | 13.31% |
| Estimated logistics cost per return | €90 |

## Methodology

### Phase 1 — Data preparation

- Exploratory data analysis and data quality assessment.
- Standardisation of categorical values, missing-value treatment and correction of inconsistent prices.
- Feature engineering, numerical encoding and removal of redundant variables.
- Exclusion of post-shipment information to reduce target leakage.
- Validation and export of the processed dataset.

### Phase 2 — Feature selection and predictive modelling

- Integration of order and web browsing datasets using the order identifier.
- Low-variance filtering and correlation analysis.
- Exploratory feature ranking using ANOVA F-tests and mutual information (SelectKBest).
- Feature standardisation and principal component analysis (PCA).
- Stratified 80/20 train-test split with random seed 42.
- Comparison of four class-weighted logistic regression configurations using scikit-learn pipelines.

## Results

The strongest overall configuration in the reported test-set comparison was logistic regression with standardisation and PCA retaining 95% of the variance.

| Metric | Result |
|---|---:|
| Principal components | 34 |
| Recall | 0.652 |
| F1-score | 0.393 |
| ROC-AUC | 0.759 |

This configuration identified 65.2% of actual returns in the test set. PCA reduced the filtered feature space from 45 variables to 34 components. The two-component configuration achieved the same recall but lower F1 and ROC-AUC scores.

## Key findings

- Browsing activity and sizing mismatch emerged as promising predictors in the exploratory feature rankings.
- Standardisation substantially affected PCA because the original variables had different numerical scales.
- The first two principal components were interpreted as browsing activity and customer physical measurements, respectively, but did not clearly separate returned and non-returned orders.
- Predictions could support proactive sizing advice or additional product guidance before shipment.

## Technologies

Python · Jupyter Notebook · pandas · NumPy · Matplotlib · scikit-learn

## Repository structure

```text
.
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   └── 02_feature_selection_and_modeling.ipynb
├── data/
└── README.md
```

## Getting started

Install the dependencies:

```bash
python -m pip install pandas numpy matplotlib scikit-learn jupyterlab
jupyter lab
```

Run the notebooks in numerical order. The original notebooks use relative CSV paths in their working directory. Either place the required CSV files alongside the notebooks or update their paths to point to the `data/` directory.

1. Run the first notebook with `voltbike_pedidos.csv`. It generates `voltbike_vista_minable.csv` and `voltbike_vista_minable_con_id.csv`.
2. Run the second notebook with `voltbike_vista_minable_con_id.csv` and `voltbike_navegacion_web.csv`.

The original datasets are required to reproduce the analysis. Their redistribution is subject to the applicable permissions.

## Limitations and future work

- The target is imbalanced, and the reported F1-score indicates room for improvement.
- Some preprocessing and exploratory feature selection decisions were made before the train-test split. Future versions should fit all data-dependent preprocessing and selection steps exclusively on training data.
- Cross-validation, threshold optimisation and an analysis of false-positive intervention costs would strengthen the evaluation.
- Further validation on independent data is required before operational deployment.

## Academic context

Collaborative academic project developed as part of the Artificial Intelligence and Big Data specialisation at IES Abastos, Valencia, Spain.

The notebooks are documented in Spanish. This project is an educational proof of concept, not a production-ready prediction system.
