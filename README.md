# ML Model Benchmarking Platform — Protein Structure Prediction

An end-to-end platform for benchmarking machine-learning models that predict 3D
protein complex structures (specifically antibody–antigen complexes). Researchers
upload a folder of predicted structures from any model; the platform scores every
prediction against experimental ground-truth structures across a broad panel of
structural-accuracy metrics, stores the results relationally, and serves them
through a web leaderboard where models can be ranked, filtered, and compared.

It turns a manual, script-driven, one-model-at-a-time scoring process into a
self-service pipeline: **upload → automatic scoring → live leaderboard** — wired
end-to-end and running in production.

> **Public overview.** Developed during a machine learning pipeline development
> internship. Company names, internal hostnames, bucket names, git remotes, and
> SSO details have been removed. The scientific domain (antibody/antigen structure
> prediction) and the model/metric names below are public research artifacts — no
> proprietary targets, sequences, or datasets are referenced.

![Model benchmarking box plots](Model%20Benchmarking%20Boxplots.png)

---

## The Business Problem

Multiple state-of-the-art structure-prediction models exist (Boltz-2, Chai-1,
Protenix, IntelliFold, RoseTTAFold3, OpenFold3, …), and new ones ship constantly.
To decide which model is best for a given task, researchers need to score each
model's predictions against known-correct structures using consistent, comparable
metrics.

Before this platform, that comparison was:

- **Manual and ad-hoc** — someone ran a scoring script by hand for each model, one at a time.
- **Inconsistent** — different models write confidence scores in different JSON schemas, use different chain-naming conventions, and produce different file layouts, so every comparison required custom glue code.
- **Not shareable** — results lived in scattered CSV files with no central store, no history, and no UI.
- **Error-prone** — hardcoded assumptions (e.g. "chain A is always the antibody, chain B the antigen") silently broke on real data.

---

## Automation Solution

A three-layer system, wired end-to-end:

1. **Upload wizard (web UI)** — a researcher points the platform at a folder of predictions (upload from computer, copy from another cloud bucket, or reference a folder already in storage). A 5-step wizard validates the folder, previews what will be scored, and flags problems before anything runs.
2. **Ingest + queue** — the upload creates one scoring job ("report") per model, grouped into a "folder" batch, deduplicated by a content hash so the same model×dataset isn't scored twice. Jobs land in a queue that is simply a `pending` status on the report row — no separate queue infrastructure.
3. **Scoring workers** — background workers atomically claim pending jobs (`SELECT … FOR UPDATE SKIP LOCKED` so multiple workers never double-claim), stage input files from cloud storage, run the scientific scorer as a subprocess, parse its output, and write metrics back to the database. Workers handle cancellation, stale-job re-queueing (crashed-worker recovery), and orphan cleanup.
4. **Read/serve API + leaderboard UI** — a REST API serves the stored metrics, and a React SPA renders a sortable leaderboard, per-metric box plots, per-model drill-ins (mean ± std computed client-side over random seeds), and a "comparable mode" that re-ranks models over only the entries they all have in common.

---

## Impact & Results

- **Self-service, end-to-end** — a manual per-model CLI chore is now upload-and-walk-away. The full path (upload → queue → score → store → serve → visualize) is wired and shipped, verified live with real reports on the leaderboard.
- **Model-agnostic** — adding a brand-new prediction model requires **zero code changes** to storage, API, or frontend; new models and their metrics flow through automatically because everything is driven by declared metadata, not hardcoded lists.
- **Correctness on real data** — replaced fragile hardcoded chain assumptions with a general schema (the "manifest") that resolves chain correspondence by sequence identity, catching real-world edge cases (homo-oligomers, missing chains, mislabeled entries) that silently corrupted the old pipeline.
- **Parallelized** — scoring is embarrassingly parallel per (entry, model, seed); measured ~3.7× speedup on 8 cores, across two concurrency axes (multiple workers × multi-core scoring per job).
- **Trustworthy comparisons** — a cross-check "gate" verifies that independent models agree on model-independent facts about each ground-truth structure (e.g. residue counts at an interface), catching a single model that mis-pairs an entry before its bad numbers pollute the leaderboard. *(Real example it caught: one model reporting 504 paired residues where the others agreed on 844.)*

---

## Key Features

- **5-step upload wizard** with three source modes (local upload via presigned URLs, server-side copy from another bucket, or reference an existing folder), dry-run preview, and append-to-existing-folder support.
- **Broad metric panel** computed in full float64, with rounding as a read-time-only concern.
- **Relational metric store** — metrics stored one-row-per-metric-per-sample (not opaque JSON blobs), enabling SQL aggregation, summary views, and flexible querying.
- **Queue + worker model** built on nothing more than a status column and PostgreSQL row locking — no external message broker.
- **Job lifecycle management** — cancel a single model or a whole folder mid-run, crashed-worker recovery, orphan reaping, and folder merging.
- **Score-then-classify** — under-delivered runs are still scored for what they delivered and marked partial rather than thrown away.
- **"Comparable mode"** — client-side re-ranking over the intersection of entries all selected models share, so comparisons are apples-to-apples; mean and ± std always derived from the same shared-entry set.
- **CSV export** — raw and cleaned wide-format exports, per-folder and global.

---

## Technical Details

### Architecture (three connected sub-projects in one repo)

