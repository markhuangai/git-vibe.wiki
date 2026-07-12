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
| `.github/git-vibe.yml`               | Runner actions             | `ai`, `safety`, `tests.commands`, and repository prompt additions by file path                                                                                                |
| Example-only or planned config shape | Documentation and examples | `permissions`, `labels`, `commands`, `event_delivery` non-webhook modes, community triggers, `external_agents`                                                                |

Repository owners do not configure hosted app runtime env. The example config
includes future-facing sections. Today, the app hard-codes the command prefix,
managed labels, and trusted permission set. Treat this page as the source for
implemented config behavior.

## Minimal Active Runner Config

```yaml
version: 1

safety:
  # Enabled by default. Set false to skip input/output prompt-injection scans.
  prompt_injection_gate: true
  # Enabled by default. Set false to keep approvals when safety blocks.
  remove_approval_on_block: true
  # CodeRabbit comments and reviews are ignored by default. Add more bot logins here.
  # ignored_authors:
  #   - custom-review-bot[bot]

ai:
  profiles:
    codex_sdk:
      adapter: codex-sdk
      api_key:
        from_bundle: GITVIBE_AI_API_KEY
      base_url:
        from_bundle: CODEX_BASE_URL
      model: gpt-5.3-codex
      reasoning:
        effort: high
        summary: concise
    claude_code:
      adapter: claude-code-sdk
      env:
        ANTHROPIC_API_KEY:
          from_bundle: GITVIBE_AI_API_KEY
        ANTHROPIC_BASE_URL:
          from_bundle: GITVIBE_AI_BASE_URL
        ANTHROPIC_DEFAULT_OPUS_MODEL: kimi-k2.5
        ANTHROPIC_DEFAULT_SONNET_MODEL: kimi-k2.5
        ANTHROPIC_DEFAULT_HAIKU_MODEL: kimi-k2.5
        ANTHROPIC_MODEL: opus
        CLAUDE_CODE_SUBAGENT_MODEL: opus
      model: opus
      reasoning:
        effort: high
  role_groups:
    review_gate:
      synthesizer: codex_sdk
      parallel: 2
      roles:
        - role: correctness.md
          profile: claude_code
        - role: security.md
          profile: claude_code
        - role: maintainability.md
          profile: claude_code
  stages:
    investigate:
      role_group: review_gate
    validate:
      role_group: review_gate
    materialize:
      profile: codex_sdk
    review-matrix:
      role_group: review_gate

tests:
  commands: []
```

Every active stage must define `profile` or `role_group`. GitVibe fails fast if
a stage has no explicit profile routing.

Current runtime stage keys are `investigate`, `validate`, `materialize`, and
`review-matrix`. Older starter configs may still contain stage entries such as
`implement`, `create-pr`, or `address-pr-feedback`; current workflows do not
dispatch those stages, so those entries are inert.

## Safety Gate

Safety settings live at the top level of `.github/git-vibe.yml`:

```yaml
safety:
  prompt_injection_gate: true
  remove_approval_on_block: true
  ignored_authors:
    - custom-review-bot[bot]
```

| Field                      | Default                             | Effect                                                                                                                                                                                       |
| -------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prompt_injection_gate`    | `true`                              | Runs the AI prompt-injection classifier for untrusted input before AI execution and for stage output before publishing. Set `false` to skip both scans.                                      |
| `remove_approval_on_block` | `true`                              | Removes stale approval state when a safety block fires. Set `false` to preserve existing approval labels while still blocking the run.                                                       |
| `ignored_authors`          | `coderabbitai`, `coderabbitai[bot]` | Adds GitHub logins whose comment and review timeline items are omitted from prompt-injection scans and model context. Human comments, PR files, issue bodies, and outputs are still scanned. |

The prompt-injection gate is an AI classifier, not a regex discovery pass. It
uses the same configured AI routing as the stage being protected: matrix member
runs use that member profile, role-group finalization uses the synthesizer
profile, and single-profile stages use their configured stage profile.

## AI Profiles

Profiles live under:

```yaml
ai:
  profiles:
    <profile-name>:
      adapter: ...
```

Common fields:

| Field               | Required                 | Notes                                                                                                                    |
| ------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `enabled`           | No                       | Profile-level value is used by AI smoke profile selection; stage runtime enablement lives on `ai.stages.<stage>.enabled` |
| `adapter`           | Yes                      | Supported values are `codex-sdk` and `claude-code-sdk`                                                                   |
| `model`             | Yes                      | Model name passed to the selected SDK adapter                                                                            |
| `api_key`           | For `codex-sdk`          | Required `from_bundle` source for the proxy API key                                                                      |
| `base_url`          | For `codex-sdk`          | Required `from_bundle` source for the Codex-compatible proxy base URL                                                    |
| `env`               | Adapter/profile specific | Environment values passed to the SDK, with `from_bundle` support                                                         |
| `reasoning.effort`  | No                       | Passed to adapters that support reasoning effort                                                                         |
| `reasoning.summary` | No                       | Used by `codex-sdk` as model reasoning summary                                                                           |
| `provider_options`  | No                       | Preserved for compatibility; only adapter-supported fields have runtime effect                                           |

### Claude Code SDK Profile

```yaml
ai:
  profiles:
    claude_code:
      adapter: claude-code-sdk
      env:
        ANTHROPIC_API_KEY:
          from_bundle: GITVIBE_AI_API_KEY
        ANTHROPIC_BASE_URL:
          from_bundle: GITVIBE_AI_BASE_URL
        ANTHROPIC_DEFAULT_OPUS_MODEL: kimi-k2.5
        ANTHROPIC_DEFAULT_SONNET_MODEL: kimi-k2.5
        ANTHROPIC_DEFAULT_HAIKU_MODEL: kimi-k2.5
        ANTHROPIC_MODEL: opus
        CLAUDE_CODE_SUBAGENT_MODEL: opus
      model: opus
      reasoning:
        effort: high
