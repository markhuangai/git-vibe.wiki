# Quick Start

This page is the setup path for a repository owner who wants to start using
GitVibe. It avoids architecture details and points to deeper pages only when
needed.

Use this page when you need to:

- install the starter files with `git-vibe-setup`,
- configure `.github/git-vibe.yml`,
- add required AI secrets and repository variables,
- run the GitVibe app server,
- install the GitVibe GitHub App,
- run the first GitVibe command or label.

For system design and internals, use the developer guides:
[Architecture](Architecture), [AI and Stage Contracts](AI-and-Stage-Contracts),
and [Development and Testing](Development-and-Testing).

## 1. Confirm Requirements

In the consumer repository:

- Issues are enabled.
- GitHub Actions are enabled.
- Discussions are enabled only if you want feature refinement or
  materialization from Discussions.
- You have admin access to install GitHub Apps and create Actions secrets.

On the app host:

- Docker and Docker Compose are installed.
- The app can be reached from a public HTTPS URL.
- You have the registered GitHub App ID, private key, and webhook secret.

For the full preflight checklist, see
[Setup Requirements](Setup-Requirements).

## 2. Install Starter Files

Run this from the consumer repository root:

```bash
npx git-vibe-setup setup
```

The installer adds the files GitVibe needs:

```text
.github/git-vibe.yml
.github/workflows/address-feedback.yml
.github/workflows/develop.yml
.github/workflows/investigate.yml
.github/workflows/materialize.yml
.github/workflows/review.yml
.github/workflows/validate.yml
.git-vibe/role-group/correctness.md
.git-vibe/role-group/maintainability.md
.git-vibe/role-group/security.md
```

The installer fetches `examples/consumer` from the latest stable GitVibe
release, pins reusable workflow refs to that release, and refuses to overwrite
existing files.

Read more: [Repository Settings](Repository-Settings#starter-files).

To refresh existing GitVibe wrapper workflows after upgrading
`git-vibe-setup`, run:

```bash
npx git-vibe-setup update
```

`update` rewrites only `.github/workflows/*.yml` GitVibe wrapper files and
pins them to the latest stable GitVibe release. It does not change
`.github/git-vibe.yml`, `.git-vibe`, secrets, or variables, and it refuses to
overwrite same-named workflow files that do not look like GitVibe wrappers.

For prerelease testing, use a `git-vibe-setup` version that supports release
selection and pin an exact GitVibe release tag:

```bash
npx git-vibe-setup@<setup-version> update --release <git-vibe-release-tag>
```

Use `--include-prereleases` only when automatic latest-release lookup should be
allowed to choose prereleases:

```bash
npx git-vibe-setup@<setup-version> update --include-prereleases
```

## 3. Configure `.github/git-vibe.yml`

Open:

```text
.github/git-vibe.yml
```

At minimum:

- configure one `ai.profiles` entry,
- route each `ai.stages` entry to a `profile` or `role_group`,
- set `tests.commands` to the repository's validation commands,
- adjust `.git-vibe/role-group/*.md` if you use role groups.

Read more: [Configuration](Configuration).

## 4. Add Repository Secrets And Variables

Create repository or organization secrets:

```text
Repository Settings
-> Secrets and variables
-> Actions
-> Secrets
```

Required for AI stages:

| Secret                | Value                                                                     |
| --------------------- | ------------------------------------------------------------------------- |
| `GITVIBE_AI_ENV_JSON` | JSON object with AI provider keys, endpoint values, and optional CLI auth |

Minimal `GITVIBE_AI_ENV_JSON`:

```json
{
  "GITVIBE_AI_API_KEY": "your-provider-key",
  "GITVIBE_AI_BASE_URL": "https://api.provider.example/v1"
}
```

Optional repository variables:

```text
Repository Settings
-> Secrets and variables
-> Actions
-> Variables
```

| Variable                      | Value                                                         |
| ----------------------------- | ------------------------------------------------------------- |
| `GITVIBE_BASE_BRANCH`         | Base branch for workflow dispatch and implementation branches |
| `GITVIBE_DISCUSSION_CATEGORY` | Discussion category, default `Ideas`                          |
| `GITVIBE_AI_MODEL`            | Optional AI smoke-test model override                         |

Read more: [Repository Settings](Repository-Settings).

## 5. Run The App Server

On the host that receives GitHub App webhooks, run the GitVibe app container.

Example `.env`:

```env
GITHUB_APP_ID=123456
GITHUB_WEBHOOK_SECRET=replace-with-webhook-secret
GITVIBE_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----..."
GITVIBE_DISCUSSION_CATEGORY=Ideas
GITVIBE_IMAGE=ghcr.io/markhuangai/git-vibe:latest
```

Start or recreate the app:

```bash
docker compose up -d --force-recreate
```

Check local health:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{ "ok": true }
```

Check public health after configuring your reverse proxy, tunnel, or load
balancer:

```bash
curl https://your-public-gitvibe-url/health
```

Read more: [App Server Settings](App-Server-Settings#docker-compose).

## 6. Install The GitHub App

Register or update the GitVibe GitHub App with:

```text
Homepage URL: https://markhuang.ai/manuals/git-vibe
Setup URL: https://markhuang.ai/manuals/git-vibe/repository-settings
Webhook URL: https://git-vibe.markhuang.ai/webhooks
Callback URL: blank
Request user authorization during installation: off
Device flow: off
```

GitHub Apps receive installation events by default. Subscribe the App to the
repository events GitVibe handles:

```text
Issues
Issue comments
Sub-issues
Discussions
Discussion comments
Pull requests
Pull request reviews
Workflow job
Workflow run
```

Install the App on the repositories you want GitVibe to manage. Customer
repositories do not create repo-level webhooks or `GITVIBE_GITHUB_TOKEN`
secrets.

Read more: [App Server Settings](App-Server-Settings#github-app-settings).

## 7. Run The First GitVibe Action

Start with a read-only or planning-oriented action:

| Task                           | Human action                                                                      | Result                          |
| ------------------------------ | --------------------------------------------------------------------------------- | ------------------------------- |
| Investigate a bug issue        | Add `git-vibe:investigate` or comment `/git-vibe investigate`                     | Posts findings                  |
| Validate issue or discussion   | Add `git-vibe:validate`                                                           | Posts validation result         |
| Materialize feature discussion | After `gvi:validated`, add `git-vibe:approved` or comment `/git-vibe materialize` | Creates implementation issue(s) |
| Review an existing PR          | Add `git-vibe:review` to the pull request                                         | Runs review matrix              |

Command and label details live in
[Commands and Labels](Commands-and-Labels).
