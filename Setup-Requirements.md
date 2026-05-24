# Setup Requirements

This page owns prerequisites, secrets, variables, runtime environment, and
webhook setup. Configuration file details live in [Configuration](Configuration).
For the step-by-step setup path, see [Quick Start](Quick-Start).

## Components

```mermaid
flowchart LR
  subgraph ConsumerRepo[Consumer repository]
    Config[.github/git-vibe.yml]
    Wrappers[wrapper workflows]
    Secrets[repo or org secrets]
  end

  subgraph Host[Self-hosted GitVibe host]
    Server[GitVibe app server]
    RuntimeEnv[runtime environment]
  end

  subgraph GitHub[GitHub]
    Webhook[repository webhook]
    Actions[Actions runner]
    API[GitHub API]
  end

  Webhook --> Server
  Server --> API
  Server --> Actions
  Actions --> Config
  Actions --> Secrets
```

## Repository Prerequisites

| Requirement                | Why                                                                                                                                                                                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub Issues enabled      | Bugs, implementation issues, PR labels, and PR conversation comments use issue APIs                                                                                                                                                                                                             |
| GitHub Discussions enabled | Feature refinement and feature issue conversion use Discussions; see [GitHub's Discussions setup docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/enabling-or-disabling-github-discussions-for-a-repository) |
| Discussion category exists | The app startup preflight looks for `GITVIBE_DISCUSSION_CATEGORY`, default `Ideas`                                                                                                                                                                                                              |
| GitHub Actions enabled     | Consumer wrapper workflows call reusable GitVibe workflows                                                                                                                                                                                                                                      |
| GitVibe starter installed  | Provides `.github/git-vibe.yml`, wrapper workflows, and `.git-vibe/role-group` files                                                                                                                                                                                                            |

Feature requests submitted through the issue form can be converted into linked
Discussions. If Discussions are disabled or the category is missing, GitVibe
posts a setup error comment instead of silently losing the request.

## Host Prerequisites

| Requirement                     | Notes                                                                                                                                                                                                |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Public HTTPS endpoint           | Production webhook mode requires GitHub to reach `POST /webhooks`                                                                                                                                    |
| Node `22`                       | Required for local app builds and GitHub workflow execution; install from [nodejs.org](https://nodejs.org/en/download)                                                                               |
| pnpm `10.33.3` or Corepack      | Workflows install pnpm `10.33.3`; local development uses Corepack. See [Corepack](https://github.com/nodejs/corepack) and [pnpm installation](https://pnpm.io/installation)                          |
| Docker and Docker Compose       | Required for the packaged app deployment path. Use [Docker Desktop](https://docs.docker.com/desktop/) on a personal computer or [Docker Engine](https://docs.docker.com/engine/install/) on a server |
| Trusted runner for CLI adapters | `cli-codex` and `cli-claude-code` bypass native CLI permission prompts                                                                                                                               |

Webhook mode is the implemented production path. Relay, Actions-native receiver,
and polling modes exist as planned config shape; see
[Event Delivery](Architecture#event-delivery).

## Repository Secrets

| Secret                 | Required                    | Used by                   | Purpose                                                       |
| ---------------------- | --------------------------- | ------------------------- | ------------------------------------------------------------- |
| `GITVIBE_GITHUB_TOKEN` | Yes                         | App server and workflows  | Fine-grained PAT for GitHub writes                            |
| `GITVIBE_AI_ENV_JSON`  | Yes for AI stages           | Workflows and AI adapters | JSON string bundle for provider keys, base URLs, and CLI auth |
| `WEBHOOK_SECRET`       | Yes for app deploy workflow | Deploy workflow           | Mapped into the container as `GITHUB_WEBHOOK_SECRET`          |

Do not commit secrets into `.github/git-vibe.yml`. Token permissions are
documented in
[Fine-Grained PAT Permissions](Security-and-Permissions#fine-grained-pat-permissions).
GitHub's secret setup flow is documented in
[Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/security-for-github-actions/security-guides/using-secrets-in-github-actions).

## Repository Variables

| Variable                      | Required | Used by                              | Purpose                                                                                                  |
| ----------------------------- | -------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `GITVIBE_BASE_BRANCH`         | No       | App dispatch and runner branch logic | Base branch for workflow dispatch and new implementation branches; empty means repository default branch |
| `GITVIBE_DISCUSSION_CATEGORY` | No       | App deployment                       | Discussion category for feature issue conversion; default `Ideas`                                        |
| `GITVIBE_AI_MODEL`            | No       | AI smoke workflow                    | Optional model override for the local proxy smoke test                                                   |

The example config contains `runner.default`, but the current wrapper workflows
pass runner labels through workflow inputs. Change the consumer wrapper workflow
inputs when you need a different runner label.
GitHub's variable setup flow is documented in
[Store information in variables](https://docs.github.com/actions/learn-github-actions/environment-variables).

## Runtime Environment

The self-hosted app reads runtime environment variables, not
`.github/git-vibe.yml`.

| Environment variable          | Required | Default                  | Purpose                                                    |
| ----------------------------- | -------- | ------------------------ | ---------------------------------------------------------- |
| `GITHUB_WEBHOOK_SECRET`       | Yes      | None                     | Shared secret used to verify `x-hub-signature-256`         |
| `GITVIBE_GITHUB_TOKEN`        | Yes      | None                     | Fine-grained PAT for app-side GitHub API calls             |
| `GITHUB_API_URL`              | No       | `https://api.github.com` | GitHub API base URL                                        |
| `GITHUB_REPOSITORY`           | No       | Empty                    | Optional `owner/repo` for startup preflight                |
| `GITVIBE_DISCUSSION_CATEGORY` | No       | `Ideas`                  | Preferred Discussion category for feature issue conversion |
| `PORT`                        | No       | `3000`                   | HTTP listen port inside the app process                    |

Docker Compose exposes container port `3000` to host port `3000`. Change the
Compose port mapping or an override file when the host port differs.

## Webhook Events

Configure a repository webhook with these events:

```text
Issues
Issue comments
Sub-issues
Discussions
Discussion comments
Pull requests
Pull request reviews
```

The app endpoint is:

```text
POST /webhooks
```

Health checks use:

```text
GET /health
```

GitHub's webhook concepts and setup UI are documented in
[About webhooks](https://docs.github.com/articles/creating-webhooks).

## AI Environment Bundle

`GITVIBE_AI_ENV_JSON` must be valid JSON where every value is a string.

```json
{
  "GITVIBE_AI_API_KEY": "...",
  "GITVIBE_AI_BASE_URL": "https://api.provider.example/v1",
  "CODEX_AUTH_JSON": "{\"tokens\":[]}",
  "CLAUDE_OAUTH_TOKEN": "..."
}
```

Profile-specific mapping is documented in
[AI Profiles](Configuration#ai-profiles).

For Codex auth JSON, store escaped file contents:

```bash
jq -Rs . < ~/.codex/auth.json
```

## Setup Checklist

```mermaid
flowchart TD
  A[Run git-vibe-setup] --> B[Configure .github/git-vibe.yml]
  B --> C[Create PAT with required permissions]
  C --> D[Create repository secrets]
  D --> E[Start app server]
  E --> F[Create repository webhook]
  F --> G[Run AI smoke test if needed]
  G --> H[Trigger investigation, validation, or materialization]
```
