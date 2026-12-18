# System Design — Data Pipeline Immune System

> Concise 1-page architecture reference. For deep dives, see [docs/architecture/system-architecture.md](architecture/system-architecture.md) and the full decision log in [docs/decisions/](decisions/).

## 1. Problem Statement

Batch and streaming data pipelines on cloud warehouses fail in predictable ways — transient task timeouts, upstream volume drops, malformed payloads, and additive or breaking schema drift — yet typically default to either silent data corruption or 2 AM manual reruns. The **Data Pipeline Immune System** adds an independent, policy-gated reliability layer alongside a GCP Medallion pipeline (`GCS -> PySpark -> BigQuery`) that detects anomalies, classifies root causes, blocks unsafe actions via deterministic code invariants, executes bounded remediations, and verifies outcomes before closing an incident.

## 2. Architecture & Data Flow

```mermaid
flowchart LR
    SRC[Upstream Feeds\nOrders · Customers · Payments\nInventory · Shipments] --> GCS[(GCS Raw Landing)]
    GCS --> SPARK[PySpark Bronze/Silver/Gold\nAirflow DAGs]
    SPARK -->|Valid Rows| BQ[(BigQuery Medallion\nBronze · Silver · Gold)]
    SPARK -->|Invalid Rows| DLQ[(Dead-Letter Quarantine\nGCS JSONL + BQ DLQ)]
    BQ --> OBS[Observability & Quality Engine\nMetrics · Lineage · Schema Snapshots]
    OBS --> CTRL[ImmuneSystemController\nCloud Run FastAPI]
    subgraph Agents [Decoupled Six-Agent Workflow]
        DET[1. Detection\nRead-Only] --> DIAG[2. Diagnosis\nHeuristic / Pluggable]
        DIAG --> RISK[3. Risk Gate\nNever-Allow Invariants]
        RISK -->|LOW / MEDIUM Approved| REM[4. Remediation\nBounded Actions]
        RISK -->|HIGH / P0| HITL[Human Escalation Gate]
        REM --> VER[5. Verification\nRead-Only]
        VER --> LRN[6. Learning\nincident_memory]
    end
    CTRL --> DET
    LRN --> AUDIT[(BigQuery Audit & Incident Store)]
    AUDIT --> ALERT[Dashboard · Telegram · Email]
```

- **Data plane:** Airflow DAGs (`dags/ingestion_dag.py`, `dags/transformation_dag.py`) orchestrate PySpark Bronze/Silver/Gold jobs across five business domains (`spark/jobs/`).
- **Control plane:** `dags/immune_monitor_dag.py` invokes the stateless Cloud Run API (`src/api.py`), which runs `ImmuneSystemController` (`src/controller/controller.py`) across six decoupled agents (`agents/`).
- **Health scoring:** Composite pipeline health formula combines `30% reliability + 20% freshness + 20% data quality + 15% schema stability + 15% SLA compliance` (implemented as an operational indicator; does not claim achieved production SLAs).

## 3. Failure Modes & Recovery (DLQ, Idempotency & Retries)

| Failure Mode (Simulated in `failure_injection/`) | Detection Signal | Automated Recovery / Guardrail |
| :--- | :--- | :--- |
| **Transient task timeout** | Airflow task failure signature | Bounded task retry with exponential backoff (`src/remediation/actions.py`) |
| **Corrupted records / null or duplicate spikes** | `DataQualityValidator` contract checks | Fail-forward split gate routes violating rows with `rejection_rule` metadata to DLQ; clean rows proceed to Silver; replay via `scripts/replay_quarantine.py` |
| **Severe volume drop** | Rolling baseline z-score (`src/detection/baseline.py`) | Holds downstream Gold publication and escalates to human review to prevent partial aggregates |
| **Additive vs. breaking schema drift** | `SchemaComparator` (`src/detection/schema_comparator.py`) | Additive non-PII changes follow policy-gated evolution; column drops, type breaks, or PII detections trigger P0 block + escalation |

All remediation handlers are designed to be idempotent and bounded; post-remediation `VerificationAgent` re-checks row counts, nulls, duplicates, and schema before marking an incident resolved.

## 4. Cost & Scalability Trade-offs

- **Deterministic-first execution:** Detection, Risk, and Verification run in pure Python in milliseconds with zero external LLM inference cost. `src/diagnosis/llm_client.py` currently executes a deterministic heuristic engine for offline/test determinism rather than a live paid LLM API call.
- **Serverless scaling:** Cloud Run scales to zero in dev; BigQuery batch loads from GCS avoid streaming-insert surcharges, and partition/cluster pruning bounds analytical scan bytes.
- **Storage vs. safety trade-off:** Preserving Bronze raw files plus BigQuery/GCS quarantine tables increases storage footprint, traded deliberately for zero data loss and deterministic backfill replay.

## 5. Security & Guardrails

- **Code-enforced Never-Allow invariants (`rules/safety_rules.yaml`, `tests/unit/test_never_allow.py`):** Hard blocks against `DROP TABLE`, `TRUNCATE`, arbitrary SQL execution, IAM changes, disabling validation rules, financial-record mutation, and unmasked PII exposure. These cannot be overridden by model confidence scores.
- **Least-privilege separation:** Detection, Diagnosis, Risk, and Verification agents are read-only; only `RemediationAgent` holds narrow write permissions restricted to pre-coded action handlers.
- **Secrets & PII hygiene:** Credentials are sourced from GCP Secret Manager / Workload Identity (never committed); customer identifiers are SHA-256 masked (`tests/unit/test_crypto_masking.py`), and outbound telemetry transmits aggregate counters only.
