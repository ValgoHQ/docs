# Valgo — Gastro-Analytics Platform

Valgo sammelt und analysiert Bestelldaten fuer Restaurants. Betriebe nutzen das Dashboard zur Bestellverwaltung, Valgo liefert datengetriebene Insights zur Optimierung.

## Architektur

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLOUDFLARE EDGE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│   ┌──────────────┐     ┌──────────────────────────────────┐     │
│   │  CF Pages    │     │       CF Workers (Hono)           │     │
│   │  (Frontend)  │────▶│                                    │     │
│   │  React 19    │     │  /venues  /orders  /analytics     │     │
│   │  Vite + TS   │     │  /guest   /ai     /onboarding     │     │
│   └──────────────┘     └───────────┬──────────┬────────────┘     │
│                                     │          │                   │
│                          ┌──────────▼──┐  ┌───▼────────┐         │
│                          │   D1 (SQLite)│  │ Workers AI │         │
│                          │   11 Tables  │  │ Llama 3.1  │         │
│                          └─────────────┘  └────────────┘         │
│                                                                   │
│                          ┌─────────────┐                         │
│                          │  KV Storage  │                         │
│                          │  Auth Cache  │                         │
│                          └─────────────┘                         │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │    Firebase Auth       │
                    │    (Google Sign-In)    │
                    └───────────────────────┘
```

## Tech Stack

| Layer | Technologie | Kosten |
|-------|-------------|--------|
| Frontend | React 19, Vite, Tailwind CSS 4, TypeScript | Kostenlos (CF Pages) |
| Backend | Hono on Cloudflare Workers | Kostenlos (100k req/Tag) |
| Datenbank | Cloudflare D1 (SQLite Edge) | Kostenlos (5M reads/Tag) |
| AI | Cloudflare Workers AI — Llama 3.1 8B | Kostenlos (10k Tokens/Tag) |
| Auth | Firebase Authentication (Google) | Kostenlos (unlimited Users) |
| Cache | Cloudflare KV | Kostenlos (100k reads/Tag) |
| Hosting | Cloudflare Pages | Kostenlos (unlimited BW) |
| Code | GitHub Organisation (ValgoHQ) | Kostenlos (Free Plan) |

## Live URLs

| Service | URL |
|---------|-----|
| Frontend | https://valgo-frontend.pages.dev |
| Backend API | https://valgo-api.jalal-essmail.workers.dev |
| Health Check | https://valgo-api.jalal-essmail.workers.dev/health |
| GitHub | https://github.com/ValgoHQ |

## Repositories

- **valgo-frontend** — React SPA mit Admin-Dashboard und Guest-Ordering
- **valgo-backend** — Hono Workers API mit D1, Auth, AI
- **docs** — Architektur-Dokumentation (dieses Repo)

## Datenmodell (D1)

```
venues ──┬── categories ── products ── product_modifiers
         ├── tables                        │
         ├── modifiers ── modifier_options  │
         └── orders ── order_items ── order_item_modifiers
                            └── daily_stats (Aggregation)
```

11 Tabellen, Preise in Cents, UUIDs als TEXT, ISO 8601 Timestamps.

## API-Endpunkte

### Authentifiziert (Firebase Bearer Token)
```
POST   /onboarding/setup          → Auto-Setup mit Seed-Daten
GET    /venues/mine               → Eigene Venues
POST   /venues                    → Neue Venue
GET    /venues/:id                → Venue Details
PUT    /venues/:id                → Venue updaten
GET    /venues/:id/categories     → Kategorien
POST   /venues/:id/categories     → Kategorie erstellen
GET    /venues/:id/products       → Produkte
POST   /venues/:id/products       → Produkt erstellen
GET    /venues/:id/orders         → Bestellungen
PUT    /venues/:id/orders/:oid/status → Status aendern
GET    /venues/:id/tables         → Tische
GET    /venues/:id/analytics/summary  → Umsatz-Summary
GET    /venues/:id/analytics/top-products → Top-Produkte
GET    /venues/:id/analytics/hourly → Stunden-Heatmap
POST   /venues/:id/ai/insights    → AI-Analyse (Llama 3.1)
POST   /venues/:id/ai/analyze     → Freie Fragen an AI
```

### Oeffentlich (Guest, kein Auth)
```
GET    /guest/:slug/menu          → Menue fuer QR-Seite
GET    /guest/:slug/tables/:t     → Tisch validieren
POST   /guest/:slug/orders        → Bestellung aufgeben
```

## AI-Features (nur Backend, nicht Customer-facing)

- **Insights**: Automatische Restaurant-Analyse basierend auf 30-Tage-Daten
- **Analyze**: Freie Fragen ueber eigene Daten stellen
- Modell: Meta Llama 3.1 8B Instruct (via Cloudflare Workers AI)
- Komplett kostenlos, keine API-Keys noetig

## Auth-Flow

1. Frontend: Firebase Google Sign-In → ID Token
2. Jeder API-Request: `Authorization: Bearer <token>`
3. Worker: JWT verifizieren (Firebase Public Keys, cached in KV)
4. Venue-Middleware: `owner_uid` pruefen

## Deployment

### Automatisch (GitHub Actions)
Push to `main` → Build → Deploy (nach Konfiguration der Secrets)

### Manuell
```bash
# Backend
cd valgo-backend
CLOUDFLARE_API_TOKEN=xxx npx wrangler deploy

# Frontend
cd valgo-frontend
npm run build
CLOUDFLARE_API_TOKEN=xxx npx wrangler pages deploy dist --project-name=valgo-frontend
```

## Entwicklung

```bash
# Node 22 noetig
nvm use 22

# Backend lokal
cd valgo-backend
npm install
npx wrangler dev  # → http://localhost:8787

# Frontend lokal
cd valgo-frontend
npm install
npm run dev       # → http://localhost:3000
```

## Kosten-Kalkulation

Bei 1000 Bestellungen/Tag:
- Workers: ~3000 Requests/Tag (weit unter 100k Limit)
- D1: ~10k Reads/Tag (weit unter 5M Limit)
- AI: ~50 Inference Calls/Tag (weit unter 10k Limit)
- **Gesamtkosten: 0 EUR/Monat**

Skalierung bis ~50 Restaurants moeglich bevor Paid Plans noetig werden.
