# 🏥 TrialMatch — AI-Powered Clinical Trial Matching System

> An explainable clinical trial matching system combining transformer-based NLP, deterministic clinical eligibility scoring, and calibrated machine learning.

## 📌 Overview

TrialMatch is an end-to-end healthcare AI prototype that extracts structured clinical information from unstructured Electronic Health Records (EHRs), evaluates patient eligibility against clinical trial requirements, and generates ranked recommendations with interpretable explanations.

Developed as a Summer Internship project by a team of five CSE students at **VNR VJIET, Hyderabad**, the system aims to reduce the manual burden of preliminary patient screening and support clinical research workflows.

## 🎯 Problem Statement and Objectives

Clinical trial eligibility criteria are frequently expressed in complex, unstructured medical text. Manual screening requires evaluating demographics, disease conditions, laboratory thresholds, vital signs, performance status, and treatment history across numerous patient–trial combinations.

TrialMatch aims to:
- Transform unstructured clinical information into structured, machine-readable features.
- Automate preliminary patient–trial compatibility assessment.
- Combine transparent clinical rules with machine learning predictions.
- Generate ranked, explainable trial recommendations for human review.

## ✨ Key Features

- **EHR ingestion:** Upload patient documents or enter clinical information manually.
- **Biomedical NLP:** Extract diagnoses, demographics, laboratory values, vitals, ECOG scores, and treatment history.
- **Clinical trial extraction:** Retrieve and structure ClinicalTrials.gov records using its REST API v2.
- **Disease hierarchy:** Use exact matching, parent–child relationships, and sibling blocking to reduce incompatible disease matches.
- **Hybrid matching:** Combine rule-based compatibility scores (70%) with calibrated XGBoost predictions (30%).
- **Explainability:** Provide Decision Tree reasoning paths and per-criterion PASS / PARTIAL / FAIL breakdowns.
- **Ranked recommendations:** Display the top 10 trial matches through a browser-based interface.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Patient EHR / Manual Input] --> C[Clinical NLP and Preprocessing]
    B[ClinicalTrials.gov REST API] --> D[Trial Eligibility Extraction]
    C --> E[Patient-Trial Feature Engineering]
    D --> E
    E --> F[Rule-Based Scoring]
    E --> G[Calibrated XGBoost]
    E --> H[Decision Tree Explainer]
    F -->|70%| I[Hybrid Compatibility Score]
    G -->|30%| I
    I --> J[Trial Ranking and Classification]
    H --> K[Explainable Recommendations]
    J --> K
    K --> L[Gradio Web Interface]
