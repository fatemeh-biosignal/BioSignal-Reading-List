# Statistical Analysis Overview

This document outlines the high-level statistical methods planned for evaluating the BioSignal device.

## 1. Primary Endpoints
- **Sensitivity:** The ability of BioSignal to correctly identify arrhythmias (True Positive Rate).
- **Specificity:** The ability of BioSignal to correctly identify normal rhythms (True Negative Rate).

## 2. Statistical Methods
- **Descriptive Statistics:** Continuous variables (e.g., age, heart rate) reported as mean ± SD; categorical variables reported as frequencies and percentages.
- **Confidence Intervals:** 95% confidence intervals for sensitivity and specificity calculated using the Wilson score interval method, suitable for clinical sample sizes.
- **Hypothesis Testing:** McNemar's test for comparing paired binary outcomes between BioSignal and the reference standard (12-lead ECG).

## 3. Handling Missing Data
- Multiple Imputation and Intention-to-Treat (ITT) principles will be applied to ensure unbiased analysis of enrolled participants.

## 4. Reproducibility
- Statistical analyses will be performed using open-source tools (Python: SciPy, Statsmodels; R), with code available for reproducibility.
