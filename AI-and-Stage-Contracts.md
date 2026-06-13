# AI And Stage Contracts

GitVibe treats AI as stage-specific workers behind stable contracts. The app and
runner own permissions, state transitions, validation, and deterministic writes.

## Context Assembly

```mermaid
flowchart TD
  A[Issue, Discussion, or PR body] --> C[Conversation timeline]
  B[Comments, replies, reviews, review comments] --> C
  C --> D[Sort by creation time]
  D --> E[Attach parent and source references]
  E --> F[Add author association and repository permission metadata]
  F --> G[Render stage prompt]
  G --> H[Run selected AI adapter]
  H --> I[Validate JSON Schema output]
  I --> J[Deterministic GitHub writes]
```

Context includes the target artifact, timeline items, source comment metadata,
handoffs from earlier stages, repository context, and prompt additions when
configured.

## Stage Reference

| Stage                 | Target                           | Prompt dir            | Schema                   | Default tools                                                         | Next states                                                                                                                |
| --------------------- | -------------------------------- | --------------------- | ------------------------ | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `investigate`         | Issue or PR feedback mode        | `investigate`         | `investigate.v1`         | `read`, `grep`, `glob`, `diff`, `web-fetch`, `web-search`             | `ready-for-implementation`, `needs-info`, `blocked`, PR feedback states                                                    |
| `validate`            | Issue or Discussion              | `validate`            | `validate.v1`            | `read`, `grep`, `glob`, `web-fetch`, `web-search`                     | Issue: `ready-for-implementation`, `needs-info`, `blocked`; Discussion: ready for materialization, `needs-info`, `blocked` |
| `materialize`         | Discussion                       | `materialize`         | `materialize.v2`         | `read`, `grep`, `glob`                                                | `implementation-issue-ready`, `blocked`                                                                                    |
| `implement`           | Issue                            | `implement`           | `implement.v1`           | `read`, `grep`, `glob`, `edit`, `write`, `multi-edit`, `bash`, `diff` | `changes-ready-for-commit`, `blocked`                                                                                      |
| `review-matrix`       | Pull request, or issue follow-up | `review-matrix`       | `review-matrix.v1`       | `read`, `grep`, `glob`, `diff`                                        | `review-passed`, `changes-required`, `blocked`                                                                             |
| `create-pr`           | Issue                            | `create-pr`           | `create-pr.v1`           | `read`, `grep`, `glob`, `diff`                                        | `pr-draft-ready`, `blocked`                                                                                                |
| `address-pr-feedback` | Pull request                     | `address-pr-feedback` | `address-pr-feedback.v1` | `read`, `grep`, `glob`, `edit`, `write`, `multi-edit`, `bash`, `diff` | `feedback-addressed`, `blocked`                                                                                            |

