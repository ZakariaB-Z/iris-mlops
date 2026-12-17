# Iris MLOps

Automated CI/CD/CT/CM pipeline for an Iris flower classification service using FastAPI, Scikit-learn, MLflow, Ruff, Black, Pytest, SonarQube, Apache JMeter, GitHub Actions, Azure App Service, Prometheus, and Grafana.

## Project Structure

```text
iris-mlops/
|-- .github/
|   |-- workflows/
|       |-- ci-cd.yml
|-- app/
|   |-- __init__.py
|   |-- main.py
|   |-- train.py
|-- tests/
|   |-- test_api.py
|-- performance/
|   |-- test.jmx
|   |-- check_results.py
|-- monitoring/
|   |-- docker-compose.yml
|   |-- prometheus.yml
|   |-- grafana/
|       |-- dashboards/
|       |   |-- iris-mlops.json
|       |-- provisioning/
|           |-- alerting/alerts.yml
|           |-- dashboards/dashboards.yml
|           |-- datasources/prometheus.yml
|-- screenshots/
|-- requirements.txt
|-- requirements-dev.txt
|-- sonar-project.properties
|-- pyproject.toml
|-- .gitignore
|-- README.md
```

## Local Setup (Python 3.11)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
```

## Training & MLflow UI

```powershell
python -m app.train
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000
```

## FastAPI Service

```powershell
uvicorn app.main:app --port 8000
```

Swagger UI: `http://localhost:8000/docs`

## Quality & Unit Tests

```powershell
ruff check .
black --check .
pytest --cov=app.main --cov-report=xml
```

## Performance Validation (JMeter)

```powershell
jmeter -n -t performance/test.jmx -l results.jtl
python performance/check_results.py
```

## Monitoring with Prometheus & Grafana (Parts 9–10)

Start Prometheus (`http://localhost:9090`) and Grafana (`http://localhost:3000`, default `admin`/`admin`) scraping the Azure App Service `/metrics` endpoint:

```powershell
cd monitoring
docker compose up -d
docker compose ps
```

### Key PromQL Queries
- Availability: `up{job="iris-api-azure"}`
- Total predictions: `sum(iris_predictions_total)`
- Predictions by class: `sum by (classe) (iris_predictions_total)`
- Predictions/sec: `sum(rate(iris_predictions_total[5m]))`
- Average `/predict` latency: `sum(rate(http_request_duration_seconds_sum{handler="/predict"}[5m])) / sum(rate(http_request_duration_seconds_count{handler="/predict"}[5m]))`
- P95 `/predict` latency: `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{handler="/predict"}[5m])))`
- HTTP 5xx error rate (%): `100 * sum(rate(http_requests_total{handler="/predict",status=~"5.."}[5m])) / sum(rate(http_requests_total{handler="/predict"}[5m]))`

### Provisioned Grafana Dashboard & Alert Rules
- Dashboard: **Iris MLOps – Production Monitoring** (`monitoring/grafana/dashboards/iris-mlops.json`)
- Alert rules (`monitoring/grafana/provisioning/alerting/alerts.yml`):
  - **Cible indisponible**: `up{job="iris-api-azure"} < 1` for `1m`
  - **Latence élevée**: `P95 > 0.5 s` (`500 ms`) for `2m`
  - **Erreurs serveur**: `HTTP 5xx rate > 5%` for `2m`

## Pipeline Validation Experiments (Part 11)
- Quality/Test/Gate blocking: Ruff unused import, Black formatting mismatch, Pytest assertion failure, SonarQube Quality Gate failure, unreachable MLflow F1 threshold (`< 0.90`), strict JMeter threshold failure.
- Hyperparameter update & redeployment: updated `LogisticRegression(max_iter=1200)` and `RandomForestClassifier(n_estimators=150)` in `app/train.py` to trigger retraining, performance validation, and Azure deployment.
- Live observability & alerting: send multi-class `/predict` requests, observe Prometheus & Grafana updates, temporarily stop/start the Azure App Service to trigger `up = 0` and the `Cible indisponible` alert.
