# Security And Permissions

GitVibe keeps authority in GitHub. AI can recommend and produce structured
results, but trusted humans control approval, protected labels, review, and
merge decisions.

## Security Boundaries

```mermaid
flowchart TD
  A[GitHub webhook] --> B[Verify HMAC signature]
  B --> C[Check repository actor permission]
  C --> D{Trusted action?}
  D -->|no| E[Reject command or remove protected label]
  D -->|yes| F[Dispatch workflow or update GitHub state]
  F --> G[AI stage returns JSON]
  G --> H[Schema validation]
  H --> I[Deterministic write code]
  I --> J[Human review and merge]
```

Rules:

- Webhook bodies must pass `x-hub-signature-256` verification.
- Commands and protected labels require `write`, `maintain`, or `admin`.
- `gvi:` labels are internal runtime labels.
- AI output must validate against a stage schema before writes.
- GitVibe can open or update PRs, but does not approve or merge its own PRs.
- PR feedback writes are blocked when the PR head branch is in another
  repository.
- Web safety rules are prompt guidance, not a hard network boundary. Use runner
  or network egress controls for strict web isolation.

## Fine-Grained PAT Permissions

Create a fine-grained PAT scoped to the managed repository. Use the narrowest
repository set possible:

| Token setting       | Value                                              |
| ------------------- | -------------------------------------------------- |
| Resource owner      | The owner or organization that owns the repository |
| Repository access   | Only selected repositories                         |
| Selected repo       | The consumer repository GitVibe will manage        |
| Account permissions | No access                                          |

| Permission    | Access                  | Required for                                               |
| ------------- | ----------------------- | ---------------------------------------------------------- |
| Metadata      | Read                    | Repository lookup, collaborator checks, metadata           |
| Variables     | Read                    | Reading repository variables such as `GITVIBE_BASE_BRANCH` |
| Actions       | Read/write              | Workflow dispatch, workflow run lookup, artifacts          |
| Contents      | Read/write              | Branches, commits, contents, releases, merges              |
| Discussions   | Read/write              | Discussions, comments, labels                              |
| Issues        | Read/write              | Issues, comments, assignees, labels, milestones            |
| Pull requests | Read/write              | Pull requests, comments, labels, merges                    |
| Workflows     | Read/write              | Updating GitHub Actions workflow files                     |
| Secrets       | No access unless needed | Updating `GITVIBE_AI_ENV_JSON` after Codex auth refresh    |

`Secrets` read/write is only needed when a `cli-codex` profile uses
`auth_json.from_bundle`, because GitVibe writes refreshed Codex auth back to the
repository secret.

## Token Placement

| Token or secret         | Store in                                           | Never store in                               |
| ----------------------- | -------------------------------------------------- | -------------------------------------------- |
| `GITVIBE_GITHUB_TOKEN`  | Repository or organization secret, app runtime env | `.github/git-vibe.yml`, issue comments, logs |
| `GITVIBE_AI_ENV_JSON`   | Repository or organization secret                  | Repository files                             |
| `GITHUB_WEBHOOK_SECRET` | App runtime env                                    | Repository files                             |
| `WEBHOOK_SECRET`        | Repository secret for app deploy workflow          | Repository files                             |

Runner logging redacts values from `GITVIBE_AI_ENV_JSON` and sensitive
environment variable names. Do not rely on redaction as a substitute for narrow
tokens.

## Trusted Actor Model

```mermaid
flowchart LR
  Actor[Webhook sender] --> API[GET collaborator permission]
  API --> Perm{permission or role_name}
  Perm -->|admin, maintain, write| Trusted[Trusted]
  Perm -->|read, triage, none, missing| Untrusted[Untrusted]
```

Trusted actors can:

- Run supported `/git-vibe` commands.
- Add public trigger labels.
- Trigger PR feedback automation with `changes_requested` review submissions.
- Approve GitVibe pull requests in GitHub.

Untrusted actors can still report bugs, participate in Discussions, and leave PR
feedback. They cannot start write automation.

## CLI Adapter Risk

`cli-codex` and `cli-claude-code` run fixed non-interactive commands with native
permission prompts bypassed. Use them only on dedicated runners with:

- Narrow repository PAT scope.
- No unnecessary host mounts.
- No unrelated secrets.
- Controlled network and filesystem access appropriate for the repository.

GitVibe prompts CLI adapters to treat web access as read-only research and avoid
forms, uploads, state-changing requests, and suspicious downloads. That prompt is
not a substitute for runner-level egress controls.

Use `ai-sdk-agentool` profiles for hosted provider execution when a repository
does not need CLI-native behavior.

## Protected Label Policy

GitHub does not protect labels natively. GitVibe enforces policy in webhook
handling:

```mermaid
sequenceDiagram
  participant User
  participant GitHub
  participant App as GitVibe app

  User->>GitHub: Add git-vibe:* or gvi:* label
  GitHub->>App: labeled webhook
  App->>GitHub: Check actor permission
  alt unauthorized
    App->>GitHub: Remove label
    App->>GitHub: Post audit comment
  else authorized trigger label
    App->>GitHub: Dispatch workflow
  else internal runtime label
    App->>GitHub: Accept only managed runtime state
  end
```

For label names and effects, see
[Commands and Labels](Commands-and-Labels).

## Accepted Risk Label

`git-vibe:accept-risk` is the maintainer escape hatch for a blocked
prompt-injection input risk. It does not disable safety scanning globally.

When a trusted maintainer applies the label to an artifact with a blocked
GitVibe result:

1. The app finds the latest trusted blocked stage result for that artifact.
2. It dispatches the same workflow again and records run-bound accepted-risk
   metadata on the blocked result comment or pull request review.
3. The `security-review` job for that run treats context before the acceptance
   cutoff as accepted risk and scans context created or edited after the cutoff.
4. If the post-cutoff delta is safe, GitVibe removes `git-vibe:accept-risk` and
   downstream jobs continue.
5. For pull requests, the acceptance is also bound to the current head SHA. A
   changed head requires a fresh acceptance.

The downstream review-matrix synthesizer does not need the security-review
blocked result as input. After accepted-risk metadata has been consumed, GitVibe
filters that metadata source out of prompt context and does not reblock on
already accepted pull request context during synthesis. Role definitions, MCP
prompt additions, and new post-cutoff context are still scanned.
