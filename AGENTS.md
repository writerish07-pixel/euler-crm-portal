# AGENTS.md

## Cursor Cloud specific instructions

This repo (`euler-crm-portal`) is a **static, build-free frontend** for the Euler Motors CRM (branded "EV Dealership CRM" in the live data). There is **no package manager, build step, bundler, test suite, or linter** — no `package.json`, `Makefile`, or CI. Third-party libs (Tailwind, Chart.js) load from CDNs at runtime, so internet access is required for the UI to render fully.

### Live production site (different codebase)

- The **currently working production site** is **https://euler-crm.onrender.com/**.
- That site is **not** this repo. It is the React SPA from sibling repo `writerish07-pixel/euler-crm` (`frontend/`, Create React App + yarn), deployed on Render as a static service, calling backend `https://euler-crm-production.up.railway.app` (`REACT_APP_BACKEND_URL`).
- This workspace (`euler-crm-portal`) is the older static Apps Script portal. Do not assume Render deploy config, React tooling, or Railway backend live here — they do not. README / `DEPLOY-GITHUB.md` still describe GitHub Pages; treat https://euler-crm.onrender.com/ as the live reference, not GitHub Pages.

### Services / how to run (this repo)

- **Serve the app from the repo root over HTTP** (a static file server). Any static server works, e.g. `python3 -m http.server 8080` (Python 3 and Node 22 are preinstalled). Then open:
  - Staff portal: `http://localhost:8080/index.html` (SPA hash router, defaults to `#/dashboard`)
  - Company share board (read-only): `http://localhost:8080/share.html`
- **Do NOT open the HTML via `file://`.** API calls hard-fail under the `file:` protocol (see `assets/js/api/api.js`); it must be served over `http`.

### Backend (external, not in this repo)

- The frontend is presentation-only. All data/business logic lives in an **external Google Apps Script Web App** backed by a **Google Sheet**. The `/exec` URL is configured in `assets/js/config.js` (`API_BASE_URL`). Neither the Apps Script nor the Sheet is in this repo.
- The configured backend is a **shared/live deployment**. Actions like creating a lead (`New Lead` → `Create Lead`) write **real records** to that Sheet, so avoid creating junk data unless intentionally testing the write path.
- **Apps Script `POST` calls intermittently return an HTML interstitial** instead of JSON, surfaced in the UI as `Apps Script returned HTML instead of JSON.` This is transient Google behavior, not a frontend bug — just **retry**. The `GET` health check (`Settings → Ping API`, i.e. `?action=ping`) is the most reliable connectivity probe and returns `{"pong":true, ... ,"user":"..."}`.
- **Known backend-data caveat:** the Dashboard may show `Could not load dashboard` (missing "Current Status" column) and the Leads list may be empty. These stem from the external Sheet's schema/state, are independent of the frontend, and are not fixable from this repo.

### Demo / offline mode

- To review the UI without a live backend, set `API_BASE_URL: ''` and keep `ALLOW_DEMO: true` in `assets/js/config.js`; the API client (`demoResponse_` in `assets/js/api/api.js`) then returns mock empty-state data.

### Testing notes

- Success feedback is shown via **transient toasts (~3s)** (`toast()` in `assets/js/utils/helpers.js`) — e.g. `Lead created: LD#######`. Capture screenshots promptly. For persistent, easy-to-verify evidence of live connectivity, prefer `Settings → Ping API`.
