# GitVibe Wiki

GitVibe turns GitHub issues, discussions, labels, Actions, branches, and pull
requests into a maintainer-gated AI development pipeline.

Use this wiki by task. Setup details live in one place, configuration details
live in one place, and workflow pages link back to those references instead of
duplicating tables.

## Start Here

| Need                                                                    | Page                                                             |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Follow the practical setup path                                         | [Quick Start](Quick-Start)                                       |
| Check prerequisites before setup                                        | [Setup Requirements](Setup-Requirements)                         |
| Configure repository features, PAT, secrets, variables, and AI bundle   | [Repository Settings](Repository-Settings)                       |
| Configure Docker, app runtime env, public URLs, and webhooks            | [App Server Settings](App-Server-Settings)                       |
| Configure `.github/git-vibe.yml`, AI profiles, stage routing, and tests | [Configuration](Configuration)                                   |
| Learn the `/git-vibe` commands and labels                               | [Commands and Labels](Commands-and-Labels)                       |
| Understand bug, feature, implementation, and PR feedback flows          | [Workflows and Lifecycle](Workflows-and-Lifecycle)               |
| Scope tokens and understand trust boundaries                            | [Security and Permissions](Security-and-Permissions)             |
| Run, monitor, and troubleshoot the app server                           | [Operations and Troubleshooting](Operations-and-Troubleshooting) |
| Read developer architecture and internals                               | [Architecture](Architecture)                                     |
| Understand AI context, stage schemas, adapters, and tools               | [AI and Stage Contracts](AI-and-Stage-Contracts)                 |
| Work on GitVibe itself                                                  | [Development and Testing](Development-and-Testing)               |

## Endpoint Quick Reference

| Purpose        | Method and path  |
| -------------- | ---------------- |
| GitHub webhook | `POST /webhooks` |
| Health check   | `GET /health`    |

Use `https://your-public-gitvibe-url/webhooks` as the GitHub repository webhook
Payload URL. The full app runtime and webhook setup live in
[App Server Settings](App-Server-Settings).

## Reader Paths

| Reader                | Start here                                 | Then read                                                                                            |
| --------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| First-time operator   | [Quick Start](Quick-Start)                 | [Repository Settings](Repository-Settings), [App Server Settings](App-Server-Settings)               |
| Repository maintainer | [Commands and Labels](Commands-and-Labels) | [Workflows and Lifecycle](Workflows-and-Lifecycle)                                                   |
| App operator          | [App Server Settings](App-Server-Settings) | [Operations and Troubleshooting](Operations-and-Troubleshooting)                                     |
| Developer             | [Architecture](Architecture)               | [AI and Stage Contracts](AI-and-Stage-Contracts), [Development and Testing](Development-and-Testing) |

## System Map

```mermaid
flowchart LR
  GH[GitHub issues, discussions, PRs] --> App[Self-hosted GitVibe server]
  App -->|verify webhook signature| App
  App -->|check actor permission| API[GitHub API]
  App -->|dispatch workflow| WF[Reusable GitVibe workflow]
  WF --> Runner[GitHub Actions runner]
  Runner --> AI[Configured AI adapter]
  Runner --> Repo[Repository checkout]
  Runner -->|comments, labels, commits, PRs| GH
  Maintainer[Admin or collaborator] -->|labels, reviews, commands| GH
  Human[Human reviewer] -->|review and merge| GH
```

GitVibe does not auto-merge pull requests or let AI authorize work. Trusted
repository actors control commands, protected labels, approval, review, and
merge decisions.

## Canonical References

- Setup checklist: [Setup Requirements](Setup-Requirements)
- Repository settings, secrets, and variables: [Repository Settings](Repository-Settings)
- App runtime, Docker, and webhooks: [App Server Settings](App-Server-Settings)
- `.github/git-vibe.yml`: [Configuration](Configuration)
- Commands and managed labels: [Commands and Labels](Commands-and-Labels)
- PAT permissions and security boundaries: [Security and Permissions](Security-and-Permissions)
- Stage targets, schemas, tools, and next states: [AI and Stage Contracts](AI-and-Stage-Contracts)

## Source Notes

The wiki is the canonical long-form documentation source for GitVibe. The
implementation lives in `../git-vibe`, including `src/app`, `src/runner`,
`src/shared`, `.github/workflows`, `examples/consumer`,
`packages/git-vibe-setup`, prompts, schemas, and composite actions.
