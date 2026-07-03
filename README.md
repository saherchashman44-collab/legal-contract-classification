# Legal Contract Classification using Machine Learning and NLP

## Project Overview
Categorizes legal contracts by type, risk level, and key clause presence
to speed up legal review, using the CUAD (Contract Understanding Atticus Dataset).

## Dataset
- CUAD v1 (510 contracts, 41 clause categories)
- Source: https://www.atticusprojectai.org/cuad

## Pipeline
1. Dataset Analysis — data exploration, Contract Type & Risk Level derivation
2. Data Preprocessing — text cleaning, label encoding
3. Feature Engineering — TF-IDF vectorization, multi-label clause matrix
4. Train-Test Split
5. Baseline Models — Logistic Regression, Random Forest
6. Model Evaluation
7. LegalBERT Feature Extraction
8. Final Model Selection

## Results
| Task | Baseline Accuracy/F1 | LegalBERT |
|------|----------------------|-----------|
| Contract Type | 70.6% | ... |
| Risk Level | 76.5% | ... |
| Clause Presence (Micro F1) | 0.742 | ... |

## How to Run
1. Download CUAD dataset, place in `dataset/CUAD/CUADv1.json`
2. `pip install -r requirements.txt`
3. Run notebooks in order (01 → 08)

## Project Structure