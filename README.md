# Drug Use Statistical Analysis

Statistical analysis in R examining how age and personality traits (sensation-seeking and neuroticism) relate to recent cannabis, cocaine, and nicotine use among U.S. survey respondents.

## Findings
- Ages 18-24 had a higher rate of recent cannabis use than ages 25-44 (96.3% vs. 79.1%, p < 0.0001).
- Recent cannabis users had a higher average sensation-seeking score than non-recent users (0.474 vs. 0.088, p = 0.0008).
- Ages 18-34 had a higher rate of recent cocaine use than ages 55+ (40.8% vs. 5.3%, p = 0.0008).
- Neuroticism (N-score) distributions overlapped heavily across drug groups. Single-feature Naive Bayes classifiers reached 85.1% accuracy for cannabis, 66.7% for cocaine, and 70.2% for nicotine, though class imbalance caused the cannabis model to predict all observations as recent users.

## Data & Methods
- Dataset: [UCI Drug Consumption (Quantified)](https://archive.ics.uci.edu/dataset/373/drug+consumption+quantified), filtered to 557 U.S. respondents.
- Tools: R, R Markdown (`tidyverse`, `ggplot2`, `kdensity`, `e1071`).
- Methods: Permutation tests, bootstrap confidence intervals, kernel density estimation, and Naive Bayes classification.
- Role: 3-person group project. Handled data cleaning, variable recoding, and the cannabis age and sensation-seeking analyses (questions 1 & 2).

## Files
- `drug_use_report.pdf`: Full knitted report with plots and code appendix.
- `drug_use_analysis.Rmd`: R Markdown source code.