```

## 📊 Data Sources

| Dataset | Description |
|---|---|
| ClinicalTrials.gov | Public clinical trial records retrieved through REST API v2 |
| Synthea | Synthetic patient health records containing structured clinical information |

### Dataset statistics reported in the manuscript

| Statistic | Count |
|---|---:|
| Total clinical trial records | 20,090 |
| Recruiting | 2,230 |
| Not yet recruiting | 922 |
| Enrolling by invitation | 487 |
| Trials in recruitment-related statuses | 3,639 |
| Synthetic patient profile corpus | 4,000 |
| Patient profiles selected for model development | 1,000 |
| Training patients | 800 |
| Hold-out patients | 200 |

The trial corpus contains multiple disease domains, with substantial oncology representation. Patient profiles include intentional missing fields and inconsistent units to simulate clinical data variability.

**Sources:** [ClinicalTrials.gov API](https://clinicaltrials.gov/data-api/api) · [Synthea](https://synthetichealth.github.io/synthea/)

## 🧠 Methodology

### 1. Clinical Information Extraction

Biomedical NLP and regular expressions transform unstructured eligibility criteria and patient documents into structured clinical information. The pipeline extracts inclusion and exclusion criteria, numerical thresholds, disease conditions, demographics, and prior treatment requirements.

### 2. Feature Engineering

Each patient–trial pair is represented as a numerical feature vector.

| Feature group | Example features |
|---|---|
| Age | Compatibility and distance from age bounds |
| Sex | Demographic compatibility |
| Disease conditions | Condition overlap and generic trial indicator |
| Laboratory tests | Compliance ratios and threshold margins |
| Vital signs | Compliance ratios and threshold margins |
| ECOG | Performance status compatibility |
| Prior treatments | Treatment compatibility and restrictions |
| Trial phase | Ordinal phase representation |

### 3. Disease Hierarchy

A curated disease hierarchy distinguishes equivalent terminology, broader disease categories, and competing disease subtypes.

| Patient condition | Trial condition | Overlap score |
|---|---|---:|
| NSCLC | Non-small cell lung cancer | 1.00 |
| Bladder cancer | Bladder cancer | 1.00 |
| Ovarian cancer | Cervical cancer | 0.00 |
| Ovarian cancer | Solid tumor | 0.20 |
| Breast cancer | HER2-positive breast cancer | 0.70 |

These are heuristic disease-overlap scores, not independent clinical eligibility determinations.

### 4. Rule-Based Eligibility Scoring

The deterministic scoring engine evaluates seven clinical dimensions.

| Clinical dimension | Weight |
|---|---:|
| Age compatibility | 25% |
| Disease condition overlap | 20% |
| Sex compatibility | 15% |
| Laboratory compliance | 15% |
| Prior treatment compatibility | 10% |
| ECOG performance status | 10% |
| Vital sign compliance | 5% |
| **Total** | **100%** |

Additional scoring gates and penalties account for incompatible demographics, inadequate laboratory compliance, disease mismatch, and generic trials.

In the absence of clinician-annotated ground truth, supervised training labels are generated from the rule score:

- `1` (eligible proxy label) when rule score ≥ 0.50.
- `0` (ineligible proxy label) when rule score < 0.50.

### 5. XGBoost Model Development

XGBoost learns nonlinear relationships between engineered patient–trial features and rule-generated eligibility labels. The reported training workflow uses an 80:20 patient-level hold-out split, three-fold cross-validation, and isotonic probability calibration.

| Hyperparameter | Value |
|---|---:|
| `n_estimators` | 100 |
| `max_depth` | 4 |
| `learning_rate` | 0.1 |
| `subsample` | 0.8 |
| `colsample_bytree` | 0.8 |
| `min_child_weight` | 5 |
| Calibration | Isotonic regression |
| Cross-validation | 3 folds |

### 6. Hybrid Matching and Ranking

```text
Final Score = (0.7 × Rule-Based Score) + (0.3 × XGBoost Probability)
```

The hybrid design retains explicit clinical scoring while incorporating learned predictions. The resulting score is a prototype compatibility measure, not a clinically validated probability of enrollment.

| Match category | Score |
|---|---|
| 🟢 Potential Match | ≥ 75% |
| 🟡 Possible Match | 50% to < 75% |
| 🟠 Low Match | 30% to < 50% |
| 🔴 Unlikely Match | < 30% |

### 7. Explainability

A parallel depth-4 Decision Tree provides human-readable decision paths. Criterion-level breakdowns allow users to inspect individual compatibility factors. The Decision Tree is a separate explanatory model rather than an exact explanation of every XGBoost prediction.

## 📈 Experimental Results

The following figures are reported in the submitted research manuscript.

### Clinical trial extraction

| Metric | Result |
|---|---:|
| Trials with extractable inclusion and exclusion criteria | 18,911 / 20,090 |
| Structural extraction coverage | 94.1% |
| Trials with laboratory constraints | 3,404 |
| Trials with vital sign constraints | 4,312 |
| Trials with clinical score requirements | 3,389 |
| Trials with treatment history requirements | 11,507 |
| Disease hierarchy unit tests passed | 6 / 6 |

### Calibrated XGBoost performance

| Metric | 3-fold CV | Hold-out patients |
|---|---:|---:|
| ROC-AUC | 0.92 ± 0.01 | 0.94 |
| F1-score | 0.88 ± 0.01 | 0.89 |
| Precision | 0.87 | 0.88 |
| Recall | 0.89 | 0.91 |

The manuscript identifies disease condition overlap, age compatibility, and laboratory compliance as the three most influential features.

> **Evaluation note:** These results are based on synthetic patient profiles and rule-generated labels, not clinician-adjudicated eligibility or real enrollment outcomes. Only two patient profiles were used in the hold-out evaluation. The results should not be interpreted as evidence of clinical effectiveness or broad real-world generalization. Manuscript metrics should be reconciled with the saved experimental notebook before being treated as reproducible benchmarks.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| NLP | BioBERT, ClinicalBERT, scispaCy, regular expressions |
| Machine learning | XGBoost, scikit-learn Decision Tree |
| Probability calibration | CalibratedClassifierCV, isotonic regression |
| Data processing | NumPy, Pandas |
| Document extraction | PyMuPDF, pytesseract, python-docx |
| Interface | Gradio / Streamlit |
| Data source | ClinicalTrials.gov REST API v2 |
| Model serialization | Joblib / Pickle |
| Model development | Google Colab |

## 📂 Project Structure

```text
├── api_client.py              # ClinicalTrials.gov API fetcher
├── raw_extractor.py           # Trial JSON flattening
├── eligibility_splitter.py    # Inclusion/exclusion criteria parser
├── clinical_extractor.py      # Structured eligibility extraction
├── schema_builder.py          # Trial JSON schema builder
├── patient_extractor.py       # EHR NLP pipeline
├── trial_manager.py           # Trial filtering and disease hierarchy
├── feature_engineering.py     # Patient–trial feature vectors
├── xgboost_module.py          # Model training, calibration, DT explainer
├── matching_engine.py         # Hybrid matching and ranking
├── app.py                     # Web interface
├── trials_extracted.json      # Pre-extracted trial records
├── patients_data.json         # Sample patient profiles
└── model_bundle.pkl           # Saved model, scaler and Decision Tree
```

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- pip
- Project dependencies and model/data files

### Installation

```bash
git clone https://github.com/siddharthq26/AI-Based-Clinical-Trial-Matching.git
cd AI-Based-Clinical-Trial-Matching
pip install -r requirements.txt
```

Install the compatible scispaCy model required by the implementation using the instructions for the installed scispaCy version. Ensure the extracted trial dataset and model bundle are available before launching the application.

### Run the application

```bash
python app.py
```

Open the local URL displayed in the terminal if using the Gradio entry point. Refer to the application code if a Streamlit entry point is used instead.

### Usage

1. Upload a sample patient document or manually enter patient details.
2. Review the extracted clinical information.
3. Run the matching engine against available clinical trials.
4. Inspect ranked recommendations, compatibility scores and criterion-level explanations.
5. Review trial requirements with a qualified clinical professional before making any clinical decisions.

## 👨‍💻 Model Development Notebook

[Google Colab — Rule-Based Scoring and XGBoost Development](https://colab.research.google.com/drive/1wwc4dyH4F9rsYJDgDQhdCi2gNULJXWU0?usp=sharing)

## 📄 Research Manuscript

**Automated Clinical Trial Matching Using Transformer-Based NLP and Feature-Driven Machine Learning**

- Journal: Journal of Intelligent & Fuzzy Systems
- Manuscript ID: IFS-26-1715
- Submitted: 11 December 2026
- Status: Submitted manuscript (not claimed as accepted or published)

## 🤝 Team and Contributions

| Name | Registration No. | Contributions |
|---|---|---|
| Ishitha Alluru | 23071A05M8 | Clinical trial data extraction, NLP pipeline, data visualizations |
| Harshini Devarapalli | 23071A05P6 | Patient data extraction, feature engineering, preprocessing |
| Harshini Reddy Gurram | 23071A05P7 | Eligibility criteria extraction, model training and calibration, trial matching pipeline |
| Sai Krishik Nagavaram | 23071A05T0 | BioBERT training and analysis, feature engineering, model evaluation |
| Siddhartha Brahmanapally | 23071A05U3 | Rule-based eligibility scoring, XGBoost development and analysis, hybrid patient–trial matching and ranking, UI development |

**Institution:** VNR Vignana Jyothi Institute of Engineering and Technology (VNR VJIET), Hyderabad  
**Department:** Computer Science and Engineering

## 🔮 Limitations and Future Scope

- Obtain clinician-verified eligibility labels and validate against independent patient cohorts.
- Expand patient diversity and evaluate generalization using patient-grouped validation.
- Integrate privacy-preserving Electronic Health Record workflows.
- Incorporate SHAP-based explanations for XGBoost predictions.
- Improve temporal and longitudinal clinical reasoning.
- Accelerate biomedical NLP extraction using GPU inference.
- Investigate learning-to-rank approaches and validate hybrid scoring weights.

## ⚠️ Medical Disclaimer

TrialMatch is an academic research prototype and is not intended for clinical deployment. Recommendations do not establish clinical eligibility, replace medical judgment, or guarantee enrollment. All results must be independently reviewed by qualified medical professionals. Use synthetic or appropriately de-identified data when demonstrating the system.

## 📜 License

This project is intended for academic and research purposes. Refer to the repository's license terms, if provided, for permissions and redistribution conditions.
