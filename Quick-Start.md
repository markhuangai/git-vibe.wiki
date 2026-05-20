# Quick Start

This page installs GitVibe into a consumer repository and connects it to the
self-hosted GitVibe app server. It is written for first-time operators: the
steps are the normal setup path, with short explanations and official install
links included.

## What You Are Building

GitVibe has two connected parts:

```mermaid
flowchart LR
  Student[You] --> Repo[Your GitHub repository]
  Repo --> Config[.github/git-vibe.yml, wrapper workflows, and role files]
  GitHub[GitHub] -->|webhook event| Server[GitVibe app server]
  Server -->|starts workflow| Actions[GitHub Actions runner]
  Actions -->|runs AI stage| AI[AI provider or CLI]
  Actions -->|comments, labels, commits, PRs| Repo
```

Plain-language terms:

| Term               | Meaning                                                                         |
| ------------------ | ------------------------------------------------------------------------------- |
| Repository         | The GitHub project where issues, discussions, workflows, and pull requests live |
| GitVibe app server | A small web server that listens for GitHub events                               |
| Webhook            | GitHub calling your server when something happens                               |
| Workflow           | A GitHub Actions automation file                                                |
| Secret             | A private value stored in GitHub, such as a token or API key                    |
| Variable           | Non-secret configuration, such as a branch name                                 |
| PAT                | Personal access token; GitVibe uses it to call GitHub APIs                      |
| Docker             | Runs the GitVibe app server in a container                                      |

## Flow

```mermaid
flowchart TD
  A[1. Check requirements] --> B[2. Install consumer starter]
  B --> C[3. Configure GitVibe]
  C --> D[4. Add secrets and variables]
  D --> E[5. Run app server]
  E --> F[6. Create webhook]
  F --> G[7. Use GitVibe]
```

## 1. Check Requirements

Before installing starter files, confirm the repository and host meet
[Setup Requirements](Setup-Requirements).

### Install Tools

Use the official docs for your operating system.

