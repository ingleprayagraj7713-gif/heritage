# महाराष्ट्र गड-किल्ले व देवस्थान एक्सप्लोरर

Next.js + FastAPI application without infrastructure/IaC. Marathi is the default language and English is available instantly.

## Run frontend
```bash
cd frontend
npm ci
npm run dev
```
Open http://localhost:3000.

## Run API (optional)
```bash
cd backend
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Deploy to EKS
See the [manual end-to-end deployment guide](docs/MANUAL-DEPLOYMENT.md) for required
software, AWS services, macOS Docker/ECR/EKS steps, validation, troubleshooting,
and cleanup. The frontend uses a public HTTP load balancer; the backend stays
internal. The default SQLite database is temporary and is lost when its pod is
replaced, so configure persistent storage or a managed database before using this
deployment for durable user data.

## Data policy
Sample records include provenance. Images in this demo are remote placeholders from Unsplash and must be replaced with licensed, place-accurate images before production. Live timings, fees, weather, hotels and routes are deliberately not fabricated.
