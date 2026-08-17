# Model Benchmarking Platform

*Built at Takeda as a Machine Learning Pipeline Development Intern (Summer 2026).*

A platform for benchmarking the ML models that predict 3D protein complex
structures, specifically antibody-antigen complexes. A researcher uploads a
folder of predictions from any model, and the platform scores each one against
experimental ground-truth structures across a wide panel of accuracy metrics,
saves the results in a database, and shows them on a live leaderboard you can
sort, filter, and compare.

What used to be a manual chore of scoring one model at a time on the command
line is now self-service: upload, walk away, and check the leaderboard. It runs
in production.

> **Public overview.** Built during my Machine Learning Pipeline Development
> internship at Takeda. Company names, internal hostnames, bucket names, git remotes, and
> SSO details have been removed. The scientific domain (antibody/antigen
> structure prediction) and the model and metric names below are all public
> research. No proprietary targets, sequences, or datasets are referenced.

![Model benchmarking box plots](Model%20Benchmarking%20Boxplots.png)

---

## The problem

There are many state-of-the-art structure-prediction models (Boltz-2, Chai-1,
Protenix, IntelliFold, RoseTTAFold3, OpenFold3), and new ones ship constantly.
To decide which model is best for a given task, you have to score each one's
predictions against known-correct structures using consistent, comparable
metrics.

Before this platform, that comparison was manual: someone ran a scoring script
by hand for each model, one at a time. It was inconsistent, because different
models write confidence scores in different JSON schemas, name their chains
differently, and lay out their files differently, so every comparison needed its
own glue code. Results lived in scattered CSV files with no central store, no
history, and no shared view. And it was easy to get wrong, because assumptions
like "chain A is always the antibody" broke silently on real data.

---

## How it works

The system has three layers, wired together end to end.

**Upload wizard.** A researcher points the platform at a folder of predictions,
either uploaded from their computer, copied from another cloud bucket, or
referenced from a folder already in storage. A 5-step wizard validates the
folder, previews what will be scored, and flags problems (like a ground-truth
entry that no prediction covers) before anything runs.

**Ingest and queue.** The upload creates one scoring job per model, grouped into
a folder batch, deduplicated by a content hash so the same model and dataset are
not scored twice. Each job is just a `pending` status on its row. There is no
separate queue infrastructure.

**Scoring workers.** Background workers claim pending jobs with
`SELECT ... FOR UPDATE SKIP LOCKED`, so two workers never pick up the same job.
Each worker stages the input files from cloud storage, runs the scientific
scorer as a subprocess, parses the output, and writes the metrics back to the
database. Workers also handle cancellation, re-queue jobs left behind by a
crashed worker, and clean up orphans.

**API and leaderboard.** A REST API serves the stored metrics, and a React app
renders a sortable leaderboard, per-metric box plots, per-model drill-ins with
mean and standard deviation computed over random seeds, and a "comparable mode"
that re-ranks models over only the entries they all share.

---

## What it does well

**A real job queue with no queue infrastructure.** No Redis, Celery, or message
broker. The queue is a `pending` status column, and the atomic claim comes from
`SELECT ... FOR UPDATE SKIP LOCKED`. From those Postgres primitives you get
multiple workers with no double-claiming, recovery from crashed workers, orphan
cleanup, and mid-run cancellation. A battle-tested database already gives you
the concurrency guarantee you need, so there is nothing extra to run.

**Add a model without touching code.** The platform started antibody-specific,
with hardcoded assumptions, and was reworked so the scorer is the single source
of truth. It emits its own metric metadata (labels, groupings, sort order,
comparability) as a sidecar, which flows into the database, the API, and the UI.
Adding a new prediction model, or an entirely new problem type, needs no edits to
storage, the API, or the frontend.

**Chain matching that survives real data.** The old pipeline assumed a fixed
chain layout and quietly produced garbage when reality did not match. The rewrite
introduces a manifest schema (Entry, Group, Chain, Subregion, plus an explicit
interface list) that works out which predicted chain maps to which real one by
sequence identity rather than position. It handles the ugly cases the old code
corrupted: homo-oligomers, missing chains, and mislabeled entries, and it never
invents a correspondence it cannot prove.

**A cross-model sanity check.** Some facts about a ground-truth structure do not
depend on the model, like how many residues sit at an interface. If most models
report one number and one reports something 40% different, that model mispaired
the structure and its metrics are wrong. The platform cross-checks these
invariants across models and fails the batch before bad numbers reach the
leaderboard. In one real case it caught a model reporting 504 paired residues
where the others agreed on 844.

**It fails softly.** A single bad entry becomes an error row instead of crashing
a run over thousands of combinations. A model that under-delivers still gets
scored for what it did deliver and is marked partial rather than discarded. Bad
random seeds are dropped from the value aggregates but kept in the diagnostic
counts. Unattended pipelines live or die on this.

---

## Features

- 5-step upload wizard with three source modes (local upload via presigned URLs, server-side copy from another bucket, or reference an existing folder), a dry-run preview, and append-to-folder support.
- A broad metric panel computed in full float64, with rounding handled only at read time.
- Metrics stored one row per metric per sample rather than as opaque JSON blobs, which makes SQL aggregation, summary views, and flexible querying possible.
- A queue and worker model built on a status column and Postgres row locking, with no external broker.
- Job lifecycle management: cancel a single model or a whole folder mid-run, recover from crashed workers, reap orphans, and merge folders.
- Score-then-classify: under-delivered runs are scored for what they delivered and marked partial instead of thrown away.
- A comparable mode that re-ranks over the intersection of entries the selected models share, so comparisons are apples to apples, with mean and standard deviation always taken from the same shared-entry set.
- CSV export, both raw and cleaned wide-format, per-folder and global.

