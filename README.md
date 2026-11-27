# Self-Healing MLOps Monitoring System

This project implements an observable, self-healing MLOps deployment for a sentiment-analysis service. It combines a Flask model API, Docker and Kubernetes deployments, Prometheus metrics, Alertmanager notifications, and Grafana monitoring.

The repository is designed to demonstrate how model-service health, prediction confidence, drift injection, and recovery behavior can be monitored and validated in a containerized environment.

## What This Project Demonstrates

- Serves a Hugging Face sentiment-analysis model through a Flask REST API
- Deploys application instances in Kubernetes with blue/green-style manifests
- Exposes prediction confidence and request health for monitoring
- Supports injected model-confidence drift for resilience testing
- Collects and evaluates runtime metrics with Prometheus
- Routes alerts through Alertmanager
- Visualizes application behavior in Grafana
- Includes scripts and pytest tests for deployment validation

## Repository Structure

```text
app.py                 Flask application and prediction API
exporter.py            Prometheus metrics exporter
templates/             Flask HTML interface
tests/                 API and UI tests
k8s/                   Kubernetes deployment, service, and storage manifests
deployment-green.yml   Green deployment configuration
service.yml            Kubernetes service configuration
prometheus.yml         Prometheus scrape configuration
alert.rules.yml        Prometheus alert rules
alertmanager.yml       Alertmanager configuration
Dockerfile             Application container image
Jenkinsfile            CI/CD pipeline
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Sentiment-analysis web interface |
| `GET` | `/health` | Service health and model metadata |
| `POST` | `/predict` | Analyze text and return sentiment and confidence |
| `GET` | `/api/latest-confidence` | Return the latest recorded confidence |
| `POST` | `/inject-drift` | Inject reduced confidence for testing |
| `POST` | `/reset` | Restore normal behavior |

Example prediction request:

```bash
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"text":"The product experience was excellent."}'
```

## Run with Docker

```bash
docker build -t selfhealing-mlops .
docker run --rm -p 5000:5000 \
  -v "$(pwd)/logs:/app/logs" \
  selfhealing-mlops
```

The application will be available at `http://localhost:5000`.

## Run Locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Run the test suite with:

```bash
pytest -q
```

## Monitoring and Validation

- Prometheus configuration: `prometheus.yml`
- Alert rules: `alert.rules.yml`
- Alert delivery: `alertmanager.yml`
- Deployment validation: `validate_deployment.sh`
- Final verification: `final_verify.sh`
- Grafana dashboard reference: `Grafana Public Dashboard URL.txt`