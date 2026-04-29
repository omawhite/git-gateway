# git-gateway

An authenticating reverse proxy for GitHub, GitLab, and Bitbucket APIs. Built by Netlify, it gates Git API access behind JWT authentication so browser-side tools (like Netlify CMS) can interact with repos without exposing access tokens to clients.

## Architecture

```
main.go → cmd/ → api/ → storage/
                  ↓
         GitHub / GitLab / Bitbucket (reverse proxy)
```

**Packages:**
- `cmd/` — CLI commands via Cobra: `serve`, `migrate`, `multi` (multi-instance mode), `version`
- `api/` — HTTP server, routing, auth middleware, and per-provider reverse proxy handlers
- `conf/` — Configuration structs loaded from env vars (prefix: `GITGATEWAY_`) via `envconfig`
- `models/` — `Instance` model for multi-instance mode; GORM-backed
- `storage/` — `Connection` interface; implementations in `storage/dial/`

## Build & Run

```bash
# Build
make build         # embeds git SHA as version
go build .

# Run
./git-gateway serve --config path/to/.env

# Other commands
./git-gateway migrate    # run DB migrations
./git-gateway multi      # multi-instance mode (used by Netlify platform)
./git-gateway version

# Lint / vet / test
make lint
make vet
make test
```

## Configuration

Environment variables (prefix `GITGATEWAY_`). Copy `example.env` to `.env`:

| Variable | Description |
|---|---|
| `GITGATEWAY_JWT_SECRET` | **Required.** Shared secret for validating incoming JWTs |
| `GITGATEWAY_DB_DRIVER` | `sqlite3`, `postgres`, or `mysql` |
| `DATABASE_URL` | DB connection string |
| `GITGATEWAY_API_HOST` | Bind host (default: all interfaces) |
| `PORT` | Listen port (default: `8081`) |
| `GITGATEWAY_GITHUB_ACCESS_TOKEN` | GitHub personal access token |
| `GITGATEWAY_GITHUB_REPO` | `owner/repo` |
| `GITGATEWAY_GITLAB_ACCESS_TOKEN` | GitLab token (OAuth or PAT) |
| `GITGATEWAY_GITLAB_ACCESS_TOKEN_TYPE` | `oauth` (default) or `personal_access` |
| `GITGATEWAY_GITLAB_REPO` | `owner/repo` |
| `GITGATEWAY_BITBUCKET_REFRESH_TOKEN` | Bitbucket OAuth refresh token |
| `GITGATEWAY_BITBUCKET_CLIENT_ID` | Bitbucket OAuth client ID |
| `GITGATEWAY_BITBUCKET_CLIENT_SECRET` | Bitbucket OAuth client secret |
| `GITGATEWAY_BITBUCKET_REPO` | `owner/repo` |
| `GITGATEWAY_ROLES` | Comma-separated roles allowed access (empty = allow all) |
| `GITGATEWAY_OPERATOR_TOKEN` | Static token for operator/admin API (multi-instance mode) |
| `GITGATEWAY_MULTI_INSTANCE_MODE` | Enable multi-instance mode (`true`/`false`) |

## API Endpoints

### Public
- `GET /health` — Health check; returns version info

### Authenticated (requires `Authorization: Bearer <jwt>`)
- `/github/*` — Proxies to GitHub API (`repos/{owner}/{repo}/...`)
- `/gitlab/*` — Proxies to GitLab API (`projects/{owner%2Frepo}/...`)
- `/bitbucket/*` — Proxies to Bitbucket API (`repositories/{owner}/{repo}/...`)
- `GET /settings` — Returns current provider config (tokens redacted)

### Operator API (multi-instance mode only, requires `Authorization: Bearer <operator_token>`)
- `GET /` — App manifest
- `POST /instances` — Create instance
- `GET /instances/{id}` — Get instance
- `PUT /instances/{id}` — Update instance
- `DELETE /instances/{id}` — Delete instance

## Allowed API Paths (per provider)

Each provider restricts which upstream paths are accessible:

**GitHub** (`/github/...`):
- `git/`, `contents/`, `pulls/`, `branches/`, `merges/`, `statuses/`, `compare/`, `commits/`
- `issues/{id}/labels`

**GitLab** (`/gitlab/...`):
- `merge_requests/`
- `repository/files/`, `repository/commits/`, `repository/tree/`, `repository/compare/`, `repository/branches/`

**Bitbucket** (`/bitbucket/...`):
- `src/`

## Authentication Flow

1. Client sends `Authorization: Bearer <jwt>` where the JWT is signed with `GITGATEWAY_JWT_SECRET`
2. Server validates the JWT (HS256 only) and extracts `GatewayClaims` (email, app_metadata, user_metadata)
3. If `GITGATEWAY_ROLES` is set, the JWT's `app_metadata.roles` array must contain at least one matching role
4. On success, the server proxies the request to the upstream provider using its stored access token

## Two Operating Modes

**Single-instance** (default): One set of provider credentials for all requests, loaded from env vars.

**Multi-instance** (`GITGATEWAY_MULTI_INSTANCE_MODE=true`): Per-site credentials stored in the DB. Requests must include an `x-nf-sign` JWS header signed with `GITGATEWAY_OPERATOR_TOKEN` identifying which instance to use. This is Netlify's platform mode.

## Key Dependencies

- `go-chi/chi` — HTTP router
- `dgrijalva/jwt-go` — JWT parsing (HS256)
- `jinzhu/gorm` — ORM for instance storage
- `rs/cors` — CORS middleware
- `sebest/xff` — X-Forwarded-For handling
- `sirupsen/logrus` — Structured logging
- `spf13/cobra` — CLI framework
- `golang.org/x/oauth2` — Bitbucket token refresh