---

## Technical details

### Architecture

Three connected sub-projects in one repo.

| Layer       | Stack                  | Role                                                            |
|-------------|------------------------|----------------------------------------------------------------|
| Scorer      | Python                 | Computes the metric panel from prediction files vs. ground truth |
| Store + API | Python + PostgreSQL 16 | Relational metric store and FastAPI read/write layer           |
| UI          | React 19 + Vite        | Upload wizard and leaderboard app                              |

### The scoring engine

The scorer's only input is a manifest, a problem-agnostic schema (Entry, Group,
Chain, Subregion, plus an explicit interface list) stored in SQLite. Per entry it
records the native-to-model chain correspondence, each chain's molecule type, and
the sub-regions to score. This replaced a rigid hardcoded chain convention, so
the scorer makes no assumption about which chain is what.

Residues are paired by global sequence alignment (Biopython `PairwiseAligner`),
so differences in residue numbering between predicted and native structures do
not matter. Each entry is scored inside a safe wrapper, so one bad entry becomes
an error row rather than aborting a run over thousands of combinations. Scoring
runs in parallel with `ProcessPoolExecutor`, using processes rather than threads
because the parser and aligner are GIL-bound and not thread-safe. The work is
embarrassingly parallel per (entry, model, seed), and measures about 3.7x on 8
cores. It is not 8x because each entry pays subprocess startup and file staging
before any parallel work begins, and the serial fraction is real.

Metrics computed:

- Global: Cα RMSD (Kabsch), GDT-TS and GDT-HA, lDDT-Cα
- Per-region: antibody, antigen, heavy, and light Cα RMSD, CDR-H3 RMSD (located via ANARCI/IMGT numbering), interface lDDT
- TM-score (antibody and antigen) via tmtools
- Interface quality: DockQ and its components (iRMSD, LRMSD, fnat, contact counts, clashes)
- Model confidence: parsed from each model's confidence JSON through a declarative confidence-map (a `{column: "dotted.path"}` mapping per model family) that replaced hand-written per-model parsers, normalized where meaningful (for example pLDDT to a 0 to 1 range), with cross-model comparability flagged per metric

### The data store

PostgreSQL 16 with UUID primary keys. Metrics are stored relationally (`report`,
`report_row`, `metric_results`, with cascade deletes). Reports are deduplicated
by a SHA-256 hash of (model, dataset). Per-metric metadata (label, group,
higher-is-better, comparable) lives in the database, is authored by the scorer
itself, and is delivered as a JSON sidecar, so the leaderboard, sort order, and
UI are all data-driven. Adding a new problem type needs no read-side or frontend
edits. Schema changes go through ordered, idempotent SQL migrations.

### The pipeline and workers

Cloud object storage (S3) holds the prediction and ground-truth files, and each
scoring run gets its own temp directory so concurrent runs do not collide. The
store invokes the scorer as a subprocess across virtualenvs, since the two have
independent dependency trees. Workers run as systemd units; the queue is the
`pending` status ordered by creation time, claimed atomically with
`FOR UPDATE SKIP LOCKED`. All database access goes through a single resolver: an
env-var connection string in production, embedded Postgres in local dev.

### The API and UI

A FastAPI read/write layer covers the leaderboard, metric values, per-sample and
per-seed feeds, entry values for intersection mode, CSV export, upload
(presign, copy, preview, submit), and job status, cancel, and merge endpoints.
The React 19 app uses react-router-dom, Plotly box plots, and a sortable summary
table, and it does the intersection and mean/std math client-side so the numbers
update instantly when you toggle.

---

## Tech and skills

- **Languages:** Python, JavaScript (React 19)
- **Backend:** FastAPI, PostgreSQL 16, SQLite (embedded schema and manifest store), psycopg2, systemd services
- **Frontend:** React 19, Vite, react-router-dom, Plotly
- **Cloud and infra:** AWS S3, EC2, presigned URLs, boto3, IAM-role credentials
- **Science and ML:** protein structure evaluation (RMSD, GDT, lDDT, TM-score, DockQ), Biopython, sequence alignment, ANARCI/IMGT antibody numbering, benchmarking multiple state-of-the-art models
- **Engineering:** manifest and schema-driven design, a worker queue on a database status column with row-level locking, idempotent migrations, content-hash deduplication, relational (not blob) metric storage, cross-venv subprocess orchestration, process pools, score-then-classify degradation, job lifecycle management, data-driven UIs
- **Practices:** end-to-end pipeline design, pytest with fixtures, float-parity regression gates, reproducibility through archived run manifests

---

## Tradeoffs

Every choice above cost something. The ones worth naming:

**Postgres as the queue costs throughput.** Workers poll rather than being
pushed to, and every claim is a write against the same table, so latency is
seconds rather than milliseconds and there is a ceiling on how many workers this
design supports. For a research tool where a single run takes minutes, that buys
the team one less service to operate, which is the right trade here. A real
broker is the upgrade path if the workload ever outgrows it.

**Metadata-driven generality costs traceability.** Onboarding a model or a
problem type needs no code, but the scorer's declared metadata is now a contract
the database, API, and UI all depend on. A mistake in that metadata surfaces as a
wrong column or a bad sort order on the leaderboard rather than a stack trace,
which is a harder class of bug to notice and a harder one to locate.

**Sequence-based chain matching costs CPU.** Aligning every predicted chain
against every native one is meaningfully slower than trusting a fixed chain
order, and it is part of why the parallel speedup lands at 3.7x rather than
higher. It was worth paying: the fixed-order assumption was the thing silently
producing wrong numbers in the first place.
