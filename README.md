# 🏥 TrialMatch — AI-Powered Clinical Trial Matching System

> An intelligent end-to-end system that automatically matches patients to relevant clinical trials using NLP, rule-based filtering, and machine learning.

---

## 📌 Overview

TrialMatch extracts structured clinical information from unstructured Electronic Health Records (EHRs), compares it against a large corpus of clinical trials sourced from ClinicalTrials.gov, and produces ranked, explainable trial recommendations — significantly reducing the manual burden of patient screening.

This project was developed as a Summer Internship project at **VNRVJIET, Hyderabad** by a team of five CSE students.

---

## ✨ Features

- **EHR Ingestion** — Upload patient PDFs or enter data manually through a web UI
- **NLP-Based Extraction** — Uses BioBERT and scispaCy to extract diseases, medications, lab values, vitals, demographics, and treatment history
- **Clinical Trial Extraction** — Pulls 20,000+ recruiting trials from the ClinicalTrials.gov REST API and structures eligibility criteria
- **Hybrid Matching Engine** — Combines deterministic rule-based scoring (70%) with a calibrated XGBoost model (30%) for final eligibility scores
- **Explainability** — Decision Tree reasoning paths and per-criterion pass/fail breakdowns for every recommendation
- **Ranked Output** — Trials ranked as Potential Match (≥75%), Possible Match (≥50%), Low Match (≥30%), or Unlikely Match (<30%)
- **Gradio Web UI** — Color-coded result cards accessible directly in the browser, no coding required

---

## 🏗️ System Architecture

```
Patient Data / Clinical Trial Data
        ↓
Data Processing Pipelines (NLP Extraction, OCR, Preprocessing)
        ↓
Feature Engineering (Age, Sex, Disease Overlap, Labs, Vitals, ECOG, Treatments)
        ↓
Matching Engine (Rule-Based Filtering + XGBoost)
        ↓
Ranking & Classification
        ↓
Explainability Module (Decision Tree + Criteria Breakdown)
        ↓
Ranked Trial Recommendations with Explanations
```

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| UI Framework | Streamlit / Gradio |
| NLP Models | BioBERT, ClinicalBERT, scispaCy |
| ML Model | XGBoost + Decision Tree (scikit-learn) |
| PDF Extraction | PyMuPDF (fitz) |
| Data Source | ClinicalTrials.gov REST API v2 |
| Serialization | Joblib / Pickle |
| Numerics | NumPy, Pandas |

---

## 📂 Project Structure

```
├── api_client.py              # ClinicalTrials.gov API fetcher
├── raw_extractor.py           # Trial JSON flattening
├── eligibility_splitter.py    # Inclusion/exclusion criteria parser
├── clinical_extractor.py      # Structured clinical requirements extractor
├── schema_builder.py          # Trial JSON schema builder
├── patient_extractor.py       # EHR NLP pipeline (BioBERT + regex)
├── trial_manager.py           # Trial loading, filtering, disease hierarchy
├── feature_engineering.py     # Patient–trial feature vectors
├── xgboost_module.py          # XGBoost training, calibration, DT explainer
├── matching_engine.py         # End-to-end matching orchestrator
├── app.py                     # Gradio/Streamlit UI
├── trials_extracted.json      # Pre-extracted trial data
├── patients_data.json         # Sample patient records
└── model_bundle.pkl           # Saved XGBoost + scaler + DT bundle
```

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.9+
```

### Installation

```bash
git clone https://github.com/your-username/trialmatch.git
cd trialmatch
pip install -r requirements.txt
python -m spacy download en_core_sci_sm
```

### Run the App

```bash
python app.py
```

Then open the local URL printed in the terminal.

---

## 🧪 How It Works

1. **Input** — Upload a patient EHR PDF or fill in patient details manually.
2. **Extraction** — The NLP pipeline identifies age, sex, diagnoses, lab values, vitals, ECOG score, and treatment history.
3. **Matching** — Each patient is scored against all recruiting trials. Rule-based scoring evaluates hard eligibility constraints; XGBoost refines probability estimates.
4. **Scoring Formula**:
   ```
   Final Score = 0.7 × Rule Score + 0.3 × XGBoost Probability
   ```
5. **Output** — Top 10 ranked trials are displayed with match scores, criteria breakdowns (PASS / PARTIAL / FAIL), and Decision Tree reasoning paths.

---

## 📊 Model Performance

| Metric | Score |
|---|---|
| ROC-AUC (3-fold CV) | 0.9997 ± 0.0001 |
| F1-Score (3-fold CV) | 0.8913 ± 0.0138 |
| Test AUC (Unseen Patients) | 1.000 |
| Eligible Class Precision | 0.92 |
| Eligible Class Recall | 1.00 |
| Eligible Class F1-Score | 0.96 |

> **Note:** High AUC values reflect training on rule-generated labels rather than real clinical enrollment outcomes. This is appropriate for a prototype setting.

---

## ⚠️ Disclaimer

All trial match results are AI-generated suggestions and **must be reviewed by a qualified medical professional** before any clinical decision is made. This system is an academic prototype and is not intended for clinical deployment.

---

## 🤝 Team

| Name | Reg No | Contributions |
|---|---|---|
| Ishitha Alluru | 23071A05M8 | Clinical trial data extraction, NLP pipeline, Data visualizations |
| Harshini Devarapalli | 23071A05P6 | Patient data extraction, Feature engineering, Preprocessing |
| Harshini Reddy Gurram | 23071A05P7 | Eligibility criteria extraction, Model training & calibration, Trial matching pipeline |
| Sai Krishik Nagavaram | 23071A05T0 | BioBERT training & analysis, Feature engineering, Model evaluation |
| Siddhartha Brahmanapally | 23071A05U3 | XGBoost training & analysis, Patient–trial matching & ranking, UI development |

**Institution:** Vallurupalli Nageswara Rao Vignana Jyothi Institute of Engineering and Technology (VNRVJIET), Hyderabad
**Department:** Computer Science and Engineering

---

## 📄 License

This project is intended for academic and research purposes only.
