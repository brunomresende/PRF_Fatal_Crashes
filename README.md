# Spatial Modeling of Road Crash Fatality in Brazil

## Overview

This project investigates factors associated with crash fatality on Brazilian federal highways using publicly available data from the Brazilian Federal Highway Police (PRF) from 2022 to 2025.

The main objective is to estimate the probability of a fatal outcome conditional on a recorded crash, accounting for observed contextual characteristics and unobserved geographical heterogeneity.

## Methodology

We investigate five hierarchical logistic regression specifications incorporating different combinations of random effects and spatial Gaussian processes (GPs). These structures account for heterogeneity across federal highways and spatial dependence along road segments.

The analysis considers roadway, environmental, temporal, and geographical characteristics, combining statistical interpretability with predictive performance.

Models are compared using information criteria, temporal validation, probability calibration, and classification metrics.

## Code Description

The Python notebooks implement the main stages of the statistical analysis:

- Data preprocessing and exploratory data analysis.
- Construction of geographical and spatial structures.
- Estimation of logistic regression models with random effects and Gaussian processes.
- Parameter estimation using the Laplace approximation.
- Model comparison and temporal predictive validation.
- Probability calibration and classification threshold selection.
- Residual analysis, influence diagnostics, and sensitivity analysis.
- Estimation and visualization of geographical effects and adjusted odds ratios.
- Generation and export of tables, figures, and numerical results.

## Temporal Validation

The temporal evaluation follows three main stages:

- **2022–2023:** Initial model estimation.
- **2024:** Model selection and classification threshold optimization.
- **2025:** Predictive evaluation after refitting the models using data from 2022 to 2024.

Predictive performance is assessed using ROC AUC, average precision, Brier score, log loss, Matthews correlation coefficient, G-mean, sensitivity, and specificity.

## Power BI Dashboard

The repository also includes an interactive Power BI dashboard based on a previously developed standard logistic regression model. In this specification, the 20 federal highways with the largest numbers of recorded crashes are represented individually using dummy variables, while the remaining highways are grouped into a single category.

Unlike the hierarchical spatial models, this specification does not incorporate random effects or Gaussian processes.

## Data Source

The analysis uses publicly available occurrence-level crash records provided by the Brazilian Federal Highway Police (PRF).

[PRF Open Data](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf)

## Implementation

The statistical analysis is implemented in Python using Jupyter notebooks, which can be executed in Google Colab or a compatible local Python environment. The interactive dashboard is available as a Power BI file.

## Research Scope

This project focuses on statistical associations and predictive modeling. The estimated probabilities refer to fatal outcomes conditional on recorded crashes, rather than the probability of crash occurrence itself. The estimated associations should not be interpreted as causal effects.
