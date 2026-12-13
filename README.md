# RoadVision

**Report road damage with a photo, let a YOLOv8 model flag potholes and cracks, and track every repair through a visible status trail.**

Citizens file reports (photo, map location, damage type, severity). The road authority verifies them, assigns a crew, and closes them out, and every step is logged. The dashboards, alerts and analytics are computed from those reports. Nothing on screen is hardcoded.

**Live demo:** https://s-harshni.github.io/RoadVision-AI/ (browser-only demo mode, explained below)

![Authority overview](docs/screenshots/authority-overview-desktop.png)

| Citizen overview | Report form | Work queue (mobile) |
|---|---|---|
| ![](docs/screenshots/citizen-overview-desktop.png) | ![](docs/screenshots/report-desktop.png) | <img src="docs/screenshots/queue-mobile.png" alt="Work queue on a phone" width="260"> |

## Features

- **Photo reports with location.** Pin the spot on the map or use your device location. Photos are size-checked, re-encoded and stripped of EXIF (including GPS tags) before storage.
- **Damage detection.** A YOLOv8 model finds five classes: pothole, alligator crack, longitudinal crack, transverse crack and other surface damage. It runs on the API (onnxruntime) or fully in the browser (onnxruntime-web). It *suggests* a type and severity. The reporter decides.
- **Live camera detection** at about one frame per second.
- **Status workflow** `reported → verified → in progress → resolved` (or `rejected`), with the allowed transitions enforced server-side, crew assignment, notes and a timestamped history. Citizens can withdraw a report until someone acts on it.
- **Two roles.** *Citizen*: report, follow your reports, city map, safer route. *Road authority*: work queue in priority order, alerts, analytics, status changes. Authority sign-up needs an invite code.
- **Derived alerts:** reports past their target time (critical 2 days, severe 5, moderate 14, minor 30), new critical damage, and clusters of 3+ open reports in the same ~1 km cell.
- **Safer route.** Fetches candidate driving routes from the public OSRM router, plus two detours around the worst hazard, then ranks them by the open reports within 40 m (weighted by severity). It never suggests a route more than 60% slower than the fastest.
- Dark and light themes, keyboard and screen-reader friendly, responsive from 375 px up, reduced-motion aware.

## Two ways to run it

| | API mode | Demo mode (GitHub Pages) |
|---|---|---|
| Selected by | `VITE_API_URL` set at build time | `VITE_API_URL` empty |
| Data | FastAPI + SQLite/Postgres | `localStorage` in your browser |
| Accounts | bcrypt hashes + JWT | PBKDF2 hashes, browser session (a convenience, not a security boundary) |
| Detection | onnxruntime on the server | onnxruntime-web in the browser (about 27 MB download on first use) |

Both modes implement the same calls (`src/api/http.js` and `src/api/demoStore.js`) and seed the same 24 demo reports in Chennai (`backend/app/seed_reports.json`). **These are made-up demo records, not real incidents.** Demo accounts: `citizen@example.com` and `authority@example.com`, password `roadvision-demo`.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[React 19 + Vite UI] --> SEL{VITE_API_URL?}
    SEL -- no --> DEMO[demoStore.js<br/>localStorage + stats.js]
    DEMO --> ORTW[onnxruntime-web<br/>road-damage.onnx]
    UI --> OSRM[(OSRM public router)]
    UI --> OSM[(OpenStreetMap tiles)]
  end
  SEL -- yes --> API
  subgraph API[FastAPI]
    AUTH[/api/auth: bcrypt + JWT/] --> DB[(SQLModel<br/>SQLite or Postgres)]
    REP[/api/reports: upload checks, workflow/] --> DB
    STATS[/api/stats: summary, alerts/] --> DB
    DET[/api/detect/] --> ORT[onnxruntime<br/>road-damage.onnx]
    REP --> ORT
  end
```

The stats/alerts rules (`backend/app/stats.py` and `src/lib/stats.js`) and the YOLO post-processing (`backend/app/detector.py` and `src/lib/yolo.js`) each exist in Python and JavaScript. Shared fixtures in `backend/tests/fixtures/` are asserted by **both** pytest and Vitest, so the two implementations cannot drift apart unnoticed.

## Stack

React 19, Vite 7, React Router 7, React-Leaflet, Recharts, lucide icons, onnxruntime-web · FastAPI, SQLModel, PyJWT, bcrypt, Pillow, onnxruntime · Vitest, Playwright, pytest, ruff · GitHub Actions, GitHub Pages, Render blueprint.

## Run locally

```bash
# API (Python 3.11)
cd backend
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
export CORS_ORIGINS=http://localhost:5173   # see backend/.env.example for every variable
uvicorn main:app --reload --port 8000       # docs at http://localhost:8000/docs

