# Data Dictionary & Variable Definitions

| Variable Name | Description | Type / Coding | Clinical Rationale / Notes |
| :--- | :--- | :--- | :--- |
| `clabsi_status` | Primary outcome: Central Line-Associated Bloodstream Infection | Binary: `0 = No`, `1 = Yes` | Confirmed by CDC/NHSN criteria |
| `age` | Patient age at ICU admission | Continuous (Years) | Assessed as continuous and categorical ($\ge 65$) |
| `gender` | Biological sex | Binary: `0 = Female`, `1 = Male` | Baseline demographic |
| `cvc_duration` | Indwelling central venous catheter duration | Continuous (Days) | Primary exposure of interest; cut-off $\ge 14$ days |
| `icu_los` | Total length of stay in the ICU | Continuous (Days) | Measures critical care exposure |
| `icu_type` | Type of intensive care unit | Categorical (9 ICU categories) | Medical, Surgical, Trauma, Neurosurgical, etc. |
| `mechanical_vent` | Invasive mechanical ventilation support | Binary: `0 = No`, `1 = Yes` | Marker of illness severity / invasive device |
| `cvc_site` | Anatomic insertion site for central line | Categorical | Internal Jugular, Subclavian, Femoral |
| `tpn_administration`| Total Parenteral Nutrition administration | Binary: `0 = No`, `1 = Yes` | High-risk infuscate for CLABSI |
| `immunosuppression` | Underlying immunosuppressive state/therapy | Binary: `0 = No`, `1 = Yes` | Host defense compromise |
| `blood_transfusion` | Receipt of packed red cells / blood products | Binary: `0 = No`, `1 = Yes` | Transfusion-related immunomodulation |
| `diabetes_mellitus` | Documented pre-existing diabetes | Binary: `0 = No`, `1 = Yes` | Chronic comorbidity |
