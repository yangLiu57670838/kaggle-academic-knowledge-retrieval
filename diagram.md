# Pipeline diagrams

Step-by-step plan lives in `PRD.md`. This file draws the same plan.

## Task sequence

```mermaid
flowchart TD
  S0[Step 0: Repo scaffold] --> S1[Step 1: Load + merge KB]
  S1 --> S2[Step 2: Load train/test queries]
  S2 --> S3[Step 3: Accuracy helper]
  S3 --> S4[Step 4: Baseline TF-IDF + holdout]
  S4 --> S5{Step 5: Advanced better?}
  S5 -->|yes| KeepAdv[Keep advanced retriever]
  S5 -->|no| KeepBase[Keep baseline]
  KeepAdv --> S6[Step 6: Submission builder]
  KeepBase --> S6
  S6 --> S7[Step 7: Predict test → submission.csv]
  S7 --> S8[Step 8 optional: Academic AI demo]
```

## End-to-end data flow

```mermaid
flowchart LR
  subgraph inputs [Inputs]
    KB[knowledge_base/*.json]
    Train[train_queries.csv]
    Test[test_queries.csv]
  end

  subgraph pipeline [Pipeline]
    Merge[Merge docs to document_id + text]
    Index[Build search index]
    Rank[Rank docs for query]
    Pick[Pick top-1 document_id]
    Score[Holdout accuracy]
    Write[Write submission.csv]
  end

  KB --> Merge --> Index
  Train --> Rank
  Index --> Rank --> Pick
  Pick --> Score
  Test --> Rank
  Pick --> Write
  Write --> Out[outputs/submission.csv]
```

## File map by step

```mermaid
flowchart TB
  subgraph step1 [Steps 1–2 Data]
    KB_py[src/data/knowledge_base.py]
    Q_py[src/data/queries.py]
    T1[tests/test_knowledge_base.py]
    T2[tests/test_queries.py]
  end

  subgraph step3 [Step 3 Evaluate]
    Ev[src/evaluate.py]
    T3[tests/test_evaluate.py]
  end

  subgraph step45 [Steps 4–5 Retrieve]
    Base[src/retrieval/baseline.py]
    Adv[src/retrieval/advanced.py]
    TE[scripts/train_eval.py]
  end

  subgraph step67 [Steps 6–7 Submit]
    Sub[src/submit.py]
    Pred[scripts/predict.py]
    T4[tests/test_submit.py]
    Out[outputs/submission.csv]
  end

  KB_py --> Base
  Q_py --> TE
  Ev --> TE
  Base --> Adv
  Base --> Pred
  Adv --> Pred
  Sub --> Pred
  Pred --> Out
```

## Agent loop per step

```mermaid
flowchart LR
  Read[Read PRD / diagram] --> Define[Define smallest testable task]
  Define --> Impl[Implement only that task]
  Impl --> Verify[Run verification]
  Verify --> Diff[Review diff]
  Diff --> Next{More steps?}
  Next -->|yes| Define
  Next -->|no| Done[Done for scored path]
```
