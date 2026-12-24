<div align="center">

# 📈 QuantMind Alpha

**Financial time-series forecasting dashboard • Bi-LSTM research • Interactive prediction visualizations**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Recharts](https://img.shields.io/badge/Charts-Recharts-22B5BF)
![FastAPI](https://img.shields.io/badge/Backend_API-FastAPI-009688)

[Live demo](https://stock-pred-lstm.vercel.app) · [Architecture](#architecture) · [Getting started](#getting-started)

</div>

## Overview

QuantMind Alpha is an interactive financial forecasting terminal for exploring historical market data, multi-day model predictions and technical indicators. It is the frontend of a broader sequence-modeling project investigating how Bidirectional LSTM models behave on noisy, non-stationary financial time series.

The project is an experiment in ML inference integration and data visualization — not an automated trading system. This repository contains the Next.js dashboard and its API contracts; the Python training pipeline, model weights and FastAPI server are maintained outside this repository.

## Core features

- Ticker-based lookup with loading and error states.
- Historical prices (60-day request) and a configurable **1–7 day forecast horizon**.
- Distinct historical and predicted series with optional upper/lower forecast bands.
- RSI (14 periods) and MACD (12/26 EMA difference) calculated from historical price data in the client.
- Summary dashboard displaying current and forecast prices, model-provided signals, volatility and indicator values.
- Hypothetical outcome simulator driven by the selected forecast's percentage change.
- Educational indicator reference page.

## Architecture

```mermaid
flowchart LR
    User["Ticker and forecast horizon"] --> UI["Next.js dashboard"]
    UI -->|"GET /api/prediction"| Service["External inference API"]
    UI -->|"GET /api/price/history"| Service
    UI -->|"GET /api/price/forecast"| Service
    Service -->|JSON| UI
    UI --> Charts["Historical / forecast series and RSI / MACD"]
    UI --> HUD["Forecast summary"]
    UI --> Sim["Hypothetical outcome simulator"]
```

The frontend requests prediction metadata and a synchronized historical/forecast series. Derived chart indicators run locally, keeping the presentation layer separate from external model inference.

## ML research context

The broader project is documented as a Bi-LSTM forecasting pipeline using historical market observations, feature scaling, sliding-window sequences and temporal splits. A bidirectional recurrent network can encode both directions within an observed input window; both directions must remain restricted to information available at prediction time to avoid leakage.

```text
Historical observations → engineered features → scaling and sequences
    → Bi-LSTM training and temporal evaluation → saved model → inference API
```

The UI does not train or execute the model. The existing project documentation describes TensorFlow/Keras, FastAPI, historical market data, and evaluation with MSE, MAE and directional accuracy. The training artifacts, evaluation tables and backend implementation are not checked into this repository, so this README does not report numerical model performance or claim baseline outperformance.

## Frontend engineering

| Component | Responsibility |
| --- | --- |
| [Dashboard](app/page.tsx) | Fetches the prediction payload and manages ticker, loading, errors and forecast horizon |
| [Price chart](components/price-chart.tsx) | Fetches historical and forecast series; aligns timeline and computes RSI/MACD |
| [Heads-up display](components/heads-up-display.tsx) | Displays forecast endpoint and market/model indicators |
| [Hypothetical simulator](components/profit-simulator.tsx) | Calculates scenario value using model-predicted change |
| [Indicator reference](app/metric-info/page.tsx) | Explains indicator definitions and model signal interpretation |

### API contract

The external API base URL is configured using `NEXT_PUBLIC_API_URL`.

| Method | Path | Expected data |
| --- | --- | --- |
| GET | `/api/prediction?ticker=...` | Current/target price, predicted change, signal, RSI, MACD, volatility, forecastData |
| GET | `/api/price/history?ticker=...&days=60` | Dated historical price records |
| GET | `/api/price/forecast?ticker=...&days=3` | Dated forecasts with price, lower and upper values |

The dashboard expects `forecastData` entries containing `day`, `price` and `changePct`. Forecast chart entries include `date`, `price`, `lower` and `upper`.

The simulator uses a simple scenario calculation:

```text
projected value = hypothetical initial amount × (1 + predicted change / 100)
```

It does not incorporate fees, slippage, taxes, liquidity, calibration or live execution.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript |
| Visualization | Recharts |
| Styling | Tailwind CSS, Radix UI |
| Model service (external) | FastAPI, Python, TensorFlow/Keras and Bi-LSTM, as documented by the project |

## Getting started

Prerequisites: Node.js compatible with Next.js 16 and access to an inference API implementing the routes above.

```bash
git clone https://github.com/AnuragG-007/LSTM-financial-dashboard-build.git
cd LSTM-financial-dashboard-build
npm install
```

Create `.env.local` with the configured backend URL:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8000
```

```bash
npm run dev
```

Open `http://localhost:3000`. A production build can be created with `npm run build`.

The UI alone does not serve forecasts. Start or connect a compatible inference backend first.

## Repository structure

```text
app/
├── page.tsx                 # Interactive dashboard
├── metric-info/page.tsx     # Indicator explanations
├── loading.tsx
└── layout.tsx
components/
├── search-bar.tsx
├── heads-up-display.tsx
├── price-chart.tsx
├── profit-simulator.tsx
└── ui/
package.json
```

## Limitations and future work

- Financial data is noisy and non-stationary; historical patterns do not imply future returns.
- Forecast bands are backend-provided and are not necessarily statistically calibrated confidence intervals.
- Publish the training and inference code, temporal splits, baseline results and reproducible evaluation metrics.
- Validate RSI/MACD against reference implementations and handle short or missing price histories.
- Add API contract tests and robust handling of provider limits and stale data.

**Disclaimer:** This is an educational and research project. Forecasts and model-generated labels are not investment or trading recommendations.

