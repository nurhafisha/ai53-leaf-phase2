# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/nurhafisha/ai53-leaf-phase2.git
- Expected model version: phase1-reference-v1
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: 9fb18d8222c9a19f7c2663781802d2131d855dc3

### Question 1 · Explanation

Answer: The model version (phase1-reference-v1) identifies the specific trained model artifact (weights, architecture, and inference behavior) being deployed, while the Git SHA (9fb18d8222c9a19f7c2663781802d2131d855dc3) identifies the exact snapshot of the source code repository at that point in time.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

{
  "label": "angular_leaf_spot",
  "confidence": 0.5016347169876099,
  "model_version": "phase1-reference-v1"
}

Confidence is 0.50, so the model is only about 50% sure.

### Question 2 · Explanation

Answer: 
- /health = "the server is up", /ready = "the server is up and the model is loaded, so it can really make predictions."
- The model version is included in each prediction so we can trace which model produced it. This helps when debugging wrong predictions, comparing versions, and making sure the deployed model is the one we expect.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: main
- Local commit SHA: bfc09b211374305086c538faabdecd7d51bd4228
- Local API test count: 7 passed
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`):
- Actions run URL: https://github.com/nurhafisha/ai53-leaf-phase2/actions/runs/46259962304
- `tests` job status: succeeded
- `docker-build` job status: succeeded
- Container smoke result or first failed CI step:

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer: needs: tests is to enforces job ordering and acts as a safety gate so downstream jobs (like building or deploying) only start after the tests job succeeds, while re-running checks on main verifies the new combined state created after merging.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode: LOCAL
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: your git rev-parse HEAD (same as Checkpoint 3)
- Expected model version: phase1-reference-v1
- Observed model version from /ready: phase1-reference-v1
- Smoke check result: PASS
- First error: none
- Earlier Render attempt: none (went straight to local)

### Question 4 · Explanation

Answer: No. /health only shows the server is running. An unexpected model version means the service is predicting with a different model than the one we tested, so its results can't be trusted. First I would compare the deployed commit SHA with the one from Checkpoint 3, then check /ready and the model file in that commit to find where the wrong version came from.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574| 0.47574189751633994| K-S p_value | 0.8079631540901643 | 0.05 |NO DRIFT |
| `SHIFTED` |0.4724440528104574 | 0.16466240836601304| K-S p_value | 1.6911233892144742e-17| 0.05| DROFT |

- Final full test count: 9 passed

### Question 5 · Explanation

Answer: 
- The mean on the current batch is almost the same so nothing is suspicious so is a no drift while the shifted batch the mean is 0.165 vs 0.473 so the photos are about 3x darker.p = 1.7e-17 and that's far below 0.05 so it drift.
- When taking picture during night, cloudy weather, model of phone or camera
- Because a label is a true answer and accuracy = how often the model's prediction matches the true answer. So without that accuracy might have dropped.
