# SUN AI Clinic API

Backend foundation for the SUN AI clinic management system.

## Stack
- Python 3.12+
- FastAPI
- SQLAlchemy 2
- MySQL 8 / PyMySQL
- Pydantic Settings

## Local setup
1. Create a virtual environment.
2. Install dependencies: pip install -r requirements.txt
3. Copy .env.example to .env and set a strong APP_SECRET_KEY and database URL.
4. Run: uvicorn app.main:app --reload

The initial health endpoint is available at /api/v1/health. Database migrations, authentication, RBAC and business endpoints are intentionally not enabled until their schemas and tests are added.

## Important
- Never commit .env, API keys, gateway credentials, patient records or uploaded medical images.
- This API starter is not yet suitable for production or real patient data.
- GitHub Pages cannot host this API. Deploy it to a secured Linux VPS with HTTPS and a private MySQL service.
