# Patient- and Care-Related Factors Associated with Central Line-Associated Bloodstream Infection (CLABSI) in Adult Intensive Care Units

**A Retrospective Matched Case-Control Study at a Tertiary Referral Center**  
*Running title: Factors Associated with CLABSI in Adult ICUs*

![Status](https://img.shields.io/badge/status-under_review-yellow)
![License](https://img.shields.io/badge/license-MIT-green)

> 📌 **Status: Under peer review at *BMC Infectious Diseases* (Springer Nature).**  
> This repository serves as a supplementary materials hub containing the study documentation, analysis plan, data dictionary, and summary results. Content will be updated and linked to the final DOI upon acceptance.

---

## 📖 Citation

**Preprint / Associated study:**

> Homayoun B, Zand F, Asmarian N, Rosenthal VD, Abrishamifar K, Rostam Niakan Kalhori S*, Shafiee E, Banifatemi M.  
> *Patient- and Care-Related Factors Associated with Central Line-Associated Bloodstream Infection in Adult Intensive Care Units: A Retrospective Matched Case-Control Study at a Tertiary Referral Center.*  
> 2025. (Under review at BMC Infectious Diseases)

**Corresponding author:** Sharareh Rostam Niakan Kalhori  
Department of Health Information Management & Medical Informatics,  
School of Allied Medical Sciences, Tehran University of Medical Sciences, Tehran, Iran  
📧 *sh-rkalhori@tums.ac.ir*

---

## 📋 Overview

Central line-associated bloodstream infection (CLABSI) is one of the most severe and costly healthcare-associated infections in intensive care units (~USD 45,000 excess cost per episode; pooled ICU incidence of 4.82 per 1,000 line-days across 728 ICUs in 41 countries, and up to 10.20 per 1,000 line-days in Iranian teaching hospitals).

This study identifies **patient- and care-related factors** associated with CLABSI in adult ICUs of a tertiary academic referral center, using a rigorously matched case-control design, multivariable logistic regression, and prespecified sensitivity analyses, reported in accordance with **STROBE** guidelines.

### Key Study Details

| Item | Detail |
|---|---|
| **Design** | Retrospective matched case-control (1:2 ratio) |
| **Setting** | Namazi Hospital (tertiary academic teaching center), Shiraz University of Medical Sciences |
| **ICU Units (9)** | Cardiovascular surgery, 2 Medical ICUs, General, Surgical, Emergency, Central, 2 Neurosurgical ICUs |
| **Study Period** | January 2018 – December 2023 (6 years) |
| **Cases** | 205 patients meeting CDC/NHSN v.2017 CLABSI criteria |
| **Controls** | 412 matched controls (1:2 nearest-neighbor, without replacement; matched on age & sex; SMD < 0.1) |
| **Cohort Flow** | 3,200 screened → 432 excluded → 2,768 eligible → 617 analyzed |
| **Statistical Tool** | IBM SPSS Statistics v27.0 |
| **Ethics Approval** | IR.TUMS.SPH.REC.1403.308 (Tehran University of Medical Sciences) |

---

## 🔑 Key Findings

### Multivariable Logistic Regression (Adjusted Odds Ratios):

**Independent Risk Factors:**
- **Medical (vs. surgical) hospitalization:** aOR = 2.428 (95% CI: 1.485–3.969, *P* < 0.001)
- **General ICU admission:** aOR = 3.068 (95% CI: 1.852–5.084, *P* < 0.001)
- **Systemic antibiotics prior to ICU admission:** aOR = 2.768 (95% CI: 1.322–5.841, *P* = 0.008)
- **Invasive mechanical ventilation within first 24h:** aOR = 1.971 (95% CI: 1.152–3.374, *P* = 0.013)
- **Core body temperature (per °C increase):** aOR = 1.662 (95% CI: 1.120–2.465, *P* = 0.012)
- **Pre-ICU hospital length of stay (per day):** aOR = 1.047 (95% CI: 1.011–1.084, *P* = 0.011)
- **Body Mass Index (BMI, per kg/m² increase):** aOR = 1.055 (95% CI: 1.014–1.098, *P* = 0.008)

**Inversely Associated / Protective Factors:**
- **Direct admission from home:** aOR = 0.613 (95% CI: 0.405–0.929, *P* = 0.021)
- **ICU transfer directly from Operating Room / Recovery:** aOR = 0.647 (95% CI: 0.420–0.996, *P* = 0.048)
- **Glasgow Coma Scale (GCS, per point increase):** aOR = 0.950 (95% CI: 0.906–0.996, *P* = 0.032)
- **Platelet count (per ×10³/µL):** aOR = 0.998 (95% CI: 0.996–0.999, *P* = 0.024)
- **Serum potassium level (per mmol/L):** aOR = 0.737 (95% CI: 0.548–0.991, *P* = 0.043)

### Model Fit & Calibration:
- **Omnibus Model Likelihood Ratio Test:** $\chi^2 = 146.170$, $\text{df} = 28$, $P < 0.001$
- **Hosmer–Lemeshow Test:** $\chi^2 = 8.655$, $\text{df} = 8$, $P = 0.372$ (indicating excellent model calibration)
- **Classification Accuracy:** 74.4% overall (Sensitivity: 48.3%, Specificity: 87.4%)
- **Variance Explained:** Cox & Snell $R^2 = 0.211$, Nagelkerke $R^2 = 0.294$

---

## 🦠 Microbial Profile

A total of **284 isolates** were recovered from 205 CLABSI episodes (49 episodes / 23.9% were polymicrobial):

- **Gram-Negative Bacilli (55.3%, n = 157):**
  - *Klebsiella* spp.: 63 (22.2%)
  - *Acinetobacter* spp.: 38 (13.4%)
  - *Escherichia coli*: 16 (5.6%)
  - *Stenotrophomonas maltophilia*: 15 (5.3%)
  - *Enterobacter* spp.: 12 (4.2%)
  - *Pseudomonas aeruginosa*: 9 (3.2%)
  - *Citrobacter* spp.: 2 (0.7%)
  - *Serratia marcescens*: 2 (0.7%)
- **Gram-Positive Cocci & Bacilli (40.8%, n = 116):**
  - Coagulase-negative Staphylococci (CoNS): 41 (14.4%)
  - *Enterococcus* spp.: 31 (10.9%)
  - *Bacillus* spp.: 29 (10.2%)
  - *Staphylococcus aureus*: 13 (4.6%)
  - *Streptococcus* spp.: 2 (0.7%)
- **Fungi (3.9%, n = 11):**
  - Non-*albicans Candida*: 7 (2.5%)
  - *Candida albicans*: 4 (1.4%)

---

## 📊 Figures & Visualizations

### Study Flow Diagram (STROBE)
![STROBE Flowchart](figures/Figure1_STROBE_flowchart.png)

### Distribution Across 9 Adult ICUs
![ICU Distribution](figures/Figure2_ICU_distribution.png)

### Microorganism Distribution
![Microorganism Distribution](figures/Figure3_microorganism_distribution.png)

### Sensitivity & Robustness Analyses
- **Variable Inclusion Thresholds ($P < 0.10$ vs $P < 0.25$):**  
  ![Threshold Sensitivity](figures/Figure4A_threshold_sensitivity.png)
- **Clinical Subgroup & Adjustment Sensitivity:**  
  ![Clinical Sensitivity](figures/Figure4B_clinical_sensitivity.png)

---

## 🗂 Repository Structure
```text
CLABSI-Risk-Factors-ICU/
├── README.md                                    # Main project overview and summary
├── LICENSE                                      # MIT Open Access License
├── CITATION.cff                                 # Machine-readable citation metadata
├── docs/
│   ├── data_dictionary.md                       # Full definitions, coding & types of 48 variables
│   └── statistical_analysis_plan.md             # Complete step-by-step statistical methods & SAP
├── figures/
│   ├── Figure1_STROBE_flowchart.png             # Patient screening and selection flow
│   ├── Figure2_ICU_distribution.png             # CLABSI proportion across 9 ICUs
│   ├── Figure3_microorganism_distribution.png   # Pathogen frequencies
│   ├── Figure4A_threshold_sensitivity.png       # Model sensitivity to p-value entry criteria
│   └── Figure4B_clinical_sensitivity.png       # Robustness across clinical covariate subsets
└── results/
├── Table1_baseline_characteristics.md       # Demographic, clinical, and physiological baseline
├── Table2_univariable_and_multivariable.md   # Complete crude and adjusted odds ratios
└── Table3_model_performance.md              # Hosmer-Lemeshow calibration and fit metrics

---

## 📄 Detailed Result Tables

- [📊 Table 1 — Demographic, Clinical, and Physiological Baseline Characteristics](results/Table1_baseline_characteristics.md)
- [📈 Table 2 — Univariable and Multivariable Logistic Regression Analyses](results/Table2_univariable_and_multivariable_associations.md)
- [🎯 Table 3 — Model Calibration, Goodness-of-Fit and Diagnostic Performance](results/Table3_model_performance.md)

---

## 🔐 Data Availability Statement

The raw patient dataset contains sensitive and potentially identifying individual clinical information and **cannot be publicly shared** under institutional and national ethical guidelines (Tehran University of Medical Sciences Ethics Committee approval: `IR.TUMS.SPH.REC.1403.308`).

De-identified and aggregated research data are available from the corresponding author upon **reasonable scientific request** and subject to standard institutional data use agreements (DUA). All necessary summary statistics, effect sizes, model coefficients, and variable definitions are fully documented in this repository.

---

## ⚖️ Ethics Approval and Consent to Participate

This study was conducted in accordance with the Declaration of Helsinki and received formal approval from the Research Ethics Committee of Tehran University of Medical Sciences (
