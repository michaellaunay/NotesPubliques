---
schema_version: 1
uid: 01M02JG1VAF1362EAS71YMHEE8
titre: AirFlow
aliases:
- Apache Airflow
- Airflow
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- orchestration
- donnees
- airflow
resume: 'Note on Apache Airflow 3 (2026): what Airflow orchestrates and when to use it, what''s changed in version 3 (Task SDK, Execution API, React interface, DAG versioning, assets, event-based scheduling), concepts, architecture, installation, example of a TaskFlow DAG execution, best practices, and migration from Airflow 2.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-09-06
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VADWJNVTA96XN6WX5J
empreinte_source: e17ea6bd8d3b0d335a109df6dd96e484
---
# Apache Airflow

> [!abstract] Objective
> Understand what Apache Airflow is — a workflow orchestrator described in Python as task graphs — and learn to use it in version 3: concepts (Dag, task, execution, active), architecture, setting up a development environment, writing and testing a Dag with the Task SDK, scheduling by time or data, best practices, and migration points from Airflow 2.

> [!info] Document status
> Verified on August 29, 2026, with **Airflow 3.3.1** installed in a virtual environment; the Dag example from chapter 6 was executed with `airflow dags test`. The 2023 document described Airflow 2; Airflow 3.0 (April 22, 2025) changed the interface, architecture, and API for writing Dags.

See also: [[Python]], [[Docker]], [[Data Mining en Python]], [[RAG]], [[Initialisation système et des services]].

# 1. What is Airflow, and when to use it

Apache Airflow orchestrates **workflows**: sets of tasks linked by dependencies, scheduled in time or triggered by events, executed with error recovery, logged, and visualized. Born at Airbnb in 2014, an Apache top-level project since 2019, it has become the standard for data pipelines (extraction, transformation, loading, model training, indexing a [[RAG]]…).

A workflow is a **Dag** (directed acyclic graph) written in Python: the code is versioned, reviewed, and tested like any other program. Airflow does not perform heavy computation itself; it **triggers** tasks — a script, a SQL query, a container, a Spark job, an API call — and tracks their status.

When a simple `cron` suffices (a command, a machine, no dependencies), Airflow is overkill. It becomes useful when you need: dependencies between steps, recovery and alerts, a consultable history, multiple machines, or reacting to the arrival of data. Alternatives in 2026 are Dagster and Prefect (developer-focused and "active"), n8n for no-code automation, and cloud orchestration tools.

# 2. What has changed with Airflow 3

| Airflow 2 | Airflow 3 (since April 2025) |
|---|---|
| imports from `airflow.models`, `airflow.decorators`… | **Task SDK**: `from airflow.sdk import dag, task, DAG, Asset` — stable interface for Dag authors |
| tasks read the metadata database | **Execution API**: tasks no longer access the database; they communicate with the API server, enabling remote, isolated execution, and soon in other languages (experimental Java and Go SDKs in 3.3) |
| `airflow webserver` (Flask) | `airflow api-server`: **React** interface and REST v2 API on FastAPI |
| a Dag has only one definition | **Dag versioning**: each structural change is preserved and consultable per execution |
| `schedule_interval`, datasets | `schedule=` (cron, `timedelta`, timetable, active); **active** (`Asset`, `@asset`) and **event-driven** scheduling (message queues) |
| `execution_date` | `logical_date`, and Dags without data intervals (multiple identical executions possible, useful in machine learning) |
| SubDAGs | removed; use TaskGroups |
| sequential executor by default | `LocalExecutor` by default, **Edge** executor for remote agents |
| a single package | `apache-airflow-core`, `apache-airflow-task-sdk`, providers (`apache-airflow-providers-*`) versioned separately |

Since: 3.1 (late 2025) added human validation tasks and React interface plugins; 3.2 (2026) introduced **multi-teams** in a single deployment and asset partitioning; 3.3 (July 2026) added a **state store** for tasks and assets, customizable recovery policies, the `@result` decorator, and multi-language SDK.

# 3. Concepts

