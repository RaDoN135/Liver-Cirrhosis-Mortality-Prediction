<div align="center">

# Liver Cirrhosis Mortality Prediction | Clinical Machine Learning

**Statistical modeling, survival analysis and mortality classification**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-334155?style=flat-square)
![Survival Analysis](https://img.shields.io/badge/Survival%20Analysis-007F86?style=flat-square)

</div>

## Overview

This clinical analytics project investigates mortality among patients with liver cirrhosis using descriptive statistics, logistic regression, survival analysis and machine learning. It compares predictive models while exploring clinically relevant variables and the impact of class imbalance.

## Results at a glance

<table>
  <tr>
    <td align="center" width="33%"><strong>0.827</strong><br>Highest recorded ROC AUC</td>
    <td align="center" width="33%"><strong>76.9%</strong><br>Corresponding accuracy</td>
    <td align="center" width="33%"><strong>52</strong><br>Test records in the comparison</td>
  </tr>
</table>

| Classifier | ROC AUC | Accuracy | F1 (mortality class) |
| :--- | ---: | ---: | ---: |
| Logistic Regression | **0.827** | **0.769** | **0.571** |
| XGBoost | 0.788 | 0.731 | 0.462 |
| Random Forest | 0.748 | 0.692 | 0.333 |

Source: stored output of the final model-comparison cell (Section 5.6) in [PART4-5.ipynb](PART4-5.ipynb). These are results of the recorded notebook run, not newly reproduced or externally validated estimates.

## Analytical workflow

```mermaid
flowchart LR
    A[Clinical data] --> B[Cleaning and descriptive analysis]
    B --> C[Statistical and survival analysis]
    B --> D[Feature engineering]
    D --> E[Train/test split]
    E --> F[Training-set SMOTE and classification]
    F --> G[Performance evaluation]
```

## Repository guide

| Notebook | Contents |
| :--- | :--- |
| [PART1-3.ipynb](PART1-3.ipynb) | Clinical data preparation, Table 1, univariate and multivariate logistic regression, Kaplan–Meier curves and Cox regression |
| [PART4-5.ipynb](PART4-5.ipynb) | Missing-data handling, feature engineering, class balancing, classifier comparison, ROC and precision-recall evaluation |

## Technical methods

- Clinical data cleaning, missing-value assessment and imputation
- Descriptive statistics and regression modeling
- Kaplan–Meier survival analysis and Cox proportional hazards modeling
- Feature engineering and SMOTE oversampling experiments
- Logistic regression, Random Forest and XGBoost
- ROC AUC, accuracy, F1 score, classification reports and confusion matrices

## Getting started

```bash
git clone https://github.com/RaDoN135/Cirrhosis-Mortality-Prediction-ML.git
cd Cirrhosis-Mortality-Prediction-ML
```

Open the notebooks in Jupyter or Google Colab. The notebooks include their original installation and import sections. The original input file, `cirrhosis.csv`, is not included in this repository and must be obtained from an authorized source.

Run the notebooks in order, reviewing the dataset paths and generated intermediate files.

## Interpretation & limitations

Logistic regression achieved the highest ROC AUC in the saved final comparison. The classification analysis also explores whether oversampling improves detection of the mortality class.

The recorded evaluation uses a small test set. Preprocessing must be audited for train/test separation and potential leakage; external validation, calibration and clinical evaluation would be required before practical use. This work is educational and is not a clinical decision-support tool.

## Rights

No explicit open-source license is included. Use clinical data only in accordance with applicable access and reuse requirements.

[GitHub profile](https://github.com/RaDoN135)
