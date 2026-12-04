# kiitTransport backend

This directory contains the server-side pieces of Campus Ride: an Express API in `server/` and a FastAPI allocation service in `server/ml/`. The React client lives in the sibling `KIIT_BUS/` directory.

## Responsibilities

- Authenticate administrators and drivers with KIIT email validation, bcrypt password hashing, JWTs, and HTTP-only cookies.
- Read and update transport data through PostgreSQL.
- Expose public stop, route, and bus-search endpoints.
- Provide administrator-only fleet, route, and driver operations.
- Accept demand CSV uploads and forward allocation requests to the local Python service.
- Store the latest allocation in API process memory so administrator screens can retrieve it during that server session.

## Layout

```text
kiitTransport/
└── server/
    ├── server.js              # Express application and route mounting
    ├── controllers/           # Auth, public, admin, and ML request handlers
    ├── routes/                # HTTP route definitions
    ├── middleware/            # JWT cookie authentication middleware
    ├── queries/               # PostgreSQL queries
    ├── utils/                 # Database pool, allocation state, fleet syncing
    └── ml/
        ├── app/main.py        # FastAPI app and allocation endpoints
        ├── app/               # Two-phase allocation implementation
        ├── data/              # Included data files
        └── requirements.txt   # Python dependencies
```

## Requirements

- Node.js 18+
- Python 3.10+
- PostgreSQL database

## Configuration

Create `server/.env` locally:

```dotenv
PORT=4000
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require
JWT_SECRET=replace-with-a-long-random-secret
```

`DATABASE_URL` is consumed by `server/utils/db.js`. `JWT_SECRET` signs and verifies login tokens. Keep this file private; it is not a source-controlled configuration template.

## Start the services

Open two terminals.

### API

```bash
cd server
npm install
npm run start
```

For concurrent API and ML startup, the package also defines:

```bash
npm run dev
```

That command uses `nodemon` and runs `npm run start:ml`; install the Python dependencies first.

### Allocation service

```bash
cd server/ml
python -m venv .venv
# Windows PowerShell
.venv\\Scripts\\Activate.ps1
# macOS/Linux
# source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The service responds to `GET http://127.0.0.1:8000/` and exposes the allocation routes below. The Express ML controller expects it at `http://127.0.0.1:8000`.

## HTTP API

All Express routes below are prefixed with `/api`.

### Authentication

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/auth/register` | Register an `admin` or `driver`; `email` must end in `@kiit.ac.in`. |
| `POST` | `/auth/login` | Sign in with email or phone plus password. |
| `POST` | `/auth/logout` | Clear the auth cookie. |
| `GET` | `/me` | Return the signed-in user's ID and role. |

### Public transport data

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/getBusRoutes` | Return configured bus routes. |
| `GET` | `/getStops` | Return stops. |
| `POST` | `/getBusesForRoutes` | Return active buses for `pickupId` and `dropId`. |
| `POST` | `/getBusesForRoutesAll` | Return buses for the pair without the active-status filter. |

### Administration

Every route in this group requires a valid cookie and an `admin` role.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/admin/getDriverDetails` | Retrieve driver details. |
| `GET` | `/admin/getTotalActiveIdleMaintenanceBuses` | Retrieve fleet-status counts. |
| `GET` | `/admin/getCurrentAllocation` | Retrieve the latest in-memory allocation result. |
| `PATCH` | `/admin/updateBusStatus` | Change a bus status to `active`, `idle`, or `maintenance`. |
| `PATCH` | `/admin/updateBusRoute` | Update a bus route using two stop IDs. |
| `POST` | `/admin/syncFleetStatus` | Sync DB fleet status from an ML bus count. |

### Allocation bridge

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/ml/phase1` | Send a CSV plus `buses` and `shuttles` to the first phase. |
| `POST` | `/ml/phase2` | Run the second phase. |
| `POST` | `/ml/run-all` | Run both phases, retain the result, and try to synchronize fleet status. |

`/ml/phase1` and `/ml/run-all` use `multipart/form-data` and require a `file` field. The uploaded file is held in memory by Multer before forwarding to FastAPI.

## FastAPI allocation service

The Python service offers:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Health/status response. |
| `POST` | `/api/ml/run-all` | Run first- and second-round allocation using `file`, `buses`, and `shuttles`. |
| `POST` | `/api/ml/fleet-analysis` | Test increasing bus counts using `file` and `shuttles`. |

The allocation workflow processes demand data from the uploaded CSV, builds a first-round assignment, reassigns vehicles in a second round, and returns summaries plus a vehicle timetable. The fleet-analysis workflow reports calculated served/remaining demand for each tested bus count.

## Client integration

The frontend reads `VITE_API_BASE`. For the local configuration above, set this in `KIIT_BUS/.env.local`:

```dotenv
VITE_API_BASE=http://localhost:4000/api
```

The API enables CORS for local Vite ports `5173` and `3000`, plus the project’s configured Vercel origin. Add any other client origin to `server/server.js` before deploying.

## Scripts

From `server/`:

| Command | Purpose |
| --- | --- |
| `npm run start` | Start Express with Node.js. |
| `npm run start:ml` | Start FastAPI from the `ml` directory on port 8000. |
| `npm run dev` | Run Express with nodemon and start the ML service concurrently. |

There is currently no automated test script; `npm test` exits with the package placeholder message.
