# ecommerce-backend-fastapi

E-Commerce & Order Management API (FastAPI, PostgreSQL, SQLAlchemy 2.0).

## Yêu cầu
- Python 3.10+
- Docker Desktop

## Chạy dự án (Windows PowerShell)

```powershell
Copy-Item .env.example .env
docker compose up -d db
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

- Swagger UI: http://localhost:8000/docs
- Health check: http://localhost:8000/healthz

## Kiểm thử

```powershell
python -m pytest
```