- **Dag** : the workflow; an identifier, an ordering, a start date, tasks and their dependencies.
- **Task** and **operator** : a task is an instance of an operator (Python, Bash, SQL, Docker, Kubernetes, HTTP…); with the **TaskFlow** API, a Python function decorated by `@task` is a task, and its return values circulate between tasks via **XCom**.
- **Dag run** (*Dag run*) and **task instance** : an execution at a given `logical_date`, with a status per task (pending, running, success, failure, retry…).
- **Asset** (*asset*) : data produced or consumed (file, table, object); a Dag can be triggered by the update of an asset rather than by the clock.
- **Connections** and **variables** : identifiers and parameters stored outside the code, possibly in an external vault.
- **Executor** : where tasks run — `LocalExecutor` (same machine), Celery, Kubernetes, Edge.
- **Providers** (*providers*) : packages of operators and connections for each external system.

# 4. Architecture

```text
 auteur ──► fichiers de Dags (dossier ou bundle Git) ──► dag-processor ──► base de métadonnées
                                                                                 ▲
 api-server (interface React, API REST v2, API d'exécution) ◄── scheduler ───────┘
        ▲                                                        │
        │ Task SDK / API d'exécution                             ▼
     tâches (workers locaux, Celery, Kubernetes, agents Edge) ◄── exécuteur
 triggerer : attentes asynchrones (capteurs, événements) sans occuper un worker
```

Five services (`api-server`, `scheduler`, `dag-processor`, `triggerer`, workers according to the executor) around a PostgreSQL database in production — SQLite suffices for learning. `airflow standalone` starts everything in a single process.

# 5. Install a development environment

Airflow is installed using its version's **constraints** file, which pins the tested dependencies (Python 3.10 to 3.13 for the 3.3 series):

```bash
python -m venv .venv && . .venv/bin/activate
AIRFLOW_VERSION=3.3.1
PYTHON_VERSION="$(python -c 'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")')"
pip install "apache-airflow==${AIRFLOW_VERSION}" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"

export AIRFLOW_HOME=~/airflow           # configuration, base SQLite, journaux, dossier dags/
airflow db migrate                        # crée ou met à niveau la base
airflow standalone                        # api-server + scheduler + dag-processor + triggerer ; affiche le mot de passe admin
```

The interface is then available at <http://localhost:8080>. For a workstation or team, the official **Docker Compose** and the **Helm chart** (Kubernetes) are the documented paths; managed services (Astronomer, Amazon MWAA, Google Cloud Composer) avoid having to operate the platform yourself.

# 6. Write and test a Dag

Example executed with Airflow 3.3.1: three TaskFlow tasks, one asset produced, daily scheduling.

```python
"""Exemple Airflow 3 : extraire, transformer, publier — écrit avec le Task SDK."""
from __future__ import annotations

import json
from datetime import datetime
from pathlib import Path

from airflow.sdk import Asset, dag, task

RAPPORT = Asset("file:///tmp/rapports/ventes.json")   # l'actif produit ; d'autres Dags peuvent s'y abonner


@dag(
    dag_id="rapport_quotidien",
    schedule="@daily",                                   # cron, timedelta, Asset ou None
    start_date=datetime(2026, 1, 1),
    catchup=False,
    tags=["cours", "exemple"],
    default_args={"retries": 2},
)
def rapport_quotidien():

    @task
    def extraire() -> list[dict]:
        return [{"produit": "capteur", "qte": 12}, {"produit": "passerelle", "qte": 3}]

    @task
    def transformer(lignes: list[dict]) -> dict:
        return {"total": sum(l["qte"] for l in lignes), "produits": len(lignes)}

    @task(outlets=[RAPPORT])                                # déclare que la tâche met à jour l'actif
    def publier(resume: dict) -> None:
        cible = Path("/tmp/rapports/ventes.json")
        cible.parent.mkdir(parents=True, exist_ok=True)
        cible.write_text(json.dumps(resume, ensure_ascii=False))

    publier(transformer(extraire()))


rapport_quotidien()
```

The file is placed in `$AIRFLOW_HOME/dags/`. Dependencies stem from the calls: `extraire → transformer → publier`, with return values passing through XCom (only small data; large results go through storage and paths are exchanged).

