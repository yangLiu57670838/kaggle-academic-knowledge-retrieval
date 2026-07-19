# PRD: Academic AI Assistant — Knowledge Retrieval

## Business goal

Build a retrieval system that maps each student or staff question to the single most relevant knowledge document (`document_id`) so an academic AI assistant can answer from the right source—not from model memory alone.

This competition evaluates **retrieval accuracy only** (exact `document_id` match), not answer generation.

## Roles (who we serve)

| Role | Need |
|------|------|
| Students | Fast answers on courses, exams, attendance, hostel, placements, campus services, FAQs |
| Faculty / advisors | Correct pointers to policies, schedules, and course ownership |
| Academic ops / admin | Consistent routing of queries to the official knowledge base |
| Competition team (us) | Ship a ranked retrieval pipeline that predicts `document_id` for every test query |

We implement as **academic employees**: prioritize correctness, auditability, and use of only the provided institutional knowledge base.

## Scope

### In scope

- Load and merge all JSON files under `knowledge_base/` into a searchable corpus
- Convert each record into searchable text keyed by `document_id`
- Train / tune / validate retrieval using `train_queries.csv`
- Predict one `document_id` per row in `test_queries.csv`
- Produce a valid `submission.csv` (`query_id,document_id`)
- Optional local eval (e.g. train holdout accuracy) to guide model choice

### Out of scope

- External datasets or web scraping
- Manual labeling of hidden test queries
- Chat / generation UI (optional bonus only; not scored)
- Changing ground-truth labels or inventing document IDs

## Business requirements

1. Every test query must receive exactly one prediction.
2. Predicted `document_id` must exist in the provided knowledge base.
3. Submission must be CSV with header exactly: `query_id,document_id`.
4. Use only competition data (`knowledge_base/`, train/test CSVs).
5. Prefer methods that improve exact-match accuracy (TF-IDF, BM25, embeddings, hybrid, etc.).

## Dataset (system of record)

| Asset | Purpose |
|-------|---------|
| `knowledge_base/*.json` | Documents (prefixes: F, C, A, E, AC, P, S, H, HS, Q) |
| `train_queries.csv` | Labeled queries for development |
| `test_queries.csv` | Unlabeled queries for submission |
| `sample_submission.csv` | Required output format |

## Success criteria

| Criterion | Measure |
|-----------|---------|
| Format valid | Submission loads; columns and row count match test set |
| IDs valid | All predicted IDs present in knowledge base |
| Primary metric | **Accuracy** = correct predictions / total test queries |
| Dev quality | Holdout / CV accuracy on train used to choose the final approach |
| Leaderboard | Competitive public score; private score is the final ranking |

## Non-goals for v1

- Full RAG answer generation in the scored pipeline
- Multi-document or ranked-list submissions (only top-1 `document_id`)
- Production deployment beyond a reproducible local/Kaggle pipeline

## Step-by-step task plan

Work one task at a time per `AGENTS.md`: implement → verify → review diff → next. Visual overview: `diagram.md`.

| Step | Task | Primary files | Done when |
|------|------|---------------|-----------|
| 0 | Repo ready (docs + empty scaffold) | `PRD.md`, `AGENTS.md`, `src/`, `scripts/`, `tests/` | Folders/files exist; competition data untouched |
| 1 | Load + merge knowledge base | `src/data/knowledge_base.py`, `tests/test_knowledge_base.py` | All JSON docs → list of `{document_id, text}`; IDs unique and valid |
| 2 | Load train/test queries | `src/data/queries.py`, `tests/test_queries.py` | CSVs load with expected columns; train has labels, test does not |
| 3 | Accuracy helper | `src/evaluate.py`, `tests/test_evaluate.py` | Exact-match accuracy computed on labeled predictions |
| 4 | Baseline retriever + holdout | `src/retrieval/baseline.py`, `scripts/train_eval.py` | TF-IDF (+ cosine) predicts top-1 `document_id`; holdout accuracy reported |
| 5 | Improve only if better | `src/retrieval/advanced.py`, `scripts/train_eval.py` | BM25 / embeddings / hybrid kept only when holdout beats baseline |
| 6 | Submission builder | `src/submit.py`, `tests/test_submit.py` | Output has header `query_id,document_id`; one row per test query; IDs in KB |
| 7 | Predict test set | `scripts/predict.py`, `outputs/submission.csv` | Valid `submission.csv` ready to upload |
| 8 | (Optional) Academic assistant demo | out of scored path | Chat uses retrieval; not required for leaderboard |

### How to use this plan

1. Start at the first incomplete step.
2. Do not start the next step until verification for the current step passes.
3. Prefer the smallest change that completes the “Done when” column.
4. After step 7, stop for competition scoring; step 8 is bonus only.
