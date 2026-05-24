# App Server Settings

This page covers settings that live on the self-hosted GitVibe app server:
Docker Compose, runtime environment variables, public routes, and GitHub
webhook setup.

For repository secrets, variables, and PAT permissions, see
[Repository Settings](Repository-Settings).

## Runtime Model

```mermaid
flowchart LR
  GitHub[GitHub webhook] -->|POST /webhooks| Proxy[Public HTTPS URL]
  Proxy --> App[GitVibe app server]
  App -->|GitHub API| Repo[Consumer repository]
```

The app accepts only:

| Purpose        | Method and path  |
| -------------- | ---------------- |
| Health check   | `GET /health`    |
| GitHub webhook | `POST /webhooks` |

All other routes return `404`.

## Runtime Environment

The app reads environment variables from the process or container. It does not
read `.github/git-vibe.yml`.

| Environment variable          | Required | Default                  | Purpose                                                    |
| ----------------------------- | -------- | ------------------------ | ---------------------------------------------------------- |
| `GITHUB_WEBHOOK_SECRET`       | Yes      | None                     | Shared secret used to verify `x-hub-signature-256`         |
| `GITVIBE_GITHUB_TOKEN`        | Yes      | None                     | Fine-grained PAT for app-side GitHub API calls             |
| `GITHUB_REPOSITORY`           | No       | Empty                    | Optional `owner/repo` for startup preflight                |
| `GITHUB_API_URL`              | No       | `https://api.github.com` | GitHub API base URL                                        |
| `GITVIBE_DISCUSSION_CATEGORY` | No       | `Ideas`                  | Preferred Discussion category for feature issue conversion |
| `PORT`                        | No       | `3000`                   | HTTP listen port inside the app process                    |

Use `GITHUB_REPOSITORY=owner/repo` when one app instance is dedicated to one
repository. Omit it only when the same app instance intentionally handles
multiple repositories; webhook payloads still carry their repository identity.

## Docker Compose

Example for one consumer repository:

```yaml
services:
  git-vibe-app:
    image: ghcr.io/markhuangai/git-vibe:v3.0.1
    container_name: git-vibe-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      GITHUB_REPOSITORY: owner/repo
      GITHUB_WEBHOOK_SECRET: ${GITHUB_WEBHOOK_SECRET:?GITHUB_WEBHOOK_SECRET is required}
      GITVIBE_GITHUB_TOKEN: ${GITVIBE_GITHUB_TOKEN:?GITVIBE_GITHUB_TOKEN is required}
      GITVIBE_DISCUSSION_CATEGORY: ${GITVIBE_DISCUSSION_CATEGORY:-Ideas}
```

Prefer a local uncommitted `.env` file for secrets:

```env
GITHUB_WEBHOOK_SECRET=replace-with-webhook-secret
GITVIBE_GITHUB_TOKEN=replace-with-token
```

After changing Compose or `.env`, recreate the container:

```bash
docker compose up -d --force-recreate
```

## Webhook Secret

The same exact string must exist in both places:

| Place                                   | Value                      |
| --------------------------------------- | -------------------------- |
| GitHub webhook `Secret` field           | Shared webhook secret      |
| Running app env `GITHUB_WEBHOOK_SECRET` | Same shared webhook secret |

Use a hex secret to avoid YAML and shell interpolation surprises:

```bash
openssl rand -hex 32
```

The secret does not need to be 32 characters. The command above returns 64 hex
characters, which is a safe practical default.

## Public URL

Expose the app through HTTPS before configuring GitHub's webhook.

| Purpose             | URL                                        |
| ------------------- | ------------------------------------------ |
| Health check        | `https://your-public-gitvibe-url/health`   |
| Webhook payload URL | `https://your-public-gitvibe-url/webhooks` |

Check routing:

```bash
curl -fsS https://your-public-gitvibe-url/health
```

Expected response:

```json
{ "ok": true }
```

If multiple GitVibe containers are running, verify the hostname routes to the
right container by watching that container's logs while sending a request.

## Webhook Events

Create a repository webhook in the consumer repository:

```text
Repository Settings -> Webhooks -> Add webhook
```

Webhook fields:

| Field            | Value                                                   |
| ---------------- | ------------------------------------------------------- |
| Payload URL      | `https://your-public-gitvibe-url/webhooks`              |
| Content type     | `application/json`                                      |
| Secret           | Same value as the running app's `GITHUB_WEBHOOK_SECRET` |
| SSL verification | Enabled                                                 |

Select these events:

```text
Issues
Issue comments
Sub-issues
Discussions
Discussion comments
Pull requests
Pull request reviews
```

Do not select "Send me everything".

## Signature Troubleshooting

Unsigned request:

```bash
curl -i -X POST https://your-public-gitvibe-url/webhooks \
  -H 'content-type: application/json' \
  --data '{}'
```

Expected response:

```json
{ "error": "missing GitHub signature" }
```

Expected app log:

```text
[git-vibe] app error: missing GitHub signature
```

If the response appears but the expected container does not log it, the public
hostname is routed to the wrong backend.

Wrong secret test:

```bash
BODY='{"zen":"debug","repository":{"name":"repo","owner":{"login":"owner"}}}'
SIG="$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac 'wrong-secret' | sed 's/^.* //')"

curl -i -X POST https://your-public-gitvibe-url/webhooks \
  -H 'content-type: application/json' \
  -H 'x-github-event: ping' \
  -H "x-hub-signature-256: sha256=$SIG" \
  --data-binary "$BODY"
```

Expected response:

```json
{ "error": "invalid GitHub signature" }
```

If GitHub still reports `401` after routing is correct, the GitHub webhook
Secret field and the running container's `GITHUB_WEBHOOK_SECRET` do not match.

## Startup Logs

Healthy startup for a dedicated repository looks like:

```text
[git-vibe] app server listening on :3000
[git-vibe] bootstrapped labels for owner/repo
[git-vibe] startup preflight ok: GitHub Discussions available for owner/repo using category "Ideas"
```

If `GITHUB_REPOSITORY` is omitted, startup preflight is skipped and repository
checks happen on the first webhook for each repository.
