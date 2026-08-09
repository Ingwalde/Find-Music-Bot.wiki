# Find Music Bot — Wiki

Telegram bot that searches Deezer, enriches tracks with Spotify links, shows lyrics, recommendations, and similar artists. Built with aiogram 3, asyncpg, Redis, FastAPI monitoring, Prometheus metrics.

**Version:** v3.7.7 · **Coverage:** ~94% · **Languages:** 8

---

## Navigation

| Section | What's inside |
|---------|---------------|
| [Architecture](Architecture) | Layered diagram, data flow, module map |
| [Bot Layer](Bot-Layer) | Handlers, callbacks, keyboards, middleware, rate limiter |
| [Services Layer](Services-Layer) | Deezer, recommendations, lyrics, track formatter |
| [Platform Layer](Platform-Layer) | Spotify auth, client, matcher, aggregator |
| [Database Layer](Database-Layer) | asyncpg pool, repositories, maintenance, Alembic |
| [Infrastructure](Infrastructure) | FastAPI /health /ready /metrics, Prometheus, Grafana, alerts |
| [Configuration](Configuration) | Settings, .env variables, admin IDs |
| [Localization](Localization) | Translator, t(), 8 locales, coverage checker |
| [Testing](Testing) | Test structure, fixtures, PG integration tests, coverage gate |
| [CI-CD](CI-CD) | GitHub Actions, GHCR, automated SSH deploy, health check |

---

## Quick Reference

```
python -m ruff check .
python -m mypy app/utils/types.py app/utils/http_client.py ...  (11 modules)
python -m pytest --cov=app --cov-report=term-missing
python scripts/check_release_clean.py
```

Health endpoints (port 9090): `GET /health` · `GET /ready` · `GET /metrics`

Bot mode: `BOT_MODE=polling` (default) or `BOT_MODE=webhook`
