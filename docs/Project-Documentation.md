## CloudQuery: Weather Intelligence from NASA Data

### 1) High‑Level Project Summary

- **What we developed**: CloudQuery is a two-part system that turns 40+ years of NASA historical weather data into actionable, activity-aware insights. It consists of a backend analytics engine (FastAPI, Python) and a modern frontend web app (React Router + Tailwind). The system analyzes a 31‑day climatology window around any future target date for a selected location, summarizes typical conditions, and produces recommendations and risks tailored to a user’s planned activity.
- **How it addresses the challenge**: Planning outdoor activities is hard under uncertainty. Using NASA POWER historical data, CloudQuery quantifies likely temperature ranges, precipitation risks, wind, and humidity for the user’s chosen date and coordinates. An AI step converts raw stats into user-friendly guidance (e.g., “Good for hiking; bring a light jacket; 25% rain chance”).
- **Why it’s important**: Historical climatology is a strong baseline for expectation-setting, risk assessment, and decision support. CloudQuery democratizes this capability with a friendly UI, clear summaries, and transparent provenance from NASA data.

### 2) Project Details

- **What it does**:

  - Lets users select a location (interactive map), pick a future date, and specify their planned activity.
  - Fetches multi-decade daily weather records for that location from NASA POWER.
  - Harmonizes and analyzes those records for a 31‑day window centered on the target date.
  - Computes descriptive statistics: average/min/max temperature, precipitation risk and maximum daily precipitation, average and max wind speed (in km/h), and average humidity.
  - Enhances results with an AI model to generate a suitability score, recommendations, and risk factors tailored to the activity context.

- **How it works (pipeline)**:

  1. Data fetch: `analytics-engine/src/core/data_fetcher.py` calls NASA POWER point endpoint using parameters `T2M,T2M_MAX,T2M_MIN,PRECTOTCORR,RH2M,WS10M,WS10M_MAX` for 1984‑01‑01 → 2024‑12‑31 and returns a cleaned DataFrame.
  2. Data harmonization: `analytics-engine/src/core/data_harmonizer.py` standardizes column names, constructs a `Date` column from YEAR/MO/DY, and prepares fields for analysis.
  3. Analysis: `analytics-engine/src/core/weather_analyzer.py` slices a 31‑day window around the target date across all years, computes summary metrics, converts wind m/s → km/h, and rounds values.
  4. Orchestration: `analytics-engine/src/core/weather_service.py` ties the steps together and returns a structured analysis object.
  5. API exposure: `analytics-engine/src/api/main.py` provides `/analyze` and `/health` endpoints. `/analyze` validates input, runs analysis, and enhances the result via an LLM.
  6. Frontend experience: `web-app/app/components/WeatherQueryForm.tsx` gathers inputs (map click for coordinates, date picker, activity), navigates to `/weather/results`, and `web-app/app/routes/weather-results.tsx` calls the backend and renders `WeatherResults` with charts/metrics/AI guidance.

- **Benefits**:

  - Evidence-based planning using authoritative NASA data.
  - Simple UI for non-experts with clear, interpretable outputs.
  - Activity-aware guidance combining climatology with human-friendly recommendations.
  - Extensible architecture for more variables, regions, or alternative data sources.

- **Goals**:

  - Improve planning confidence for outdoor events and field operations.
  - Provide transparent, reproducible, and explainable insights from open data.
  - Offer a foundation for additional climate-risk features (e.g., extremes, trends).

- **Tech stack**:
  - Backend (`analytics-engine`): Python, FastAPI, Pydantic, Pandas, Requests, Uvicorn, `python-dotenv`. and Google Generative AI (Gemini) via `google-generativeai`.
  - Frontend (`web-app`): React 19, React Router v7 (SSR-ready template), TypeScript, Tailwind CSS, shadcn/ui primitives, Leaflet + React-Leaflet for maps.
  - Packaging/Infra: Dockerfile for the web app; CORS enabled in backend for local dev at ports 5173/3000.

### 3) NASA Data

- **Data source**: NASA POWER (Prediction Of Worldwide Energy Resources) API point endpoint: `https://power.larc.nasa.gov/api/temporal/daily/point`.
- **Variables used** (daily):
  - `T2M` (Avg_Temperature_C)
  - `T2M_MAX` (Max_Temperature_C)
  - `T2M_MIN` (Min_Temperature_C)
  - `PRECTOTCORR` (Precipitation_mm)
  - `RH2M` (Humidity_Percent)
  - `WS10M`, `WS10M_MAX` (Wind_Speed_m/s, Max_Wind_Speed_m/s)
