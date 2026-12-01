# LastEdge App

Control plane and server interfaces of LastEdge: web dashboard + mobile API gateway (port `8080`), and
Telegram / Discord bot adapters. The App holds no trading logic: it reads and controls the Trading Engine
(`:8081`) and the Strategy Lab (`:8082`) over HTTP only: it never imports `MetaTrader5` and never reads or
writes the Engine/Lab SQLite databases.

> **Official Mobile App (Google Play):** the Android/iOS mobile client is distributed as an official binary
> only (source closed). Download it from Google Play:
> **[LastEdge on Google Play (placeholder link)](https://play.google.com/store/apps/details?id=com.lastedge.app)**
> *(replace with the final Play Store URL once live)* and connect it to your own gateway (`:8080`) using your
> `DASHBOARD_PIN` or `DASHBOARD_API_TOKEN`.

> **Status (November 2026):** in development, no live trading. No strategy has passed the Six Pillars
> validation (see the Strategy Lab repository, `backtest_results/OVERNIGHT_2026-11-17.md`).
> H-023 (BTC) and H-026 (gold) run on a demo account as an incubation test since 2026-11-18; incubation is
> not a promotion.

---

## 1. What it does

- **Web dashboard** (`dashboard/`, served by `services/dashboard_server.py`): equity, positions, signals,
  risk, and a **view-only** Lab tab (research tracker: hypotheses by stage and Six Pillars runs,
  `dashboard/lab_tracker*.js/css`). Login with `DASHBOARD_PIN` (no default); an expired session (e.g. after
  an App restart) brings back the PIN screen.
- **Mobile gateway**: the same server exposes `/api/*` for the mobile app. Every `/api/*` route requires a
  session token (or the optional static `DASHBOARD_API_TOKEN`) except health, version and auth routes.
- **Bot adapters** (`services/bot_manager.py`): Telegram long polling (`services/telegram_adapter.py`) and
  Discord slash commands (`services/commands_refactored.py`), each behind an `on/off` switch. The App is the
  **only** process that polls Telegram (`getUpdates`); engines only send.
- **Mobile client (Google Play):** connect the official app from
  [Google Play (placeholder link)](https://play.google.com/store/apps/details?id=com.lastedge.app) to this
  `:8080` gateway (`PIN` login, local notifications, labelled sample-data mode when no server is configured,
  risk notice, view-only Lab tab).
- **Research is view-only from the App**: research write routes (`/api/research/promote|backtest|run`,
  `POST/PATCH /api/research/experiments/{id}`) answer `405 VIEW_ONLY`. Runs are launched on the server; the
  Lab's own write API still exists for server-side use.
- **Signal accept** (mobile `POST /api/signals/{id}/accept`) goes through the Engine with its price-drift
  guard (`force` only if the client sends it); nothing is marked `ACCEPTED` locally.
- **Graceful degradation**: if the Engine or the Lab is offline, the App keeps serving with explicit
  `OFFLINE` / `NOT_COMPUTED` states. It never invents numbers (Six Pillars results come from the Lab or from
  real result files in `SIX_PILLARS_RESULTS_DIRS`, default every `lab/backtest_results/six_pillars*`).

```text
Browser / Mobile app / Telegram / Discord
                 │
     services/dashboard_server.py (:8080, APP_HOST default 127.0.0.1)
     services/dashboard_auth.py   (PIN login, sessions, rate limit, CORS allow-list)
                 │
   ┌─────────────┴──────────────┐
   ▼                            ▼
TradingClient ──► Engine :8081   ResearchClient ──► Lab :8082
(X-LastEdge-Internal-Token)
```

Details: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## 2. Security model (summary)

- `APP_HOST` defaults to `127.0.0.1`. Use `0.0.0.0` only behind a firewall or private VPN; remote access
  goes through the private mesh, never a public port.
- `DASHBOARD_PIN` has **no default**; if unset, PIN login is disabled. Short or common PINs trigger a
  startup warning. Failed logins are rate-limited per IP and globally.
- Sessions: random tokens stored server-side as SHA-256 digests, TTL `DASHBOARD_SESSION_TTL_HOURS` (12 h).
- `POST /api/positions/close_all` always re-asks for the PIN, even with a valid session.
- `LASTEDGE_INTERNAL_TOKEN` must match the Engine's value (sent as `X-LastEdge-Internal-Token`).
- Never put `EXPO_PUBLIC_API_SECRET` in a store build: it would be embedded in the APK/AAB.

---

## 3. Running

Python 3.12 recommended (CI target).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate      Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # set DASHBOARD_PIN, LASTEDGE_INTERNAL_TOKEN, bot tokens
python main.py              # dashboard + gateway on http://127.0.0.1:8080, bots per switches
```

- **Windows:** run as above. No pm2 / service configuration is tracked in this repository for Windows.
- **Linux (headless server):** the App runs as the `app` program under supervisord next to the Engine and
  the Lab. See the Trading Engine repository runbook `deploy/linux/README.md` (`engine/deploy/linux/README.md` in the umbrella layout).

Mobile app connection guide: [`docs/MOBILE.md`](docs/MOBILE.md).

---

## 4. Configuration

Backend (`.env.example`; full reference in [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md)):

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `APP_HOST` / `APP_PORT` | `127.0.0.1` / `8080` | Bind address and port of dashboard + gateway |
| `TRADING_ENGINE_URL` / `STRATEGY_LAB_URL` | `http://localhost:8081` / `:8082` | Backends |
| `SIX_PILLARS_RESULTS_DIRS` (legacy alias `LASTEDGE_SIX_PILLARS_DIR`) | every `../lab/backtest_results/six_pillars*` | Real result files used when the Lab is offline |
| `DASHBOARD_PIN` | *(none)* | Login PIN; unset = login disabled |
| `DASHBOARD_API_TOKEN` | *(none)* | Optional static token (min 16 chars) for automation / advanced mobile use |
| `DASHBOARD_SESSION_TTL_HOURS` | `12` | Session lifetime |
| `DASHBOARD_LOGIN_MAX_ATTEMPTS` / `DASHBOARD_LOGIN_MAX_ATTEMPTS_GLOBAL` / `DASHBOARD_LOGIN_WINDOW_SECONDS` | `5` / `30` / `300` | Login rate limit |
| `APP_CORS_ORIGINS` | *(empty = same-origin)* | Browser origins allowed for CORS |
| `LASTEDGE_INTERNAL_TOKEN` | *(none)* | Shared secret with the Engine API |
| `ACTIVATE_DISCORD_BOT` / `ACTIVATE_TELEGRAM_BOT` | `on` | Bot switches |
| `DISCORD_BOT_TOKEN`, `DISCORD_CHANNEL_ID`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `TELEGRAM_VIP_*` | | Bot credentials / notification targets |
| `TELEGRAM_AUTHORIZED_USER_IDS`, `DISCORD_AUTHORIZED_USER_IDS` / `DISCORD_AUTHORIZED_ROLE_IDS` | *(none = nobody)* | Fail-closed bot allow-lists (see [`docs/BOTS.md`](docs/BOTS.md)) |

## 5. Tests

```bash
python -m pytest -q                                                   # backend & gateway
```

CI (repository root `.github/workflows/`): `app-ci.yml` (backend pytest on Python 3.12). See
[`docs/TESTING.md`](docs/TESTING.md).

---

## 6. Layout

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
├── scripts/                      # version sync, release notes
├── tests/                        # backend tests
└── docs/                         # see docs/README.md
```

Documentation index: [`docs/README.md`](docs/README.md).
