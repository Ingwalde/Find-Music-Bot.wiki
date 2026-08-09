# CI/CD

## Tests Workflow

File: `.github/workflows/tests.yml`

Triggers: every push and pull request.

| Job | Steps |
|-----|-------|
| **Ruff** | `python -m ruff check .` |
| **Pytest Coverage** | alembic upgrade head → pytest with coverage (min 85%) |
| **Release Cleanup** | `python scripts/check_release_clean.py` |
| **Locale Coverage** | `python scripts/check_locale_coverage.py` |
| **Env Validation** | `python scripts/check_env_example.py` |
| **Docker Build** | Build image; push to GHCR on `main` only |

The Docker job runs in parallel with the test jobs. On push to `main` it logs into GHCR and pushes `ghcr.io/ingwalde/find-music-bot:latest`. On PRs it builds but does not push.

CI Postgres service: `postgres:16-alpine`, `testuser`/`testpass`/`testdb`, port 5432.

## Deploy Workflow

File: `.github/workflows/deploy.yml`

Trigger: `workflow_run` on Tests workflow completion (branch `main`, conclusion `success`).

This guarantees the GHCR image is fully pushed before deploy starts — no race condition.

```
Tests workflow completes successfully on main
  → Deploy workflow starts
    1. Checkout repo
    2. SCP docker-compose.yml to server ~/Find-Music-Bot/
    3. SSH into server:
         docker compose pull --quiet
         docker compose up -d --remove-orphans
         docker image prune -f
         poll /ready every 3s, up to 60s
         success → exit 0
         timeout → dump container logs, exit 1
```

## GHCR Image

Registry: `ghcr.io/ingwalde/find-music-bot:latest`

Public image — server pulls anonymously, no `docker login` needed on the server.

The `packages: write` permission is granted only to the Docker job in `tests.yml`, not to the deploy job.

## Server Deployment

The server never runs `git pull`. App code comes from the Docker image. Only `docker-compose.yml` is transferred (via SCP) to pick up any stack configuration changes.

Required GitHub secrets:

| Secret | Value |
|--------|-------|
| `SSH_HOST` | Server IP or hostname |
| `SSH_USER` | SSH username (e.g. `ubuntu`) |
| `SSH_PRIVATE_KEY` | Private key content (PEM format) |

## Branch Protection

`main` is protected — direct pushes are rejected. All changes must go through a PR that passes all required CI checks.

PR flow:
1. Create feature/chore branch
2. Push branch, open PR (base: `main`)
3. If branch is behind main: "Merge latest changes from main" in GitHub UI
4. Wait for all checks green
5. Merge via GitHub "Merge pull request"
6. After merge: `git checkout main && git pull`
7. For versioned releases: `git tag vX.Y.Z && git push origin vX.Y.Z`

Never: `git push origin main` or local `git merge main`.

## Release Safety Script

File: `scripts/check_release_clean.py`

Checks that Git-tracked files don't include:
- `.env`
- `config/admins.json`
- `certs/`
- `data/`
- `logs/`
- `*.db`, `*.log`, `coverage.xml`, `.coverage`

Fails CI if any forbidden file is tracked.

## Local Pre-Commit Checks

Run before pushing:

```bash
python -m ruff check .
python -m mypy app/utils/types.py app/utils/http_client.py \
  app/services/deezer_service.py app/services/lyrics_service.py \
  app/platforms/aggregator.py app/platforms/spotify/client.py \
  app/services/track_formatter.py app/services/recommendations_service.py \
  app/bot/rate_limit.py app/health.py app/monitoring.py
python -m pytest --cov=app --cov-report=term-missing
python scripts/check_release_clean.py
```
