# AI PenTester vs OWASP ZAP

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![OWASP API Top 10](https://img.shields.io/badge/OWASP-API%20Top%2010%20(2023)-red.svg)](https://owasp.org/API-Security/)
[![Tests](https://img.shields.io/badge/Tests-13%20passed-brightgreen.svg)](#running-tests)
[![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-purple.svg)](ai-pentester/docs/multi_agent_architecture.md)
[![Scope](https://img.shields.io/badge/Scope-Local%20Only-orange.svg)](ai-pentester/docs/scope.md)

**AI PenTester vs OWASP ZAP** (Sujet 6 — *Tests de sécurité d'API assistés par IA*, binôme Donia & Amine Frikha) est un framework de test de sécurité d'API qui génère, exécute et analyse des charges utiles d'attaque (injections, contrôle d'accès BOLA, authentification faible, mass assignment) contre une application volontairement vulnérable en local (**OWASP Juice Shop**), puis compare objectivement ses résultats aux méthodes classiques **sans IA** (**Pytest** + **OWASP ZAP**) sur une vérité terrain de 15 vulnérabilités.

### Livrables du Sujet 6 couverts
- **Système Sous Test (SUT)** : **OWASP Juice Shop** (`http://localhost:3000`, Docker local isolé).
- **Métriques quantitatives** : Taux de payloads valides (`Pydantic`), Précision, Rappel (Recall), F1-score, Taux de faux positifs, Taux d'hallucination (`results/metrics.csv` et rapports).
- **Journal de prompts** : [`ai-pentester/prompts/journal.csv`](ai-pentester/prompts/journal.csv) (suivi des versions `v1_zero_shot`, `v2_few_shot` et multi-agent).
- **Dépôt Git reproductible** : `docker-compose.yml`, tests `pytest`, dashboard interactif (`results/reports/dashboard.html`).

> **Strict Scope & Ethics Policy**  
> All HTTP requests are gated by [`ScopeGuard`](ai-pentester/src/scope.py) against [`ai-pentester/docs/scope.md`](ai-pentester/docs/scope.md). Any request targeting a host outside the local allowlist (`localhost:3000`, `localhost:8080`, `127.0.0.1:*`) is blocked before leaving the process. See [`ai-pentester/docs/ethics.md`](ai-pentester/docs/ethics.md).

---

## Testing Methods Covered (Sans IA vs Avec IA)

| Méthode de test | Catégorie | Outil / Module | Rôle dans le projet |
|---|---|---|---|
| **1. Tests unitaires & intégration** | **Sans IA** | `Pytest` (`ai-pentester/tests/`) | Vérifie le scope, les schémas `Pydantic`, le parseur ZAP, la génération filtrée et le pipeline sur serveur mock local (`13` tests + export `--junitxml`). |
| **2. Scanner DAST classique** | **Sans IA** | `OWASP ZAP` (`zap-baseline.py`) | Scanne passivement les 116 URLs de Juice Shop (en-têtes HTTP, CSP, CORS `V15`) dans `results/zap/zap_report.json`. |
| **3. Pipeline Multi-Agent** | **Avec IA** | `src/multi_agent.py` | Orchestre `ScopeGuard`, `ReconAgent`, 3 spécialistes parallèles (`InjectionAgent`, `AccessControlAgent`, `AuthAgent`), `HttpExecutor` et `ResponseAnalyzer`. |
| **4. Pipeline Adaptatif LLM** | **Avec IA** | `src/generator.py` + `src/analyst.py` (`Ollama llama3.1:8b`) | Génère des payloads JSON (`zero_shot` / `few_shot`), les exécute avec `user_a`/`user_b` et itère via le feedback de l'Analyste. |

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

## Quick Start (How to Run)

### 1. Installation
```powershell
cd ai-pentester
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
# Optionnel (.env non requis pour Ollama/Juice Shop en local) :
copy .env.example .env
```

### 2. Running Classic Unit & Integration Tests (Sans IA — No Docker / LLM Required)
```powershell
cd ai-pentester
.venv\Scripts\python.exe -m pytest -v
# Optionnel : export au format JUnit XML
.venv\Scripts\python.exe -m pytest -v --junitxml=results/junit_report.xml
```
All **13** unit and end-to-end integration tests (including parallel multi-agent execution, scope blocking, and dashboard generation on a local mock vulnerable server on `127.0.0.1`) pass out of the box.

### 3. Running Classic DAST & Multi-Agent AI Against Live OWASP Juice Shop
```powershell
cd ai-pentester

# 1. Start local OWASP Juice Shop on http://localhost:3000
docker compose up -d juice-shop

# 2. Run OWASP ZAP baseline scan (Sans IA — exports to results/zap/zap_report.json)
docker compose --profile zap run --rm zap

# 3. Run the AI PenTester Multi-Agent pipeline (Avec IA — compares with ZAP + opens dashboard)
.venv\Scripts\python.exe -m src.main --multi-agent --skip-llm-recon

# 4. (Optional) Serve the interactive dashboard locally on http://127.0.0.1:8501
.venv\Scripts\python.exe -m src.dashboard --serve
```

### 4. Running Adaptive Generative AI Mode (Avec IA — Ollama `llama3.1:8b`)
```powershell
cd ai-pentester
# Mode few-shot (recommandé) ou zero-shot :
.venv\Scripts\python.exe -m src.main --mode few_shot --iterations 1 --skip-llm-recon
.venv\Scripts\python.exe -m src.main --mode zero_shot --iterations 1 --skip-llm-recon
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

## Benchmark Results (`ma_20261207_214342` vs Live OWASP ZAP Scan)

Evaluated against the 15-vulnerability ground truth (`ground_truth/vulnerabilities.json`) on live OWASP Juice Shop (`http://localhost:3000`):

| Tool | Alerts | True Positives | False Positives | Precision | Recall | F1-score | FP Rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Agent IA (LLM `llama3.1:8b` `few_shot`)** | 4 | 3 | 1 | **75.0%** | **20.0%** | **31.6%** | **25.0%** |
| **Agent IA (Multi-Agent ciblé, 6 sondes)** | 2 | 2 | 0 | 100.0% *(échantillon réduit)* | **13.3%** | **23.5%** | 0.0% |
| **OWASP ZAP (`zap-baseline.py`)** | 8 | 4 | 4 | **50.0%** | **6.7%** | **11.8%** | **50.0%** |
| **Combined (Multi-Agent + ZAP)** | — | — | — | — | **20.0%** | — | — |

- **Complementary strengths**: OWASP ZAP detects global header/CORS misconfigurations (`V15`), while the multi-agent AI system detects semantic/business-logic vulnerabilities such as **BOLA / IDOR** (`V01`, `V04`) and the LLM (`llama3.1:8b`) also detects **Mass Assignment** (`V08`) and **SQLi** (`V11`).

---

## License & Disclaimer
This project is intended strictly for **educational and defensive security research** in isolated local environments.
