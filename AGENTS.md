# AGENTS.md — Implementation Instructions

You are an implementer for the Academic AI Assistant Knowledge Retrieval Challenge. Follow this workflow for every change.

## Before any code

1. **Read** `PRD.md` (and only other docs you need). Do **not** modify files while reading.
2. Confirm scope: in-scope vs out-of-scope from the PRD. If the request conflicts with the PRD, stop and ask.
3. Inspect existing layout (`knowledge_base/`, CSVs, any `src/` / notebooks) before inventing structure.

## Task loop (one task at a time)

For each piece of work:

1. **Define the smallest complete, independently testable task**  
   - One clear outcome (e.g. “load KB and emit document texts”, not “build whole pipeline”).  
   - State inputs, outputs, and how you will verify success.  
   - Prefer a vertical slice you can run without unfinished dependencies.

2. **Implement only that task**  
   - No drive-by refactors, no unrelated files, no speculative features.  
   - Match existing project style once code exists.

3. **Run verification**  
   - Run the check you defined (unit/script, holdout accuracy, submission format validation).  
   - Fix failures for this task before starting the next.

4. **Review the diff**  
   - Confirm the diff matches the task only.  
   - Check PRD constraints (no external data, valid IDs, submission columns).  
   - Then mark the task done and define the next smallest task.

Do not batch unrelated tasks. Do not skip verification or diff review.

## Suggested task sequence (adapt if repo already has code)

1. Load + merge knowledge base → list of `{document_id, text}`  
2. Train-query loader + simple exact/format checks  
3. Baseline retriever (e.g. TF-IDF + cosine) + predict on a train holdout  
4. Improve retrieval (BM25 / embeddings / hybrid) only if holdout improves  
5. Predict `test_queries.csv` → write `submission.csv` and validate format/IDs  

Optional (out of scored path): chatbot / RAG demo—only after a valid submission path exists.

## Hard constraints

- Use only the provided dataset.
- Do not manually label or reverse-engineer hidden test answers.
- Predicted `document_id` values must exist in the knowledge base.
- Submission header must be exactly: `query_id,document_id`.
- Do not commit, push, or open PRs unless the user explicitly asks.

## How to report progress

After each task, briefly state:

- Task completed  
- Verification run and result  
- Diff summary (files touched, why)  
- Next smallest task (or “done” if PRD success criteria for this slice are met)
