![V-Check AICTE – intelligent document validation](https://raw.githubusercontent.com/gopala95970-bot/v-check-aicte/main/docs/assets/vcheck-banner-v2.svg)

<h1 align="center">V-Check AICTE</h1>
<p align="center"><strong>Explainable document validation & compliance review assistant</strong></p>
<p align="center">Verify smarter. Review faster. Decide responsibly.</p>

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![Tests: 202 reported](https://img.shields.io/badge/Tests-202%20reported-brightgreen.svg)](vcheck-aicte/TESTING_AND_EVALUATION.md)
[![Rules: 34](https://img.shields.io/badge/Rules-34-orange.svg)](vcheck-aicte/backend/rules/demo_ruleset_v1.json)
[![Deployment: Docker and Render](https://img.shields.io/badge/Deployment-Docker%20%7C%20Render-blueviolet.svg)](render.yaml)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-46E3B7)](https://vcheck-aicte-kknp.onrender.com/)
[![Status: Under development](https://img.shields.io/badge/Status-Under%20development-yellow.svg)](#development-status)

**An independent Smart India Hackathon demonstration prototype for evidence-driven institutional document review.**

> **Development status:** This project is still under active development. Features, validation rules and deployment may change. It is not production-ready.
>
> Not an official AICTE portal. No government integration, official authentication, or approval decisions are provided. Use synthetic data only.

## The problem

Institutional application review requires checking multiple documents, comparing extracted information, identifying inconsistencies and maintaining a traceable review history. Manual review can be time-consuming and difficult to reproduce.

V-Check explores how deterministic validation rules, document extraction and human review can make this process more transparent.

## Live Demo & Project Output

**[Open the live V-Check AICTE prototype](https://vcheck-aicte-kknp.onrender.com/)**

The Render-hosted landing page demonstrates an illustrative institution identifier mismatch, including severity, source evidence and recommended reviewer action. Use synthetic data only.

## System architecture

```mermaid
flowchart TD
 A[Applicant] --> B[Web interface]
 B --> C[Python REST API]
 C --> D[Upload validation]
 D --> E[Text extraction / OCR]
 E --> F[Field extraction]
 F --> G[Rules engine]
 G --> H[Explainable findings]
 H --> I[Human reviewer]
 I --> J[Demonstration outcome]
 C --> K[(SQLite)]
 C --> L[Audit trail]
```

## Document verification workflow

```mermaid
flowchart TD
 A[Submit synthetic application] --> B[Validate document format]
 B --> C{Supported document?}
 C -- No --> D[Report unsupported input]
 C -- Yes --> E[Extract text and fields]
 E --> F[Evaluate versioned rules]
 F --> G{Findings?}
 G -- No --> H[No findings reported]
 G -- Yes --> I[Warnings and evidence]
 H --> J[Human review]
 I --> J
 J --> K[Record review action]
```

## Core capabilities

| Capability | Description |
|---|---|
| Document processing | File checks, PDF text extraction and OCR |
| Explainable findings | Rule IDs, evidence, source page and line |
| Cross-document validation | Compare application and document values |
| Duplicate signals | Identify potential reuse for human review |
| Review workflow | Applicant, reviewer and administrator roles |
| Audit trail | Record review actions and blocked transitions |
| Rules management | Versioned rules with historical traceability |
| Analytics | Application and validation summaries |

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Python, standard-library WSGI |
| Frontend | HTML, CSS, JavaScript ES modules |
| Database | SQLite |
| Documents | Tesseract OCR, PDF processing |
| Security | scrypt password hashing, JWT authentication, RBAC |
| Testing | unittest, Playwright |
| Deployment | Docker, Render, GitHub Actions |

## Project structure

```text
v-check-aicte/
├── README.md
├── render.yaml
├── .github/workflows/
├── docs/assets/vcheck-banner.svg
└── vcheck-aicte/
    ├── backend/
    │   ├── vcheck/          # Validation engine
    │   ├── vcheck_api/      # REST API
    │   ├── rules/           # Versioned rules
    │   ├── tests/           # Engine tests
    │   ├── tests_api/       # API tests
    │   └── tests_ui/        # Browser tests
    ├── frontend/            # Web application
    ├── data/synthetic/      # Synthetic dataset
    ├── scripts/             # Demo and evaluation
    └── docs/                # API and evaluation
```

## Quick start

```bash
git clone https://github.com/gopala95970-bot/v-check-aicte.git
cd v-check-aicte/vcheck-aicte
python -m venv .venv
```

Activate the environment, then:

```bash
pip install -r backend/requirements.txt
cd backend
python -m vcheck_api
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

Tesseract is required for scanned documents and images. Text-based synthetic demo documents can run without it.

## Demonstration scenarios

| Scenario | Purpose |
|---|---|
| Clean application | No findings |
| Missing document | Required document check |
| Inconsistent data | Institution ID mismatch |
| Expired document | Date validation |
| Duplicate evidence | Reuse and mismatch signals |
| Source unavailable | Manual review instead of false verification |

## Example output

The following is an **illustrative example**, not a captured runtime result. It demonstrates how a synthetic application review could be presented.

| Check | Example finding |
|---|---|
| Required documents | Missing supporting document |
| Institution details | Institution ID mismatch |
| Expiry check | Document expired |
| Review status | Human review required |

```text
Application: SYNTHETIC-001
Validation: Completed with findings
Decision: Pending human review
Evidence: Document-level validation findings
```

A clean submission may return no findings; this does not constitute official approval.

## Testing and evaluation

The existing project documentation reports:

| Test suite | Reported count |
|---|---:|
| Validation engine | 112 |
| API | 59 |
| Chromium browser | 31 |
| **Total** | **202** |
| Synthetic evaluation scenarios | 43 |

```bash
cd backend
python -m unittest discover -s tests -t .
python -m unittest tests_api.test_api
python -m unittest tests_ui.test_ui
cd ..
python scripts/run_evaluation.py
```

These are repository-reported results; see [testing and evaluation](vcheck-aicte/TESTING_AND_EVALUATION.md) for details.

## Development status

- Prototype document validation, API and frontend components are present.
- Further integration testing, OCR reliability improvements and production hardening are needed.
- The Render landing page is publicly accessible. End-to-end verification and real-world institutional validation have not been independently verified.

## Deployment

The repository includes a Dockerfile and Render Blueprint. The landing page is deployed on [Render](https://vcheck-aicte-kknp.onrender.com/).

Free-tier hosting uses ephemeral storage. Do not upload real or confidential documents. See the [full setup and deployment guide](vcheck-aicte/README.md).

## Documentation

- [Detailed README](vcheck-aicte/README.md)
- [Architecture](vcheck-aicte/ARCHITECTURE.md)
- [Research and gap analysis](vcheck-aicte/RESEARCH_AND_GAP_ANALYSIS.md)
- [Testing and evaluation](vcheck-aicte/TESTING_AND_EVALUATION.md)
- [Known limitations](vcheck-aicte/KNOWN_LIMITATIONS.md)
- [API documentation](vcheck-aicte/docs/API.md)
- [Demo script](vcheck-aicte/DEMO_SCRIPT.md)
- [Presentation outline](vcheck-aicte/PRESENTATION_OUTLINE.md)

## Responsible use

V-Check supports human review; it does not replace an authorised reviewer. Rules are illustrative, OCR can be inaccurate, duplicate signals are not proof of fraud, and trusted-source verification is simulated. Digital-signature validation and visual-forgery detection are not implemented.

---

<p align="center"><strong>Built for transparent, evidence-driven review — not automated approval.</strong></p>
