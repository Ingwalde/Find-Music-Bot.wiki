# Architecture

## Layered Diagram

```mermaid
flowchart TD
    TG["Telegram API"]

    subgraph Bot["Bot Layer (app/bot/)"]
        H["Handlers & Callbacks"]
        MW["Middlewares\n(Correlation, Shutdown)"]
        RL["Rate Limiter"]
    end

    subgraph Svc["Services Layer (app/services/)"]
        DS["Deezer Service"]
        RS["Recommendations Service"]
        RC["Redis Client"]
        TF["Track Formatter"]
    end

    subgraph Plat["Platform Layer (app/platforms/)"]
        AGG["Aggregator"]
        SP["Spotify Client"]
    end

    subgraph DB["Database Layer (app/database/)"]
        REPO["Repositories (facade)"]
        MAINT["Maintenance Helpers"]
    end

    subgraph Infra["Infrastructure"]
        PG[("PostgreSQL\nasyncpg pool")]
        RED[("Redis\noptional")]
        FA["FastAPI\n/health /ready /metrics\n:9090"]
    end

    TG -->|webhook / polling| H
    H --> MW
    H --> RL
    RL --> RED
    H --> Svc
    Svc --> Plat
    Svc --> DB
    Plat --> SP
    DB --> PG
    RC --> RED
    FA -->|readiness| PG
    FA -->|readiness| RED
```

## Module Map

```
app/
├── bot/           → Telegram handlers, callbacks, keyboards, middlewares
├── config/        → Settings (pydantic), admin ID loader
├── database/      → asyncpg pool singleton, repositories (facade + modules)
├── localization/  → Translator, t(), 8 language locales
├── platforms/     → Spotify (auth, client, matcher), aggregator
├── services/      → Deezer, lyrics, recommendations, Redis client, track formatter
├── utils/         → logging, errors, text helpers, http_client, http_retry, metrics, types
├── admin_tools.py → Admin report formatters (/stats, /maintenance, /cleanup_*)
├── health.py      → Admin /health command diagnostics
├── main.py        → Bot startup, asyncio.wait race (polling + uvicorn)
├── monitoring.py  → FastAPI /health /ready /metrics (port 9090)
└── webhook.py     → aiohttp webhook server + TLS context (BOT_MODE=webhook)
```

## Data Flow — Search Request

```
User sends query
  → rate_limit check (Redis)
  → search_tracks_cached() — PostgreSQL 24h cache
      hit → return cached results
      miss → Deezer API → save_search_cache()
  → enrich_track_with_platform_links() — Aggregator
      Spotify enabled → search_spotify_track()
  → send_search_results() — paginated InlineKeyboard
User taps track button
  → get_track_from_cache_or_deezer()
  → format_track_card()
  → send_track_card()
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| asyncpg (no ORM) | Direct SQL, predictable query plans, schema owned by Alembic |
| Facade pattern | `app/database/repositories.py` re-exports inner modules — callers never import internals |
| Redis optional | Rate limiter and trending cache degrade gracefully if Redis is down |
| `asyncio.wait(FIRST_COMPLETED)` | Polling + uvicorn race — either failing causes clean shutdown |
| Circuit breaker | External API outages (Deezer, Spotify) open the breaker; half-open retry after cooldown |
| Correlation ID middleware | Every request tagged `X-Correlation-ID` for structured log tracing |

## Compatibility Facades

Kept for backwards-compatible imports:

```
app/database/repositories.py        → re-exports all repository modules
app/database/spotify_repository.py  → re-exports spotify module
app/localization/translations.py    → re-exports translator
app/services/spotify_service.py     → re-exports spotify platform
app/services/track_platform_service.py → re-exports aggregator
```

Never import from inner modules directly — always use the facade path.
