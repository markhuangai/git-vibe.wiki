# Setup Requirements

This page is the preflight checklist. Detailed settings are split by where they
live:

| Setting area                                                                  | Page                                                 |
| ----------------------------------------------------------------------------- | ---------------------------------------------------- |
| GitHub repository features, starter files, secrets, variables, AI bundle | [Repository Settings](Repository-Settings)           |
| App runtime env, Docker Compose, public URL, and GitHub App webhooks     | [App Server Settings](App-Server-Settings)           |
| `.github/git-vibe.yml`, AI profiles, stages, tests                       | [Configuration](Configuration)                       |
| App permissions and trust boundaries                                     | [Security and Permissions](Security-and-Permissions) |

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
    Webhook[GitHub App webhook]
    Actions[Actions runner]
    API[GitHub API]
  end

  Webhook --> Server
  Server --> API
  Server --> Actions
  Actions --> Config
  Actions --> Secrets
```

## Repository Checklist

| Requirement                                 | Where to configure                                                           |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| Issues enabled                              | Repository `Settings -> General -> Features`                                 |
| Discussions enabled, optional               | Repository `Settings -> General -> Features`                                 |
| Discussion category exists, default `Ideas` | Required only when using Discussion-backed feature workflows                  |
| Actions enabled                             | Repository `Settings -> Actions`                                             |
| Starter files installed                     | `npx git-vibe-setup setup`                                                   |
| Existing workflow wrappers updated          | `npx git-vibe-setup update`                                                  |
| Optional prerelease wrapper test            | `npx git-vibe-setup@<setup-version> update --release <git-vibe-release-tag>` |
| GitHub App installed                        | GitHub App installation page                                                 |
| Repository secrets created                  | Repository `Settings -> Secrets and variables -> Actions -> Secrets`         |
| Optional repository variables created       | Repository `Settings -> Secrets and variables -> Actions -> Variables`       |

Exact token and secret settings live in
[Repository Settings](Repository-Settings).

## Host Checklist

| Requirement                     | Notes                                                                  |
| ------------------------------- | ---------------------------------------------------------------------- |
| Public HTTPS endpoint           | GitHub must reach `POST /webhooks`                                     |
| Docker and Docker Compose       | Required for the packaged container path                               |
| Node `22` plus Corepack         | Required only for local source builds                                  |
| Trusted runner for CLI adapters | `cli-codex` and `cli-claude-code` bypass native CLI permission prompts |
| Network egress controls         | Required when prompt-guided web policy is not strict enough            |

Runtime variables, Compose examples, webhook fields, and routing checks live in
[App Server Settings](App-Server-Settings).

## Endpoint Checklist

| Purpose        | Method and path  |
| -------------- | ---------------- |
| Health check   | `GET /health`    |
| GitHub webhook | `POST /webhooks` |

The GitHub webhook Payload URL is:

```text
https://your-public-gitvibe-url/webhooks
```

## Setup Checklist

```mermaid
flowchart TD
  A[Install starter files] --> B[Configure .github/git-vibe.yml]
  B --> C[Create repository secrets and variables]
  C --> D[Start app server]
  D --> E[Install GitHub App]
  E --> F[GitHub App webhooks bootstrap labels]
  F --> G[Run AI smoke test if needed]
  G --> H[Trigger investigation, validation, or materialization]
```

## Official Setup Links

| Task               | Link                                                                                                                                                                                                                 |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Git setup          | [Set up Git - GitHub Docs](https://docs.github.com/en/get-started/git-basics/set-up-git)                                                                                                                             |
| Docker install     | [Docker Engine install docs](https://docs.docker.com/engine/install/)                                                                                                                                                |
| Docker Desktop     | [Docker Desktop docs](https://docs.docker.com/desktop/)                                                                                                                                                              |
| Node.js            | [Download Node.js](https://nodejs.org/en/download)                                                                                                                                                                   |
| Corepack           | [Corepack README](https://github.com/nodejs/corepack)                                                                                                                                                                |
| pnpm               | [pnpm installation](https://pnpm.io/installation)                                                                                                                                                                    |
| GitHub Discussions | [Enable GitHub Discussions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/enabling-or-disabling-github-discussions-for-a-repository) |
| GitHub secrets     | [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/security-for-github-actions/security-guides/using-secrets-in-github-actions)                                                            |
| GitHub variables   | [Store information in variables](https://docs.github.com/actions/learn-github-actions/environment-variables)                                                                                                         |
| GitHub Apps        | [About creating GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps)                                                                                                        |
| GitHub webhooks    | [About webhooks](https://docs.github.com/articles/creating-webhooks)                                                                                                                                                 |
