# Campus Ride — Smart Transport Management

Campus Ride is a full-stack university transport-management application for KIIT. It gives students a route-and-bus search experience, provides role-protected workspaces for administrators and drivers, and includes a CSV-driven allocation service for planning fleet use.

## What is in this repository?

| Directory | Purpose |
| --- | --- |
| `KIIT_BUS/` | React single-page application for student, administrator, and driver interfaces. |
| `kiitTransport/server/` | Express API, PostgreSQL access layer, JWT/cookie authentication, and API-to-ML bridge. |
| `kiitTransport/server/ml/` | FastAPI service that processes demand CSV files and runs allocation and fleet-analysis workflows. |

## Highlights

- Student-facing pickup/drop selection, route viewing, live-tracking interface, support, and complaints pages.
- Administrator dashboard for fleet, hostels, drivers, reports, route/status updates, and allocation results.
- Driver dashboard, student list, route, and profile pages.
- KIIT email validation for administrator and driver registration, with JWT stored in an HTTP-only cookie.
- PostgreSQL-backed buses, stops, routes, users, and driver information.
- CSV upload workflow that runs two allocation phases, returns a vehicle timetable, and can analyse bus counts for full coverage.

## Technology

- **Client:** React 18, Vite, React Router, Tailwind CSS, Framer Motion, Lucide React
- **API:** Node.js, Express 5, PostgreSQL (`pg`), JWT, bcrypt, Multer, CORS, dotenv
- **Allocation service:** Python, FastAPI, Uvicorn, pandas, NumPy, scikit-learn

## Prerequisites

- Node.js 18 or newer
- Python 3.10 or newer and `pip`
- A PostgreSQL database reachable by the API

## Run locally

Use three terminals from the repository root.

### 1. Start the allocation service

```bash
cd kiitTransport/server/ml
python -m venv .venv
# Windows PowerShell
.venv\\Scripts\\Activate.ps1
# macOS/Linux
# source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The service is available at `http://127.0.0.1:8000`; its health endpoint is `GET /`.

### 2. Configure and start the API

Create `kiitTransport/server/.env` (do not commit it):

```dotenv
PORT=4000
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require
JWT_SECRET=replace-with-a-long-random-secret
```

Then run:

```bash
cd kiitTransport/server
npm install
npm run start
```

The default example above serves the API at `http://localhost:4000/api`.

### 3. Configure and start the client

Create `KIIT_BUS/.env.local`:

```dotenv
VITE_API_BASE=http://localhost:4000/api
```

Then run:

```bash
cd KIIT_BUS
npm install
npm run dev
```

Vite prints the local client URL (normally `http://localhost:5173`).

## Key API routes

The API is mounted under `/api`.

| Method | Route | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register an admin or driver using a KIIT email. |
| `POST` | `/api/auth/login` | Public | Authenticate and set the session cookie. |
| `POST` | `/api/auth/logout` | Public | Clear the session cookie. |
| `GET` | `/api/me` | Authenticated | Return the authenticated user ID and role. |
| `GET` | `/api/getStops` | Public | List stops. |
| `GET` | `/api/getBusRoutes` | Public | List bus routes. |
| `POST` | `/api/getBusesForRoutes` | Public | Find active buses for a pickup/drop pair. |
| `POST` | `/api/ml/run-all` | Public | Upload demand CSV and run both allocation phases. |
| `POST` | `/api/ml/fleet-analysis` | Public | Evaluate service coverage across bus counts. |

Administrative endpoints under `/api/admin` require an authenticated user whose role is `admin`.

## Allocation input

The admin allocation screen accepts a CSV file plus bus and shuttle counts. The Python service calculates first-round assignments, reuses vehicles in a second round, and returns summaries and a sorted vehicle timetable. The fleet-analysis endpoint evaluates increasing bus counts and marks the first count that achieves full calculated coverage, when one is found.

## Repository notes

- The deployed-client origin currently listed in the API CORS configuration is `https://kiit-transport-app.vercel.app`; add any additional development or production origin in `kiitTransport/server/server.js` when needed.
- The Express API calls the local allocation service at `127.0.0.1:8000`. Start both services before using allocation features.
- This repository includes an MIT [license](LICENSE).

## License

Distributed under the [MIT License](LICENSE).
