# Bot Layer

```
app/bot/
├── actions.py            → send_search_results(), send_track_card(), show_main_menu()
├── callbacks.py          → callback_router() — dispatches all inline button events
├── constants.py          → CB_* callback prefixes, button text strings, make_callback()
├── context.py            → in-memory search context (paginated results per user)
├── correlation_middleware.py → attaches X-Correlation-ID to every update
├── handlers.py           → command handlers (/start, /help, admin commands)
├── keyboard_favorites.py → favorites inline keyboard builder
├── keyboard_menus.py     → main menu, admin menu keyboard builders
├── language_callbacks.py → language selection handler
├── rate_limit.py         → per-user sliding-window rate limiter
├── shutdown_middleware.py → graceful drain on SIGTERM
├── similar_callbacks.py  → 🎯 Similar button handler
└── track_callbacks.py    → track selection handler
```

## Callback Router

`callback_router()` in `callbacks.py` is the single entry point for all `CallbackQuery` events. It dispatches based on `CB_*` prefix:

| Prefix | Handler |
|--------|---------|
| `CB_PAGE` | pagination — `send_current_results_page()` |
| `CB_TRACK` | track detail — `handle_track_callback()` |
| `CB_SIMILAR` | similar artists — `handle_similar_callback()` |
| `CB_FAV_*` | favorites CRUD |
| `CB_LANG` | language selection |
| `CB_ADMIN_*` | admin actions |

## Rate Limiter

File: `app/bot/rate_limit.py`

Per-user, in-memory sliding-window limiter (v3.1.2+). Backed by Redis when available, falls back to in-process dict. Applied at the top of every handler that calls an external API. Blocked requests increment `bot_rate_limit_blocked_total` Prometheus counter.

```python
# Usage pattern in handlers
if not await check_rate_limit(user_id):
    await message.answer(t("rate_limited", lang))
    return
```

## Middlewares

### CorrelationMiddleware

Attaches a UUID `X-Correlation-ID` to every incoming update. Propagated through structured JSON logs so all log lines for one request share the same ID.

### ShutdownMiddleware

On SIGTERM, sets a shutdown flag. New updates are rejected with a user-friendly message. Existing in-flight handlers drain before the process exits.

## Search Context

File: `app/bot/context.py`

Holds paginated search results per user (no Deezer round-trip for pagination).

Since v3.7.8, contexts are stored in **Redis** (`sc:{user_id}`, 1h TTL via `SETEX`) when Redis is available, so pagination survives a bot restart. Redis expires the keys itself. Falls back to the in-memory dict when Redis is down or not configured — same fallback pattern as `rate_limit.py`.

- `get_search_context(user_id)` — fetch current context
- `get_page_tracks(user_id, page_size, page)` — slice for a page
- `set_search_page(user_id, page, page_size)` — set page, clamped to range
- `cleanup_expired_search_contexts()` — prunes the in-memory tier only (Redis self-expires)

## Admin Commands

Registered in `handlers.py`. All guarded by `is_admin_user()`. Admin IDs loaded from `config/admins.json` (never committed) or `ADMIN_ID` env variable.

| Command | Action |
|---------|--------|
| `/stats` | database stats, table row counts |
| `/maintenance` | DB size, schema version, table summary |
| `/health` | bot, DB, Redis, Deezer, Spotify, Genius status |
| `/cleanup_errors` | delete saved error log entries |
| `/cleanup_history` | prune old search history |
| `/audit` | recent admin action audit log |
