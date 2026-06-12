# Configuration

This page owns `.github/git-vibe.yml`, AI profiles, stage routing, validation
commands, prompt additions, and AI secret bundle shape.

## Configuration Boundaries

GitVibe has two configuration surfaces:

```mermaid
flowchart TD
  Env[Hosted app runtime env] --> App[Hosted app server]
  Vars[GitHub repository variables] --> App
  Vars --> Runner[Reusable workflow runner]
  Yaml[.github/git-vibe.yml] --> Runner
  Secrets[GitHub secrets] --> Runner
  Secrets --> App

  App -->|webhooks, permission checks, workflow dispatch| GitHub[GitHub API]
  Runner -->|AI stages, tests, deterministic writes| GitHub
```

Current implementation detail:

| Surface                              | Currently read by          | Effective fields                                                                                                                                                              |
| ------------------------------------ | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hosted app runtime env               | `src/app/server.ts`        | Operator-owned: `GITHUB_APP_ID`, `GITHUB_WEBHOOK_SECRET`, `GITVIBE_APP_PRIVATE_KEY`, `GITHUB_API_URL`, `GITVIBE_ACTIONS_OIDC_AUDIENCE`, `GITVIBE_DISCUSSION_CATEGORY`, `PORT` |
| GitHub repository variables          | App and runner             | `GITVIBE_BASE_BRANCH`; deploy workflow also uses `GITVIBE_DISCUSSION_CATEGORY`                                                                                                |
| `.github/git-vibe.yml`               | Runner actions             | `ai`, `tests.commands`, and repository prompt additions by file path                                                                                                          |
| Example-only or planned config shape | Documentation and examples | `permissions`, `labels`, `commands`, `event_delivery` non-webhook modes, community triggers, `external_agents`                                                                |

Repository owners do not configure hosted app runtime env. The example config
includes future-facing sections. Today, the app hard-codes the command prefix,
managed labels, and trusted permission set. Treat this page as the source for
implemented config behavior.

## Minimal Active Runner Config

```yaml
version: 1

ai:
  profiles:
    local_proxy:
      adapter: ai-sdk-agentool
      provider:
        type: openai-compatible
        model: glm-5
        base_url:
          from_bundle: GITVIBE_AI_BASE_URL
        api_key:
          from_bundle: GITVIBE_AI_API_KEY
      reasoning:
        effort: high
  role_groups:
    review_gate:
      synthesizer: local_proxy
      parallel: 2
      roles:
        - role: correctness.md
          profile: local_proxy
        - role: security.md
          profile: local_proxy
        - role: maintainability.md
          profile: local_proxy
  stages:
    investigate:
      role_group: review_gate
    validate:
      role_group: review_gate
    materialize:
      profile: local_proxy
    implement:
      profile: local_proxy
    review-matrix:
      role_group: review_gate
    create-pr:
      profile: local_proxy
    address-pr-feedback:
      profile: local_proxy

tests:
  commands: []
```

Every active stage must define `profile` or `role_group`. GitVibe fails fast if
a stage has no explicit profile routing.

## AI Profiles

Profiles live under:

```yaml
ai:
  profiles:
    <profile-name>:
      adapter: ...
```

Common fields:

| Field                   | Required                     | Notes                                                                                                 |
| ----------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------- |
| `enabled`               | No                           | Present in examples; current runner enforces `enabled` on stage config, not profile config            |
| `adapter`               | No                           | Defaults to `ai-sdk-agentool`; supported values are `ai-sdk-agentool`, `cli-codex`, `cli-claude-code` |
| `model`                 | Required for CLI adapters    | Model name passed to Codex or Claude Code                                                             |
| `provider.model`        | Required for AI SDK profiles | Model name for `ai-sdk-agentool`                                                                      |
| `reasoning.effort`      | No                           | Passed to adapters that support reasoning effort                                                      |
| `reasoning.summary`     | No                           | Used by `cli-codex`                                                                                   |
| `context_window_tokens` | No                           | Per-profile context window used for usage logging and compaction                                      |
| `provider_options`      | No                           | Adapter/provider-specific passthrough                                                                 |