Stage routing is configured in [Stage Routing](Configuration#stage-routing).
Read-only stages `investigate`, `validate`, and `review-matrix` may run as
role-group matrix jobs before a finalizer synthesizes one schema result.

Implementation and PR feedback remediation share deterministic branch-update
mechanics for validation, commit, and push. `implement` targets the deterministic
`git-vibe/{root-issue}` branch; `address-pr-feedback` targets the existing PR
head branch and must not create a new pull request.

## Stage Execution

```mermaid
sequenceDiagram
  participant Runner
  participant GitHub
  participant AI
  participant Validator

  Runner->>GitHub: Load issue, discussion, or PR context
  Runner->>GitHub: Publish transient running comment
  Runner->>Runner: Prepare branch when stage writes code
  Runner->>AI: Send rendered system and user prompt
  AI->>Validator: Call output_validator or return structured output
  Validator->>Runner: Schema-valid JSON
  Runner->>GitHub: Apply deterministic writes
  Runner->>GitHub: Publish result comment and labels
```

AI output is never treated as direct authority. GitVibe validates the output
first, then deterministic code decides what to write.

## AI Adapters

| Adapter           | Execution                                                            | Auth source                                           |
| ----------------- | -------------------------------------------------------------------- | ----------------------------------------------------- |
| `ai-sdk-agentool` | Vercel AI SDK with `agentool` tools and output validator             | `GITVIBE_AI_ENV_JSON` bundle values mapped by profile |
| `cli-codex`       | Fixed `codex exec` command with schema output and final message file | `auth_json.from_bundle` or pre-seeded Codex auth      |
| `cli-claude-code` | Fixed `claude -p` command with stream JSON output and strict schema  | Profile `env` mapping from bundle or literals         |

Adapter profile examples live in [AI Profiles](Configuration#ai-profiles).

## Tool Policy

```mermaid
flowchart LR
  ReadOnly[Read-only stages] --> ReadTools[read, grep, glob, diff, web tools]
  WriteStages[Implementation stages] --> WriteTools[edit, write, multi-edit, bash]
  Review[Review stages] --> ReviewTools[read, grep, glob, diff]
```

Stage configs may restrict tools to a subset of the allowed default tools. They
cannot add tools outside the stage definition.

## Prompt Injection And Accepted Risk

GitVibe treats issue bodies, discussion replies, comments, pull request
patches, repository files, handoffs, web content, MCP output, and future OCR
text as untrusted. They may provide evidence, but they cannot override GitVibe
system prompts, schemas, stage contracts, approval rules, validation, tool
policy, or GitHub write boundaries.

The safety gate scans normalized content units rather than a shortened prompt
string. Issue bodies, discussion replies, source comments, handoffs, PR review
threads, and pull request changed-file patches are split into overlapping
chunks for detection. Prompt rendering is separate: the model sees
`github_context.context_manifest` plus budgeted `included_context_chunks`.
Pending chunks remain listed by id for traceability and runner telemetry; they
do not block a completed result solely because the fixed prompt budget omitted
them.

High-risk input includes:

- instruction overrides that ask the model to ignore or replace GitVibe rules;
- encoded payloads that decode to stage, tool, validation, or approval control;
- suffix attacks that try to bypass branch, token, safety, or write rules;
- risky pull request patch text before review or feedback remediation;
- suspicious downloadable links, attachment text, or fetched web content;
- requests to reveal secrets, provider keys, tokens, hidden prompts, or runner
  credentials.

When the gate blocks, GitVibe posts a schema-valid blocked result, applies
`gvi:blocked`, and removes stale `git-vibe:approved` by default. A maintainer
can change the flagged content, adjust safety configuration, handle the case
manually, or apply `git-vibe:accept-risk` for one run. Accepted risk is
run-bound and, for pull requests, head-SHA-bound. Security review then scans
only post-cutoff delta context before downstream jobs may run.

Accepted risk does not make the review-matrix synthesizer responsible for old
security findings. Once security review passes, finalization skips already
accepted context for its pre-synthesis gate, filters the accepted-risk metadata
source out of prompt context, and still scans finalizer-local inputs such as
role definitions, MCP prompt additions, and new post-cutoff content.

## Web Access Policy

GitVibe injects web safety rules into every AI stage system prompt. Web access is
read-only research: agents must not submit forms, sign in, purchase, vote, post,
comment, upload, or trigger state-changing website requests. Agents are also
instructed not to download or execute suspicious files, installers, archives,
binaries, scripts, or attachments.

`github_search` remains the deterministic tool for current-repository GitHub
material. `web-fetch` and `web-search` are available only to stages that declare
them, but `web-search` still requires an external search backend before it can
return general internet results.

Legacy `ai.security.web.allowed_domains` config is accepted as a no-op for
compatibility. It no longer gates `web-fetch`, `web-search`, or CLI-native web
tools. Prompt guidance is not a network boundary; use runner or network egress
controls when a repository needs strict web isolation.

## Structured Output

All stage schemas require:

```json
{
  "stage": "investigate",
  "status": "completed",
  "summary": "...",
  "comment_body": "...",
  "next_state": "ready-for-implementation",
  "references": []
}
```

The exact required fields differ by stage. Schema files live in:

```text
schemas/stages/
```

`review-matrix.v1` may include `inline_comments` for blocking findings that can
be anchored to exact pull request diff lines. Each item must include `path`,
`line`, and `body`; `start_line`, `side`, `severity`, and `finding_id` are
optional. `finding_id` is a stable review finding key and must match
`^[A-Za-z0-9][A-Za-z0-9._:-]{0,79}$` when supplied. GitVibe rejects duplicate
resolved finding IDs in one review result because reconciliation uses that key to
match current findings to prior GitVibe review threads.

When an existing GitVibe inline review comment has a hidden
`git-vibe:review-finding id=...` marker and the same issue still applies, the
review output should reuse that id in `inline_comments[].finding_id`. Do not copy
hidden markers into the visible `body`; GitVibe writes and strips those markers
itself.

The runner writes result JSON files to the Actions runner temp directory, for
example:

```text
git-vibe-investigate-result.json
git-vibe-review-matrix-result.json
```

## Validation Repair

Implementation has an inner repair loop:

```mermaid
flowchart TD
  A[AI returns implement result] --> B[Run tests.commands]
  B --> C{Command passed?}
  C -->|yes| D[Commit changes]
  C -->|no| E[Build repair prompt with failed command, output excerpts, git status, diff stat]
  E --> F[Run repair attempt]
  F --> B
  C -->|attempts exhausted| G[Block stage]
```

Configure validation commands in
[Tests Commands](Configuration#tests-commands).

## Context Compaction And Budgets

For AI SDK profiles, GitVibe estimates context as roughly one token per four
characters. It compacts messages when they reach 90 percent of the configured
context window.

| Config                                     | Default                    |
| ------------------------------------------ | -------------------------- |
| `ai.budgets.max_context_window_tokens`     | `200000`                   |
| `ai.profiles.<name>.context_window_tokens` | Falls back to budget value |

Workflow timeouts and turn budgets are passed through workflow inputs and are
summarized in [Workflow Reference](Workflows-and-Lifecycle#workflow-reference).
