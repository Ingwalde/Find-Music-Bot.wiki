# Services Layer

```
app/services/
├── deezer_service.py          → Deezer API: search, artist, trending, lyrics URL
├── lyrics_service.py          → Genius API lyrics lookup
├── recommendations_service.py → DB-based and Redis-cached recommendations + similar
├── redis_client.py            → Redis connection, optional-fallback wrapper
├── search_cache_service.py    → two-tier 24h search cache (Redis + PostgreSQL)
└── track_formatter.py         → format_track_card() for Telegram message
```

## Search Cache — two tiers

File: `app/services/search_cache_service.py`

`search_tracks_cached(query, limit)` checks two 24h caches before hitting Deezer:

1. **Redis** (`searchcache:deezer:{normalized}`, `SETEX` 24h) — fast path, checked first.
2. **PostgreSQL** — durable source of truth. Read on a Redis miss, written on every fill,
   and used to warm Redis on a hit.

The PostgreSQL tier was deliberately **kept, not replaced**, when Redis was added in
v3.7.8: a Redis restart, eviction, or outage costs latency but never a cold cache.
A Redis error is caught and the lookup falls through to PostgreSQL.

## Deezer Service

File: `app/services/deezer_service.py`

Primary music data source. All HTTP calls go through `get_http_client()` (shared `httpx.AsyncClient` from `app/utils/http_client.py`) and the `get_with_retry()` circuit-breaker wrapper.

| Function | Description |
|----------|-------------|
| `search_tracks(query)` | Search tracks by text |
| `search_tracks_cached(query)` | Wraps search with 24h PostgreSQL cache |
| `get_artist_top_tracks(artist_name)` | Top tracks by artist name |
| `get_artist_top_tracks_by_id(artist_id)` | Top tracks by Deezer artist ID |
| `get_related_artists(artist_id)` | Related artists list |
| `get_trending_tracks()` | Deezer chart top 20 |
| `_parse_raw_track(item)` → `TrackDict` | Normalize raw Deezer API response |

`TrackDict` (defined in `app/utils/types.py`) is a TypedDict covering all track fields including optional Spotify enrichment fields.

## Lyrics Service

File: `app/services/lyrics_service.py`

Calls Genius API (`GENIUS_TOKEN` in `.env`). If token not set, quietly returns `None`. Uses `get_http_client()` + retry wrapper.

## Recommendations Service

File: `app/services/recommendations_service.py`

Two recommendation sources:

| Function | Source | Description |
|----------|--------|-------------|
| `get_db_recommendations(user_id)` | PostgreSQL | Based on user's track history |
| `get_cached_trending()` | Redis (24h) | Deezer chart, cached |
| `get_similar_by_genre(track)` | PostgreSQL | Tracks sharing genre/decade |

Format functions: `format_recommendations_text()`, `format_similar_text()`, `_format_grouped()`, `_format_numbered()`.

## Redis Client

File: `app/services/redis_client.py`

Optional Redis connection. All operations catch `RedisError` and log a warning — the bot continues without Redis. Used for:
- Rate limiter state
- Trending tracks cache (24h TTL)

## Track Formatter

File: `app/services/track_formatter.py`

`format_track_card(track: TrackDict, lang: str) -> str` — builds the Telegram message shown when a user taps a track. Includes title, artist, album, duration, Deezer link, optional Spotify link, optional popularity label.

## Shared HTTP Client

File: `app/utils/http_client.py`

`get_http_client()` returns a module-level `httpx.AsyncClient` singleton. All services import and call this function rather than constructing their own client. Simplifies mocking in tests — `monkeypatch.setattr(service_module, "get_http_client", lambda: fake)`.

## HTTP Retry & Circuit Breaker

File: `app/utils/http_retry.py`

`get_with_retry(url, ...)` / `post_with_retry(url, ...)`:
- Up to 3 attempts with exponential backoff
- Opens a per-service circuit breaker after N failures
- Breaker stays open for `EXTERNAL_SERVICE_COOLDOWN_SECONDS`
- Half-open probe: one attempt allowed after cooldown expires
- Metrics: `bot_external_api_requests_total`, `bot_external_api_latency_seconds`, `bot_circuit_breaker_open`
