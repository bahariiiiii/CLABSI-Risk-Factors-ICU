# Statistical Analysis Plan (SAP)

## 1. Study Design & Population
- **Design:** Retrospective observational cohort study.
- **Population:** Adult ICU patients with central venous lines meeting eligibility criteria.
- **Reporting Guideline:** STROBE (Strengthening the Reporting of Observational Studies in Epidemiology).

## 2. Statistical Methodology
- **Descriptive Statistics:** 
  - Categorical variables reported as counts ($n$) and percentages ($\%$).
  - Continuous variables presented as mean $\pm$ standard deviation (SD) or median with interquartile range (IQR) based on normality testing (Shapiro-Wilk test).
- **Univariable Comparisons:**
  - Categorical comparisons via Pearson’s $\chi^2$ test or Fisher’s exact test.
  - Continuous comparisons via Student’s $t$-test or Mann-Whitney $U$ test.
- **Multivariable Modeling:**
  - Binary Multivariable Logistic Regression.
  - Candidate variables selected based on univariable significance ($P < 0.10$ / $P < 0.25$) and clinical plausibility.
  - Results reported as Adjusted Odds Ratios (aOR) with 95% Confidence Intervals (95% CI) and two-sided $P$-values ($\alpha = 0.05$).
- **Model Diagnostics & Calibration:**
  - Goodness-of-fit evaluated via the Hosmer–Lemeshow test ($\chi^2$ statistic, degrees of freedom, and $P$-value).
  - Discrimination assessed via Area Under the Receiver Operating Characteristic curve (AUC-ROC / $C$-statistic).
- **Sensitivity & Robustness Analyses:**
  - Comparison of candidate variable selection thresholds ($P < 0.10$ vs $P < 0.25$).
  - Subgroup analyses across ICU specialties and catheter characteristics.
