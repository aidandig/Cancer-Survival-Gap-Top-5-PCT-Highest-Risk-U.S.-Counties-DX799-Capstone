# Exposing the Cancer Survival Gap: Top 5% Highest-Risk U.S. Counties (2019-2023)

![](https://raw.githubusercontent.com/aidandig/Cancer-Survival-Gap-Top-5-PCT-Highest-Risk-U.S.-Counties-DX799-Capstone/7a84987319ae46829799f894e1c9f99a00fc771d/img/main%20results/cancer_mir_vulnerability_map.svg)

## Project Summary:
Developed an unsupervised anomaly detection pipeline across six federal datasets to identify the most vulnerable U.S. counties by cancer mortality-to-incidence ratio (MIR). Cancer MIR is an age and population adjusted metric to compare the ratio of cancer mortalities and diagnoses for every county in the United States. Flagged counties showed a median 20.8% higher cancer MIR and a 39.3% larger population in poverty than inlier counties. Findings were delivered in both technical and policy-oriented reports.

## Recommendations:

  - Minimum $1 billion healthcare infrastructure and hiring investment for most vulnerable states, funded by the state and federal government
  - Federally subsidized cancer preventive screening for most vulnerable counties
  - Pass single-payer universal healthcare to significantly reduce income-based disparities, and emphasize research into cancer disparities for people of color.

## Repository Contents:

This repository includes:
  
  - [Technical and Non-Technical Reports](https://github.com/aidandig/Cancer-Survival-Gap-Top-5-PCT-Highest-Risk-U.S.-Counties-DX799-Capstone/blob/main/DiGregorio_Aidan_Integrated_Capstone.pdf)
  - [Analysis Notebooks](https://github.com/aidandig/Cancer-Survival-Gap-Top-5-PCT-Highest-Risk-U.S.-Counties-DX799-Capstone/tree/main/Analysis)
  - [EDA & Data Cleaning Notebooks](https://github.com/aidandig/Cancer-Survival-Gap-Top-5-PCT-Highest-Risk-U.S.-Counties-DX799-Capstone/tree/main/EDA%20%26%20Data%20Cleaning)
  - [EDA & Results Visualizations](https://github.com/aidandig/Cancer-Survival-Gap-Top-5-PCT-Highest-Risk-U.S.-Counties-DX799-Capstone/tree/main/img)

## Topics Covered:

  - Healthcare Disparities
  - Anomaly Detection
  - Unsupervised Learning
  - Multiple Imputation
  - Translating Machine Learning Model Results into Domain-specific Recommendations

## Potential Future Use-Case and Ethical Acknowledgements:
Applying the pipeline structure, Isolation Forests could be retrained on current data in order to have an up-to-date understanding of cancer survival vulnerability within the United States. A future use-case would be to combine the findings into an interactive dashboard where a policymaker or public health official could easily toggle between features with the U.S. map visualizations. This would be an effective way of showcasing the data alongside the highlighted most vulnerable counties. See [this example](https://github.com/aidandig/Cancer-Survival-Gap-Top-5-PCT-Highest-Risk-U.S.-Counties-DX799-Capstone/blob/main/img/main%20results/food_insecurity_results.svg) for how it could look like once a feature is toggled. 

In a real world setting, it is crucial to understand that multiple imputation used in this project introduced bias and inaccuracy with the results because the imputed values are simply estimates. Additionally, this project had judgement calls with the qualifications for measuring anomaly vote stability. Depending on the use-case, this pipeline can easily be adapted to have a stricter or more lenient cut-off for considering counties true anomalies.

## Data Sources:
- [National Cancer Institute](https://statecancerprofiles.cancer.gov/index.html)
- [National Center for Health Statistics](https://data.cdc.gov/National-Center-for-Health-Statistics/NCHS-Death-rates-and-life-expectancy-at-birth/w9j2-ggv5/about_data)
- [IPUMS National Historical Geographic Information System](https://data.ihgis.ipums.org/)
- [USDA Economic Research Service](https://www.ers.usda.gov/data-products/county-level-data-sets/county-level-data-sets-download-data)
- [KFF](https://www.kff.org/racial-equity-and-health-policy/racial-disparities-in-life-expectancy/)

## Author

Aidan DiGregorio
