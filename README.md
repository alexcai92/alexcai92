# ChargeDash SG

**Singapore's EV charging intelligence platform** — real-time charger availability, live pricing, total cost calculator (charging + parking), and an AI driving assistant.

🌐 **[chargedash.sg](https://chargedash.sg)** &nbsp;·&nbsp; Status: **Beta**

![ChargeDash SG](frontend/public/og-banner.jpg)

---

## What it does

EV drivers in Singapore face a fragmented charging landscape: availability data spread across a dozen operator apps, no unified pricing, and no way to know the true cost of a charging stop (charger + carpark combined). ChargeDash SG solves this by aggregating everything into one platform.

- **Unified live map** — all 1,800+ charging points in Singapore, availability updated every 5 minutes via LTA DataMall
- **Total cost calculator** — charging cost + carpark cost, calculated for your specific vehicle and expected session duration
- **All operators in one place** — including Tesla Supercharger locations with deep-links to the Tesla app
- **ChargeBot AI assistant** — voice-enabled, context-aware driving assistant powered by Claude (Pro tier)
- **No account required** — the map, calculator, and vehicle profile are fully anonymous

---

## Tech stack

### Backend
- **FastAPI** (Python) — async REST API with auto OpenAPI docs
- **PostgreSQL 16 + PostGIS** — geospatial charger queries
- **Redis** — live availability cache (TTL 300s, aligned with LTA's 5-minute update cycle)
- **APScheduler** — scraper scheduler with overlap prevention
- **Tenacity** — exponential backoff on external API calls
- **Supervisor** — process management and auto-restart

### Frontend
- **React + TypeScript + Vite** — PWA, installable on mobile
- **OneMap SG API** — Singapore government map tiles (official, free)
- **Web Speech API** — browser-native voice input for ChargeBot

### Infrastructure
- **Oracle Cloud Always Free** — ARM A1 (4 OCPUs, 24 GB RAM), Singapore region
- **Nginx + Let's Encrypt** — reverse proxy and SSL
- **GitHub Actions** — CI/CD: test → build → SSH deploy → Alembic migrate → restart
- **Local dev:** Docker Compose (PostgreSQL + Redis + FastAPI + React)

### External data sources

| Source | Data | Update frequency |
|---|---|---|
| LTA DataMall | Charger locations, live availability, pricing | Every 5 min |
| data.gov.sg (HDB) | HDB carpark locations and rates | Monthly |
| URA API | URA-managed carpark rates | Monthly |
| Manual entry | Tesla Supercharger locations (12 sites, 37 stalls) | As needed |
| API Ninjas | EV vehicle database | On demand |

---

## Architecture

Monolithic-first on a single VM for Phases 1 and 2. No Docker in production, no microservices. Designed to decompose later without rewrites.

```
Oracle Cloud VM (ARM A1, Singapore)
├── Nginx (reverse proxy + SSL termination)
├── FastAPI app          ← API + business logic
├── APScheduler          ← scraper jobs (LTA, HDB, URA)
├── PostgreSQL + PostGIS ← persistent store
└── Redis                ← live availability cache
```

---

## Getting started (local development)

**Prerequisites:** Docker Desktop, Node.js 20+, Python 3.11+

### 1. Clone and configure environment

```bash
git clone https://github.com/alexcai92/ChargeDash.git
cd ChargeDash
cp backend/.env.example backend/.env
# Edit backend/.env and fill in your API keys (see Environment variables below)
```

### 2. Start the backend stack

```bash
cd backend
docker compose up -d          # starts PostgreSQL + Redis
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
alembic upgrade head           # run all migrations
uvicorn app.main:app --reload  # API at http://localhost:8000
```

### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev                    # dev server at http://localhost:5173
```

The Vite dev server proxies `/api/v1/*` to `http://localhost:8000` automatically.

---

## Environment variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection string |
| `LTA_DATAMALL_API_KEY` | LTA DataMall API key — [register here](https://datamall.lta.gov.sg/content/datamall/en/request-for-api.html) |
| `URA_ACCESS_KEY` | URA API access key |
| `API_NINJAS_KEY` | API Ninjas key for vehicle database |
| `ANTHROPIC_API_KEY` | Anthropic Claude API key (ChargeBot, Pro tier) |

---

## Roadmap

| Phase | Scope | Target |
|---|---|---|
| **Phase 1 — Web beta** | Unified map, live availability, cost calculator, vehicle profile | Month 4 |
| **Phase 2 — Public launch** | Dark mode, Tesla Superchargers, AI assistant (Pro), historical analytics | Month 6 |
| **Phase 3 — Mobile apps** | React Native + Expo for iOS and Android | Month 10 |

---

## Data attribution

- Charger data: [LTA DataMall](https://datamall.lta.gov.sg) — Land Transport Authority of Singapore
- HDB carpark data: [data.gov.sg](https://data.gov.sg) — Housing & Development Board
- URA carpark data: [URA eService](https://eservice.ura.gov.sg) — Urban Redevelopment Authority
- Map tiles: [OneMap](https://www.onemap.gov.sg) — Singapore Land Authority

This platform is independent and is not affiliated with, endorsed by, or in partnership with any Charge Point Operator, LTA, URA, HDB, SLA, or any other government agency.

---

## Author

**Alex Cai Hongliang**
[LinkedIn](https://www.linkedin.com/in/alexcaihl/) · [GitHub](https://github.com/alexcai92/)

---

© 2026 Alex Cai Hongliang. All rights reserved.
