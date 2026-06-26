# TeenMind - Mental Health App

A full-stack mental health support app for students and parents with:
- Questionnaire-based mental health assessment
- Journal writing + analytics
- Rule-based support chatbot
- Risk detection + parent alerts
- Student and parent dashboards

## Project Structure

- `backend/` - Node.js + Express + MongoDB API
- `frontend/` - Expo React Native app (Expo Router)
- `ml-service/` - FastAPI ML/risk prediction service
- `TeenMind/` - older/parallel project copy (use top-level `backend`, `frontend`, `ml-service` for this setup)

## Prerequisites

- Node.js `18+`
- npm `9+`
- Python `3.11+`
- MongoDB running locally (recommended)
- Expo Go app on mobile
  - This project is aligned to **Expo SDK 54**

## 1) Backend Setup (`backend`)

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/teenmind
JWT_SECRET=replace-with-strong-secret
JWT_EXPIRE=7d
BCRYPT_SALT_ROUNDS=12
ML_SERVICE_URL=http://localhost:8000
JOURNAL_ENCRYPTION_KEY=replace-with-strong-key
```

Run backend:

```bash
npm run dev
```

Health check:
- `http://localhost:5000/api/health`

## 2) ML Service Setup (`ml-service`)

```bash
cd ml-service
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create `ml-service/.env`:

```env
PORT=8000
MONGODB_URL=mongodb://localhost:27017
DATABASE_NAME=teenmind
```

Run ML service:

```bash
python app.py
```

Health / docs:
- `http://localhost:8000/health`
- `http://localhost:8000/docs`

## 3) Frontend Setup (`frontend`)

```bash
cd frontend
npm install --legacy-peer-deps
```

Run Expo:

```bash
npx expo start -c --port 8084
```

Then:
- Open Expo Go on phone
- Scan the QR from terminal
- Keep phone and laptop on same Wi-Fi

## Running All Services (3 terminals)

Terminal 1:
```bash
cd backend
npm run dev
```

Terminal 2:
```bash
cd ml-service
source .venv/bin/activate
python app.py
```

Terminal 3:
```bash
cd frontend
npx expo start -c --port 8084
```

## Key API Endpoints

### Backend
- `GET /api/health`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/questionnaire/start`
- `POST /api/questionnaire/session/:sessionId/complete`
- `GET /api/questionnaire/latest/:studentId`
- `POST /api/risk/evaluate/:studentId`

### ML Service
- `POST /ml/predict`
- `GET /ml/states`
- `GET /health`

## Troubleshooting

### 1) Expo shows: "Open up App.tsx to start working on your app!"
You are likely running stale Metro cache or wrong project session.

Fix:
```bash
cd frontend
npx expo start -c --port 8084
```
Close old project tab in Expo Go and scan latest QR.

### 2) Metro error: "Got unexpected undefined" (`nullthrows`)
This usually comes from stale/inconsistent bundler state.

Fix:
```bash
cd frontend
rm -rf .expo
npm install --legacy-peer-deps
npx expo start -c --port 8084
```

### 3) API not reachable from phone
- Ensure backend is running on port `5000`
- Phone/laptop must be on same network
- Frontend auto-detects host IP from Expo session (`src/services/api.ts`)

### 4) MongoDB connection refused
Start MongoDB locally, then restart backend/ML service.

### 5) Expo SDK mismatch in Expo Go
Use Expo Go version compatible with **SDK 54**.

## Notes

- Frontend entry is `expo-router/entry`.
- If port `8084` is busy, Expo may auto-switch ports; always scan the **latest QR**.
- In production, replace secrets and configure proper CORS/domain values.
