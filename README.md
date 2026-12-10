# ML Engineering Portfolio — Nelson Vergara

Hands-on path from Data Engineer (Azure / Microsoft Fabric) to **ML / ML Platform Engineer**.
Every project is built on a real business problem from a fintech (invoice OCR and cashback),
using **anonymized or synthetic data only**.

## Projects

| # | Project | Technique | Status |
|---|---------|-----------|--------|
| P1 | [OCR failure prediction](p1-ocr-failure-prediction/) | Supervised classification (scikit-learn) | Not started |
| P2 | [Cashback anomaly detection](p2-cashback-anomaly-detection/) | Unsupervised anomaly detection + MLOps (MLflow, CI/CD, drift monitoring) | Not started |
| P3 | [Merchant & product classification](p3-merchant-product-classification/) | Pre-trained models: embeddings, vector search, LLM (RAG pattern) | Not started |

## Foundations

[`00-foundations/`](00-foundations/) holds notebooks for statistics, pandas/NumPy and core ML
(regression, classification, model evaluation).

## Stack

Python · pandas · scikit-learn · PySpark · Microsoft Fabric · MLflow · Docker · GitHub Actions

## Certifications roadmap

- DP-700 — Microsoft Certified: Fabric Data Engineer Associate (target: Feb 2027)
- AI-300 — Microsoft Certified: MLOps Engineer Associate (target: Jun 2027)

## Data policy

No company data is stored in this repository. See [`data/README.md`](data/README.md).

## Decisions

Architecture decisions are recorded in [`docs/adr/`](docs/adr/). Weekly progress is in [`LOG.md`](LOG.md); current status in [`HANDOFF.md`](HANDOFF.md).
