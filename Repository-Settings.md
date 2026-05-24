# Repository Settings

This page covers settings that live in the consumer GitHub repository or
organization: repository features, starter files, secrets, variables, and the AI
environment bundle.

For app-server runtime variables and webhook routing, see
[App Server Settings](App-Server-Settings).

## Repository Features

Enable these features in the consumer repository:

| Feature     | Where                             | Why                                                                             |
| ----------- | --------------------------------- | ------------------------------------------------------------------------------- |
| Issues      | `Settings -> General -> Features` | Bugs, implementation tasks, labels, and PR conversation comments use issue APIs |
| Discussions | `Settings -> General -> Features` | Feature refinement and materialization start from Discussions                   |
| Actions     | `Settings -> Actions`             | Wrapper workflows call reusable GitVibe workflows                               |
| Webhooks    | `Settings -> Webhooks`            | GitHub delivers events to the app server                                        |

Create the Discussion category named by `GITVIBE_DISCUSSION_CATEGORY`; the
default category is `Ideas`.

## Starter Files

Install the consumer starter from the consumer repository root:

```bash
npx git-vibe-setup setup
```

The starter adds:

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

`git-vibe-setup` fetches `examples/consumer` from the selected GitVibe release.
The wrapper workflows are small repository-local entrypoints. They call reusable
workflows from the pinned GitVibe release.

To update existing GitVibe wrapper workflows after upgrading `git-vibe-setup`,
run:

```bash
npx git-vibe-setup update
```

The update command fetches `examples/consumer` from the latest stable GitVibe
release, rewrites only `.github/workflows/*.yml` GitVibe wrapper files, and pins
them to that release. It does not update `.github/git-vibe.yml`, `.git-vibe`,
secrets, or variables, and it refuses to overwrite workflow files that do not
look like GitVibe wrappers.

For prerelease testing, use a `git-vibe-setup` version that supports release
selection and pin the exact GitVibe release tag:

```bash
npx git-vibe-setup@<setup-version> update --release <git-vibe-release-tag>
```

For example, after publishing matching prereleases:

```bash
npx git-vibe-setup@3.0.4-rc.1 update --release v3.0.4-rc.1
```

The exact tag may be a prerelease tag. Consumer wrapper workflows can call
prerelease reusable workflows as long as that Git tag exists and contains the
reusable workflow files:

```yaml
jobs:
  validate:
    uses: markhuangai/git-vibe/.github/workflows/validate.yml@v3.0.4-rc.1
```

Use automatic prerelease lookup only when you explicitly want the latest
non-draft prerelease to be eligible:

```bash
npx git-vibe-setup@<setup-version> update --include-prereleases
```

## Fine-Grained PAT

Create `GITVIBE_GITHUB_TOKEN` as a fine-grained personal access token:

```text
GitHub account Settings -> Developer settings -> Personal access tokens -> Fine-grained tokens -> Generate new token
```

Token settings:

| Setting             | Value                                                       |
| ------------------- | ----------------------------------------------------------- |
| Resource owner      | The owner or organization that owns the consumer repository |
| Repository access   | Only selected repositories                                  |
| Selected repo       | The consumer repository GitVibe will manage                 |
| Account permissions | No access                                                   |

Repository permissions:

| Permission    | Access                  | Why                                                     |
| ------------- | ----------------------- | ------------------------------------------------------- |
| Metadata      | Read                    | Repository lookup, collaborator checks, metadata        |
| Variables     | Read                    | Reading variables such as `GITVIBE_BASE_BRANCH`         |
| Actions       | Read/write              | Workflow dispatch, workflow run lookup, artifacts       |
| Contents      | Read/write              | Branches, commits, contents, releases, merges           |
| Discussions   | Read/write              | Discussions, comments, labels                           |
| Issues        | Read/write              | Issues, comments, assignees, labels, milestones         |
| Pull requests | Read/write              | Pull requests, comments, labels, merges                 |
| Workflows     | Read/write              | Updating GitHub Actions workflow files                  |
| Secrets       | No access unless needed | Updating `GITVIBE_AI_ENV_JSON` after Codex auth refresh |

`Secrets` read/write is only needed when a `cli-codex` profile uses
`auth_json.from_bundle`. In that mode GitVibe writes refreshed Codex auth back
to the repository `GITVIBE_AI_ENV_JSON` secret.

Security details live in
[Security and Permissions](Security-and-Permissions#fine-grained-pat-permissions).

## Repository Secrets

Create secrets in:

```text
Repository Settings -> Secrets and variables -> Actions -> Secrets
```

| Secret                 | Required                          | Value                                                                     |
| ---------------------- | --------------------------------- | ------------------------------------------------------------------------- |
| `GITVIBE_GITHUB_TOKEN` | Yes                               | Fine-grained PAT with the permissions above                               |
| `GITVIBE_AI_ENV_JSON`  | Yes for AI stages                 | JSON object containing AI provider keys, endpoints, and optional CLI auth |
| `WEBHOOK_SECRET`       | Yes for GitVibe's deploy workflow | Shared secret mapped into the container as `GITHUB_WEBHOOK_SECRET`        |

Do not commit these values into `.github/git-vibe.yml` or repository files.

## Repository Variables

Create variables in:

```text
Repository Settings -> Secrets and variables -> Actions -> Variables
```

| Variable                      | Required | Value                                                                                                |
| ----------------------------- | -------- | ---------------------------------------------------------------------------------------------------- |
| `GITVIBE_BASE_BRANCH`         | No       | Base branch for workflow dispatch and implementation branches; empty means repository default branch |
| `GITVIBE_DISCUSSION_CATEGORY` | No       | Discussion category for feature issue conversion; default `Ideas`                                    |
| `GITVIBE_AI_MODEL`            | No       | Optional model override for the AI smoke workflow                                                    |

Variables are not secret. Do not store tokens, API keys, or OAuth values in
repository variables.

## AI Environment Bundle

`GITVIBE_AI_ENV_JSON` must be valid JSON. Every value must be a string.

Minimal OpenAI-compatible bundle:

```json
{
  "GITVIBE_AI_API_KEY": "your-provider-key",
  "GITVIBE_AI_BASE_URL": "https://api.provider.example/v1"
}
```

Optional CLI keys:

```json
{
  "CODEX_AUTH_JSON": "{\"tokens\":[]}",
  "CLAUDE_OAUTH_TOKEN": "your-oauth-token"
}
```

For Codex auth JSON, store escaped file contents:

```bash
jq -Rs . < ~/.codex/auth.json
```

Map these bundle keys from `.github/git-vibe.yml` profiles. Profile examples
live in [Configuration](Configuration#ai-profiles).

## Consumer Config

Repository settings and secrets only provide access. The runner still needs
`.github/git-vibe.yml` to know which AI profile and validation commands to use.

Minimum config checklist:

- At least one `ai.profiles` entry.
- Every `ai.stages` entry points to a `profile` or `role_group`.
- `tests.commands` matches the repository's validation gate.
- Role-group markdown files are filled when a stage uses `role_group`.

Use [Configuration](Configuration) for the full active config reference.
