# Deployment

## Frontend on Vercel
1. Push this project to GitHub.
2. Import it in Vercel; set Root Directory to `frontend`.
3. Build command `npm run build`; output directory `dist`.
4. Set `VITE_API_BASE_URL` to your deployed backend URL.
5. Add your custom domain in Vercel.

## Backend on Render, Railway or AWS
1. Deploy the `backend` directory using its Dockerfile.
2. Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`.
3. Set `OPENAI_API_KEY`, model names and `CORS_ORIGINS`.
4. Configure persistent database storage; use managed PostgreSQL for production.
5. Enable HTTPS, authentication, backups, monitoring, rate limits and secret management.

## Android
This project is a PWA. Visit the deployed site in Android Chrome and select Install app / Add to Home screen. For Play Store distribution, package with Capacitor or create a Flutter client using the API.
