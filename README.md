# BlueShield IDS

**AI-driven network intrusion detection and SOC platform.**
Graduation project, B.Sc. Artificial Intelligence, Delta University for Science and Technology (2025/2026). Team of 5.

BlueShield IDS pairs a supervised ML ensemble for network intrusion detection with a 14-module SOC dashboard. Most academic IDS prototypes stop at the classifier. This one adds what an analyst needs around it: alert triage, incident cases, PCAP forensics, IP blocking and threat intelligence enrichment.

| Metric (CIC-IDS-2017, held-out 20% test set, about 560,000 flows) | Result |
|---|---|
| Voting ensemble accuracy | **98.14%** |
| Macro F1 | **96.03%** |
| Weighted F1 | 98.11% |
| PCAP processing rate | about 300 flows/s |
| API latency (dashboard and management endpoints) | under 50 ms at p95 |

## Features

- **Ensemble detection.** Five models vote: XGBoost, Random Forest, Extra Trees, Decision Tree and a Stacked Meta-Learner. Confidence is the agreement ratio between models.
- **Seven traffic classes.** BENIGN, DoS, PortScan, BruteForce, WebAttack, Bot, Infiltration, mapped to four severity levels.
- **Built-in PCAP feature extraction.** A custom `CICFeatureExtractor` (Scapy) builds bidirectional flows and computes the 78 CIC-IDS flow features. No CICFlowMeter needed. Accepts PCAP, PCAPNG and CAP files.
- **Alert triage with deduplication.** Repeated detections from the same source IP and attack type update one alert with a detection count instead of flooding the queue.
- **Incident case management.** Create cases from alerts, track status, add comments.
- **IPS firewall.** Manual IP blocking, plus automatic blocking of sources of High severity flows (DoS, BruteForce, Infiltration). Every block and unblock is written to an audit log.
- **Threat intelligence.** VirusTotal API v3 lookup with a 0 to 100 composite score (High above 70, Medium 30 to 70, Low below 30).
- **Model lifecycle.** Retrain from CIC-IDS family CSVs (CIC-IDS-2017, CIC-DDoS-2019, CIC-IoT-2023) in a background thread, with a version registry and hot reload.
- **14 dashboard modules.** Dashboard, Live Traffic, Alert Feed, Incident Cases, PCAP Upload, IPS Firewall, IP Lookup, Search, What-If analysis, Model Retrain, Model Versions, Model Compare, PDF reporting and more.

## Architecture

Three tiers:

1. **Frontend:** React + Vite single-page app.
2. **Backend:** FastAPI + SQLAlchemy REST API, one router per functional domain (11 routers), SQLite storage.
3. **ML engine:** Scikit-learn / XGBoost inference service with Joblib-serialised models.

Flow: PCAP upload, two-layer file validation, flow extraction (78 features), ensemble classification, severity mapping, alert generation, dashboard.

## Model results

| Model | Accuracy (%) | Macro F1 (%) |
|---|---|---|
| Decision Tree | 94.21 | 89.14 |
| Random Forest | 96.93 | 93.47 |
| Extra Trees | 97.12 | 94.01 |
| Stacked Meta-Learner | 97.61 | 94.88 |
| XGBoost | 97.83 | 95.22 |
| **Voting Ensemble** | **98.14** | **96.03** |

Per-class F1 for the voting ensemble: PortScan 99.89, BENIGN 99.34, DoS 98.37, BruteForce 97.15, WebAttack 94.75, Bot 92.51, Infiltration 86.40.

Infiltration has only 36 test samples in CIC-IDS-2017, so that number should be read with caution (recall 85.19%).

Throughput example: a 1,000-flow PCAP takes 3.39 s end to end (3.04 s feature extraction, 0.21 s inference, 0.14 s database writes).

## Security controls

Twelve application security controls aligned with the OWASP API Security Top 10, including per-IP rate limiting (SlowAPI), security headers (HSTS, nosniff, X-Frame-Options, X-XSS-Protection, Referrer-Policy), strict CORS allowlist, Pydantic input validation, parameterised ORM queries, command injection prevention (`shell=False` plus allowlist validation), upload validation and an admin audit log. Tested with automated payload fuzzing (SQL injection, command injection, path traversal, malformed IPs) and manual header and CORS checks.

## Limitations

- Supervised only. Traffic unlike the training distribution (zero-days) can be classified as BENIGN.
- Offline analysis of uploaded PCAPs. No live packet capture.
- Tied to the 78-feature CIC-IDS format.
- SQLite limits concurrent writers.
- No authentication or role-based access. Built for a trusted internal SOC network.

## Roadmap

Unsupervised anomaly detection, live capture, PostgreSQL, deep learning models, authentication and multi-tenancy.

## Dataset and credits

Trained and evaluated on CIC-IDS-2017 from the Canadian Institute for Cybersecurity (University of New Brunswick). Built with FastAPI, React, XGBoost, scikit-learn and Scapy. Supervised by Dr. Moatasem Daraz, Faculty of Artificial Intelligence, Delta University.
