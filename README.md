# Gridwise — Smart Grid Energy Intelligence & 3D Blueprint Digital Twin

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)](https://fastapi.tiangolo.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.7.1-EE4C2C.svg)](https://pytorch.org/)
[![React 19](https://img.shields.io/badge/React-19.1.0-61dafb.svg)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-0.186.1-black.svg)](https://threejs.org/)

**Gridwise** is a full-stack smart-grid energy intelligence platform and interactive **3D Blueprint Digital Twin** for microgrid operations. It connects deep-learning electricity demand forecasting, weather-driven renewable generation physics, constrained linear-programming demand response, and unsupervised anomaly detection to a live 3D city network where every flow, meter reading, and animation is driven directly by computed dispatch data.

---

## Live Demo

### 1. Grid Overview & Supply Mix
Real-time KPIs (current demand, weather-estimated renewable generation, grid import, forecast peak), shortage alerts, supply mix breakdown, and an embedded 3D network preview.

![Gridwise Overview Dashboard](docs/images/overview.png)

### 2. Live Grid Simulation — 3D Blueprint Digital Twin
Interactive Three.js / React Three Fiber 3D microgrid with orbit/pan/zoom controls, live megawatt power-flow lines, scenario sliders, lens switching (`Flows`, `Shifts`, `Alerts`, `Compare`), and automated shortage tours.

![Gridwise Live 3D Blueprint Digital Twin](docs/images/simulation-3d.png)

---

## Core Project Concept

Modern microgrids face a structural timing mismatch:
- **Solar PV** peaks at midday and drops to zero after sunset.
- **Wind turbines** depend on local atmospheric conditions.
- **City demand** peaks in the evening (`17:00–22:00`) when residential appliances, HVAC, water pumps, and EV chargers overlap—causing grid import congestion, high tariff costs, or unserved load.

Gridwise addresses this end-to-end without fabricated numbers or hidden assumptions:
1. **Forecast demand** 24–72 hours ahead at native 15-minute resolution using PyTorch sequence models (`LSTM` and `Lightweight Transformer`) trained on real household meter data.
2. **Estimate renewable supply** from real Open-Meteo weather forecasts (temperature, global horizontal irradiance, and 10m wind speed) using engineering physics models.
3. **Reschedule flexible demand** using a sparse transport Linear Program (`SciPy HiGHS`) that shifts divisible loads (EV charging, water pumps, commercial, industrial, HVAC, residential) into lower-cost or high-renewable intervals while **strictly conserving total energy** and **never shifting or shedding critical hospital load**.
4. **Detect consumption anomalies** with an `Isolation Forest` trained on historical load patterns to flag sudden equipment surges.
5. **Verify physical invariants** both on the backend and in the browser (`invariants.js`) so every megawatt-hour is accounted for.

---

## System Architecture

```mermaid
flowchart TD
  subgraph Data["Data & Weather Sources"]
    UCI["UCI Household Meter Data<br/>(15-min historical kW)"]
    METEO["Open-Meteo Pune Forecast<br/>(GHI, Temp, Wind @ 10m)"]
  end

  subgraph Backend["Backend (Python 3.12 · FastAPI)"]
    ML["PyTorch Forecasters<br/>(LSTM · Transformer · Seasonal Baseline)"]
    PHY["Weather Physics Engine<br/>(PV Cell Derating · 80m Wind Shear)"]
    LP["SciPy HiGHS Transport LP<br/>(Energy-Preserving Demand Response)"]
    IF["Scikit-learn Isolation Forest<br/>(Unsupervised Surge Detection)"]
    DB["SQLite (WAL Mode)<br/>(Scenarios & Simulation Runs)"]
  end

  subgraph Frontend["Frontend (React 19 · Vite 6 · Three.js)"]
    PAGES["6 Workspace Views<br/>(Overview · AI Forecasting · Simulation ·<br/>Demand Response · Anomalies · Reports)"]
    WORLD["3D Blueprint Digital Twin<br/>(City · Site · Equipment Levels)"]
    INV["Browser Invariants Verifier<br/>(Star Balance & Conservation Checks)"]
  end

  UCI --> ML
  UCI --> IF
  METEO --> PHY
  ML --> LP
  PHY --> LP
  ML --> IF
  LP --> DB
  IF --> DB
  DB --> PAGES
  PAGES --> WORLD
  WORLD --> INV
```

---

## How the 4 Intelligence Engines Work

### 1. AI Demand Forecasting (`backend/app/ml.py`)
- **Dataset**: Cleaned 15-minute UCI individual household electric power consumption (`backend/data/household_15min.csv.gz`), scaled to an 800-household equivalent for city simulation.
- **Models**:
  - `Seasonal baseline`: Repeats the prior week (`-672` steps) or prior day (`-96` steps).
  - `LSTM` (`6,817` parameters): Single-layer LSTM encoder over a 96-step (24h) context window + cyclic hour/day-of-week calendar embeddings.
  - `Lightweight Transformer` (`22,177` parameters): 2-layer `TransformerEncoder` (4 attention heads, learned positional embeddings) + GELU prediction head.
- **Holdout Test Accuracy** (from `backend/models/registry.json`, evaluated on untouched test data in original household kW):
  - **24h Horizon (15-min)**: Seasonal Baseline MAE `0.816 kW` · Transformer MAE `0.606 kW` · **LSTM MAE `0.586 kW`**
  - **72h Horizon (15-min)**: Seasonal Baseline MAE `0.784 kW` · Transformer MAE `0.616 kW` · **LSTM MAE `0.605 kW`**

### 2. Renewable Weather Physics (`backend/app/weather.py`)
- **Location**: Pune, India (`18.52, 73.85`, `Asia/Kolkata`), supporting either live Open-Meteo API calls or the bundled offline snapshot (`backend/data/weather_snapshot.json`).
- **Solar PV**: Computes cell temperature $T_{\text{cell}} = T_{\text{air}} + 0.03 \cdot \text{GHI}$, applying a `0.86` system performance ratio and `-0.4%/°C` temperature derating above `25 °C`.
- **Wind Power**: Extrapolates 10m wind speed to an `80m` hub height using a `0.14` shear exponent, then applies a cubic power curve (`3 m/s` cut-in, `12 m/s` rated, `25 m/s` cut-out).

### 3. Constrained Demand Response (`backend/app/optimization.py`)
Formulated as a sparse transport Linear Program solved with **SciPy HiGHS**:
- **Energy Conservation**: Every flexible source slot must send 100% of its MW budget to valid destination slots (`energy_error_mwh` $< 10^{-13}\,\text{MWh}$ in verified scenarios).
- **Critical Load Protection**: Hospital load is fixed at `0.85 MW` (`share = 0%`) and receives critical-first allocation during supply shortages.
- **Operational Constraints**:
  - Same-day moves only within allowed operating windows and feeder headroom caps.
  - Maximum shift radii: `HVAC` $\le 1\text{h}$, `Residential` $\le 1\text{h}$, `Commercial` $\le 2\text{h}$, `Industry` $\le 2\text{h}$, `EV charging` $\le 6\text{h}$ (strictly within `00–07`, `07–17`, and `17–24` connection sessions), `Water pumps` $\le 8\text{h}$.
- **Objective**: Balances grid import tariff costs (`₹5/kWh` off-peak, `₹8/kWh` `08–17h`, `₹12/kWh` `17–22h`), peak demand reduction (`cost`, `balanced`, or `peak` mode), minimal schedule disruption, and an explicit unserved-load slack penalty.

### 4. Unsupervised Anomaly Detection (`backend/app/anomalies.py`)
- **Model**: Scikit-learn `IsolationForest` (`contamination=0.025`, trained on `24,480` historical rows).
- **Features**: Load relative to prior-24h rolling mean, step-to-step change relative to rolling mean, $\log(1 + \text{kW})$, and cyclic hour-of-day (`sin`/`cos`).
- **Behavior**: Negative decision scores trigger grouped alerts (`medium` or `high` severity when `score < -0.08`), catching injected industrial surges (`+4.2 MW` between `17:00` and `18:30`) as well as unusual demand profiles.

---

## Data Honesty & Provenance

Gridwise explicitly labels the origin of every number in the UI and API:
- **Real Historical**: UCI household meter readings (`[H]`).
- **Predicted**: LSTM, Transformer, and Seasonal Baseline demand forecasts (`[P]`).
- **Weather-Estimated**: Open-Meteo solar PV and wind generation curves (`[E]`).
- **Simulated**: City sector loads, feeder limits, tariffs, and injected surges (`[S]`).
- **Optimized**: SciPy HiGHS demand-response dispatch schedule (`[O]`).

---

## Project Structure

```text
smart-grid/
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI entrypoint, CORS, and REST endpoints
│   │   ├── simulation.py      # City load synthesis, dispatch accounting & stats
│   │   ├── optimization.py    # SciPy HiGHS sparse transport LP solver
│   │   ├── ml.py              # PyTorch LSTM/Transformer inference & registry
│   │   ├── weather.py         # Open-Meteo client & PV/wind physics models
│   │   ├── anomalies.py       # Isolation Forest anomaly detection
│   │   ├── database.py        # SQLite (WAL mode) scenarios & run history
│   │   ├── schemas.py         # Pydantic v2 request/response schemas
│   │   └── config.py          # Paths & 15-min step constants (DT = 0.25h)
│   ├── data/                  # Compressed UCI dataset, provenance & weather snapshot
│   ├── models/                # Trained .pt weights, Isolation Forest & backtest metrics
│   ├── scripts/               # Data prep, weather fetch & model training scripts
│   └── tests/test_system.py   # Backend pytest suite (11 system tests)
├── frontend/
│   ├── src/
│   │   ├── App.jsx            # Shell, navigation, scenario state & modal workflows
│   │   ├── api.js             # Fetch wrapper & Indian locale formatters
│   │   ├── components/        # Charts (Recharts), Pages & UI controls
│   │   └── world/             # Three.js / R3F 3D Blueprint Digital Twin & invariants
│   └── scripts/lint-world.mjs # Enforces deterministic 3D world rules
├── docs/                      # Architecture, data/model docs, verification & images
└── scripts/                   # Cross-platform setup, dev supervisor & test runners
```

---

## Setup & Running Locally

### Prerequisites
- **Python** `3.12.x`
- **Node.js** `20.19+` or `22+` and **npm** `10+`

### Automated Setup & Start
```bash
# 1. Create .venv, install PyTorch CPU + Python & frontend dependencies
bash scripts/setup.sh        # Windows PowerShell: .\scripts\setup.ps1

# 2. Start both FastAPI (port 8000) and Vite (port 5173)
npm run dev
```

### Manual Run (Backend & Frontend Separately)
```bash
# Terminal 1 — FastAPI backend
.venv/bin/python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload

# Terminal 2 — React / Vite frontend
npm --prefix frontend run dev -- --port 5173
```

Once running:
- **Dashboard**: `http://localhost:5173`
- **Swagger / OpenAPI Docs**: `http://localhost:8000/api/docs`

---

## Automated Verification & Tests

Run the full backend and frontend verification suite:
```bash
npm test
```
This runs:
- **Backend (`pytest`)**: Energy conservation, EV session & operating window constraints, star balance, hospital immutability, critical-first rationing, PyTorch determinism, Isolation Forest scoring, and FastAPI/SQLite endpoints.
- **Frontend (`vitest` + `lint-world.mjs`)**: Design token parity, city polygon topology validation, browser physics invariants (including negative corruption tests), site part counts, and deterministic 3D world linting.
