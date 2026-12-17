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
