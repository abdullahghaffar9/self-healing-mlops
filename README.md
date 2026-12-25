# Self-healing MLOps

A sentiment-analysis model service that monitors its own prediction confidence and rolls itself back to a stable version when confidence drops. Built as a course project to practise the full loop of MLOps: containerise, test, deploy, monitor, alert and recover automatically.

![The model's confidence falls below 0.68, an alert is raised, and traffic moves to the stable version. An animation of the loop, faster than real life](docs/loop.webp)

## The self-healing loop

```mermaid
flowchart LR
    U[User / tests] --> A[Flask API<br/>DistilBERT SST-2]
    A -- logs confidence --> L[(predictions.log)]
    X[Exporter<br/>polls every 5 s] --> A
    X -- prediction_confidence_score --> P[Prometheus]
    P -- confidence below 0.68 for 1 min --> M[Alertmanager]
    M -- webhook --> J[Jenkins job<br/>rollback-to-stable]
    J -- switch Service selector --> G[Green deployment<br/>stable image]
    P --> D[Grafana dashboard]
```

1. **Model service.** `app.py` serves the Hugging Face model `distilbert-base-uncased-finetuned-sst-2-english` through Flask and records the confidence of every prediction.
2. **Simulated drift.** `POST /inject-drift` scales the reported confidence down to 30-60% of its real value, imitating a model that has started to fail. `POST /reset` restores normal behaviour.
3. **Metrics.** `exporter.py` polls `/api/latest-confidence` every 5 seconds and exposes it to Prometheus as the gauge `prediction_confidence_score` on port 8000.
4. **Alerting.** The rule `ModelConfidenceDrift` in `alert.rules.yml` fires when the score stays below **0.68 for one minute**.
5. **Recovery.** Alertmanager sends the alert to a Jenkins webhook, which runs a `rollback-to-stable` job. That job (configured in Jenkins, not stored in this repository) switches the Kubernetes Service selector from the **blue** deployment (unstable image) to the **green** deployment (stable image). `service.yml` is the green-slot version of the Service.

## CI/CD pipeline

The `Jenkinsfile` runs on every build:

| Stage | What it does |
|---|---|
| Fetch | Clean workspace and check out the code |
| Build and Run | Build the Docker image and wait until `/health` responds |
| Unit Test | `pytest tests/test_api.py` inside the container (health and prediction endpoints) |
| UI Test | `pytest tests/test_ui.py`, a headless Selenium test of the web page |
| Build and Push | Tag and push the image to Docker Hub |
| Deploy to Minikube | Apply the blue and green deployments, the Service and the log volume claim |

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Web page for entering text |
| `GET` | `/health` | Status and model version |
| `POST` | `/predict` | `{"text": "..."}` returns label, confidence and request count |
| `GET` | `/api/latest-confidence` | Last recorded confidence (read by the exporter) |
| `POST` | `/inject-drift` | Start simulated drift |
| `POST` | `/reset` | Stop simulated drift |

```bash
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "The product experience was excellent."}'
```

## Repository structure

```text
app.py                   Flask model service
exporter.py              Prometheus exporter for prediction confidence
templates/index.html     web page
tests/                   API tests (pytest) and UI test (Selenium)
Dockerfile               container image
Jenkinsfile              CI/CD pipeline
k8s/                     blue and green deployments, Service, log volume claim
service.yml              Service pointing at the green (stable) slot
deployment-green.yml     standalone green deployment manifest
prometheus.yml           scrape configuration
alert.rules.yml          confidence-drift alert rule
alertmanager.yml         webhook to the Jenkins rollback job
final_verify.sh          end-to-end test: injects drift and waits for the rollback
course/                  the scripts it was checked and graded with, kept as they were
```

## Running it

**Model service only (Docker)**

```bash
docker build -t selfhealing-mlops .
docker run --rm -p 5000:5000 selfhealing-mlops
```

Open `http://localhost:5000`. The first start downloads the model, so it takes a minute.

**End-to-end check.** `final_verify.sh` injects drift, sends a prediction and then polls `/health` for up to about 90 seconds until the service reports the stable model version, which shows the rollback happened.

**Tests** (with the service running on port 5000)

```bash
pip install -r requirements.txt
pytest tests/test_api.py
```

The UI test needs Chromium and chromedriver at `/usr/bin`, as in the CI container.

**Full loop.** Running the complete self-healing loop needs Minikube, Prometheus, Alertmanager, Grafana and a Jenkins server with the Generic Webhook Trigger plugin and a `rollback-to-stable` job. Before deploying, replace `<WEBHOOK_TOKEN>` and `<JENKINS_API_TOKEN>` in `alertmanager.yml` with your own. Never commit real tokens.

## Limitations

- Drift is simulated by scaling the confidence score, not by real changes in the input data.
- The rollback job lives in the Jenkins configuration, so the recovery step cannot be reproduced from this repository alone.
- Hosts and ports in the scripts point at the original course deployment and need changing for a new environment.
