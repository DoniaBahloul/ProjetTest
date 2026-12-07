# AI PenTester vs OWASP ZAP

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![OWASP API Top 10](https://img.shields.io/badge/OWASP-API%20Top%2010%20(2023)-red.svg)](https://owasp.org/API-Security/)
[![Tests](https://img.shields.io/badge/Tests-13%20passed-brightgreen.svg)](#running-tests)
[![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-purple.svg)](ai-pentester/docs/multi_agent_architecture.md)
[![Scope](https://img.shields.io/badge/Scope-Local%20Only-orange.svg)](ai-pentester/docs/scope.md)

A **multi-agent AI API security testing framework** that generates, executes, and analyzes non-destructive security test cases against intentionally vulnerable local applications (such as **OWASP Juice Shop**), benchmarks findings against **OWASP ZAP** and a curated **Ground Truth**, and visualizes everything in an **interactive HTML Test Dashboard**.

> **Strict Scope & Ethics Policy**  
> All HTTP requests are gated by [`ScopeGuard`](ai-pentester/src/scope.py) against [`ai-pentester/docs/scope.md`](ai-pentester/docs/scope.md). Any request targeting a host outside the local allowlist (`localhost:3000`, `localhost:8080`, `127.0.0.1:*`) is blocked before leaving the process. See [`ai-pentester/docs/ethics.md`](ai-pentester/docs/ethics.md).

---

## Multi-Agent Architecture

```mermaid
flowchart TD
    SG["ScopeGuard (docs/scope.md)"] --> COORD["MultiAgentOrchestrator (src/multi_agent.py)"]
    COORD --> RECON["ReconAgent (src/recon.py)"]
    RECON --> INJ["InjectionAgent (prompts/injection_prompt.md)"]
    RECON --> BOLA["AccessControlAgent (prompts/access_control_prompt.md)"]
    RECON --> AUTH["AuthAgent (prompts/auth_prompt.md)"]
    INJ --> EXEC["ExecutorAgent (rate-limit + results/raw/)"]
    BOLA --> EXEC
    AUTH --> EXEC
    EXEC --> ANALYST["AnalystAgent (CONFIRMED / SUSPECTED / NOT_CONFIRMED)"]
    ANALYST --> COMP["Comparator (AI vs OWASP ZAP vs Ground Truth)"]
    COMP --> REP["ReportGenerator (Markdown / HTML / PNG)"]
    COMP --> DASH["Interactive Test Dashboard (results/reports/dashboard.html)"]
```

See [`ai-pentester/docs/multi_agent_architecture.md`](ai-pentester/docs/multi_agent_architecture.md) for details on the `AgentMessage` coordination bus and parallel specialist execution.

---

## Repository Structure

```text
ai-pentester/
├── docs/                  # Scope, methodology, ethics, ZAP usage, multi-agent arch, presentation brief & results summary
├── ground_truth/          # Known vulnerabilities inventory (vulnerabilities.json — 15 OWASP API vulns)
├── prompts/               # Versioned prompts (injection, access_control, auth, zero/few-shot)
├── results/
│   ├── metrics.csv        # Run-by-run Precision, Recall, Hallucination & latency log
│   ├── raw/               # Timestamped raw HTTP request/response logs
│   ├── reports/           # Generated Markdown, HTML reports, PNG charts & interactive dashboard.html
│   └── zap/               # OWASP ZAP JSON/HTML exports
├── src/                   # Core Python modules (scope, multi_agent, payload_generator, executor, analyzer, comparator, report_generator, dashboard, main)
├── tests/                 # Unit tests & local mock server E2E integration tests (13 tests)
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
All **13** unit and end-to-end integration tests (including parallel multi-agent execution, scope blocking, and dashboard generation on a local mock vulnerable server on `127.0.0.1`) pass out of the box.

### 3. Running Multi-Agent Mode & Interactive Test Dashboard
```bash
cd ai-pentester

# Run the multi-agent pipeline and generate reports + dashboard.html
python -m src.main --multi-agent --skip-llm-recon --no-open

# Serve the interactive test dashboard locally on http://127.0.0.1:8501
python -m src.dashboard --serve
```

### 4. Running Against Live OWASP Juice Shop & OWASP ZAP
```bash
cd ai-pentester

# Start local Juice Shop on http://localhost:3000
docker compose up -d juice-shop

# Run OWASP ZAP API scan (exports to results/zap/zap_report.json)
docker compose --profile zap run --rm zap

# Run the AI PenTester multi-agent pipeline and compare with ZAP
python -m src.main --target juice-shop --multi-agent
```

---

## Inputs & Outputs

| Stage | Inputs | Outputs |
|---|---|---|
| **Scope** | `docs/scope.md` | Strict local URL/port allowlist enforced before every HTTP call |
| **Generation** | `prompts/*.md` / `*.txt` + Recon endpoints | Structured JSON test cases generated in parallel by `InjectionAgent`, `AccessControlAgent`, `AuthAgent` |
| **Execution** | Validated `AttackPayload` list + test accounts | Raw timestamped HTTP logs in `results/raw/*_raw.json` |
| **Analysis** | HTTP status, SQL error signatures, latency, auth headers | `AnalystVerdict` (`CONFIRMED` / `SUSPECTED` / `NOT_CONFIRMED`) with confidence score & remediation |
| **Comparison** | AI verdicts + `results/zap/zap_report.json` + `ground_truth/vulnerabilities.json` | Precision, Recall, F1-score, FPR, Markdown matrix & `matplotlib` PNG chart |
| **Reporting & UI** | All findings, `AgentMessage` trace & comparison metrics | `results/reports/*_report.md`, `*_report.html`, `*_comparison.png`, `dashboard.html`, `docs/results_summary.md` |

---

## Benchmark Results (`multi_agent_demo` vs Reference ZAP Export)

Evaluated against the 15-vulnerability ground truth (`ground_truth/vulnerabilities.json`):

| Tool | Alerts | True Positives | False Positives | Precision | Recall | F1-score | FP Rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Agent IA (Multi-Agent)** | 4 | 4 | 0 | **100.0%** | **26.7%** | **42.1%** | **0.0%** |
| **OWASP ZAP** | 4 | 1 | 3 | **25.0%** | **6.7%** | **10.5%** | **75.0%** |

- **Complementary strengths**: OWASP ZAP excels at signature/header checks (SQLi, XSS, CORS, missing headers), while the multi-agent AI system detects semantic/logic vulnerabilities such as **BOLA / IDOR** (`V01`, `V04`) and **JWT `alg=none`** (`V07`).

---

## License & Disclaimer
This project is intended strictly for **educational and defensive security research** in isolated local environments.
