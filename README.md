# V-Check AICTE
### Explainable document validation & compliance review assistant

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/Tests-202_reported-success)](vcheck-aicte/TESTING_AND_EVALUATION.md)
[![Rules](https://img.shields.io/badge/Validation_rules-34-orange)](vcheck-aicte/backend/rules/demo_ruleset_v1.json)
[![Deployment](https://img.shields.io/badge/Deployment-Docker%20%2B%20Render-purple)](render.yaml)

**An independent Smart India Hackathon demonstration prototype for evidence-driven institutional document review.**

> Not an official AICTE portal. No government integration, official authentication, or approval decisions are provided. Use synthetic data only.

## The problem

Institutional application review requires checking multiple documents, comparing extracted information, identifying inconsistencies and maintaining a traceable review history. Manual review can be time-consuming and difficult to reproduce.

V-Check explores how deterministic validation rules, document extraction and human review can make this process more transparent.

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

## Architecture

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

## Technology stack

- **Backend:** Python, standard-library WSGI
- **Frontend:** HTML, CSS, JavaScript ES modules
- **Database:** SQLite
- **Documents:** Tesseract OCR, PDF processing
- **Security:** scrypt password hashing, JWT authentication, RBAC
- **Testing:** unittest, Playwright
- **Deployment:** Docker, Render, GitHub Actions

## Project structure

```text
v-check-aicte/
├── render.yaml
├── .github/workflows/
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

## Testing and evaluation

The existing project documentation reports:

- 112 validation-engine tests
- 59 API tests
- 31 Chromium browser tests
- 43 synthetic evaluation scenarios

```bash
cd backend
python -m unittest discover -s tests -t .
python -m unittest tests_api.test_api
python -m unittest tests_ui.test_ui
cd ..
python scripts/run_evaluation.py
```

These are repository-reported results; see [testing and evaluation](vcheck-aicte/TESTING_AND_EVALUATION.md) for details.

## Deployment

The repository includes a Dockerfile and Render Blueprint. A live deployment is not assumed.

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

**Built for transparent, evidence-driven review — not automated approval.**
