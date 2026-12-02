# Product classification

A category prediction service for product listings: hash high-cardinality fields, train LightGBM, track the run in MLflow, and serve predictions from FastAPI.

## Overview and key features

The model predicts a product category from the title, seller, brand, subcategory, price, rating, and review count.

- Hash encoding for seller, brand, and subcategory, plus a brand-by-price-range cross and simple title features.
- Training logs parameters, metrics, and the model to MLflow.
- A Prefect flow runs data preparation, training, evaluation, and registration.
- FastAPI exposes `/health`, `/predict`, and `/predict/batch`.
- Dockerfiles package training and inference. GitHub Actions runs tests, a training workflow, and a deploy workflow.
- `scripts/generate_sample_data.py` writes 10,000 synthetic rows, so the pipeline runs without an external dataset.

## System architecture and tech stack

| Stage | Stack |
| --- | --- |
| Features and model | Python, pandas, scikit-learn, LightGBM |
| Tracking | MLflow |
| Orchestration | Prefect |
| Serving | FastAPI, Uvicorn |
| Packaging | Docker Compose, GitHub Actions |

## Visual preview

There is no UI in this repository. After training, the MLflow comparison view is at http://localhost:5000. The API reference is at http://localhost:8000/docs.

## Local setup and installation

Prerequisites: Python 3.10 or newer, and Docker if you want MLflow or the packaged API.

```bash
pip install -r requirements.txt
python scripts/generate_sample_data.py
```

Start MLflow:

```bash
mlflow server --backend-store-uri sqlite:///mlflow.db --default-artifact-root ./mlflow/artifacts --host 0.0.0.0 --port 5000
```

Train, then serve:

```bash
python src/main.py
python -m uvicorn src.inference.api:app --host 0.0.0.0 --port 8000
```

Predict:

```bash
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Nike Pro Running Shoes Premium 2024",
    "seller_id": "SELLER_00001",
    "brand": "Nike",
    "subcategory": "Clothing",
    "price": 129.99,
    "rating": 4.5,
    "reviews_count": 1250
  }'
```

Packaged inference:

```bash
docker build -f docker/Dockerfile.inference -t product-classifier-api .
docker run -p 8000:8000 -v "$(pwd)/models:/app/models" product-classifier-api
```

Configuration lives in `configs/default.yaml`. The full stack Compose file is `docker/docker-compose.yml`. Tests:

```bash
pytest
```
