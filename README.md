# PulseWatch — Full-Stack MERN API & Service Uptime and Latency Monitor

**PulseWatch** is a full-stack API & Service Uptime and Latency Monitor built with **MongoDB, Express.js, React.js, and Node.js (MERN)**. It solves the practical challenge of monitoring distributed HTTP/HTTPS microservices from a reliable backend vantage point—measuring true network latency without browser CORS restrictions, visualizing historical performance trends, and automatically logging and resolving downtime incidents.

---

## Features and Functionality

* **Monitor Management (Full CRUD):** Register HTTP/HTTPS service endpoints with custom display names, URLs, HTTP methods (`GET`, `POST`, `HEAD`, `PUT`), expected status codes, and timeout thresholds (`ms`). Edit thresholds, pause/resume active checks, or delete monitors cleanly.
* **Active Server-Side Health Check Engine:** Trigger on-demand single-endpoint pings (**Check Now**), concurrent batch sweeps (**Check All**), or automated periodic background sweeps from Node.js using native `fetch()`, `AbortController` timeouts, and high-resolution `performance.now()` timing.
* **Latency & Uptime Analytics:** Track global and per-service uptime percentages, average response latency (`ms`), real-time SVG latency sparkline trends, and 30-check status history bars.
* **Automated Incident Lifecycle Tracking:** When a health check fails (status code mismatch, network failure, or request timeout), PulseWatch automatically opens an `OPEN` incident record in MongoDB; when a subsequent check succeeds, it transitions the incident to `RESOLVED` and computes exact downtime duration.
* **Multi-Theme Responsive Dashboard:** Switch seamlessly across four high-contrast UI palettes (*Midnight Cyan*, *Obsidian Ember*, *Forest Emerald*, and *Crisp Daylight*) with live 15-second dashboard auto-refresh.

---

## Technologies Used

* **Frontend:** React.js (v18), Vite, Tailwind CSS, Lucide React Icons
* **Backend:** Node.js (v18+), Express.js, RESTful API Architecture, Native `fetch` & `perf_hooks` (`performance.now()`)
* **Database:** MongoDB, Mongoose ODM (with compound indexes and 7-day TTL auto-expiration on time-series check logs)
* **Testing & Tooling:** Node.js Native Test Runner (`node:assert/strict`), `mongodb-memory-server` (zero-config local DB option), Git & GitHub

---

## Application Architecture

PulseWatch separates the React observability client from the Express/MongoDB health-probing backend so all HTTP checks originate from the server rather than the user's browser:

```text
pulsewatch-mern/
├── README.md                             # Project documentation & GitHub submission guide
├── Screenshot 2026-12-15 201246.png      # Live Uptime & Latency Dashboard (Dark Mode)
├── Screenshot 2026-12-15 201419.png      # Crisp Daylight Light Mode Theme
├── Screenshot 2026-12-15 201433.png      # Register New Endpoint Modal
├── package.json                          # Root workspace helper scripts
├── server/                               # Node.js + Express + MongoDB Backend
│   ├── package.json
│   ├── .env.example                      # Environment variable template
│   ├── server.js                         # Express app, CORS config, demo seeder & 60s sweep scheduler
│   ├── config/
│   │   └── db.js                         # MongoDB connection handler
│   ├── models/
│   │   ├── Monitor.js                    # Endpoint config, validation rules & cached metrics
│   │   ├── CheckResult.js                # Time-series latency & status logs (TTL indexed)
│   │   └── Incident.js                   # Automated downtime tracking & duration calculation
│   ├── services/
│   │   └── healthCheckService.js         # Probe engine (performance.now + AbortController + Incident sync)
│   ├── controllers/
│   │   ├── monitorController.js          # CRUD, pause/resume, single check & batch sweep handlers
│   │   └── incidentController.js         # Incident feed & manual resolution endpoints
│   ├── routes/
│   │   ├── monitorRoutes.js
│   │   └── incidentRoutes.js
│   ├── middleware/
│   │   └── errorHandler.js               # Centralized Mongoose validation & error formatting
│   └── tests/
│       └── api.smoke.test.js             # End-to-end API & incident lifecycle verification tests
└── client/                               # React.js + Vite + Tailwind CSS Frontend
    ├── package.json
    ├── index.html
    ├── vite.config.js                    # Dev server with /api proxy to http://localhost:5000
    ├── tailwind.config.js
    └── src/
        ├── main.jsx
        ├── index.css
        ├── App.jsx                       # Dashboard state, polling & multi-theme switcher
        ├── services/
        │   └── api.js                    # Frontend API client wrapper
        └── components/
            ├── Navbar.jsx                # Top bar with theme switcher & Check All sweep button
            ├── StatsOverview.jsx         # Global Uptime %, Avg Latency, Active Monitors & Open Incidents
            ├── MonitorCard.jsx           # Latency sparkline, 30-check bar & endpoint controls
            ├── MonitorModal.jsx          # Create / Edit endpoint modal with form validation
            └── IncidentFeed.jsx          # Open & resolved incident timeline
```

---

## Setup and Installation Instructions

### Prerequisites

* **Node.js** v18.0 or higher (includes native `fetch`, `AbortController`, and `performance.now()`)
* **MongoDB** running locally (`mongodb://127.0.0.1:27017/pulsewatch`), a **MongoDB Atlas** cloud URI, or `mongodb-memory-server` for zero-setup local testing