| Layer       | Stack                  | Role                                                             |
|-------------|------------------------|-----------------------------------------------------------------|
| Scorer      | Python                 | Computes the metric panel from prediction files vs. ground truth |
| Store + API | Python + PostgreSQL 16 | Relational metric store and FastAPI read/write layer            |
| UI          | React 19 + Vite        | Upload wizard + leaderboard SPA                                 |

### The scoring engine

- **Manifest-driven, model-agnostic design.** The scorer's single input is a "manifest" — a problem-agnostic schema (Entry → Group → Chain → Subregion + explicit interface list) stored in SQLite. It records, per entry, the native↔model chain correspondence, each chain's molecule type, and sub-regions to score. This replaced a rigid hardcoded chain convention, so the scorer makes no assumptions about which chain is what.
- **Residue pairing by global sequence alignment** (Biopython `PairwiseAligner`), so differences in residue numbering between predicted and native structures are irrelevant.
- **Never crashes a batch** — each entry is scored in a safe wrapper; a single bad entry becomes an error row rather than aborting a run over thousands of combinations.
- **Parallel via `ProcessPoolExecutor`** (processes, not threads — the parser and aligner are GIL-bound and not thread-safe).

### Metric panel computed

- **Global:** Cα RMSD (Kabsch), GDT-TS / GDT-HA, lDDT-Cα
- **Per-region:** antibody/antigen/heavy/light Cα RMSD, CDR-H3 RMSD (located via ANARCI/IMGT numbering), interface lDDT
- **TM-score** (antibody & antigen) via tmtools
- **Interface quality:** DockQ and its components (iRMSD, LRMSD, fnat, contact counts, clashes)
- **Model confidence:** parsed from each model's confidence JSON via a declarative confidence-map system (a `{column: "dotted.path"}` mapping per model family) that replaced hardcoded per-model parsers — normalized across models where meaningful (e.g. pLDDT to 0–1), with cross-model-comparability explicitly flagged per metric.

### The data store

- PostgreSQL 16, UUID primary keys, metrics stored relationally (`report → report_row → metric_results`, cascade deletes).
- Reports deduplicated by a SHA-256 hash of (model, dataset).
- Per-metric metadata (label, group, higher-is-better, comparable) lives in the DB, authored by the scorer itself and delivered via a JSON sidecar — so the leaderboard, sort order, and UI are fully data-driven. Adding a new problem type needs zero read-side or frontend edits.
- Schema evolution via ordered, idempotent SQL migrations.

### The pipeline / worker

- Cloud object storage (S3) for prediction and ground-truth files; each scoring run gets an isolated temp directory so concurrent runs don't collide.
- Cross-virtualenv subprocess invocation of the scorer (the store and scorer have independent dependency trees).
- Systemd-managed worker units; queue = `pending` status ordered by creation time; atomic claim via `FOR UPDATE SKIP LOCKED`.
- All DB access routed through a single resolver (env-var connection string in production, embedded Postgres in local dev).

### The API + UI

- **FastAPI** read/write layer: leaderboard, metric-values, per-sample/seed feeds, entry-values (for intersection mode), CSV export, upload (presign/copy/preview/submit), and job status/cancel/merge endpoints.
- **React 19 + react-router-dom SPA** with Plotly box plots and a sortable summary table; all intersection and mean/std math computed client-side so numbers update instantly on toggle.

---

## Tech & Skills Demonstrated

- **Languages:** Python, JavaScript (React 19)
- **Backend:** FastAPI, PostgreSQL 16, SQLite (embedded schema/manifest store), psycopg2, systemd services
- **Frontend:** React 19, Vite, react-router-dom, Plotly
- **Cloud/infra:** AWS S3 (object storage), EC2, presigned URLs, boto3, IAM-role-based credentials
- **Scientific/ML:** protein structure evaluation (RMSD, GDT, lDDT, TM-score, DockQ), Biopython, sequence alignment, ANARCI/IMGT antibody numbering, benchmarking multiple SOTA structure-prediction models
- **Engineering patterns:** manifest/schema-driven design, worker-queue on a DB status column with row-level locking, idempotent migrations, content-hash deduplication, relational (vs. blob) metric storage, cross-venv subprocess orchestration, embarrassingly-parallel process pools, graceful degradation (score-then-classify), job lifecycle management (cancel/reap/merge), data-driven UIs
- **Practices:** end-to-end pipeline design, pytest test suites with fixtures, float-parity regression gates, reproducibility (archived run manifests), documentation-as-contract

---

## Project Significance

The core engineering achievement is **generality without code churn**: the platform
started as an antibody/antigen-specific tool with hardcoded assumptions, and was
refactored into a problem-type-agnostic system driven by a unified schema and
declarative metadata. A new prediction model — or even a new scientific problem type —
flows through the store, API, and UI with zero edits to read-side or frontend code.
The scorer is the single source of truth, and everything downstream is data-driven.

It also demonstrates **pragmatic infrastructure choices**: a production-grade job
queue built on nothing more than a PostgreSQL status column and `SKIP LOCKED` (no
Redis, no Celery, no message broker), and correctness safeguards (cross-model
invariant checks, safe per-entry error isolation, score-then-classify) that keep a
fully automated, unattended pipeline trustworthy on messy real-world data.