```

Rules:

- `env` entries may be literals or `{ from_bundle: KEY }` mappings from
  `GITVIBE_AI_ENV_JSON`.
- GitVibe calls the Claude Code SDK with the installed Claude Code
  configuration, a separate system prompt, user prompt, strict JSON schema
  output format, permission bypass, no session persistence, and isolated MCP
  configuration.
- `reasoning.effort` supports Claude Code SDK effort values such as `high`,
  `xhigh`, and `max`.

### Codex SDK Profile

```yaml
ai:
  profiles:
    codex_sdk:
      adapter: codex-sdk
      api_key:
        from_bundle: GITVIBE_AI_API_KEY
      base_url:
        from_bundle: CODEX_BASE_URL
      model: gpt-5.3-codex
      reasoning:
        effort: high
        summary: concise
```

GitVibe requires Codex SDK profiles to provide both `base_url.from_bundle` and
`api_key.from_bundle`. The proxy base URL is passed to the SDK as `baseUrl`, the
key is passed as `apiKey`, and GitVibe forces `model_provider = "openai"` while
using an isolated temporary `CODEX_HOME` for each run. The adapter combines
GitVibe's rendered system and user prompts into the prompt passed to the Codex
thread. The selected SDK adapter resolves its native executable after profile
selection, so reusable stage actions do not prepare Codex or Claude Code
executables before knowing which profile will run.

### Legacy Adapter Migration

`git-vibe-setup update` migrates removed adapter names in existing
`.github/git-vibe.yml` files:

- `ai-sdk-agentool` -> `claude-code-sdk`
- `cli-claude-code` -> `claude-code-sdk`
- `cli-codex` -> `codex-sdk`

For `ai-sdk-agentool` profiles, the migration preserves the profile name, moves
`provider.api_key` and `provider.base_url` into Claude environment mappings,
copies `provider.model` into the Claude default model env values, sets
`model: opus`, and removes Agentool-only provider fields. Runtime fallback for
removed adapters is not supported.

## Stage Routing

Stages live under:

```yaml
ai:
  stages:
    investigate:
      profile: codex_sdk
```

Routing rules:

| Shape                     | Meaning                                                        |
| ------------------------- | -------------------------------------------------------------- |
| `profile: codex_sdk`      | Use one profile                                                |
| `role_group: review_gate` | Run configured role jobs in parallel and synthesize one result |
| `enabled: false`          | Stage errors as disabled                                       |
| `tools: [...]`            | Restrict tools to a subset allowed by the stage definition     |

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

`tests.commands` is repository-owned validation guidance for investigation
handoffs and future implementation work. Current GitVibe workflows do not run
these commands automatically because code-writing stages are removed.

```yaml
tests:
  commands:
    - pnpm install --frozen-lockfile
    - pnpm check
```

Keep the commands accurate so investigation and validation results can point a
human implementer at the right repository gate.

## AI Budgets

Runtime-supported workflow budget keys:

| Key                                  | Default workflow input | Purpose                                                                                        |
| ------------------------------------ | ---------------------- | ---------------------------------------------------------------------------------------------- |
| `ai.budgets.default_timeout_minutes` | `60`                   | Maps to `timeout_minutes` for investigate, validate, materialize, and review unless overridden |
| `ai.budgets.review_timeout_minutes`  | `60`                   | Maps to `timeout_minutes` for `review.yml` and overrides the default timeout                   |
| `ai.budgets.default_max_turns`       | `90`                   | Maps to `max_turns` for reusable workflows                                                     |

The starter config may contain older or forward-compatible budget names such as
implementation, feedback, repair, retry, and iteration controls. Current runtime
code ignores those keys unless they are added to the workflow budget mapping.

## Repository Prompt Additions

Consumer repositories can append prompt text without replacing GitVibe stage
contracts:

```text
.git-vibe/prompts/<stage>/system.md
.git-vibe/prompts/<stage>/user.md
```

Example:

```text
.git-vibe/prompts/review-matrix/user.md
.git-vibe/prompts/validate/system.md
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
  "CODEX_BASE_URL": "https://codex-proxy.example/v1"
}
```

Profiles read bundle values through:

```yaml
from_bundle: GITVIBE_AI_API_KEY
```

GitVibe passes only explicitly mapped profile environment values plus the
adapter-required isolated runtime environment.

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