### AI SDK Profile

```yaml
ai:
  profiles:
    local_proxy:
      adapter: ai-sdk-agentool
      provider:
        type: openai-compatible # openai | anthropic | openai-compatible
        model: glm-5
        base_url:
          from_bundle: GITVIBE_AI_BASE_URL
        api_key:
          from_bundle: GITVIBE_AI_API_KEY
      reasoning:
        effort: high
      generation:
        temperature: 0.2
```

Rules:

- `provider.api_key.from_bundle` is required.
- `provider.base_url.from_bundle` is required for `openai-compatible`.
- `provider.base_url.from_bundle` is optional for native `openai`.
- `anthropic` profiles use the Anthropic AI SDK provider.

### Codex CLI Profile

```yaml
ai:
  profiles:
    codex_cli:
      adapter: cli-codex
      auth_json:
        from_bundle: CODEX_AUTH_JSON
      model: gpt-5.3-codex
      reasoning:
        effort: high
        summary: concise
```

GitVibe runs `codex exec` with fixed non-interactive arguments. Profile config
chooses model, auth source, and reasoning settings; it does not override the
command.

When `auth_json.from_bundle` is used, GitVibe can write refreshed Codex auth
back to `GITVIBE_AI_ENV_JSON`. That path requires the GitHub App `Secrets`
permission listed in
[GitHub App Permissions](Security-and-Permissions#github-app-permissions).

### Claude Code Profile

```yaml
ai:
  profiles:
    claude_code:
      adapter: cli-claude-code
      env:
        CLAUDE_CODE_OAUTH_TOKEN:
          from_bundle: CLAUDE_OAUTH_TOKEN
      model: opus
      bare: false
      reasoning:
        effort: xhigh
```

GitVibe runs `claude -p` with a strict JSON schema, stream JSON output, and
non-interactive permission bypass. Use dedicated trusted runners for CLI
profiles.

## Stage Routing

Stages live under:

```yaml
ai:
  stages:
    investigate:
      profile: local_proxy
```

Routing rules:

| Shape                         | Meaning                                                        |
| ----------------------------- | -------------------------------------------------------------- |
| `profile: local_proxy`        | Use one profile                                                |
| `role_group: review_gate`     | Run configured role jobs in parallel and synthesize one result |
| `fallback_profile: codex_cli` | Optional fallback for single-profile execution                 |
| `enabled: false`              | Stage errors as disabled                                       |
| `tools: [...]`                | Restrict tools to a subset allowed by the stage definition     |

A stage cannot define both `profile` and `role_group`. `role_group` is allowed
only for read-only stages: `investigate`, `validate`, and `review-matrix`.

Default stage targets, schemas, tools, and next states are in
[Stage Reference](AI-and-Stage-Contracts#stage-reference).

## MCP Context And Tools

MCP server definitions live under `ai.mcp.servers`. Stage entries under
`ai.stages.<stage>.mcp` choose which servers are active and which MCP tools may be
used by that stage.

```yaml
ai:
  mcp:
    servers:
      dense_mem:
        transport: stdio
        command: node
        args: ["./scripts/dense-mem-mcp.js"]
        env:
          DENSE_MEM_API_KEY:
            from_bundle: DENSE_MEM_API_KEY

  stages:
    review-matrix:
      mcp:
        dense_mem:
          required: false
          tools: ["search_memory"]
```

MCP rules:

| Shape                          | Meaning                                                                 |
| ------------------------------ | ----------------------------------------------------------------------- |
| `ai.mcp.servers.<name>`        | Defines one stdio, HTTP, or SSE MCP server                              |
| `ai.stages.<stage>.mcp.<name>` | Enables that MCP server for one stage                                   |
| `tools: ["tool_name"]`         | Stage-level allowlist for model-callable MCP tools                      |
| `allow_tools.context`          | Allowlist for deterministic pre-model context calls                     |
| `context_calls`                | MCP calls GitVibe runs before the model and injects into prompt context |
| `required: false`              | Logs MCP setup or call failures as warnings instead of blocking the run |
| `GITVIBE_MCP_ENV_JSON`         | Optional secret bundle used by MCP `from_bundle` credential mappings    |

`tools` is an allowlist, not a required capability list. If an allowlisted model
tool is missing from the MCP server's actual `listTools` result, GitVibe logs a
warning and continues without exposing that tool. Required MCP servers still
block the stage when GitVibe cannot connect, list tools, or complete required
deterministic `context_calls`.

## Tests Commands

`tests.commands` is the consumer repository validation gate.

```yaml
tests:
  commands:
    - pnpm install --frozen-lockfile
    - pnpm check
```

The implementation stage runs these commands mechanically after AI returns a
schema-valid result. When a command fails, GitVibe feeds the failed command,
bounded output, git status, and diff stat back into a validation repair attempt.

## AI Budgets

Supported budget keys include:

| Key                                      | Default  | Purpose                                           |
| ---------------------------------------- | -------- | ------------------------------------------------- |
| `ai.budgets.default_max_turns`           | `90`     | General stage turn budget in docs and examples    |
| `ai.budgets.implementation_max_turns`    | `200`    | Implementation workflow input default             |
| `ai.budgets.feedback_max_turns`          | `120`    | PR feedback workflow input default                |
| `ai.budgets.validation_repair_attempts`  | `3`      | Repair attempts after validation command failures |
| `ai.budgets.validation_repair_max_turns` | `45`     | AI turns per validation repair                    |
| `ai.budgets.max_context_window_tokens`   | `200000` | AI SDK context compaction window                  |

Workflow inputs own many runtime budgets. The config budget currently used
directly by code is `ai.budgets.max_context_window_tokens`; validation repair
defaults are also passed through workflow/action inputs.

## Repository Prompt Additions

Consumer repositories can append prompt text without replacing GitVibe stage
contracts:

```text
.git-vibe/prompts/<stage>/system.md
.git-vibe/prompts/<stage>/user.md
```

Example:

```text
.git-vibe/prompts/implement/system.md
.git-vibe/prompts/review-matrix/user.md
```

The stage folder name matches the prompt directory in
[Stage Reference](AI-and-Stage-Contracts#stage-reference). Additions are wrapped
in a repository-provided XML section after GitVibe-controlled prompt content.

## Secret Bundle Shape

`GITVIBE_AI_ENV_JSON` is a GitHub secret, not a config file. Every value must be
a string:

```json
{
  "GITVIBE_AI_API_KEY": "...",
  "GITVIBE_AI_BASE_URL": "https://api.provider.example/v1",
  "CODEX_AUTH_JSON": "{\"tokens\":[]}",
  "CLAUDE_OAUTH_TOKEN": "..."
}
```

Profiles read bundle values through:

```yaml
from_bundle: GITVIBE_AI_API_KEY
```

GitVibe removes sensitive environment variables from child CLI process
environments unless the profile maps them explicitly.

## Config Failure Modes

| Symptom                                                               | Likely cause                                | Fix                                                                                  |
| --------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------ |
| `ai.stages.<stage> must define profile or role_group`                 | Stage routing missing                       | Add `profile` or `role_group`                                                        |
| `ai.stages.<stage> cannot define both profile and role_group`         | Both shapes used                            | Keep one routing shape                                                               |
| `ai.stages.<stage>.role_group is only supported for read-only stages` | A write/publish stage used a role group     | Use `profile` for write or publishing stages                                         |
| `GITVIBE_AI_ENV_JSON must be valid JSON`                              | Secret is malformed                         | Store a JSON object string                                                           |
| `GITVIBE_AI_ENV_JSON.<key> must be a string`                          | Bundle value is not a string                | Quote or escape the value                                                            |
| `ai.stages.<stage>.tools includes disallowed tools`                   | Stage requested a tool outside its contract | Use the stage tool list in [Stage Reference](AI-and-Stage-Contracts#stage-reference) |
| `did not provide allowlisted model tools`                             | MCP server omitted a configured tool name   | Fix the allowlist spelling or ignore the warning if that tool is optional            |
