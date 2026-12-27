# Sentiment API with a CI/CD pipeline

**A small FastAPI sentiment service with a full CI pipeline: health check, lint, type check, tests, Docker build and push, and an SBOM for every image.**

Team project for CISC 814 DevOps & MLOps, Queen's University (May 2026), team of 4. **I led the team** and built the CI pipeline (all 6 jobs) and the repository setup.

**Stack:** Python 3.11 · FastAPI · TextBlob · Prometheus client · pytest · ruff · mypy · Docker · Gitea Actions · Syft

```
pull request → health check → lint + type check + tests → merge to main → Docker build and push → SBOM
                                                                              ↓
                                             sentiment-api-gitops → ArgoCD → Kubernetes (canary)
```

The Kubernetes side is in [sentiment-api-gitops](https://github.com/marwanahmedaly/sentiment-api-gitops). The second part of the project, with an LLM, is in [sentiment-llm-mlops](https://github.com/marwanahmedaly/sentiment-llm-mlops).

## The pipeline

Defined in [`.gitea/workflows/ci.yml`](.gitea/workflows/ci.yml).

| Job | What it does | Runs after |
|---|---|---|
| `setup-and-health` | Installs the app, starts it and checks `/health` | |
| `lint` | `ruff check` | health |
| `type-check` | `mypy`, with typed definitions required | health |
| `test` | `pytest` with coverage | health |
| `build-and-push` | Builds the image, tags it `latest` and with the Git SHA, pushes it. Only on `main` or a version tag | lint, types, tests |
| `sbom` | Lists what is inside the image as SPDX JSON, with Syft | build |

Each check saves its report as an artifact, and a failed check stops the pipeline.

It was written for a self-hosted Gitea server with a local registry (`localhost:5001`), so it does not run on GitHub as it is.

## The service

| Endpoint | Returns |
|---|---|
| `GET /health` | `{"status": "healthy"}` |
| `POST /predict` with `{"text": "..."}` | `label` (positive, negative or neutral) and `confidence` |
| `GET /metrics` | Prometheus metrics: requests, predictions by label, latency |

`confidence` is the strength of TextBlob's polarity score, not a probability.

The Docker image is built in two stages and runs as a non-root user.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn src.inference:app --reload                   # API docs at http://127.0.0.1:8000/docs
```

With Docker:

```bash
docker build -t sentiment-api .
docker run -p 8000:8000 sentiment-api
```

Checks (18 tests):

```bash
ruff check src/ tests/
mypy src/ tests/
pytest
```

## Team

| | Main work |
|---|---|
| **Marwan Aly** (team lead) | CI pipeline, repository setup, Kubernetes base manifests |
| Manar Elabsi | Type safety, ArgoCD, canary rollout |
| Mohamed Othman | Tests, Prometheus metrics, ServiceMonitor |
| Aya Abdelmonem | Dockerfile, Grafana dashboard |

The app started from the course's starter code. We reviewed each other's work through pull requests on the course's Gitea server. The commit history stayed there, so the history here does not show who wrote what.
