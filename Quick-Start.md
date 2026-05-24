# Quick Start

This page is the setup path for a repository owner who wants to start using
GitVibe. It avoids architecture details and points to deeper pages only when
needed.

Use this page when you need to:

- install the starter files with `git-vibe-setup`,
- create the fine-grained GitHub token,
- add required repository secrets and variables,
- start the Docker app,
- configure the GitHub webhook,
- run the first GitVibe command or label.

For system design and internals, use the developer guides:
[Architecture](Architecture), [AI and Stage Contracts](AI-and-Stage-Contracts),
and [Development and Testing](Development-and-Testing).

## 1. Confirm Requirements

In the consumer repository:

- Issues are enabled.
- Discussions are enabled.
- GitHub Actions are enabled.
- You have admin access to create secrets and webhooks.

On the app host:

- Docker and Docker Compose are installed.
- The app can be reached from a public HTTPS URL.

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

For example, after publishing matching prereleases:

```bash
npx git-vibe-setup@3.0.4-rc.1 update --release v3.0.4-rc.1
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

## 4. Create The Fine-Grained Token

Create `GITVIBE_GITHUB_TOKEN` as a fine-grained personal access token:

```text
GitHub account Settings
-> Developer settings
-> Personal access tokens
-> Fine-grained tokens
-> Generate new token
```

Token settings:

| Setting             | Value                                              |
| ------------------- | -------------------------------------------------- |
| Resource owner      | The owner or organization that owns the repository |
| Repository access   | Only selected repositories                         |
| Selected repo       | The consumer repository GitVibe will manage        |
| Account permissions | No access                                          |

Repository permissions:

| Permission    | Access                  |
| ------------- | ----------------------- |
| Metadata      | Read                    |
| Variables     | Read                    |
| Actions       | Read/write              |
| Contents      | Read/write              |
| Discussions   | Read/write              |
| Issues        | Read/write              |
| Pull requests | Read/write              |
| Workflows     | Read/write              |
| Secrets       | No access unless needed |

`Secrets` read/write is only needed when a `cli-codex` profile uses
`auth_json.from_bundle`.

Read more:
[Fine-Grained PAT Permissions](Security-and-Permissions#fine-grained-pat-permissions).

## 5. Add Repository Secrets And Variables

Create repository or organization secrets:

```text
Repository Settings
-> Secrets and variables
-> Actions
-> Secrets
```

Required secrets:

| Secret                 | Value                                                                     |
| ---------------------- | ------------------------------------------------------------------------- |
| `GITVIBE_GITHUB_TOKEN` | Fine-grained PAT from the previous section                                |
| `GITVIBE_AI_ENV_JSON`  | JSON object with AI provider keys, endpoint values, and optional CLI auth |
| `WEBHOOK_SECRET`       | Shared webhook secret if you deploy the app from GitHub's deploy workflow |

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

## 6. Start The Docker App

On the host that will receive GitHub webhooks, run the GitVibe app container.

Example `.env`:

```env
GITHUB_REPOSITORY=owner/repo
GITHUB_WEBHOOK_SECRET=replace-with-webhook-secret
GITVIBE_GITHUB_TOKEN=replace-with-token
GITVIBE_DISCUSSION_CATEGORY=Ideas
GITVIBE_IMAGE=ghcr.io/markhuangai/git-vibe:v3.0.1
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

## 7. Configure The GitHub Webhook

In the consumer repository:

```text
Repository Settings
-> Webhooks
-> Add webhook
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

After saving the webhook, GitHub sends a `ping` event. A healthy delivery should
return `202`.

Read more: [Webhook Events](App-Server-Settings#webhook-events) and
[Signature Troubleshooting](App-Server-Settings#signature-troubleshooting).

## 8. Run The First GitVibe Action

Start with a read-only or planning-oriented action:

| Task                           | Human action                                                                      | Result                          |
| ------------------------------ | --------------------------------------------------------------------------------- | ------------------------------- |
| Investigate a bug issue        | Add `git-vibe:investigate` or comment `/git-vibe investigate`                     | Posts findings                  |
| Validate issue or discussion   | Add `git-vibe:validate`                                                           | Posts validation result         |
| Materialize feature discussion | After `gvi:validated`, add `git-vibe:approved` or comment `/git-vibe materialize` | Creates implementation issue(s) |
| Review an existing PR          | Add `git-vibe:review` to the pull request                                         | Runs review matrix              |

Command and label details live in
[Commands and Labels](Commands-and-Labels).
