# CS430 Final Project – SLCM Utility Payment Hardship

**Author:** Hanan Mohamed  
**University:** Bellarmine University  
**Course:** CS430 – Machine Learning

## Research Question

Can household demographic, employment, and financial characteristics identify households that are behind on utility payments?

## Dataset

The SLCM Rent Arrears dataset contains 1,754 household records. After cleaning, 1,638 records were used for analysis.

The original dataset is not included in this repository due to confidentiality requirements.

## Machine Learning Models

- Dummy Classifier (baseline)
- Logistic Regression
- Random Forest
- Gradient Boosting
- Tuned Random Forest

## Key Findings

The Tuned Random Forest achieved the best observed performance:

- Accuracy: 60.37%
- Precision: 57.32%
- Recall: 61.04%
- F1-score: 59.12%

Income sources and employment status were the most important predictors of utility payment hardship.

## How to Run

1. Open the Jupyter notebook in Google Colab.
2. Upload the authorized SLCM dataset to the Colab session.
3. Run all cells in order.

## Limitations and Ethics

The model has limited predictive ability and identifies existing utility hardship rather than future hardship. It should not be used to automatically approve or deny financial assistance.

## AI-Use Statement

ChatGPT was used to assist with research question development, code generation, debugging, model selection, interpretation of results, and report organization. The code was executed in Google Colab, and the findings were based on the actual model outputs.
