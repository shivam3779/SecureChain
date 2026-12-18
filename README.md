<div align="center">

<img src="./SC_logo.png" alt="SecureChain Logo" width="110" />

# SecureChain

**Real-Time Software Supply Chain Security, SBOM Generation & Zero-Trust CI/CD Policy Platform**

[![Node.js](https://img.shields.io/badge/Node.js-22_Alpine-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![CycloneDX](https://img.shields.io/badge/SBOM-CycloneDX_1.5_%7C_SPDX_2.3-0F172A?style=flat-square)](https://cyclonedx.org/)
[![ML](https://img.shields.io/badge/ML-Balanced_Random_Forest-8B5CF6?style=flat-square)](./backend/src/modules/kaggle_multi_ecosystem_trainer.py)
[![Tests](https://img.shields.io/badge/Security_Tests-46_Passing-10B981?style=flat-square)](./backend/test)

[Architecture](#-architecture) •
[Key Features](#-key-features) •
[ML Pipeline](#-ml-malware--typosquat-detection) •
[Quick Start](#-quick-start) •
[Live Demo](#-live-demo-packages) •
[Security Tests](#-security-test-suite)

</div>

---

## Overview

**SecureChain** protects modern software delivery pipelines against supply-chain attacks, hidden transitive CVEs, dependency confusion, typosquatting, and CI build tampering.

Instead of relying solely on static CVE lists, SecureChain resolves full transitive dependency trees across ecosystems, correlates advisories from **OSV.dev**, **NVD**, and **GitHub Advisory DB**, fuses severity with **FIRST EPSS** real-world exploitation probability, runs **sub-millisecond ML malware inference**, and enforces a **fail-closed CI/CD policy gate**.

---

## Key Features

- **Multi-Ecosystem SBOM Engine** — Live transitive dependency resolution for **npm** (`package.json`), **PyPI** (`requirements.txt` / `pyproject.toml`), **Maven** (`pom.xml`), **Go** (`go.mod`), and **NuGet** (`.csproj` / `packages.config`). Exports **CycloneDX 1.5** and **SPDX 2.3** manifests with a resilient regex fallback for malformed/corrupted manifests.
- **EPSS–CVSS Priority Fusion** — Ranks threats by real-world exploitation likelihood rather than raw theoretical CVSS alone:
  $$\text{Priority Score} = \text{CVSS}_{\text{base}} \times (1 + \text{EPSS} \times 2.0)$$
- **Offline-Trained ML Malware & Typosquat Detector** — Scores packages across a 16-feature behavioral/metadata vector plus 1D dynamic-programming Levenshtein distance (`lodahs` → `lodash`) with **< 0.5 ms** inference latency and zero Python runtime dependency in production.
- **Fail-Closed Zero-Trust Policy Gate** — Automatically returns `BLOCKED` or `FAILED` on typosquats, high-confidence malware, corrupt manifests (Risk Score `0`), build script integrity mismatches, or exceeded CVE/EPSS thresholds.
- **Build Script Integrity & Compliance** — SHA-256 baseline verification of CI workflows paired with automated **SLSA Level 2** and **NIST SP 800-218 (SSDF)** compliance reporting.
- **Multi-Tenant Isolation & RBAC** — Strict per-user (`solo`) and per-organization (`orgId`) repository isolation (`isRepoAuthorized`, `getAllowedRepoIds`) with `Admin`, `Developer`, and `Viewer` role enforcement.
- **AI Security Assistant** — Powered by **Google Gemini** (with Anthropic Claude fallback) for plain-English CVE analysis, MITRE ATT&CK threat classification, streaming SSE explanations, and step-by-step remediation guidance.
- **Real-Time Threat Feed & Alerting** — WebSocket feed (`/ws/threat-feed`) for live OSV updates plus P0 alert dispatching via **Slack** (SSRF-protected), **PagerDuty**, **Jira**, and **SMTP Email**.

---

## Architecture

```mermaid
flowchart TD
    A["Ingestion<br/>GitHub OAuth · GitLab CI · Webhooks · Manual Manifest"] --> B["SBOM Engine<br/>Transitive Graph · CycloneDX 1.5 · SPDX 2.3 · Corrupt Fallback"]

    B --> C["Vulnerability Engine<br/>OSV.dev · NVD · GitHub Advisory · FIRST EPSS"]
    B --> D["ML & Malware Analyzer<br/>16-Feature Vector · 1D Levenshtein · Ecosystem Weights"]

    C --> E["EPSS–CVSS Priority Fusion<br/>Priority = CVSS × (1 + EPSS × 2.0)"]
    D --> E

    E --> F{"Zero-Trust Policy Gate<br/>(Fail-Closed)"}
    F -->|"Clean & Compliant"| G["PASS<br/>Risk Score 100 · Attestation"]
    F -->|"Malware / Corrupt / Threshold Exceeded"| H["BLOCKED / FAILED<br/>CI Gate Halted · Alerts Dispatched"]

    H --> I["Notifications & Compliance<br/>Slack · PagerDuty · Jira · SMTP · SLSA / NIST SSDF"]
```

---

## ML Malware & Typosquat Detection

Public package vulnerability datasets suffer from severe class imbalance (~98% benign vs. ~2% malicious) and zero-day delays before CVEs are assigned.

1. **Offline Training ([`kaggle_multi_ecosystem_trainer.py`](./backend/src/modules/kaggle_multi_ecosystem_trainer.py))**
   - Trains **Balanced Random Forest** classifiers with stratified under-sampling and TF-IDF n-grams across Kaggle OSV datasets.
   - Specialist accuracy benchmarks: **npm (96.85%, ROC-AUC 0.9892)**, **PyPI (94.66%)**, **Maven (88.65%)**, **Go (86.94%)**.
   - Exports lightweight JSON weight files (`model_weights_*.json`).
2. **Production Inference ([`mlClassifier.js`](./backend/src/modules/mlClassifier.js))**
   - Pure-JavaScript scoring (`sigmoid` + calibrated feature multipliers) over 16 normalized `[0, 1]` metadata and behavioral signals (`package-age`, `maintainer-count`, `install-scripts`, `typosquat-distance`, `release-burst`, `crypto-miner-keyword`, `steal-keyword`, `trusted-scope`, etc.).
   - Provides per-feature attribution so security engineers see exactly *why* a package was flagged.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, React Router v7, Recharts, Framer Motion, Lucide Icons, React Markdown, Oxlint |
| **Backend** | Node.js 22, Express 5, Axios, WebSockets (`ws`), JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `xml2js`, Nodemailer |
| **Data & Persistence** | `lowdb` (zero-config local JSON store) + **Supabase PostgreSQL** (`@supabase/supabase-js` for production multi-tenant persistence) |
| **AI & ML** | Google Gemini API (`gemini-2.5-flash`), Anthropic SDK fallback, Python (`scikit-learn`, `pandas`, `numpy`) offline trainer, pure-JS inference |
| **Infrastructure & Security** | Multi-stage Dockerfiles (`node:22-alpine`, `nginx:1.27-alpine`), Nginx reverse proxy (TLS 1.2/1.3, HSTS, CSP, rate limiting), HMAC-SHA256 webhooks |

---

## Project Structure

```text
securechain/
├── backend/
│   ├── bin/securechain-cli.js           # CLI scanner for CI pipelines
│   ├── src/
│   │   ├── db/                          # Unified store (lowdb + Supabase PostgreSQL)
│   │   ├── middleware/auth.js           # JWT auth, RBAC, and tenant isolation guards
│   │   ├── modules/                     # SBOM, EPSS/OSV engine, ML classifier, Policy Gate, AI, Alerts
│   │   ├── routes/                      # REST API, CI/CD webhooks, AI SSE, Notifications, Admin
│   │   └── server.js                    # Express + WebSocket entrypoint
│   ├── test/                            # 46 automated security & unit tests (node --test)
│   └── Dockerfile
├── frontend/
│   ├── public/                          # Brand assets (logo.png, favicon.png)
│   ├── src/
│   │   ├── components/                  # Sidebar, OnboardingModal, AiChatbot, ThreatFeedTicker, UI primitives
│   │   ├── hooks/                       # Auth context & live WebSocket threat feed
│   │   ├── pages/                       # Landing, Auth, Overview, Repositories, SBOM, Vulnerabilities, Admin
│   │   └── lib/api.js                   # Typed REST client
│   └── Dockerfile
├── demo-packages/                       # Ready-to-scan Vulnerable & Clean demo manifests
├── docker-compose.yml                   # Full-stack production orchestration
├── nginx.conf                           # Reverse proxy, SSL termination & security headers
└── SC_logo.png
```

---

## Quick Start

### Option 1: Local Development

**1. Start Backend (`:4000`)**
```bash
cd backend
npm install
cp .env.example .env
# Add JWT_SECRET, GITHUB_CLIENT_ID, and GITHUB_CLIENT_SECRET in backend/.env
npm run dev
```

**2. Start Frontend (`:5173`)**
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```
Open **[http://localhost:5173](http://localhost:5173)**.

### Option 2: Docker Compose (Production)

```bash
# Configure environment variables (JWT_SECRET, OAuth credentials, etc.)
docker compose up -d --build
```
Serves frontend + reverse proxy on port `80` / `443` via Nginx (`nginx.conf`).

---

## Environment Variables

<details>
<summary><strong>Click to view Backend & Frontend configuration reference</strong></summary>

### Backend (`backend/.env`)

| Variable | Required | Description |
|---|---|---|
| `PORT` | Optional | Backend port (default: `4000`) |
| `JWT_SECRET` | **Yes** | Secret used to sign user session JWTs (32+ random chars) |
| `FRONTEND_URL` | **Yes** | Allowed CORS origin & OAuth callback redirect URL (e.g. `http://localhost:5173`) |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | **Yes** | GitHub OAuth App credentials |
| `GITHUB_CALLBACK_URL` | **Yes** | Backend GitHub OAuth callback (`<BACKEND_URL>/api/auth/github/callback`) |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_CALLBACK_URL` | Optional | Enables "Continue with Google" login |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | Optional | Enables AI threat explanations & chat (`gemini-2.5-flash`) |
| `ANTHROPIC_API_KEY` | Optional | Fallback LLM provider |
| `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE_KEY` | Optional | Cloud PostgreSQL persistence (falls back to local `lowdb` if unset) |
| `GITHUB_TOKEN` / `NVD_API_KEY` | Optional | Increases external API rate limits |
| `GITHUB_WEBHOOK_SECRET` / `GITLAB_WEBHOOK_SECRET` | Optional | HMAC-SHA256 / token verification for CI webhooks |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Optional | Email notifications for P0 alerts |
| `SLACK_WEBHOOK_URL`, `PAGERDUTY_ROUTING_KEY`, `JIRA_*` | Optional | Incident alerting and automated Jira bug creation |

### Frontend (`frontend/.env`)

| Variable | Required | Description |
|---|---|---|
| `VITE_API_URL` | **Yes** | Backend base URL without trailing slash (default: `http://localhost:4000`) |

</details>

---

## Live Demo Packages

Test the scanner immediately without connecting a private repository using [`demo-packages/`](./demo-packages/README.md) or the one-click presets inside **Repositories → Paste manifest**:

| Preset | Included Dependencies | Expected Verdict | What It Demonstrates |
|---|---|---|---|
| **Vulnerable Demo** | `lodash@4.17.15`, `axios@0.21.1`, `minimist@1.2.0`, `lodahs@1.0.0` | `BLOCKED` | Prototype pollution CVEs, SSRF, and Levenshtein typosquatting (`lodahs` → `lodash`) |
| **Clean Demo** | `zod@3.23.8`, `nanoid@5.0.7`, `clsx@2.1.1`, `picocolors@1.1.0`, `tiny-invariant@1.3.3` | `PASS` | Zero critical/high transitive CVEs; passes zero-trust policy gate with Risk Score `100` |

---

## Security Test Suite

SecureChain uses Node's built-in test runner (`node --test`) with **46 tests across 8 security suites**:

```bash
cd backend
npm test
```

- **Tenant Isolation & Anti-IDOR** — Verifies users and organizations cannot query or scan another tenant's repositories or pipeline logs.
- **Auth & RBAC Enforcement** — Validates JWT verification, role gates (`Admin` / `Developer` / `Viewer`), and last-admin protection.
- **Corrupt Manifest & Fail-Closed Gate** — Verifies regex fallback extraction and forced `BLOCKED` verdict (`Risk Score 0`) on malformed manifests.
- **Policy Gate Engine** — Validates critical/high CVE thresholds, EPSS limits, malware blocks, and override behavior.
- **Webhook & Alert Channel Security** — Tests constant-time HMAC-SHA256 verification and anti-SSRF Slack URL filtering.
- **Build Integrity & ML Classifier** — Verifies SHA-256 pipeline tampering detection and 1D Levenshtein typosquat scoring.

---

## CI/CD Integration

Ready-to-use templates are included in [`backend/`](./backend):

- **GitHub Actions**: [`backend/.github/workflows/ci.yml.example`](./backend/.github/workflows/ci.yml.example) & [`action.yml`](./backend/.github/actions/securechain-scan/action.yml)
- **GitLab CI**: [`backend/gitlab/.gitlab-ci.yml.example`](./backend/gitlab/.gitlab-ci.yml.example)
- **Jenkins**: [`backend/jenkins/Jenkinsfile.example`](./backend/jenkins/Jenkinsfile.example)
- **CLI Tool**: [`backend/bin/securechain-cli.js`](./backend/bin/securechain-cli.js)
