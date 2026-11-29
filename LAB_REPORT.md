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

- Local branch:
- Local commit SHA:
- Local API test count:
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`):
- Actions run URL:
- `tests` job status:
- `docker-build` job status:
- Container smoke result or first failed CI step:

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer:

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`):
- Target URL:
- Tested commit SHA:
- Expected model version from Checkpoint 1:
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none):
- Smoke check result (`PASS` or `FAIL`):
- First error, if any:
- Earlier Render attempt, if switching to local (URL if available and reason for switching):

### Question 4 · Explanation

Answer:

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | | | | | | |
| `SHIFTED` | | | | | | |

- Final full test count:

### Question 5 · Explanation

Answer:
