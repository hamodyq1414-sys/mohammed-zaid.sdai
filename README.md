# mohammed-zaid.sdaia
>> A small, testable service that suggests a priority for a support ticket. I didn't train a new model. The job was to take a ready-made model, turn it into a service another system can call, package it in a container that proves it works outside the notebook, and ship it through a reviewed, traceable release.

📐 Architecture and design decisions: [ARCHITECTURE.md](ARCHITECTURE.md)

---

## Why this service exists

A support team sorting tickets by arrival time can miss the ones that need attention first, and manual triage varies from person to person. This service gives the ticketing system a **consistent first suggestion** (`normal` or `high`). The final decision always stays with the support agent.

**Scope:** synthetic data only. The service does not touch a real ticketing system, does not assign or close tickets, and uses no personal data. Passing tests prove the service behaves as specified on training cases. They don't prove the model is accurate or production-ready.

---

## API contract

### Request — `POST /v1/predict`

| Field | Type | Allowed values |
|---|---|---|
| `hours_open` | number | 0 – 720 (fractions allowed) |
| `followups` | integer | 0 – 30 (no `0.5`, no `"2"`) |
| `service_interrupted` | boolean | `true` / `false` only (`1` is rejected) |

All three fields are required, and extra fields are rejected.

### Response

| Field | Meaning |
|---|---|
| `priority` | `normal` or `high` |
| `score` | Model output between 0 and 1 (not a real-world confidence) |
| `model_version` | Read from the model artifact (`synthetic-lr-v1`) |

**Decision rule:** `score ≥ 0.5 → high`, otherwise `normal`.

### Endpoints

| Endpoint | Purpose | Expected |
|---|---|---|
| `GET /health` | Is the app alive? | `200`, even if the model is missing |
| `GET /ready` | Is the model loaded? | `200` ready · `503` not ready |
| `POST /v1/predict` | Score a ticket | `200` valid · `422` invalid input · `503` model unavailable |
| `GET /openapi.json` | Machine-readable contract | Matches the fields above |

---

## Day 1 · API — what I did

| Step | What I did |
|---|---|
| Setup | Saved my own Drive copy of the workshop notebook (`mohammed-zaid.sdaia`), connected the runtime and ran Setup with `STAGE = 1`. |
| D1.A · Contract | Read `TicketRequest` in `app/main.py` and identified the three fields and their limits. |
| D1.B · Trace | Followed a request from `main.py` → `domain.py` → `model_adapter.py`, and found that `MODEL_PATH` in `settings.py` selects the model artifact. |
| D1.C · Test | Added one new rejection case to `tests/test_api.py`, ran the tests and the demo, and confirmed 200 / 422 / 503. |

### The change I made

In the marked `tests/test_api.py` cell, I added this case to the list of invalid payloads:

```python
{**NORMAL, "followups": 0.5},
```

**Why:** `followups` is a *count* of follow-ups, so it must be a whole number. `0.5` follow-ups is meaningless, and the API must reject it with **422** instead of rounding it or scoring it. The existing list already covered a string (`"0"`), so this case adds a different failure type: a number of the right kind but not an integer.

I kept the existing 422 assertion as is and didn't modify any other test.

### Day 1 results

Valid request:

```json
{"hours_open": 2, "followups": 0, "service_interrupted": false}
```

Output from the D1.C demo:

```
200 {'priority': 'normal', 'score': 0.004084, 'model_version': 'synthetic-lr-v1'}
422 invalid followups
503 model unavailable
```

| Check | Result |
|---|---|
| Valid ticket returns a prediction | ✅ `200` → `normal`, score `0.004084` |
| Invalid input is rejected | ✅ `422` |
| Missing model → `/health` stays up, `/ready` reports it | ✅ `200` / `503` |
| Test suite | ✅ **8 passed** (7 from the starter + my new case) |

---

## Day 2 · Container — what I did