# Frontend (Node 20+), in another terminal
npm install
VITE_API_URL=http://localhost:8000 VITE_SHOW_DEMO_LOGIN=true npm run dev
# or omit VITE_API_URL for the browser-only demo
```

Open http://localhost:5173/RoadVision-AI/.

### Environment variables

`backend/.env.example` lists them all. The important ones:

- `APP_ENV=production` requires `SECRET_KEY` (32+ characters) and disables `/docs`.
- `DATABASE_URL` defaults to SQLite.
- `CORS_ORIGINS` is an explicit comma-separated list (no wildcard, no credentials).
- `MAX_UPLOAD_MB` defaults to 6.
- `SEED_DEMO` and `DEMO_PASSWORD` control the demo data.
- `AUTHORITY_INVITE_CODE`: leave it empty to disable authority self-registration.

Frontend: `.env.example`.

## API

| Method | Path | Who | |
|---|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | anyone | returns a JWT; rate limited |
| GET | `/api/auth/me` | signed in | |
| GET | `/api/reports?status=&severity=&open=&mine=` | anyone (`mine` needs sign-in) | reporter identity is never exposed |
| POST | `/api/reports` (multipart: `photo`, `lat`, `lng`, `severity`, `damage_type`, `address`, `description`) | signed in | JPEG/PNG/WebP, size-capped |
| GET | `/api/reports/{id}`, `/api/reports/{id}/photo` | anyone | includes status history |
| PATCH | `/api/reports/{id}/status` | authority | 409 on an illegal transition |
| DELETE | `/api/reports/{id}` | reporter, while still `reported` | |
| GET | `/api/stats/summary` · `/api/stats/me` · `/api/stats/alerts` | anyone · signed in · authority | |
| POST | `/api/detect` (multipart `file`) | anyone, rate limited | nothing is stored |
| GET | `/api/health` | anyone | |

## Tests

```bash
cd backend && pytest && ruff check .     # 34 API tests: auth, roles, uploads, workflow, stats and YOLO parity
npm run lint && npm test                 # 20 Vitest tests: stats/YOLO parity, workflow, routing, demo store
npm run test:e2e                         # 8 Playwright journeys against the demo build
E2E_API_URL=http://localhost:8108 npm run test:e2e   # same journeys against a running API (demo reset skipped)
```

CI (`.github/workflows/ci.yml`) runs lint, pytest, Vitest, the build and Playwright on every push and PR.

## Deploy

- **Frontend:** `.github/workflows/pages.yml` builds the demo-mode site and publishes it to GitHub Pages on every push to `main`.
- **API:** `render.yaml` is a ready Render blueprint (free plan; no PyTorch needed). It is **not deployed**. Free Render instances have no persistent disk, so SQLite data resets on redeploy. Point `DATABASE_URL` at a hosted Postgres (and add `psycopg[binary]`) for durable data. Then build the frontend with `VITE_API_URL` set to the API URL.

## Model and credits

- **Weights are third-party.** They come from [`ozair23/yolov8-road-damage-detector`](https://huggingface.co/ozair23/yolov8-road-damage-detector) on Hugging Face (revision `22f923c`). Its `data.yaml` points at the [RDD2022](https://github.com/sekilab/RoadDamageDetector) dataset. This project did not train them and has not measured their accuracy. That repository declares no licence. The exported model's metadata carries Ultralytics' AGPL-3.0 notice. `backend/tools/export_onnx.py` downloads the pinned file, checks its hash and exports `backend/models/road-damage.onnx`.
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) (AGPL-3.0, used only for the export) · [ONNX Runtime](https://onnxruntime.ai) (MIT).
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors · routing by the [OSRM](https://project-osrm.org) public demo server, which has a fair-use policy and no uptime guarantee.
- `yolov8_webcam_detection/` is a separate desktop script for generic COCO object detection from a webcam. The app does not use it.

## Limitations

- Model accuracy on your roads is unverified. Treat detections as hints.
- Demo mode keeps data in one browser only. Clearing site data erases it. Browser storage limits the number of photo reports (photos are downscaled to 1600 px).
- The rate limiter is in-memory, per process.
- Safer routing depends on the public OSRM demo server and only considers reports already in the system.
- There is no email verification or password reset.

## Licence

AGPL-3.0 (see `LICENSE`), matching the Ultralytics licence attached to the model weights. © S Harshni.
