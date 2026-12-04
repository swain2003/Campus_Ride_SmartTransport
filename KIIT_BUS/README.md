# KIIT Transit Web Client

`KIIT_BUS` is the React single-page client for the Campus Ride Smart Transport system. It contains separate experiences for students, administrators, and drivers, and communicates with the Express API through the `VITE_API_BASE` environment variable.

## Included experiences

### Student portal

| Route | Screen | Current behavior |
| --- | --- | --- |
| `/` | Route selection | Fetches stops and bus routes, then searches buses for a selected pickup and drop. |
| `/live-tracking` | Live tracking | Provides a map-style interface, bus list, route-stop view, and responsive mobile list panel. The displayed bus locations are currently in-component sample data. |
| `/routes` | Routes | Shows available routes. |
| `/support` | Support | Provides support and help content. |
| `/complaints` | Complaints | Provides a complaint-submission interface. |

### Administrator portal

| Route | Screen |
| --- | --- |
| `/admin/login` | Administrator sign-in |
| `/admin` | Dashboard and fleet-status overview |
| `/admin/vehicles` | Vehicle status and route management |
| `/admin/hostels` | Hostel-related allocation view |
| `/admin/drivers` | Driver management |
| `/admin/reports` | Reports view |
| `/admin/live-map` | Live-map view |
| `/admin/ml` | CSV-driven transport allocation and fleet-size analysis |

The administrator routes are protected by `AdminGuard`, which asks the API for the current signed-in user.

### Driver portal

| Route | Screen |
| --- | --- |
| `/driver` | Driver dashboard |
| `/driver/students` | Student list |
| `/driver/route` | Route details |
| `/driver/profile` | Driver profile |

The driver portal uses its own mobile-first layout and bottom navigation.

## Features

- Responsive desktop and mobile navigation for the student experience.
- Pickup/drop bus search backed by the transport API.
- Admin fleet status, vehicle route/status actions, driver management, reports, and live-map views.
- Allocation workspace: upload a CSV, supply bus/shuttle counts, run a two-phase simulation, review allocation results, analyse fleet size, and export the generated vehicle timetable as CSV.
- Client-side persistence of the latest allocation result in `sessionStorage` for the current browser session.
- React Router route-based organisation, reusable UI components, Tailwind styling, Lucide icons, and Framer Motion transitions.

## Project layout

```text
KIIT_BUS/
├── public/
│   └── kiitTransportLogo.svg
├── src/
│   ├── apiBase.js              # Reads VITE_API_BASE
│   ├── App.jsx                 # Student, admin, and driver routes
│   ├── components/             # Shared navigation, footer, stat cards, UI primitives
│   ├── pages/                  # Student screens
│   ├── admin/                  # Administrator screens and access guard
│   ├── driver/                 # Driver layout, pages, and components
│   └── utils/                  # Client-side allocation helpers
├── index.html
├── vite.config.js
├── tailwind.config.js
└── package.json
```

## Technology

- React 18
- Vite 5
- React Router 6
- Tailwind CSS 3, PostCSS, and Autoprefixer
- Framer Motion
- Lucide React
- Capacitor packages for Android integration

## Prerequisites

- Node.js 18 or newer
- A running Campus Ride API. See the root README and `kiitTransport/README.md` for API, database, and Python allocation-service setup.

## Configure the API

Create `.env.local` in this directory:

```dotenv
VITE_API_BASE=http://localhost:4000/api
```

`VITE_API_BASE` must include the API prefix. For example, the route-selection screen requests `${VITE_API_BASE}/getStops`, and the allocation screen requests `${VITE_API_BASE}/ml/run-all`.

For cookie-based admin authentication in local development, start the API with a CORS origin that includes the Vite URL (the server currently permits `http://localhost:5173` and `http://localhost:3000`).

## Run locally

```bash
npm install
npm run dev
```

Vite prints the local URL, normally `http://localhost:5173`.

## Build and preview

```bash
npm run build
npm run preview
```

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Create a production build. |
| `npm run preview` | Preview the production build locally. |

## API touchpoints

The client uses the following API capabilities:

| Area | API routes used |
| --- | --- |
| Route selection | `GET /getStops`, `GET /getBusRoutes`, `POST /getBusesForRoutes`, `POST /getBusesForRoutesAll` |
| Authentication | `POST /auth/login`, `POST /auth/logout`, `GET /me` |
| Administration | `/admin/getDriverDetails`, `/admin/getTotalActiveIdleMaintenanceBuses`, `/admin/updateBusStatus`, `/admin/updateBusRoute`, `/admin/syncFleetStatus` |
| Allocation | `POST /ml/run-all`, `POST /ml/fleet-analysis` |

All paths in the table are relative to `VITE_API_BASE`.

## Notes for contributors

- Keep secrets and deployment URLs out of committed `.env` files.
- Student live-tracking data is not yet wired to a live map/GPS provider; do not describe it as real-time GPS tracking until that integration is added.
- The app does not currently define a test script in `package.json`. Run a production build after UI changes to catch compile-time issues.

## License

This client is part of Campus Ride and is distributed under the repository’s [MIT License](../LICENSE).