- **Temporal coverage**: 1984‑01‑01 to 2024‑12‑31 (configurable in `analytics-engine/config/settings.py`).
- **Geographic coverage**: Global; user selects a latitude/longitude on the map.
- **Usage in the project**:
  - Historical records are fetched for a specific point and re-framed by day-of-year to create a 31‑day climatology window around the user’s target date across all years.
  - Precipitation risk is computed as fraction of days exceeding a threshold (default 0.2 mm) within the window.
  - Wind speeds are converted to km/h using a configurable factor (3.6).
  - The resulting statistics drive the UI and the  AI-generated guidance.
- **Why NASA POWER**: POWER provides consistent, global, long-term weather and solar parameters suitable for climatology and decision support. It’s well-documented, open, and reliable.

### 4) Space Agency Partner & Other Data / Tools

- **Space agency data**: NASA POWER (as above).
- **Other resources/tools**:
  - Mapping: OpenStreetMap tiles via `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` rendered with Leaflet and React‑Leaflet.
  - UI: Tailwind CSS and shadcn/ui components.
  - Frontend framework: React Router (SSR-capable template) with TypeScript.
  - Backend framework: FastAPI with Pydantic models and CORS.
  - Python libraries: Pandas (processing), Requests (HTTP), `python-dotenv` (env), Uvicorn (ASGI), Google Generative AI SDK .
  - Dev tooling: Vite, TypeScript, and Docker (web app image).

### 5) Use of Artificial Intelligence (AI)

- **Whether AI is used**: Yes, to enhance user-facing guidance.
- **Model / SDK**: Google Gemini via `google-generativeai` (model name `gemini-2.5-flash`; API key via `GEMINI_API_KEY`).
- **How it’s used**:
  - After raw climatology metrics are computed, `analytics-engine/src/core/llm_service.py` prompts Gemini with a strict JSON transformation spec and the user’s context (activity + description). The model returns a normalized JSON structure containing a suitability score (1–100), confidence label (based on number of years), mapped weather conditions, and concise recommendations and risk factors.
  - If LLM enhancement fails or is disabled (missing API key), the backend returns a deterministic, transformed structure with sensible defaults so the UI remains fully functional.

### System Walkthrough

- Backend API:

  - `POST /analyze` (body: `latitude`, `longitude`, `target_date`, `user_activity`, `user_activity_desc`) → returns `{ success, data | error }` where `data` conforms to the AI‑enhanced schema.
  - `GET /health` for basic service checks.

- Frontend flow:
  - `WeatherQueryForm` → user selects location on the map or via geolocation, picks date, enters activity/description → navigates to `/weather/results` with URL params.
  - Route loader calls the backend, validates structure, and renders `WeatherResults` with suitability score, confidence, key metrics, recommendations, and risks.

### Configuration & Extensibility

- Key knobs in `analytics-engine/config/settings.py`:
  - Analysis window length and half-span, precipitation threshold, wind conversion factor, decimal rounding.
  - NASA POWER parameters, time range, and request timeout.
  - LLM model name and API key.
- Straightforward to add more variables (e.g., solar radiation, cloud cover) by:
  1. Including variables in `NASA_POWER_PARAMETERS`.
  2. Extending harmonization to map new columns.
  3. Adding metrics in `weather_analyzer.py` and projecting them in the output.

### Setup (Dev)

- Backend:
  - `cd analytics-engine && pip install -r requirements.txt`
  -  set `GEMINI_API_KEY` in environment for AI enhancement.
  - Run: `python run.py` (serves FastAPI at port 8001).
- Frontend:
  - `cd web-app && npm install`
  - `npm run dev` (default at `http://localhost:5173`). Ensure the backend CORS allows 5173 (already configured).

### Limitations & Future Work

- Limitations:

  - Climatology does not reflect short‑term anomalies or real‑time forecasts.
  - Suitability score and guidance depend on either AI availability or fallback rules.
  - Current variables are a subset of POWER; extremes and variability metrics can be expanded.

- Future work:
  - Add extreme percentiles and variability bands per metric.
  - Incorporate forecast/nowcast sources with clear distinction from climatology.
  - Add caching and rate‑limit handling for NASA POWER.
  - Improve accessibility and localization in the UI.
