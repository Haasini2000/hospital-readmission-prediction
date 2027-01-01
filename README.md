# Hospital Readmission Prediction

Educational multiclass hospital readmission analysis with patient-grouped validation.

## Overview

An AI-assisted portfolio refactor of earlier diabetes dataset EDA and KNN classification. This is an educational encounter-level modeling study, not a clinically validated tool or medical recommendation.

## Methodology

- Explore three readmission categories and missing values.
- Avoid patient overlap by using stratified group splitting; exclude identifiers from features.
- Compare dummy, KNN, logistic regression and random forest models using balanced accuracy and macro F1.
- Report methodological limits and avoid clinical deployment claims.

## Getting started

1. Clone or download this repository.
2. Install dependencies: `pip install pandas matplotlib 'scikit-learn>=1.2' jupyter`.
3. Place an authorized, appropriately de-identified copy of `diabetic_data.csv` beside the notebook. The notebook expects the readmission label, patient identifier for grouping only, and selected encounter features. Do not commit patient records.
4. Open [`hospital_readmission.ipynb`](./hospital_readmission.ipynb) in Jupyter or Google Colab and run the cells in order.

## Results

The notebook generates evaluation metrics and plots when run. Outputs are deliberately cleared in this portfolio copy; the updated pipeline has not been executed against the original data, so no performance figures are claimed here.

## Provenance and limitations

This is an AI-assisted portfolio adaptation of prior notebook work. Original Colab notebooks remain unchanged. No private data, datasets, or Drive paths are included. Verify data access and licensing before redistributing any dataset. See the notebook for analysis limitations.