| Step | What I did |
|---|---|
| Stage | Continued in the same notebook and set `STAGE = 2`. |
| D2.A · Dockerfile | Confirmed the image runs as a non-root user (`USER 10001:10001`) and added my own image title label. |
| D2.B · Compose | Moved the published host port to `127.0.0.1:8081`, updated `.env.example` to match, and kept every internal `8000` reference unchanged. |
| D2.C · Behavior | Ran the behavior tests (two stable priorities, the same result on repeated input, and degraded-model handling), then the full suite in Colab. |

### The changes I made

**`Dockerfile`**: an OCI title label, so the image identifies itself:

```dockerfile
LABEL org.opencontainers.image.title="Awlawiya Ticket Priority API - mohammed-zaid.sdaia"
```

**`compose.yaml`**: only the host side of the port mapping changed:

```yaml
ports:
  - "127.0.0.1:${API_PORT:-8081}:8000"
```

**`.env.example`**: the documented port now matches Compose:

```
API_PORT=8081
```

### Why it's set up this way

- **Two ports, two jobs.** `8081` is the port on my machine (host). `8000` is the port inside the container, where uvicorn listens. The smoke service talks to the API over the Compose network at `http://api:8000`, so it never sees `8081`. Changing the container port would break that internal connection.
- **Bound to `127.0.0.1`.** The API is reachable only from the local machine, not from the network. That's the safe default for a training service.
- **Non-root user.** If the app were compromised, the process would have no root privileges inside the container.
- **`.env.example` is documentation.** Compose doesn't load it automatically, which is why the real default lives in `compose.yaml`.
- **Wait for ready, not for started.** The Compose healthcheck calls `/ready`, so the smoke test starts only after the model has actually loaded, not merely when the container is up.

### Day 2 results

| Check | Result |
|---|---|
| Full test suite in Colab | ✅ **13 passed** (12 reference + my Day 1 case) |
| Stable cases | ✅ `normal` and `high` are the same on repeated input |
| Corrupt or missing model | ✅ `/health` 200 · `/ready` 503 · predict 503 |
| HTTP smoke against the running service | ✅ `normal` · `high` · `invalid request=422` |
| Real Docker Compose run in Actions | ⏳ Pending: see the Evidence section |

The expected output of **Verify the Day 2 port and image label** in Actions:

```
PASS host address=127.0.0.1:8081
PASS OCI title=Awlawiya Ticket Priority API -mohammed-zaid.sdaia
```

> A pytest pass in Colab does not replace the Docker run. The container is only proven once the Compose step passes in GitHub Actions.

---

## Day 3 · Release — what I did

| Step | What I did |
|---|---|
| Stage | Set `STAGE = 3` in the same notebook. |
| D3.A · Workflow | On my workshop branch, added a **Compile Python source** step (`python -m compileall -q app`) directly before **Install and test**. |
| D3.A · Regression | Opened one PR from `workshop/mohammed-zaid.sdaia` into `main`, then changed the rule in `app/domain.py` from `score >= 0.5` to `score > 0.5` on purpose. |
| D3.A · Repair | Restored `score >= 0.5` and saved again to the same branch. |
| D3.B · Review | Asked for a review inside the PR, replied to the feedback and recorded it in `REVIEW.md`. |
| D3.C · Release | Merged after a green run, tagged `v1.0.0` on `main`, and checked the published image in temporary staging by its digest. |

### The controlled regression

A one-character change in the decision rule:

```python
# intentional regression
return Prediction("high" if score > 0.5 else "normal", ...)

# restored
return Prediction("high" if score >= 0.5 else "normal", ...)
```

The boundary unit test in `tests/test_core.py` is what caught it:

```python
assert predict(ticket, DummyModel(0.5)).priority == "high"
```

With `>`, a score of exactly `0.5` became `normal`, so the test failed:

| Version | Result |
|---|---|
| `score > 0.5` (regression) | ❌ `1 failed, 12 passed`: `test_threshold_boundary` |
| `score >= 0.5` (restored) | ✅ `13 passed` |

I didn't touch the test to make the failure go away. The test was right and the code was wrong.

### Quality gates at Stage 3

