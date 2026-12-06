# AI PenTester vs OWASP ZAP

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![OWASP API Top 10](https://img.shields.io/badge/OWASP-API%20Top%2010%20(2023)-red.svg)](https://owasp.org/API-Security/)
[![Tests](https://img.shields.io/badge/Tests-11%20passed-brightgreen.svg)](#running-tests)
[![Scope](https://img.shields.io/badge/Scope-Local%20Only-orange.svg)](ai-pentester/docs/scope.md)

An AI-assisted API security testing framework that generates, executes, and analyzes non-destructive security test cases against intentionally vulnerable local applications (such as **OWASP Juice Shop**), and benchmarks its findings against **OWASP ZAP** and a curated **Ground Truth**.

> **Strict Scope & Ethics Policy**  
> All HTTP requests are gated by [`ScopeGuard`](ai-pentester/src/scope.py) against [`ai-pentester/docs/scope.md`](ai-pentester/docs/scope.md). Any request targeting a host outside the local allowlist (`localhost:3000`, `localhost:8080`, `127.0.0.1:*`) is blocked before leaving the process. See [`ai-pentester/docs/ethics.md`](ai-pentester/docs/ethics.md).

---

## Architecture

```mermaid
flowchart LR
    A["ScopeGuard\n(docs/scope.md)"] --> B["ReconAgent\n(src/recon.py)"]
    B --> C["PayloadGenerator\n(prompts/*.md)"]
    C --> D["HttpExecutor\n(rate-limit + raw logs)"]
    D --> E["ResponseAnalyzer\n(CONFIRMED / SUSPECTED / SAFE)"]
    E --> F["Comparator\n(AI vs OWASP ZAP vs Ground Truth)"]
    F --> G["ReportGenerator\n(Markdown + HTML + PNG Chart)"]
```

---

## Repository Structure

```text
ai-pentester/
├── docs/                  # Scope, methodology, ethics, ZAP usage, limitations & results summary
├── ground_truth/          # Known vulnerabilities inventory (vulnerabilities.json)
├── prompts/               # Versioned prompts (injection, access_control, auth, zero/few-shot)
├── results/
│   ├── raw/               # Timestamped raw HTTP request/response logs
│   ├── reports/           # Generated Markdown, HTML reports & matplotlib charts
│   └── zap/               # OWASP ZAP JSON/HTML exports
├── src/                   # Core Python modules (scope, payload_generator, executor, analyzer, comparator, report_generator, main)
├── tests/                 # Unit tests & local mock server E2E integration tests
├── docker-compose.yml     # OWASP Juice Shop + OWASP ZAP services
└── requirements.txt       # Python dependencies
```

---

## Quick Start

### 1. Installation
```bash
cd ai-pentester
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
```

### 2. Running Tests (No Docker / LLM Required)
```bash
cd ai-pentester
python -m pytest -v
```
All 11 unit and end-to-end integration tests (including a local mock vulnerable server on `127.0.0.1`) pass out of the box.

### 3. Running Against OWASP Juice Shop & OWASP ZAP
```bash
cd ai-pentester

# Start local Juice Shop on http://localhost:3000
docker compose up -d juice-shop

# Run OWASP ZAP API scan (exports to results/zap/zap_report.json)
docker compose --profile zap run --rm zap

# Run the AI PenTester pipeline and compare with ZAP
python -m src.main --target juice-shop --mode few_shot --iterations 2 --compare-zap
```

---

## Inputs & Outputs

| Stage | Inputs | Outputs |
|---|---|---|
| **Scope** | `docs/scope.md` | Strict local URL/port allowlist enforced before every HTTP call |
| **Generation** | `prompts/*.md` / `*.txt` + Recon endpoints | Structured JSON test cases (`endpoint`, `method`, `payload`, `vulnerability_type`, `hypothesis`, `expected_signal`) |
| **Execution** | Validated `AttackPayload` list + test accounts | Raw timestamped HTTP logs in `results/raw/*_raw.json` |
| **Analysis** | HTTP status, SQL error signatures, latency, auth headers | `AnalystVerdict` (`CONFIRMED` / `SUSPECTED` / `NOT_CONFIRMED`) with confidence score |
| **Comparison** | AI verdicts + `results/zap/zap_report.json` + `ground_truth/vulnerabilities.json` | Precision, Recall, F1-score, FPR, Markdown matrix & `matplotlib` PNG chart |
| **Reporting** | All findings & comparison metrics | `results/reports/*_report.md`, `*_report.html`, `*_comparison.png`, `docs/results_summary.md` |

---

## Demo Benchmark Results (Local Mock Server vs Reference ZAP Export)

Evaluated against the 15-vulnerability ground truth (`ground_truth/vulnerabilities.json`):

| Tool | Alerts | True Positives | False Positives | Precision | Recall | F1-score | FP Rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Agent IA** | 4 | 4 | 0 | 100.0% | 26.7% | 42.1% | 0.0% |
| **OWASP ZAP** | 4 | 1 | 3 | 25.0% | 6.7% | 10.5% | 75.0% |

- **Complementary strengths**: OWASP ZAP excels at signature/header checks (SQLi, XSS, CORS, missing headers), while the AI agent detects semantic/logic vulnerabilities such as **BOLA / IDOR** (`V01`, `V04`) and **JWT `alg=none`** (`V07`).

---

## License & Disclaimer
This project is intended strictly for **educational and defensive security research** in isolated local environments.