### 1. Clone the Repository

```bash
git clone https://github.com/<gopikishore3709g>/pulsewatch-mern.git
cd pulsewatch-mern
```

### 2. Install Backend Dependencies & Configure Environment

```bash
cd server
cp .env.example .env
npm install
```

*(On Windows Command Prompt, use `copy .env.example .env` instead of `cp`.)*

Open `server/.env` and configure your database connection:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/pulsewatch
CLIENT_URL=http://localhost:5173
AUTO_SWEEP_INTERVAL_MS=60000
SEED_DEMO_DATA=true
```

### 3. Install Frontend Dependencies

```bash
cd ../client
npm install
```

---

## Instructions to Run the Application

Open **two terminal windows** (or split terminals in VS Code):

### Terminal 1 — Start the Express & MongoDB Backend

```bash
cd pulsewatch-mern\server
npm run dev
```

* **Expected Output:** `[MongoDB] Connected` and `[Server] PulseWatch API running on http://localhost:5000` (automatically seeds 3 starter endpoints on first boot).

### Terminal 2 — Start the React Vite Frontend

```bash
cd pulsewatch-mern\client
npm install
npm run dev
```

* **Expected Output:** `Local: http://localhost:5173/` — open this URL in your browser.

### Optional — Run the Automated API & Incident Smoke Tests

With the backend server running on port `5000`, execute:

```bash
cd server
npm test
```

This validates `/api/health`, URL validation, automated `OPEN` incident creation upon a `503` failure, automatic `RESOLVED` transition upon recovery, pause/resume toggling, and cleanup.

---

## Short Demonstration

### 1. Live Uptime & Latency Dashboard (Midnight Cyan Theme)

![PulseWatch Live Dashboard] *Displays global uptime SLA (`100.00%`), average backend latency measured via `performance.now()`, SVG latency sparklines, 30-check history bars, and the Automated Incident Log.*


### 2. Multi-Theme Support — Crisp Daylight Light Mode

![PulseWatch Crisp Daylight Theme] *Demonstrates the high-contrast Crisp Daylight light theme switched via the header palette selector, showing real-time endpoint cards and health-check status bars.*

### 3. Register New Endpoint Modal

![Register New Endpoint Modal] *Developers register new HTTP/HTTPS endpoints with custom service names, target URLs, HTTP methods (`GET`, `POST`, `HEAD`, `PUT`), expected status codes (`200`), and timeout thresholds (`5000ms`).*

### Short End-to-End Demo Flow

1. Launch the dashboard at `http://localhost:5173` and click **Check All** to run a concurrent backend sweep across all active services (`GitHub Public API`, `JSONPlaceholder Posts`, and `HTTPBin Status 200`).
2. Click **+ Add Endpoint**, enter `https://httpbin.org/status/503` with expected status `200`, and click **Create & Ping**—observe the monitor immediately mark as `DOWN` and log an `OPEN` incident in the **Automated Incident Log**.
3. Edit the monitor's expected status to `503` and click the **Ping Now** (lightning) icon—observe the monitor recover to `UP` and the incident automatically transition to `RESOLVED` with its calculated downtime duration.

---

## AI Development Experience — Using Code0

During the development of **PulseWatch**, **Code0** served as an AI pair-programmer and architectural assistant inside VS Code. Rather than manually writing repetitive boilerplate from scratch, I used Code0 iteratively to scaffold the full-stack MERN directory structure, implement accurate server-side timing and incident state transitions, refine the React dashboard UI, and troubleshoot local environment issues in real time.

### Specific Tasks Completed with Code0

1. **Full-Stack MERN Scaffolding & Database Schema Design:** Used Code0 to generate the modular `server/` and `client/` folder architecture along with Mongoose schemas (`Monitor`, `CheckResult`, and `Incident`), including URL regex validation, compound indexing (`{ monitorId: 1, checkedAt: -1 }`), and a 7-day TTL index for automatic log cleanup.
2. **Server-Side Health Probe & Automated Incident Lifecycle Logic:** Collaborated with Code0 to build `healthCheckService.js` using Node.js `fetch()`, `AbortController` timeout enforcement, and `performance.now()` latency measurement, coupled with state-transition logic that opens incidents on failure and computes exact `durationMs` upon recovery.
3. **Interactive React Dashboard & Multi-Theme UI System:** Used Code0 to build modular React components (`StatsOverview`, `MonitorCard`, `MonitorModal`, and `IncidentFeed`) featuring custom SVG latency sparklines, 30-check history bars, and a 4-palette theme switcher persisted in `localStorage`.
4. **End-to-End API Integration & Smoke Testing:** Generated `server/tests/api.smoke.test.js` using Node's built-in `node:assert/strict` module to verify input validation, `DOWN` incident creation, recovery auto-resolution, pause/resume toggles, and cascading record deletion.
5. **Local Environment Debugging & Fallback Database Setup:** Used Code0 directly in the VS Code workflow to diagnose `ENOENT` path issues, resolve Windows MongoDB service connection errors (`ECONNREFUSED`) and port conflicts (`EADDRINUSE`), and configure `mongodb-memory-server` as a zero-setup local database fallback.
