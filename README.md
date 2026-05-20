# Marketing A/B Testing — Incremental Lift Analysis

## Project Overview

This project analyzes a marketing A/B test comparing users exposed to ads against a control group exposed to PSA messages. The goal is to evaluate whether the advertising campaign generated a statistically significant and business-relevant incremental lift in conversions.

This case study focuses on experimentation, conversion rate analysis, statistical significance, incremental impact estimation, and business interpretation for Growth and Marketing Analytics.

## Business Question

Did the ad campaign generate incremental conversions compared to the PSA control group?

## Dataset

The dataset contains user-level records from a marketing experiment, including:

- User ID
- Test group
- Conversion status
- Total ads seen
- Most active ad day
- Most active ad hour

The treatment group consists of users exposed to ads, while the control group consists of users exposed to PSA messages.

## Methodology

The analysis followed these steps:

1. Dataset import and initial inspection
2. Data quality checks
3. Conversion rate analysis by test group
4. Absolute and relative lift calculation
5. Two-proportion z-test
6. Confidence interval estimation
7. Incremental conversion analysis
8. Scenario analysis for potential business impact
9. Executive visualizations

## Key Findings

- Ad group conversion rate: 2.55%
- PSA group conversion rate: 1.79%
- Absolute lift: 0.77 percentage points
- Relative lift: 43.1%
- Estimated incremental conversions: approximately 4,343
- The difference was statistically significant based on a two-proportion z-test
- The 95% confidence interval for the absolute lift remained entirely above zero

## Business Interpretation

The campaign showed a positive and statistically significant incremental effect on conversion. Users exposed to ads converted at a higher rate than users in the PSA control group.

However, the campaign should not receive credit for all observed conversions in the ad group. Using the PSA group as a baseline, the analysis estimates that approximately 4,343 conversions were incremental.

Since the dataset does not include campaign cost, revenue, margin, or customer lifetime value, the final decision to scale the campaign would require additional financial analysis.

## Tools Used

- Python
- pandas
- numpy
- matplotlib
- statsmodels
- Google Colab

## Project Structure

```text
marketing-ab-testing-incremental-lift/
│
├── data/
│   └── raw/
│       └── marketing_AB.csv
│
├── notebooks/
│   └── Marketing_A_B_testing_analysis.ipynb
│
├── outputs/
│   └── charts/
│
├── README.md
└── requirements.txt
```