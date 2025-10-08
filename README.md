# CloudQuery Monorepo

CloudQuery turns 40+ years of NASA historical weather data into actionable, activity‑aware insights. It consists of a Python analytics API (FastAPI) and a modern React web app that analyzes a 31‑day climatology window around a future date for a selected location, then summarizes conditions and generates tailored guidance.

[Challenge Link](https://www.spaceappschallenge.org/2025/challenges/will-it-rain-on-my-parade/?tab=details)

## Packages

- `web-app`: React Router + Tailwind web application (TypeScript).
- `analytics-engine`: Python analytics engine with FastAPI.
- `docs`: Project documentation.

## What It Does

- Lets users pick a location (interactive map), date, and planned activity.
- Fetches multi‑decade daily weather records for that point from NASA POWER.
- Analyzes a 31‑day window centered on the target date across all years.
- Computes descriptive statistics: temperature (avg/min/max), precipitation risk and max precipitation, wind (avg/max in km/h), and humidity.
- Enhances results with an AI model to produce a suitability score, confidence, recommendations, and risks tailored to the activity.

## How It Works (Pipeline)

1. Data fetch: `analytics-engine/src/core/data_fetcher.py` calls NASA POWER point endpoint with variables `T2M,T2M_MAX,T2M_MIN,PRECTOTCORR,RH2M,WS10M,WS10M_MAX` for 1984‑01‑01 → 2024‑12‑31.
2. Harmonization: `analytics-engine/src/core/data_harmonizer.py` standardizes names and builds a `Date` column.
3. Analysis: `analytics-engine/src/core/weather_analyzer.py` slices a 31‑day window by day‑of‑year, converts m/s → km/h, and rounds outputs.
4. Orchestration: `analytics-engine/src/core/weather_service.py` returns a structured analysis object.
5. API: `analytics-engine/src/api/main.py` exposes `/analyze` and `/health`, and optionally enhances results via an LLM.
6. Frontend: `web-app` collects inputs and renders results with charts/metrics/AI guidance.

## Tech Stack

- Backend: FastAPI, Pydantic, Pandas, Requests, Uvicorn, `python-dotenv`, Google Generative AI SDK (Gemini).
- Frontend: React 19, React Router v7, TypeScript, Tailwind CSS, shadcn/ui primitives, Leaflet + React‑Leaflet.
- Tooling: Vite, pnpm; Dockerfile available for the web app.

## NASA Data

- Source: NASA POWER daily point API: `https://power.larc.nasa.gov/api/temporal/daily/point`
- Variables: `T2M`, `T2M_MAX`, `T2M_MIN`, `PRECTOTCORR`, `RH2M`, `WS10M`, `WS10M_MAX`
- Coverage: 1984‑01‑01 to 2024‑12‑31 (configurable in `analytics-engine/config/settings.py`)
- Method: Re‑frame by day‑of‑year to create a 31‑day climatology window around the target date. Precipitation risk is fraction of days exceeding a threshold (default 0.2 mm). Wind converted to km/h with factor 3.6.

## API

- `POST /analyze`
  - Body: `latitude`, `longitude`, `target_date` (YYYY‑MM‑DD), `user_activity`, `user_activity_desc`
  - Response: `{ success, data | error }`; `data` includes metrics and optionally AI‑enhanced guidance.
- `GET /health`: Basic service health.

## Prerequisites

- pnpm (and Node.js)
- Python (for the analytics engine)
- Docker (optional, for building/running the web app image)

## Getting Started (Dev)

1. Install dependencies (includes Python deps for the analytics engine via postinstall):
   ```bash
   pnpm install
   ```
2. (Optional) Set AI key for enhanced guidance:
   ```bash
   # Powershell
   setx GEMINI_API_KEY "your_api_key_here"
   ```
3. Start everything (frontend + backend concurrently):
   ```bash
   pnpm dev:all
   ```
   - Web app: http://localhost:5173
   - API: http://localhost:8001

Alternatively:

- Frontend only:
  ```bash
  pnpm dev
  ```
- Backend only:
  ```bash
  pnpm dev:api
  ```

## Configuration

Key settings live in `analytics-engine/config/settings.py`:

- Analysis window length and half‑span, precipitation threshold, wind conversion, decimal rounding.
- NASA POWER parameters, time range, request timeout.
- LLM model name and `GEMINI_API_KEY`.

## Documentation

See `docs/Project-Documentation.md` for a detailed overview, architecture, and future work.
