# Gender Bias in Startup Funding: UK–India Comparative Analysis

This repository contains the data and Python code used to support the quantitative analysis presented in the MSc Business Analytics dissertation:

**“Gender Bias in Startup Funding: A Comparative Analysis of the United Kingdom and India.”**

The purpose of this repository is to ensure transparency, reproducibility, and methodological clarity of the empirical analysis reported in the dissertation.

---

## Repository Contents

- **Dissertation.ipynb**  
  Jupyter notebook containing the full analytical workflow, including data loading, cleaning, variable construction, descriptive statistics, hypothesis testing (t-tests), multiple regression models, interaction analysis, and data visualisations.

- **startup_funding_data.csv**  
  Cleaned dataset used in the final analysis after applying inclusion criteria, data verification, transformation, and outlier removal as described in the dissertation methodology.

---

## Analysis Overview

The analysis examines whether founder gender is associated with differences in total startup funding and whether the magnitude of this relationship varies across national contexts.

Key features of the analysis include:
- Log-transformation of total funding to address skewness
- Control variables for country and company age
- Interaction modelling to test cross-country variation in gender effects
- Robustness checks and diagnostic assessments

All results, tables, and figures reported in the dissertation can be reproduced by executing the notebook sequentially.

---

## Software and Environment

The analysis was conducted using Python 3 with the following core libraries:
- pandas  
- numpy  
- scipy  
- statsmodels  
- matplotlib  
- seaborn  

The notebook was executed using Jupyter Notebook.

---

## Reproducibility

To reproduce the analysis:
1. Clone or download this repository  
2. Ensure the required Python libraries are installed  
3. Open and run `Dissertation.ipynb` cell by cell  

No additional data or proprietary software is required.

---

## Data and Ethics

All data used in this project was sourced from publicly available databases and company disclosures. Founder gender classification was verified using public sources. No personally identifiable information beyond publicly available details is included.

---

## Disclaimer

This repository is provided for academic and reproducibility purposes only. The analysis and interpretations reflect the author’s independent academic work and conclusions.
