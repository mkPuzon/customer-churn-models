# Customer Churn Prediction Models
A full end-to-end machine learning pipeline that includes:
- Data exploration and preprocessing
- Feature engineering
- Training ML models (XGCBoost, )
- Containerization with Docker
- Deployment to AWS
- User interface with Gradio

Tech Stack:
- Great Expectation (data quality)
- FastAPI (HTTP endpoint)
- Docker (containerization)
- MLFlow (ML experiment tracking)
- GitHub Actions (CI/CD, run, test, deploy)
- AWS ECS (Fargate), and ALB

## Project Structure

- **`data/`**: Separated into `raw` and `processed`. Always treat raw data as read-only.
- **`models/`**: Stores serialized model artifacts. 
- **`src/`**: This is where stable code lives. If you write a great preprocessing function in a notebook, move it here so it can be tested and reused.
- **`notebooks/`**: Used for "scratchpad" work. Name them with numbers (e.g., `01-eda.ipynb`) to show the order of operations.

## Setup Instructions

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```