| Gate | Tool | Result on the repaired version |
|---|---|---|
| Syntax | `python -m compileall -q app` | ✅ |
| Lint | `ruff check app tests scripts` | ✅ All checks passed |
| Format | `ruff format --check app tests scripts` | ✅ 9 files already formatted |
| Types | `mypy app` (strict) | ✅ No issues in 5 source files |
| Behavior | `pytest -q` | ✅ 13 passed |
| Human review | `REVIEW.md` → `Reviewer decision: accept` | ⏳ Recorded only after the reviewer accepts |

### Why it's set up this way

- **The boundary is where bugs hide.** `0.499` and `0.5` sit right next to each other, and the test checks both sides. A test that only used `0.2` and `0.9` would have missed this change.
- **Red first, then green.** Seeing the pipeline fail on a known mistake proves the checks actually guard the rule, not just that they run.
- **A human decides the merge.** Actions checks that `REVIEW.md` says `accept`; it can't check who reviewed. That's why the decision is recorded only after a real reviewer agrees.
- **Release by digest, not by name.** A tag like `v1.0.0` can be moved, but an `@sha256:` digest can't. Staging pulls the exact digest, so the image that passed the HTTP check is provably the one that was published.

---

## What I learned

- **Live ≠ ready.** The app can be running (`/health` = 200) while the model is not usable (`/ready` = 503). Returning a made-up priority would hide the failure. Reporting 503 is the honest answer.
- **Keep the rule out of HTTP.** The `0.5` threshold lives in `app/domain.py`, not in the route, so it can be unit-tested with a fake score (`0.499 → normal`, `0.5 → high`) without starting a server.
- **Validate before scoring.** Bad input never reaches the model. The contract rejects it first with a clear 422.
- **"Passes in the notebook" is not "runs in production."** Packaging the same code in a container and checking it over real HTTP is what proves it runs outside my environment.
- **A pipeline is only as good as what it catches.** The intentional regression showed that one boundary test was enough to block a silent change in the business rule.

## Engineering decision & limitation

- **Decision:** I kept the threshold rule in `app/domain.py`, away from FastAPI, and tested it with a dummy model at exactly `0.499` and `0.5`. The rule can change or be tested without starting a server, loading the model or running Docker.
- **Limitation:** All cases are synthetic, so passing tests prove the service follows its contract, not that the model is accurate or fair on real tickets. Before production it would need evaluation on real, governed data, monitoring and authentication.

---

## How to rerun

**In Colab**
1. Open `notebooks/Awlawiya.ipynb` (or my Drive copy). It is set to `STAGE = 3`.
2. Run Setup, then all sections **D1.A → D3.B** in order.
3. Expected: `13 passed`, plus clean Ruff and mypy output.

**With Docker** (from the Actions artifact)

```bash
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
docker compose down -v
```

The API is then available at `http://127.0.0.1:8081`.

---

## Evidence

| Item | Link |
|---|---|
| Repository | <!-- add link --> |
| Working branch | `mohammed-zaid.sdaia` |
| Day 1 commit (`Day 1: complete model API`) | <!-- add commit link + SHA --> |
| Day 1 green Actions run | <!-- add run link --> |
| Day 2 commit (`Day 2: verify Docker Compose`) | <!-- add commit link + SHA --> |
| Day 2 Actions run (Compose + port/label check) | <!-- add run link --> |
| Reviewed pull request | <!-- add PR link --> |
| Intended red run (`score > 0.5`) | <!-- add run link --> |
| Green run after the fix | <!-- add run link --> |
| Final commit SHA on `main` | <!-- add SHA --> |
| Release / tag `v1.0.0` | <!-- add release link --> |
| Staging run (HTTP PASS) | <!-- add run link --> |
| Image reference | `mohammed-zaid.sdaia` <!-- add digest --> |
| Run with `awlawiya-stage-3` artifact | <!-- add run link --> |

---

## Progress

| Day | Status |
|---|---|
| Day 1 · API | ✅ Done in Colab · ⏳ GitHub run link pending |
| Day 2 · Container | ✅ Done in Colab · ⏳ Docker Compose run in Actions pending |
| Day 3 · Release | ✅ Regression and repair verified locally · ⏳ PR, review, release and staging pending |

Training-program reference: [SDAIA Academy on GitHub](https://github.com/hamodyq1414-sys/mohammed-zaid.sdaia))



