# Platform Layer

```
app/platforms/
├── aggregator.py          → enrich_track_with_platform_links() — adds Spotify data to TrackDict
└── spotify/
    ├── auth.py            → token fetch, cooldown, temporary block
    ├── client.py          → Spotify Web API search requests
    └── matcher.py         → text normalization, fuzzy match scoring
```

## Aggregator

File: `app/platforms/aggregator.py`

Entry point for platform enrichment. Called after Deezer search returns results.

```python
await enrich_track_with_platform_links(track: TrackDict) -> TrackDict
```

Flow:
1. Check if Spotify is temporarily blocked — skip if yes
2. Check PostgreSQL cache (`get_spotify_data_by_deezer_id`)
3. Cache hit → add `spotify_track_id` and `spotify_link` to track, return
4. Cache miss → `search_spotify_track()` → `update_spotify_data_for_track()` → return enriched

Backwards-compatible facade: `app/services/track_platform_service.py` re-exports this function.

## Spotify Auth

File: `app/platforms/spotify/auth.py`

Manages the Client Credentials OAuth flow:

- `get_spotify_access_token()` — fetches token, caches in memory until expiry
- `disable_spotify_temporarily()` — sets a cooldown after 403/auth errors (avoids repeated failures)
- `is_spotify_temporarily_blocked()` / `get_spotify_block_reason()` — used by health check and aggregator

Errors raised:
- `SpotifyCredentialsError` — invalid client ID/secret
- `SpotifyForbiddenError` — Spotify returned 403 Forbidden

## Spotify Client

File: `app/platforms/spotify/client.py`

`search_spotify_track(title, artist) -> dict | None`

Builds 3 queries (strict → broad) via `build_spotify_queries()`, sends each to Spotify API, scores results with `normalize_text()` similarity, returns best match above threshold or `None`.

`handle_spotify_http_error()` converts Spotify HTTP error codes to `SpotifyCredentialsError` / `SpotifyForbiddenError`.

## Spotify Matcher

File: `app/platforms/spotify/matcher.py`

Text normalization pipeline for fuzzy matching Deezer and Spotify track metadata:
- Lowercase, strip punctuation, normalize Unicode
- `normalize_text(s)` → canonical string
- Similarity scoring used to rank Spotify search results against the Deezer source track

## Enabling Spotify

Spotify is optional. Set in `.env`:

```env
SPOTIFY_ENABLED=true
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...
```

If not set, `is_spotify_enabled()` returns `False` and the aggregator skips enrichment silently.