| Tool              | Why you need it                                       | Install link                                                                                                |
| ----------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Git               | Copy files, commit config, and work with repositories | [Set up Git - GitHub Docs](https://docs.github.com/en/get-started/git-basics/set-up-git)                    |
| Docker Desktop    | Easiest Docker install for a personal computer        | [Docker Desktop docs](https://docs.docker.com/desktop/)                                                     |
| Docker Engine     | Docker install path for Linux servers                 | [Docker Engine install docs](https://docs.docker.com/engine/install/)                                       |
| Node.js           | Required when building or running GitVibe from source | [Download Node.js](https://nodejs.org/en/download)                                                          |
| Corepack and pnpm | Package manager tooling for local source builds       | [Corepack README](https://github.com/nodejs/corepack) and [pnpm installation](https://pnpm.io/installation) |

Check Docker:

```bash
docker --version
docker compose version
```

Check Node:

```bash
node --version
corepack --version
```

GitVibe expects Node `22` for local source builds. GitHub workflows install Node
`22` and pnpm `10.33.3` automatically.

### Check GitHub Repository Features

In the repository where GitVibe will run:

| Feature           | Where                                                                         | Official docs                                                                                                                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Issues            | Repository `Settings` -> `General` -> `Features`                              | GitHub repository settings                                                                                                                                                                                           |
| Discussions       | Repository `Settings` -> `General` -> `Features`                              | [Enable GitHub Discussions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/enabling-or-disabling-github-discussions-for-a-repository) |
| Actions secrets   | Repository `Settings` -> `Secrets and variables` -> `Actions` -> `Secrets`    | [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/security-for-github-actions/security-guides/using-secrets-in-github-actions)                                                            |
| Actions variables | Repository `Settings` -> `Secrets and variables` -> `Actions` -> `Variables`  | [Store information in variables](https://docs.github.com/actions/learn-github-actions/environment-variables)                                                                                                         |
| Webhooks          | Repository `Settings` -> `Webhooks`                                           | [About webhooks](https://docs.github.com/articles/creating-webhooks)                                                                                                                                                 |
| Fine-grained PAT  | GitHub account `Settings` -> `Developer settings` -> `Personal access tokens` | [Managing personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)                                                               |

You need admin access to configure webhooks and repository secrets. If you only
have write access, ask the repository owner to complete those parts.

## 2. Install The Consumer Starter

Run this from the repository that should use GitVibe:

```bash
npx --package=git-vibe-setup git-vibe-setup
```

`git-vibe-setup` fetches the latest stable `markhuangai/git-vibe` release,
copies the packaged consumer starter, pins reusable workflow refs to that
release tag, and stops before writing if any target file already exists. It
does not authenticate to GitHub, create commits, open pull requests, or write
secrets and variables.

The starter contains:

```text
.github/
  git-vibe.yml
  workflows/
    address-feedback.yml
    decompose.yml
    develop.yml
    investigate.yml
    materialize.yml
    review.yml
    validate.yml
.git-vibe/
  role-group/
    correctness.md
    maintainability.md
    security.md
```

The wrapper workflows call GitVibe's reusable workflows. The config file tells
the runner which AI profiles, role groups, and validation commands to use.

## 3. Configure GitVibe

Edit:

```text
.github/git-vibe.yml
```

At minimum, configure:

- `ai.profiles` with at least one profile.
- `ai.stages` so every stage names `profile` or `role_group`.
- `.git-vibe/role-group/*.md` when a stage uses `role_group`.
- `tests.commands` with the consumer repository validation commands.

For a first setup, use one AI profile for every stage and role group. The
profile says:

- which adapter to use,
- which model to call,
- where to find the API key in `GITVIBE_AI_ENV_JSON`,
- which stages use the profile.

Use [Configuration](Configuration) as the canonical reference. That page also
explains which example keys are implemented today and which are planned config
shape.

## 4. Add Secrets And Variables

Create repository or organization secrets in GitHub:

```text
Repository Settings -> Secrets and variables -> Actions -> Secrets
```

| Secret                 | What to put there                                                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `GITVIBE_GITHUB_TOKEN` | Fine-grained PAT with the permissions in [Security and Permissions](Security-and-Permissions#fine-grained-pat-permissions) |
| `GITVIBE_AI_ENV_JSON`  | JSON object containing AI provider keys, endpoint values, and optional CLI auth                                            |
| `WEBHOOK_SECRET`       | A long random string shared between GitHub webhook settings and the app server                                             |

Example `GITVIBE_AI_ENV_JSON`:

```json
{
  "GITVIBE_AI_API_KEY": "your-provider-key",
  "GITVIBE_AI_BASE_URL": "https://api.provider.example/v1"
}
```

Every value in `GITVIBE_AI_ENV_JSON` must be a string. Do not commit this JSON
into the repository.

Create optional repository variables in:

```text
Repository Settings -> Secrets and variables -> Actions -> Variables
```

| Variable                      | When to use it                                        |
| ----------------------------- | ----------------------------------------------------- |
| `GITVIBE_BASE_BRANCH`         | Use a branch other than the repository default branch |
| `GITVIBE_DISCUSSION_CATEGORY` | Use a Discussion category other than `Ideas`          |
| `GITVIBE_AI_MODEL`            | Override the model used by the AI smoke test          |

Variables are not secret. Do not put tokens or API keys in variables.

## 5. Run The App Server

The app server receives webhooks from GitHub. Docker Compose is the simplest
path when you are learning or testing.

Run Docker Compose from the GitVibe project directory:

```bash
GITHUB_WEBHOOK_SECRET=replace-with-your-webhook-secret \
GITVIBE_GITHUB_TOKEN=replace-with-your-token \
docker compose up -d
```

Check that the server is alive:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{ "ok": true }
```

Local source run from the GitVibe project directory:

```bash
corepack pnpm build:app
GITHUB_WEBHOOK_SECRET=replace-with-your-webhook-secret \
GITVIBE_GITHUB_TOKEN=replace-with-your-token \
corepack pnpm start
```

If you run this on your laptop, GitHub cannot reach `localhost` directly. The
webhook needs a public HTTPS URL, such as a deployed server or a tunnel. Webhook
mode is the implemented production path; relay and polling modes are planned
config shape in GitVibe.

Runtime variables are documented in
[Runtime Environment](Setup-Requirements#runtime-environment).

## 6. Create The Repository Webhook

In the consumer repository, create a webhook:

```text
Repository Settings -> Webhooks -> Add webhook
```

| Field            | Value                                                              |
| ---------------- | ------------------------------------------------------------------ |
| Payload URL      | `https://your-public-gitvibe-url/webhooks`                         |
| Content type     | `application/json`                                                 |
| Secret           | Same value as `GITHUB_WEBHOOK_SECRET` or deployed `WEBHOOK_SECRET` |
| SSL verification | Enabled                                                            |

Select the events listed in
[Webhook Events](Setup-Requirements#webhook-events). Do not use "Send me
everything".

## 7. Use GitVibe

Start with investigation, validation, or decomposition because those do not
write code.

| Task                                     | Human action                                                                      | Result                                           |
| ---------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------ |
| Investigate a bug issue                  | Add `git-vibe:investigate` or comment `/git-vibe investigate`                     | Runs `investigate.yml` and posts findings        |
| Validate issue or discussion             | Add `git-vibe:validate`                                                           | Runs `validate.yml`                              |
| Decompose a validated feature discussion | Add `git-vibe:decompose` after `gvi:validated` exists                             | Runs `decompose.yml` and posts a story-unit plan |
| Approve investigated issue               | Add `git-vibe:approved` after `gvi:investigated` exists                           | Runs `develop.yml`                               |
| Materialize feature discussion           | Add `git-vibe:approved` to the discussion after `gvi:decomposed` exists           | Runs `materialize.yml` and creates an issue      |
| Review an existing PR                    | Add `git-vibe:review` to the pull request                                         | Runs `review.yml`                                |
| Address PR feedback                      | Submit a trusted changes-requested review or comment `/git-vibe address-feedback` | Runs `address-feedback.yml`                      |

If a comment command is accepted, GitVibe adds a rocket reaction or posts a
queued workflow comment.

Command and label details live in
[Commands and Labels](Commands-and-Labels).

## Mental Model

```mermaid
flowchart TD
  A[Human writes issue or discussion] --> B[Trusted maintainer asks GitVibe to analyze]
  B --> C[GitVibe runs an AI stage]
  C --> D[GitVibe validates structured output]
  D --> E{Does this stage write code?}
  E -->|no| F[Post comment and labels]
  E -->|yes| G[Commit to issue branch or existing PR branch]
  G --> H[Run PR review when a PR is available]
  H --> I[Human reviews and merges]
```

GitVibe is not a replacement for review. It is an automation helper that keeps
approval, labels, pull requests, and merge decisions in GitHub.

## First Bug Fix Path

```mermaid
sequenceDiagram
  participant Reporter
  participant Issue
  participant Maintainer
  participant App as GitVibe app
  participant WF as GitVibe workflows
  participant PR

  Reporter->>Issue: Open bug report
  Maintainer->>Issue: Add git-vibe:investigate
  App->>WF: Dispatch investigate.yml
  WF->>Issue: Post findings and readiness
  Maintainer->>Issue: Add git-vibe:approved
  App->>WF: Dispatch develop.yml
  WF->>Issue: Implement and validate
  WF->>PR: Create or update pull request
  WF->>PR: Run PR review matrix
  Maintainer->>PR: Review and merge
```
