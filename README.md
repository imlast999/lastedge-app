<div align="center">

<img src="branding/LastEdge_Logo.png" alt="LastEdge App Logo" width="160">

# LastEdge App

**Control Plane, Web Dashboard, Mobile API Gateway & Bot Adapters for LastEdge**

Web Dashboard Bento Grid (`:8080`) • Mobile REST Gateway • Telegram & Discord Bots • Visual Chart Engine • View-Only Lab Tracker • PIN & Session Auth

[![Google Play](https://img.shields.io/badge/Google%20Play-Official%20App-brightgreen?logo=google-play)](https://play.google.com/store/apps/details?id=com.lastedge.app)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

> **Role:** Unified Control Center, Web Dashboard, Mobile API Gateway & Bot Adapters  
> **Mobile Client:** Distributed exclusively via **[Google Play](https://play.google.com/store/apps/details?id=com.lastedge.app)** *(closed-source binary)*  
> **Status:** In development — no strategy has passed Six Pillars validation yet

</div>

---

> [!NOTE]
> **Part of the LastEdge Ecosystem**  
> This package is the control and presentation layer of **LastEdge**. It holds no trading logic: it reads and controls the **Trading Engine** (`:8081`) and the **Strategy Lab** (`:8082`) strictly over HTTP REST APIs, never imports `MetaTrader5`, and never touches Engine/Lab SQLite databases.  
> While it can run standalone with graceful degradation, we recommend installing the full suite via `./install.sh` (Linux) or `.\install.ps1` (Windows).

---

## 1. Overview & Key Capabilities

- **Web Dashboard (Bento Grid)** (`dashboard/`, served by `services/dashboard_server.py` on `:8080`): equity, positions, signals, risk metrics, multi-account stack switching, and a **view-only** Lab tab (research tracker).
- **Multi-Account Stack Switching**: `GET /api/stacks` lists configured engine stacks (`MT5 #1`, `cTrader #1`, ...) from `TRADING_ENGINE_STACKS`, and the `X-LastEdge-Stack` header scopes `/api/*` requests from both the Web Dashboard and the official Mobile App.
- **Mobile API Gateway**: exposes `/api/*` for the official Google Play app. Every `/api/*` route requires a PIN session token (or static `DASHBOARD_API_TOKEN`) except health, version, and auth endpoints.
- **Bot Adapters** (`services/bot_manager.py`): Telegram polling (`services/telegram_adapter.py`) and Discord slash commands (`services/commands_refactored.py`), controlled by `ACTIVATE_TELEGRAM_BOT` / `ACTIVATE_DISCORD_BOT` switches with fail-closed user/role allow-lists.
- **Visual Technical Chart Engine** (`services/chart_helper.py`, `services/charts.py`): dark-mode candle charts with EMA overlays and on-demand `/chart_<ticket>` triggers.
- **Research is View-Only from the App**: write routes (`/api/research/promote|backtest|run`, `POST/PATCH /api/research/experiments/{id}`) answer `405 VIEW_ONLY`.
- **Signal Accept Guard**: mobile `POST /api/signals/{id}/accept` delegates to the Engine with its price-drift guard (`force` only if explicitly requested); nothing is marked `ACCEPTED` locally.
- **Graceful Degradation**: if Engine or Lab is offline, the App stays responsive with explicit `OFFLINE` / `NOT_COMPUTED` states and never fabricates numbers.

```text
Browser / Official Mobile App (Google Play) / Telegram / Discord
                             │
     services/dashboard_server.py (:8080, APP_HOST default 127.0.0.1)
     services/dashboard_auth.py   (PIN login, sessions, rate limit, CORS)
                             │
               ┌─────────────┴──────────────┐
               ▼                            ▼
   TradingClient ──► Engine :8081   ResearchClient ──► Lab :8082
   (X-LastEdge-Internal-Token)
```

Details: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## 2. Official Mobile App (Google Play)

The Android/iOS mobile client is **closed-source** (not included in the public repository so users connect to the official Play Store release instead of compiling custom APKs).

- **Download:** **[LastEdge on Google Play](https://play.google.com/store/apps/details?id=com.lastedge.app)**.
- **Connect to your node:** run this gateway on your PC/VPS (over Tailscale / private mesh, never exposed openly without auth) and enter your server URL + `DASHBOARD_PIN` (or `DASHBOARD_API_TOKEN`) inside the app.

---

## 3. Security Model (Summary)

- `APP_HOST` defaults to `127.0.0.1`. Bind `0.0.0.0` only behind a firewall or private VPN/mesh.
- `DASHBOARD_PIN` has **no default**; if unset, PIN login is disabled. Failed logins are rate-limited per IP and globally.
- Sessions store SHA-256 token digests server-side with TTL `DASHBOARD_SESSION_TTL_HOURS` (`12` h).
- `POST /api/positions/close_all` always re-prompts for the PIN, even with an active session.
- `LASTEDGE_INTERNAL_TOKEN` must match the Engine's value (`X-LastEdge-Internal-Token`).

---

## 4. Running & Configuration

Python 3.12 recommended (CI target).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate      Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # set DASHBOARD_PIN, LASTEDGE_INTERNAL_TOKEN, bot tokens
python main.py              # dashboard + gateway on http://127.0.0.1:8080, bots per switches
```

- **Linux (headless server):** runs under `supervisord` next to Engine and Lab (see Engine `deploy/linux/README.md`).

Key variables (`.env.example`; full reference in [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md)):

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `APP_HOST` / `APP_PORT` | `127.0.0.1` / `8080` | Bind address and port of dashboard + gateway |
| `TRADING_ENGINE_URL` / `STRATEGY_LAB_URL` | `http://localhost:8081` / `:8082` | Backends |
| `TRADING_ENGINE_STACKS` | *(falls back to `default=TRADING_ENGINE_URL`)* | Optional multi-account engine map (`name=url,name2=url2` or JSON dict) exposed via `GET /api/stacks` and selected via `X-LastEdge-Stack` |
| `SIX_PILLARS_RESULTS_DIRS` | every `../lab/backtest_results/six_pillars*` | Real result files used when Lab is offline |
| `DASHBOARD_PIN` | *(none)* | Login PIN; unset = login disabled |
| `DASHBOARD_API_TOKEN` | *(none)* | Optional static token (min 16 chars) for automation / mobile |
| `LASTEDGE_INTERNAL_TOKEN` | *(none)* | Shared secret with the Engine API |
| `ACTIVATE_DISCORD_BOT` / `ACTIVATE_TELEGRAM_BOT` | `on` | Bot switches |
| `TELEGRAM_AUTHORIZED_USER_IDS` / `DISCORD_AUTHORIZED_USER_IDS` | *(none = nobody)* | Fail-closed bot allow-lists (see [`docs/BOTS.md`](docs/BOTS.md)) |

---

## 5. Tests & Layout

```bash
python -m pytest -q
```

See [`docs/DASHBOARD.md`](docs/DASHBOARD.md), [`docs/API.md`](docs/API.md), and [`docs/TESTING.md`](docs/TESTING.md).

```text
app/
├── main.py                       # Entry point: dashboard server + bot manager
├── dashboard/                    # Web dashboard (HTML/CSS/JS)
├── services/
│   ├── dashboard_server.py       # HTTP server (:8080): static files + /api gateway
│   ├── dashboard_auth.py         # PIN login, sessions, rate limit, CORS
│   ├── bot_manager.py            # Starts Telegram/Discord adapters per switches
│   ├── telegram_adapter.py       # Telegram polling adapter
│   ├── commands_refactored.py    # Discord adapter
│   ├── notification_dispatcher.py, chart_helper.py, charts.py, i18n.py
│   └── clients/                  # trading_client, research_client, research_pillars, research_catalog
├── branding/                     # Logos, banners & Play Store graphic assets
├── scripts/                      # Version sync & release notes
├── tests/                        # Backend & gateway tests
└── docs/                         # Architecture, bots, config & mobile guides
```