Test without scheduler or interface:

```bash
python dags/rapport_quotidien.py            # le module s'importe : pas d'erreur de syntaxe ni d'import
airflow dags test rapport_quotidien         # exécute une fois toutes les tâches, journaux à l'écran
airflow dags list-import-errors             # Dags refusés par le dag-processor
```

A second Dag can be triggered **when the asset is updated** : `@dag(schedule=[RAPPORT], ...)`.

# 7. Schedule

- **Time** : `schedule="0 6 * * 1-5"`, `"@hourly"`, `timedelta(hours=6)`; `start_date` and `catchup` determine whether past executions are caught up; `airflow dags backfill` to replay a period.
- **Data** : `schedule=[asset_a, asset_b]` (all updated) or expressions `asset_a | asset_b`; asset partitioning since 3.2.
- **Events** : a Dag can be triggered by a message (SQS, Kafka…) via asynchronous triggers and the `triggerer`.
- **On demand** : `schedule=None`, then `airflow dags trigger`, the REST API or interface; since 3.3, `@result` and `GET …/dagRuns/{id}/wait` allow waiting for the result of an execution.

# 8. Best practices

- **Idempotent tasks**: Re-running an execution must yield the same result; write by partition (date, key), not blindly.
- **No heavy load on the Dag file**: It is continuously re-analyzed; no queries or file reads outside of tasks.
- **Secrets outside of code**: Airflow connections and variables, or a secrets backend (Vault, cloud managers).
- **Small tasks, explicit dependencies**, TaskGroups for structuring, `retries` and `retry_delay` reasoned, alerts on failure.
- **Test**: Module import, `airflow dags test`, unit tests of business functions outside Airflow; `ruff` provides rules `AIR` that detect deprecated usages.
- **Version** Dags in Git; Airflow 3 retains versions and allows re-running an execution with the original version or the latest.
- **Monitor**: Durations, queues, logs; StatsD/OpenTelemetry metrics.

# 9. Migrate from Airflow 2

1. First upgrade to 2.10 and fix all deprecation warnings; the tool `ruff` (rules `AIR30x`) and `airflow config lint` highlight the essentials.
2. Replace imports with `airflow.sdk`; `schedule_interval` → `schedule`; `execution_date` → `logical_date`; remove SubDAGs and direct database access from tasks.
3. Rename datasets to active (`Asset`); verify installed providers and their versions.
4. Replace the service `webserver` with `api-server` in deployments; run `airflow db migrate`.
5. Re-run critical Dags with `dags test` before production.

# 10. Cheat Sheet

| Need | Command |
|---|---|
| Full local environment | `airflow standalone` |
| Metadata database | `airflow db migrate` |
| List, trigger, re-run | `airflow dags list`, `airflow dags trigger <id>`, `airflow dags backfill` |
| Test a Dag | `airflow dags test <id>` |
| Import errors | `airflow dags list-import-errors` |
| Tasks of an execution | `airflow tasks list <id>`, `airflow tasks test <id> <tâche>` |
| Connections, variables | `airflow connections add …`, `airflow variables set …` |
| Effective configuration | `airflow config list`, `airflow config get-value core executor` |

# 11. Sources

- Airflow documentation: <https://airflow.apache.org/docs/apache-airflow/stable/>; release notes: <https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html>
- Task SDK: <https://airflow.apache.org/docs/task-sdk/stable/>
- Announcements: Airflow 3.0 (April 2025) <https://airflow.apache.org/blog/airflow-three-point-oh-is-here/>, Airflow 3.3.0 (July 2026) <https://airflow.apache.org/blog/airflow-3.3.0/>
- Migration guide 2 → 3: <https://airflow.apache.org/docs/apache-airflow/stable/installation/upgrading_to_airflow3.html>
- Docker Compose and Helm: <https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html>, <https://airflow.apache.org/docs/helm-chart/stable/>
- Devoxx France, "Become an Orchestrator with Apache Airflow" (Marwen Ben Dhahbia, Airflow 2): <https://youtu.be/irAgANuiqc0>
