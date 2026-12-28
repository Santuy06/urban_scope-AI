# UrbanScope AI

An AI-assisted urban analysis prototype for mapping public facility needs, analyzing citizen feedback sentiment, and surfacing regional development priorities.

## Architecture

```text
urban_scope-AI/
├── backend/                  # FastAPI REST API + SQLAlchemy + SQLite + Gemini AI
│   ├── main.py               # API endpoints, rate limiting, input validation & AI chat
│   ├── analysis.py           # Sentiment analysis (TextBlob) & regional need scoring
│   ├── models.py             # SQLAlchemy models (Region, Facility, Review)
│   ├── database.py           # SQLite database configuration
│   ├── seeder.py             # Synthetic sample data seeder
│   ├── Dockerfile            # Container build for backend service
│   └── requirements.txt      # Python dependencies
├── frontend/                 # React + Vite + Tailwind CSS + Leaflet + Chart.js
│   ├── src/
│   │   ├── App.jsx           # Main dashboard shell & navigation
│   │   ├── main.tsx          # React entry point
│   │   ├── index.css         # Tailwind base & glass-surface styles
│   │   └── components/       # Dashboard, MapView, FacilitySearch, Analytics, InputForm, AIChat
│   ├── package.json
│   └── vite.config.js
├── .env.example              # Environment variable template
└── LICENSE                   # MIT License
```

## Key Features

- **Regional Dashboard & Interactive Map** — Visualizes sample urban regions and public facilities using Leaflet and Chart.js.
- **Facility Search & Filtering** — Searchable directory of public facilities across regions via FastAPI endpoints.
- **Citizen Feedback & Sentiment Scoring** — Submits and evaluates regional feedback using TextBlob sentiment scoring and priority recommendations.
- **AI Urban Assistant** — Optional Gemini AI chat integration (`google-genai`) when `GEMINI_API_KEY` is configured.
- **Basic API Safeguards** — In-memory rate limiting and input sanitization middleware in FastAPI.

## Tech Stack

- **Backend:** Python, FastAPI, SQLAlchemy, SQLite, TextBlob, Scikit-learn, Pandas, Google GenAI SDK
- **Frontend:** React, Vite, TypeScript/JavaScript, Tailwind CSS, Leaflet (`react-leaflet`), Chart.js (`react-chartjs-2`), Framer Motion, Axios

## Local Setup

### 1. Configure Environment
Copy `.env.example` to `.env` (optional for Gemini AI features):

```bash
cp .env.example .env
```

### 2. Run Backend (FastAPI)

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate | macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python seeder.py
uvicorn main:app --reload --port 8000
```

Interactive API docs are available at `http://localhost:8000/api/docs`.

### 3. Run Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5000` and proxies `/api` requests to `http://localhost:8000`.

## Notes

- All seeded regions, facilities, and reviews in `backend/seeder.py` are **synthetic sample data** created for prototyping and demonstration.
- The local SQLite database (`urbanscope.db`) is excluded from version control and generated cleanly via `python seeder.py`.

## License

Licensed under the [MIT License](./LICENSE).
