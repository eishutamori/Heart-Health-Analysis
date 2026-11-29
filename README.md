# Heart Disease Clinical Risk & Diagnostic Analysis (EDA03)

An end-to-end exploratory data analysis (EDA), statistical hypothesis testing, and predictive modeling project conducted for **HealthPulse Analytics** on a `1,025`-record clinical heart disease dataset (`heart.csv`).

---

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset & Data Dictionary](#dataset--data-dictionary)
- [Data Cleaning & Preprocessing](#data-cleaning--preprocessing)
- [Key Analytical Findings (25 Questions)](#key-analytical-findings-25-questions)
  - [Part 1: Basic-Level Analysis](#part-1-basic-level-analysis)
  - [Part 2: Medium-Level Analysis](#part-2-medium-level-analysis)
  - [Part 3: Advanced-Level Analysis & Predictive Modeling](#part-3-advanced-level-analysis--predictive-modeling)
- [Strategic Recommendations](#strategic-recommendations)
- [Tech Stack & Project Structure](#tech-stack--project-structure)
- [How to Run](#how-to-run)

---

## Project Overview
The objective of this study is to identify the strongest clinical, demographic, and exercise-stress biomarkers associated with heart disease diagnosis (`target`), evaluate multi-factor risk combinations, and build an interpretable baseline classification model to support clinical triage and preventive care decisions.

- **Total Records Analyzed:** `1,025` patient records (`526` with `target = 1` [`51.32%`]; `499` with `target = 0` [`48.68%`])
- **Total Analytical Questions Solved:** `25` (`10 Basic` + `10 Medium` + `5 Advanced`)
- **Methodology:** Descriptive statistics, cross-tabulations, Pearson correlations, independent Student's & Welch's t-tests, One-Way ANOVA, Chi-Square tests of independence, and standardized Logistic Regression.

---

## Dataset & Data Dictionary

| Feature | Description | Values / Units |
| :--- | :--- | :--- |
| `age` | Patient age | Years (`29` – `77`) |
| `sex` | Biological sex | `0` = Female, `1` = Male |
| `cp` | Chest pain type | `0` = Typical Angina, `1` = Atypical Angina, `2` = Non-Anginal Pain, `3` = Asymptomatic |
| `trestbps` | Resting blood pressure on admission | mm Hg (`94` – `200`) |
| `chol` | Serum cholesterol | mg/dl (`126` – `564`) |
| `fbs` | Fasting blood sugar `> 120 mg/dl` | `0` = False (`<= 120 mg/dl`), `1` = True (`> 120 mg/dl`) |
| `restecg` | Resting electrocardiographic results | `0` = Normal, `1` = ST-T Wave Abnormality, `2` = Left Ventricular Hypertrophy |
| `thalach` | Maximum heart rate achieved during exercise | bpm (`71` – `202`) |
| `exang` | Exercise-induced angina | `0` = No, `1` = Yes |
| `oldpeak` | ST depression induced by exercise relative to rest | mm (`0.0` – `6.2`) |
| `slope` | Slope of peak exercise ST segment | `0` = Upsloping, `1` = Flat, `2` = Downsloping |
| `ca` | Number of major vessels colored by fluoroscopy | `0` – `3` vessels (cleaned from out-of-range `4`) |
| `thal` | Thalassemia stress-test result | `1` = Normal, `2` = Fixed Defect, `3` = Reversible Defect (cleaned from `0`) |
| `target` | Diagnostic heart disease label | `0` = No Heart Disease / Narrowing >50%, `1` = Heart Disease Present |

---

## Data Cleaning & Preprocessing
1. **Missing Values:** Verified `0` null/NaN entries across all `14` columns.
2. **Duplicate Profiling:** Identified `723` duplicate rows (`302` unique clinical profiles) inherent to the standard `1,025`-row compiled heart dataset; retained full `1,025`-row cohort per project specification while documenting record uniqueness.
3. **Out-of-Range Categorical Imputation:**
   - Replaced invalid `ca = 4` entries with the column mode (`0`).
   - Replaced invalid `thal = 0` entries with the column mode (`2`: Fixed Defect).
4. **Feature Engineering (Analysis Helpers):** Created readable label columns (`sex_label`, `cp_label`, `target_label`) and multi-factor clinical threshold indicators (`Age >= 55`, `Chol >= 240 mg/dl`, `BP >= 130 mm Hg`) without mutating raw numeric features.

---

## Key Analytical Findings (25 Questions)

### Part 1: Basic-Level Analysis
- **Demographic Profile:** Cohort spans ages `29` to `77` (mean `54.43` years, median `56.0`), heavily skewed toward male patients (`713` males [`69.56%`] vs. `312` females [`30.44%`]).
- **Resting Vitals:** Mean resting blood pressure is `131.61 mm Hg` (above the `120 mm Hg` normal threshold); mean serum cholesterol is `246.00 mg/dl` (borderline-high).
- **Chest Pain & Stress Indicators:** Typical Angina (`cp = 0`, `497` patients) is the most common presentation; `33.66%` (`345` patients) experience exercise-induced angina (`exang = 1`), and `14.93%` (`153` patients) have elevated fasting blood sugar (`fbs = 1`).

### Part 2: Medium-Level Analysis
- **Exercise-Induced Angina vs. Max Heart Rate (Q3):** Patients with `exang = 1` achieve a significantly lower mean maximum heart rate (`136.84 bpm`) than those without angina (`155.34 bpm`) — an `-18.50 bpm` drop (Welch's $t = 13.2904$, $p = 3.66 \times 10^{-36}$).
- **Blood Pressure by Sex (Q4):** Female patients record a statistically higher mean resting blood pressure (`133.70 mm Hg`) than male patients (`130.70 mm Hg`, Welch's $t = -2.3688$, $p = 0.0182$).
- **Fasting Blood Sugar vs. Target (Q5):** Standalone `fbs > 120 mg/dl` shows **no statistically significant relationship** with `target` ($\chi^2 = 1.5134$, $p = 0.2186$).
- **Fluoroscopy Vessels (`ca`) vs. Target (Q6):** Strong inverse relationship ($\chi^2 = 256.3634$, $p = 2.75 \times 10^{-55}$); `72.15%` of `ca = 0` patients fall into `target = 1` vs. `13.04%` for `ca = 3`.
- **ST Depression (`oldpeak`) by Chest Pain Type (Q7):** Significant variation across chest pain groups (ANOVA $F = 53.1980$, $p = 5.96 \times 10^{-32}$); Typical Angina (`1.44`) and Asymptomatic (`1.38`) exhibit the highest ST depression, highlighting silent ischemia risk in asymptomatic cases.
- **Thalassemia Distribution in `target = 1` (Q8):** Highly significant association ($\chi^2 = 277.3403$, $p = 5.97 \times 10^{-61}$); Fixed Defect (`thal = 2`) accounts for `78.90%` (`415` of `526`) of all `target = 1` patients.
- **Top Risk Factor Combinations (Q9):** Among `29` unique `(cp, fbs, exang, thal)` profiles in `target = 1`, the top `3` profiles—all sharing `thal = 2` (Fixed Defect), `fbs = 0`, and `exang = 0`—account for `58.18%` (`306` of `526`) of cases.
- **Pairwise Clinical Comparison (Q10):** Across continuous metrics, `oldpeak` ($t = -15.41$, $p = 3.87 \times 10^{-47}$) and `thalach` ($t = 14.86$, $p = 3.42 \times 10^{-45}$) provide the strongest separation between `target = 1` and `target = 0`.

### Part 3: Advanced-Level Analysis & Predictive Modeling
1. **Multi-Factor Risk Interaction (`age`, `chol`, `trestbps`):** Combining elevated `Age >= 55`, `Chol >= 240 mg/dl`, and `BP >= 130 mm Hg` creates a statistically significant shift across risk tiers ($\chi^2 = 65.7672$, $p = 3.44 \times 10^{-14}$), with all-3-risk-factor patients forming the largest clinical subgroup (`206` patients, `20.10%`).
2. **Strongest Linear Correlations with `target`:** Ranked by magnitude $\vert{}r\vert{}$, the top predictors are `ca` ($r = -0.4672$), `oldpeak` ($r = -0.4384$), `exang` ($r = -0.4380$), `cp` ($r = +0.4349$), and `thalach` ($r = +0.4229$), while `fbs` ($r = -0.0412$, $p = 0.1879$) is non-significant.
3. **Standardized Logistic Regression Classifier (`80/20` Stratified Split):**
   - **Test Accuracy:** `86.83%` ($n = 205$)
   - **ROC-AUC Score:** `0.9448`
   - **Sensitivity / Recall (`target = 1`):** `0.92` (`F1-score = 0.88`)
   - **Top Standardized Features:** `ca` (`-1.2031`), `cp` (`+0.8267`), `sex` (`-0.8085`), `thal` (`-0.5572`), and `exang` (`-0.4974`).
4. **ST Segment Slope vs. Chest Pain Type:** Significant dependence ($\chi^2 = 91.3306$, $p = 1.60 \times 10^{-17}$); Typical Angina (`58.75%`) and Asymptomatic (`50.65%`) cluster in `slope = 1`, whereas Atypical Angina (`70.66%`) and Non-Anginal Pain (`55.99%`) cluster in `slope = 2`.
5. **Thalassemia Progression Across Age Stages:** Fixed Defect (`thal = 2`) maintains the highest `target = 1` rates across every age period (`95.28%` in `<45 yrs`, `82.58%` in `45–54 yrs`, `56.02%` in `55–64 yrs`, `67.50%` in `65+ yrs`).

---

## Strategic Recommendations
1. **Replace Single-Vital Triage with Multi-Factor Scoring:** Avoid relying on standalone fasting glucose (`fbs`) or resting cholesterol thresholds; weight dynamic stress-test indicators (`oldpeak`, `thalach`, `exang`, `slope`) and fluoroscopy/thalassemia markers (`ca`, `thal`, `cp`).
2. **Screen Asymptomatic High-Risk Patients Proactively:** Because asymptomatic patients (`cp = 3`) mirror typical angina patients in ST depression (`oldpeak = 1.38`) and flat ST slope (`50.65%`), integrate routine stress-ECG screening for middle-aged patients (`45–64` years) with multiple baseline risk factors.
3. **Deploy Logistic Regression Decision Support:** Integrate the validated `0.9448` ROC-AUC logistic regression model (`92%` recall) into clinical intake workflows to flag high-probability patients for expedited cardiology evaluation.

---

## Tech Stack & Project Structure
- **Language & Libraries:** Python `3.x`, `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`
- **Repository Structure:**
  ```text
  ├── data/
  │   └── heart.csv                         # Clinical heart disease dataset (1,025 records)
  ├── notebooks/
  │   └── Heart_Disease_EDA_Analysis.ipynb  # Complete 25-question Jupyter Notebook & conclusions
  └── README.md                             # Project documentation & executive summary