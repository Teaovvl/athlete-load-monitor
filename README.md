# Athlete Load Monitor

A single-page web application for monitoring and predicting the training load of athletes in team sports.
It fuses **multimodal sensor data** (GPS tracker, heart-rate strap, accelerometer/IMU, and subjective session-RPE)
into one workload index, computes the **Acute:Chronic Workload Ratio (ACWR)**, raises risk alerts,
and shows a 7-day load forecast.

The project was built for *Assignment 1: Design and Implementation of a Modular Frontend Application Architecture*.
Its domain comes from the dissertation topic *"Development of Multimodal Sensor Data Fusion Models for
Assessing and Predicting Athlete Workload in Team Sports"*; the application is a prototype of the
decision-support interface for that research.

![Architecture](docs/diagrams/architecture.png)

## Screenshots

| Dashboard | Athlete profile |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Athlete](docs/screenshots/athlete.png) |
| **Sessions** | **Error state (demo mode)** |
| ![Sessions](docs/screenshots/sessions.png) | ![Error state](docs/screenshots/error-state.png) |

## Features

| Feature | What it does |
|---|---|
| **auth** | Login, session restore from a saved token, protected routes, profile editing |
| **athletes** | Squad roster with debounced search and position filter, athlete profile |
| **sessions** | Training/match history, creating a new session for selected athletes |
| **workload** | Sensor adapters (GPS, HR/TRIMP, IMU, sRPE), weighted late fusion, ACWR, team and individual charts, forecast |
| **alerts** | Risk notifications derived from ACWR and the thresholds; acknowledge/restore |
| **settings** | ACWR thresholds, fusion weights per modality, demo mode for API errors |

## Technology stack

- **React 18 + TypeScript** (strict mode)
- **Redux Toolkit**: slices, `createAsyncThunk`, entity adapters, memoised selectors, listener middleware
- **React Router 6**: protected and lazy-loaded routes
- **Mock Service Worker (MSW)**: a mock REST API that intercepts real `fetch` calls in the browser
- **Recharts**: data visualisation
- **Vite**: dev server and build; **Vitest**: unit tests; **ESLint**: linting and architectural import rules

## Getting started

Requirements: **Node.js 18 or newer** and npm.

```bash
git clone https://github.com/Teaovvl/athlete-load-monitor.git
cd athlete-load-monitor
npm install
npm run dev
```

Open http://localhost:5173 and sign in with the demo account (the fields are pre-filled):

| Email | Password | Role |
|---|---|---|
| coach@team.io | coach123 | coach |
| scientist@team.io | science123 | sport scientist |

Other commands:

```bash
npm test          # unit tests (ACWR, adapters, fusion)
npm run lint      # ESLint, including the feature-boundary rule
npm run build     # type check + production build into dist/
npm run preview   # serve the production build
```

## Demo scenario (for the defence)

1. **Dashboard**: KPIs, team load/ACWR chart, alerts and the per-athlete table sorted by ACWR.
2. Open an athlete in the alerts list: modality breakdown, fused load with acute/chronic averages and a 7-day forecast, ACWR over the risk zones.
3. **Sessions**: add a high-intensity session for one athlete. The dashboard, the athlete's ACWR and the alerts bell update automatically.
4. **Settings → ACWR thresholds**: change "Elevated risk above". The alert counter in the header changes instantly.
5. **Settings → Fusion weights**: move a slider. All fused loads and ACWR values are recalculated.
6. **Settings → Demo mode → Simulate API errors**: every data request fails with HTTP 500, and each block shows its error state with a *Retry* button. Turn it off to recover.

## Mock API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | returns a token and the user |
| GET / PUT | `/api/auth/me` | current user / update display name |
| GET | `/api/athletes` | squad roster |
| GET / POST | `/api/sessions` | session history / create a session (generates sensor data) |
| GET | `/api/sensor-data` | raw multimodal records, each modality in its native format |
| GET | `/api/athletes/:id/forecast` | 7-day forecast (EWMA baseline, placeholder for the research model) |

The data is generated deterministically for 16 athletes over 6 weeks, with built-in scenarios
(load spike, reduced load, return from injury). It is kept in memory, so a page reload restores the initial data set.
Every request has a 400–900 ms latency so that loading states are visible.

## Project structure

```
src/
├── app/          # store, listener middleware, router, layout, global styles
├── pages/        # route pages: composition of feature containers only
├── features/     # independent functional modules
│   ├── auth/
│   ├── athletes/
│   ├── sessions/
│   ├── workload/ # adapters, fusion, ACWR, charts
│   ├── alerts/
│   └── settings/
├── shared/       # reusable UI, hooks, pure functions, types
├── core/         # HTTP client, domain types, storage
└── mocks/        # mock REST API (MSW) and data generator
```

Every feature has the same inner structure:

```
features/<name>/
├── api/          # data access: REST calls of this feature
├── model/        # Redux slice, thunks, selectors (business logic)
├── containers/   # connect the store to presenters (Container pattern)
├── components/   # pure presentational components (Presenter pattern)
├── hooks/        # feature hooks, e.g. useAthletes()
├── lib/          # pure domain functions (workload only)
└── index.ts      # public API: the only entry point for other modules
```

A detailed description is in [docs/architecture.md](docs/architecture.md).

## Documentation

- Technical report (in Russian): [`docs/Технический_отчет.docx`](docs/Технический_отчет.docx)
- Project structure: [`docs/architecture.md`](docs/architecture.md)
- Architecture diagrams: [`docs/diagrams/`](docs/diagrams/)
