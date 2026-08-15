# CI/CD

## Tests Workflow

File: `.github/workflows/tests.yml`

Triggers: every push and pull request.

| Job | Steps |
|-----|-------|
| **Ruff** | `python -m ruff check .` |
| **mypy** | `python -m mypy` — checked set defined in `pyproject.toml` |
| **pip-audit** | Known CVEs in `requirements/base.txt` |
| **Pytest Coverage** | alembic upgrade head → pytest with coverage (min 85%) |
| **Release Cleanup** | `python scripts/check_release_clean.py` |
| **Version Sync** | `python scripts/check_version_sync.py` |
| **Locale Coverage** | `python scripts/check_locale_coverage.py` |
| **Env Validation** | `python scripts/check_env_example.py` |
| **Docker Build** | Build image; on `main` push `:latest` and `:sha-<commit>` |
| **Trivy Scan** | Fails on fixable HIGH/CRITICAL CVEs in the built image |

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
    3. SSH into server (script runs under set -euo pipefail):
         docker logout ghcr.io      # avoid sending a stale credential
         docker compose pull        # FAILURE ABORTS THE DEPLOY
         docker compose up -d --remove-orphans
         assert running image ID == pulled image ID
         docker image prune -f
         poll /ready every 3s, up to 60s
         success → exit 0
         timeout → dump music-bot logs, exit 1
```

### Why a failed pull must abort

After v3.7.7 the server's `docker compose pull` failed with `error from
registry: denied` (a stale credential from the pre-v3.7.7 `docker login` step).
Compose silently fell back to the locally cached image, the old container
started, and `/ready` answered from it — so three deploys reported success while
shipping nothing. A pull failure is now fatal, and the running container's image
ID is checked against the pulled one.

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

## Image tags

`:latest` moves on every push to `main` and is what `docker-compose.yml` pulls.
`:sha-<commit>` is immutable — the only way to name a specific build once
`:latest` has moved. Rollback procedure: see docs/DEPLOYMENT.md.

## Dependency Updates

Dependabot targets the long-lived **`deps/staging`** branch, not `main`
(`target-branch` in `.github/dependabot.yml`). Weekly schedule, max 5 open PRs
per ecosystem (pip + github-actions).

`.github/workflows/sync-deps-branch.yml` runs daily at 04:00 UTC and merges
`main` into `deps/staging`, so dependency PRs never drift far enough behind to
conflict. On a merge conflict it opens an issue labelled `deps-sync` rather than
failing silently.

Flow: review + merge dependency PRs into `deps/staging` → open one PR from
`deps/staging` to `main`.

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

Install the hooks once (mirrors the CI lint job, minus pytest and the
consistency scripts, which need the Docker services):

```bash
pip install pre-commit && pre-commit install
```

The full set, run before pushing:

```bash
python -m ruff check .
python -m mypy
python -m pytest --cov=app --cov-report=term-missing
python scripts/check_release_clean.py
python scripts/check_version_sync.py
```
