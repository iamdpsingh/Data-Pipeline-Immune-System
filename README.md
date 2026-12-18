# Data Pipeline Immune System

[![CI Quality Gate](https://github.com/iamdpsingh/Data-Pipeline-Immune-System/actions/workflows/ci.yml/badge.svg)](https://github.com/iamdpsingh/Data-Pipeline-Immune-System/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 🎥 **2-Minute Architecture & Live Walkthrough:** [Add Loom Link Here]

Self-healing data reliability & schema-drift incident responder on GCP (**BigQuery, Pub/Sub, Cloud Run, Airflow, PySpark, Terraform**) with deterministic six-stage Agentic AI policy guardrails and fail-forward dead-letter quarantine.

**Architecture & Decisions:** [System Design (`docs/SYSTEM_DESIGN.md`)](docs/SYSTEM_DESIGN.md) · [ADR-001: Six-Agent Safety Boundaries](docs/ADR-001.md) · [ADR-002: Dead-Letter Quarantine Split Gate](docs/ADR-002.md) · [Full Decision Log](docs/decisions/decision.md)

---

## System Architecture

```mermaid
flowchart LR
    SRC[5 Domain Feeds\nOrders · Customers · Payments\nInventory · Shipments] --> GCS[(GCS Raw Landing)]
    GCS --> SPARK[PySpark Bronze/Silver/Gold\nAirflow DAGs]
    SPARK -->|Valid Rows| BQ[(BigQuery Medallion\nBronze · Silver · Gold)]
    SPARK -->|Contract Violations| DLQ[(Dead-Letter Quarantine\nGCS JSONL + BQ DLQ)]
    BQ --> OBS[Observability & Quality Engine\nMetrics · Lineage · Schema Diff]
    OBS --> CTRL[ImmuneSystemController\nCloud Run FastAPI]
    subgraph PolicyGatedAgents [Decoupled Six-Agent Loop]
        DET[1. Detection\nRead-Only] --> DIAG[2. Diagnosis\nHeuristic Client]
        DIAG --> RISK[3. Risk Gate\nNever-Allow Rules]
        RISK -->|Approved| REM[4. Remediation\nBounded Actions]
        RISK -->|HIGH / P0| HITL[Human Escalation]
        REM --> VER[5. Verification\nRead-Only]
        VER --> LRN[6. Learning\nincident_memory]
    end
    CTRL --> DET
    LRN --> AUDIT[(BigQuery Incident & Audit Store)]
    AUDIT --> ALERT[Dashboard · Telegram · Email]
```

## Verified Engineering Metrics (Code & Tests)

| Metric | Verified Value | Evidence / Scope |
| :--- | :--- | :--- |
| **Automated Test Suite** | **68 passing tests** across 22 test files (`pytest`) | `tests/agents/`, `tests/data_quality/`, `tests/end_to_end/`, `tests/remediation/`, `tests/unit/` |
| **Safety Invariant Coverage** | **12 dedicated never-allow tests** | `tests/unit/test_never_allow.py` blocks table drops, arbitrary SQL, IAM edits, and PII leaks in code |
| **Infrastructure as Code** | **Valid Terraform configuration** (`terraform validate`) | `terraform/` modules for BigQuery, Cloud Run, Pub/Sub, and Secret Manager |
| **Domain Pipeline Coverage** | **5 PySpark Bronze/Silver business domains** | `spark/jobs/` (`orders`, `customers`, `payments`, `inventory`, `shipments`) |
| **Simulated Failure Scenarios** | **4 controlled failure modes** (simulation harness) | `failure_injection/` & `scripts/run_5_day_simulation.py` (timeouts, corrupted data, volume drop, additive schema drift); *scenario coverage, not production recovery claims* |
| **Diagnosis Engine Scope** | **6 decoupled agents**; heuristic diagnosis client | `src/diagnosis/llm_client.py` currently uses deterministic fallback heuristics rather than a live external LLM call |

## 2-Command Quickstart

```bash
# 1. Install dependencies & run the full 68-test suite (agents, quality gates, safety invariants, E2E controller)
pip install -r requirements.txt && PYTHONPATH=. pytest -q

# 2. Validate GCP Terraform modules offline (BigQuery, Cloud Run, Pub/Sub, Secret Manager)
terraform -chdir=terraform init -backend=false && terraform -chdir=terraform validate
```

---

## Core components

| Component | Purpose |
|---|---|
| Data Ingestion Engine | Gets data from sources into GCS and BigQuery |
| Pipeline Execution Layer | Airflow DAGs orchestrate the full pipeline |
| Data Quality Engine | Checks completeness, uniqueness, validity, freshness, volume, schema |
| Observability Engine | Collects logs, metrics, lineage, execution metadata |
| Detection Engine | Identifies abnormal behaviour using rules + statistics |
| Diagnosis Engine | Determines probable root cause with evidence and confidence |
| Decision / Risk Engine | Decides whether auto-remediation is safe |
| Remediation Engine | Executes approved corrective actions |
| Verification Engine | Confirms remediation actually worked, not just that pipeline finished |
| Incident Memory | Stores historical incidents and successful resolutions for future diagnosis |

---

## Severity model & pipeline health score

| Level | Description | System response |
|---|---|---|
| P0 — Critical | Data corruption, privacy issue, major data loss | STOP → BLOCK → ESCALATE |
| P1 — High | Major pipeline failure, broken production table | Controlled remediation |
| P2 — Medium | Moderate quality degradation, duplicate spike | Auto-remediate if rule permits |
| P3 — Low | Small anomaly, minor schema addition | Monitor and record |

Composite health indicator formula (configured operational weighting; does not assert achieved SLA compliance):

```text
Health Score = 30% reliability + 20% freshness + 20% data quality + 15% schema stability + 15% SLA compliance
```

---

## Safety boundaries

Hard safety rules are enforced in application code (`agents/risk_agent.py`, `rules/safety_rules.yaml`) and cannot be overridden by model confidence scores:

```text
NEVER automatically:
  - delete production tables
  - delete large data volumes
  - change critical schemas
  - modify financial records
  - expose sensitive data
  - disable validation rules
  - bypass governance controls
  - execute arbitrary SQL
  - change IAM permissions
```

---

## Repository structure

```text
.
├── agents/            Specialised agent implementations (6 decoupled agents)
├── config/            Environment-specific configuration
├── dags/              Airflow DAGs (ingestion, transformation, immune monitor)
├── dashboard/         Operational dashboard
├── docs/              SYSTEM_DESIGN.md, ADR-001.md, ADR-002.md, architecture, operations
├── failure_injection/ Controlled failure scenarios for simulation testing
├── rules/             Detection, remediation, safety, severity, quarantine YAML rules
├── schemas/           Source, bronze, silver, gold schema definitions
├── spark/             PySpark jobs across 5 domains and utilities
├── sql/               DDL, quality checks, monitoring queries
├── src/               Core controller, detection, diagnosis, validation, observability
├── terraform/         Modular GCP Infrastructure as Code
└── tests/             Unit, data-quality, agent, remediation, and E2E tests (68 passing)
```

---

## Controlled Simulation Harness

The repository includes a controlled simulation harness ([`scripts/run_5_day_simulation.py`](scripts/run_5_day_simulation.py) and [`scripts/simulate_24h_10m_stream.py`](scripts/simulate_24h_10m_stream.py)) that exercises synthetic streams across four injected failure types (transient task timeout, corrupted data quarantine, volume drop hold, and additive schema drift):

```bash
# Run the 5-day controlled simulation harness
python3 scripts/run_5_day_simulation.py --daily-volume=100000

# Run a local micro-batch throughput benchmark
python3 scripts/simulate_24h_10m_stream.py --mode=benchmark --benchmark-records=50000
```

> **Scope note:** Simulation outputs exercise the controller, quarantine routing, and reporting daemon in a controlled synthetic environment; they are not claims of resolved production incidents or measured production downtime reductions.

---

## Documentation Index

- **[System Design](docs/SYSTEM_DESIGN.md)** — 1-page architecture, failure modes, cost trade-offs, and security guardrails
- **[ADR-001](docs/ADR-001.md)** — Decoupled six-agent architecture & code-enforced never-allow invariants
- **[ADR-002](docs/ADR-002.md)** — Fail-forward dead-letter quarantine split gate
- [Platform Engineering Guide](docs/architecture/platform-engineering-guide.md)
- [Detailed System Architecture](docs/architecture/system-architecture.md)
- [Architecture Decision Log (ADR-001 to ADR-015)](docs/decisions/decision.md)
- [Incident Response Runbook](docs/operations/incident-response.md)

---

## License

MIT — see [LICENSE](LICENSE).
