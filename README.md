# Clarity | Explainable AI Healthcare System

Clarity is a full-stack machine learning workbench that estimates the heart-disease presence label in the UCI Cleveland dataset and explains how 13 recorded measurements influenced the estimate. It pairs a patient-facing assessment and private history with an administrator workspace for inspecting model behavior.

[Open the live demo](https://brisk-harp-srd48rm.tmp.now/) · [Read the validation report](VALIDATION.md) · [View the active model report](models/versions/20260908T165602Z-02d58a0b/evaluation.json)

**Use synthetic inputs in the public demo.** Clarity is an educational research prototype. Its results have no established clinical validity.

## Engineering Highlights

- **Machine learning:** Logistic regression selected through five-fold cross-validation, achieving an internal ROC-AUC of 0.941.
- **Explainable AI:** SHAP-based feature attribution with prediction reconstruction validation.
- **Model lifecycle management:** Versioned model artifacts, reproducible training, and active model selection.
- **Model evaluation:** ROC curves, precision–recall analysis, threshold exploration, and batch validation.
- **Backend security:** Argon2 password hashing, session-based authentication, CSRF protection, and role-based access control.
- **Data persistence:** Saved assessments retain their original model version, predictions, and explanations.
- **Automated testing:** Coverage of access control, prediction consistency, SHAP reconstruction, and assessment persistence.

## Video demo

**[Watch the Clarity walkthrough (0:55)](https://cdn.jsdelivr.net/gh/blanushka004/Explainable-AI-Healthcare-System@ce9e4dd652efa94223f9e5c4ef94e7f31f859111/docs/demo/walkthrough.mp4)** · [Download MP4](https://github.com/blanushka004/Explainable-AI-Healthcare-System/raw/refs/heads/master/docs/demo/walkthrough.mp4)

Run a sample assessment, explore the SHAP contributions and reopen the saved result.

<a href="https://cdn.jsdelivr.net/gh/blanushka004/Explainable-AI-Healthcare-System@ce9e4dd652efa94223f9e5c4ef94e7f31f859111/docs/demo/walkthrough.mp4"><img src="docs/demo/preview.jpg" alt="Play the Clarity demo (0:55)" width="540"></a>

## Project metrics

| Internal evaluation | Result |
| --- | ---: |
| Training / test records | 237 / 60 |
| ROC-AUC | 0.941 |
| Correct predictions at threshold 0.50 | 49 of 60 (81.7%) |
| False positives / false negatives | 3 / 8 |

See [model evidence](#model-evidence) for the recall interval, model selection history and limits of this single-cohort evaluation.

## What you can do

| Workspace | Capabilities |
| --- | --- |
| User | Run a 13-measurement assessment, explore a SHAP waterfall, review input-support flags and educational guidance, and reopen or export saved assessments. |
| Administrator | Inspect ROC and precision–recall curves, explore thresholds and hypothetical inputs, compare model versions, view global SHAP summaries, and validate CSV batches. |

Public registration creates a user account. Create administrator accounts through the local CLI.

## Architecture

```mermaid
flowchart TD
    UI["Browser workspace"] -->|13 measurements| API["FastAPI validation and access checks"]
    API --> Engine["Prediction engine"]
    Train["Offline training and evaluation"] --> Bundle["Versioned model bundle"]
    Bundle -->|Load active version| Engine
    Engine --> Score["Logistic regression score"]
    Engine --> Explain["Permutation SHAP contributions"]
    Score --> Check["Check that contributions reconstruct the score"]
    Explain --> Check
    Check --> Save[("PostgreSQL or SQLite")]
    API <-->|Sessions and saved assessments| Save
```

[Training](src/train_model.py) produces a versioned model bundle offline. At startup, the [prediction engine](backend/engine.py) loads the version selected in [active.json](models/active.json). The [API](backend/main.py) accepts measurements and returns the score and explanation together.

The explanation starts with a reference score computed from 32 training examples. Signed SHAP contributions show which measurements raised or lowered the estimate and by how many probability points. The backend checks that the contributions reconstruct the model output. Attributions describe model behavior relative to the reference data.

Assessments store their model version, inputs, result, and explanation together, so reopening a saved result shows the original attribution. The same-origin frontend uses database-backed sessions, Argon2 password hashing, HTTP-only session cookies, CSRF checks on authenticated writes, and ownership checks on history.

## Model evidence

The packaged artifact uses logistic regression selected by five-fold training cross-validation. The Cleveland cohort contains 297 complete cases, split into 237 training records and 60 internal test records.

| Internal test metric | Value |
| --- | ---: |
| ROC-AUC | 0.941 |
| Accuracy | 81.7% |
| Precision at threshold 0.50 | 87.0% |
| Recall at threshold 0.50 | 71.4% |
| Specificity at threshold 0.50 | 90.6% |
| Brier score | 0.105 |

At threshold 0.50, the model identified 20 of 28 positive cases and missed 8. The 95% bootstrap interval for recall is 55.0%–87.5%. The historical baseline used this test split during model selection, and the sample comes from a single historical cohort. Treat these results as internal evidence. [Active evaluation artifact](models/versions/20260908T165602Z-02d58a0b/evaluation.json) · [Dataset source](https://archive.ics.uci.edu/dataset/45/heart+disease)

## Run locally

Use Python 3.12. The default setup creates a local SQLite database.

```bash
git clone https://github.com/blanushka004/Explainable-AI-Healthcare-System.git
cd Explainable-AI-Healthcare-System
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

On Windows PowerShell, create the environment with `py -3.12 -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`. The remaining commands are the same.

Open [localhost:8000](http://127.0.0.1:8000). Register from the UI, then use its prefilled synthetic example. To enable the administrator workspace, run `python -m backend.auth_cli` from the project root. Administrators can try the CSV upload with [the example batch](examples/valid-batch.csv).

### Test and retrain

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q

python -m src.train_model --seed 42
```

The tests cover access control, assessment persistence, model predictions, SHAP reconstruction, and analyst workflows. Retraining writes a versioned artifact under `models/versions/` and updates `models/active.json`. Restart the server to load the new model. [Test suite](tests/) · [Training pipeline](src/train_model.py)

## Render deployment

| Setting | Value |
| --- | --- |
| Runtime | Python 3.12 |
| Build command | `python -m pip install -r requirements-postgres.txt` |
| Start command | `python -m uvicorn backend.main:app --host 0.0.0.0 --port "$PORT"` |
| Readiness check | `/health`, which checks database connectivity and the model |
| Environment | Set `DATABASE_URL` to the PostgreSQL connection URL, `COOKIE_SECURE=true` for HTTPS, and optionally `WARM_SHAP=1` to initialize SHAP in the background |

The public demo runs on Render Free. The first visit after inactivity can take 50 seconds or more while Render starts the instance. [Render Free compute limits](https://render.com/docs/free#spinning-down-on-idle)

## Repository map

| Path | Purpose |
| --- | --- |
| [backend/](backend/) | API, inference, session authentication, and persistence |
| [frontend/](frontend/) | Same-origin browser workspace |
| [src/](src/) | Preprocessing, training, evaluation, and feature definitions |
| [models/active.json](models/active.json) | Active model version pointer |
| [tests/](tests/) | API, access-control, and ML regression tests |

## Author

**Bokka Lakshmi Anushka**  
B.Tech in Computer Science and Business Systems, SRKR Engineering College · Class of 2028  
[@blanushka004](https://github.com/blanushka004)
