# GitVibe Wiki

GitVibe turns GitHub issues, discussions, labels, Actions, branches, and pull
requests into a maintainer-gated AI development pipeline.

Use this wiki by task. Setup details live in one place, configuration details
live in one place, and workflow pages link back to those references instead of
duplicating tables.

## Start Here

| Need                                                                    | Page                                                             |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Install GitVibe with beginner explanations                              | [Quick Start](Quick-Start)                                       |
| Check prerequisites, secrets, webhook events, and runtime env           | [Setup Requirements](Setup-Requirements)                         |
| Configure `.github/git-vibe.yml`, AI profiles, stage routing, and tests | [Configuration](Configuration)                                   |
| Learn the `/git-vibe` commands and labels                               | [Commands and Labels](Commands-and-Labels)                       |
| Understand bug, feature, implementation, and PR feedback flows          | [Workflows and Lifecycle](Workflows-and-Lifecycle)               |
| Understand app, runner, and shared runtime boundaries                   | [Architecture](Architecture)                                     |
| Understand AI context, stage schemas, adapters, and tools               | [AI and Stage Contracts](AI-and-Stage-Contracts)                 |
| Scope tokens and understand trust boundaries                            | [Security and Permissions](Security-and-Permissions)             |
| Work on GitVibe itself                                                  | [Development and Testing](Development-and-Testing)               |
| Run, monitor, and troubleshoot the app server                           | [Operations and Troubleshooting](Operations-and-Troubleshooting) |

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

- Setup values, secrets, and webhook events: [Setup Requirements](Setup-Requirements)
- `.github/git-vibe.yml`: [Configuration](Configuration)
- Commands and managed labels: [Commands and Labels](Commands-and-Labels)
- PAT permissions and security boundaries: [Security and Permissions](Security-and-Permissions)
- Stage targets, schemas, tools, and next states: [AI and Stage Contracts](AI-and-Stage-Contracts)

## Source Notes

The wiki was written against the implementation in `../git-vibe`, including
`src/app`, `src/runner`, `src/shared`, `.github/workflows`, `examples/consumer`,
`packages/git-vibe-setup`, and the existing `docs` directory.
