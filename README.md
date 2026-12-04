# Farmer Saathi AI — MVP

Responsive farmer-support web app/PWA and FastAPI backend.

## Run locally
Requirements: Node.js 20+, Python 3.11+.

Backend:
1. `cd backend`
2. `python -m venv .venv`
3. Activate the environment.
4. `pip install -r requirements.txt`
5. Copy `.env.example` to `.env` and optionally add `OPENAI_API_KEY`.
6. `uvicorn app.main:app --reload --port 8000`

Frontend:
1. `cd frontend`
2. `npm install`
3. Copy `.env.example` to `.env`
4. `npm run dev`
5. Open http://localhost:5173

API docs: http://localhost:8000/docs

## Deployment
Deploy `frontend` to Vercel (build: `npm run build`, output: `dist`) and `backend` to Render, Railway or AWS using its Dockerfile. Set `VITE_API_BASE_URL` to the backend URL and `CORS_ORIGINS` to the frontend URL. Add HTTPS, persistent storage, authentication, monitoring, backups and rate limits before public production use.

The frontend is an installable PWA. For a Play Store APK/AAB, wrap it with Capacitor or build a Flutter client against this API.

## Important data notice
All default mandi prices, weather, yield, crop-health and finance figures are illustrative demo data, not live information or predictions. Connect verified market/weather feeds and have agricultural experts validate advice before launch. AI crop screening is preliminary only; do not use it as a definitive diagnosis or as the sole basis for chemical treatment.
