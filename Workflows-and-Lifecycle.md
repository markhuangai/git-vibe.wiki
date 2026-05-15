# Workflows And Lifecycle

This page explains how GitVibe work moves through GitHub. Command and label
syntax lives in [Commands and Labels](Commands-and-Labels). Stage schemas and
tools live in [AI and Stage Contracts](AI-and-Stage-Contracts).

## Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Intake

  Intake --> BugIssue: bug report
  Intake --> FeatureDiscussion: feature discussion
  Intake --> ConvertedDiscussion: feature issue form
  ConvertedDiscussion --> FeatureDiscussion: create linked Discussion and close issue

  BugIssue --> Investigation: investigate label or command
  Investigation --> BugBlocked: needs context
  BugBlocked --> Investigation: maintainer answers and retries
  Investigation --> InvestigatedIssue: ready
  InvestigatedIssue --> Development: approved label

  FeatureDiscussion --> Validation: validate label
  Validation --> FeatureBlocked: needs context
  FeatureBlocked --> Validation: maintainer clarifies and retries
  Validation --> Decomposition: decompose label
  Decomposition --> FeatureBlocked: needs context
  Decomposition --> ReadyToMaterialize: decomposition posted
  ReadyToMaterialize --> Materialize: approved label
  Materialize --> Development: implementation issue created

  Development --> ReviewMatrix: implementation and validation pass
  ReviewMatrix --> ReviewFixIssue: changes required
  ReviewFixIssue --> Development: follow-up develop run
  ReviewMatrix --> PullRequest: review passed

  PullRequest --> FeedbackInvestigation: trusted change request or feedback command
  FeedbackInvestigation --> PullRequest: no fixes needed
  FeedbackInvestigation --> FeedbackImplementation: fixes required
  FeedbackImplementation --> FeedbackReview: review matrix
  FeedbackReview --> PullRequest: review passed
  FeedbackReview --> FeedbackBlocked: still blocked

  PullRequest --> HumanMerge: human review and merge
  HumanMerge --> [*]
```

## Workflow Reference

| Workflow               | Triggered by                                                       | Main target                              | Writes code?                    |
| ---------------------- | ------------------------------------------------------------------ | ---------------------------------------- | ------------------------------- |
| `investigate.yml`      | `/git-vibe investigate` or `git-vibe:investigate`                  | Issue, or PR feedback investigation mode | No                              |
| `validate.yml`         | `git-vibe:validate`                                                | Issue or Discussion                      | No                              |
| `decompose.yml`        | `git-vibe:decompose` on validated Discussion                       | Story-unit decomposition plan            | No                              |
| `materialize.yml`      | `git-vibe:approved` on decomposed Discussion                       | Discussion to implementation issue       | No code changes                 |
| `develop.yml`          | `git-vibe:approved` on investigated issue or review-fix issue      | Issue chain                              | Yes, on `git-vibe/{root-issue}` |
| `address-feedback.yml` | Trusted `changes_requested` review or `/git-vibe address-feedback` | Existing PR branch                       | Conditional                     |
| `ai-smoke.yml`         | Manual workflow dispatch                                           | Runner/provider setup                    | No repository changes           |

Reusable workflows install Node `22` and pnpm `10.33.3`, then build and run the
source-backed composite action for each stage.

## Bug Investigation

Bug reports do not start implementation automatically. Investigation happens
before coding.

```mermaid
sequenceDiagram
  participant Maintainer
  participant Issue
  participant App as GitVibe app
  participant WF as investigate.yml

  Maintainer->>Issue: Add git-vibe:investigate or comment /git-vibe investigate
  Issue->>App: Webhook
  App->>App: Verify trusted actor
  App->>WF: Dispatch investigation
  WF->>Issue: Post findings, questions, and implementation readiness
  alt ready
    WF->>Issue: Add gvi:investigated
    Maintainer->>Issue: Add git-vibe:approved
  else blocked
    WF->>Issue: Add gvi:blocked
    Maintainer->>Issue: Answer questions and retry investigation
  end
```

## Feature Refinement

Feature requests are intended to become Discussions before implementation.

```mermaid
sequenceDiagram
  participant Community
  participant Discussion
  participant Maintainer
  participant App as GitVibe app
  participant WF as GitVibe workflows
  participant Issue

  Community->>Discussion: Discuss feature request
  Maintainer->>Discussion: Add git-vibe:validate
  App->>WF: Dispatch validate.yml
  WF->>Discussion: Confirm readiness or ask for more context
  Maintainer->>Discussion: Add git-vibe:decompose after gvi:validated
  App->>WF: Dispatch decompose.yml
  WF->>Discussion: Post story-unit decomposition plan
  Maintainer->>Discussion: Add git-vibe:approved
  App->>WF: Dispatch materialize.yml
  WF->>Issue: Create implementation issue with backlinks
```

Community reaction thresholds are documented as planned config shape; automatic
community dispatch is not the active app path today.

## Development Pipeline

```mermaid
flowchart TD
  A[Approved investigated issue] --> B[implement job]
  B --> C[Run tests.commands]
  C --> D{Validation passes?}
  D -->|no| E[Validation repair attempt]
  E --> C
  D -->|yes| F[Commit and push git-vibe/root issue branch]
  F --> G[review-matrix job]
  G --> H{Review result}
  H -->|changes-required| I[Create gvi:review-fix issue]
  I --> J[Dispatch follow-up develop run]
  J --> K[Current run fails before PR creation]
  H -->|review-passed| L[create-pr job]
  L --> M[Human PR review]
```

The review matrix is a separate gate after implementation. Required fixes create
internal review-fix issues with hidden markers; the later follow-up run creates
or updates the PR only after review passes.

## PR Feedback Loop

```mermaid
flowchart TD
  A[Trusted changes_requested review or /git-vibe address-feedback] --> B[investigate feedback]
  B --> C{Next state}
  C -->|no fixes needed| D[Reply or restore ready-for-approval]
  C -->|fixes required| E[address-pr-feedback]
  C -->|blocked| F[gvi:blocked]
  E --> G[Push fixes to existing PR branch]
  G --> H[review-matrix]
  H --> I{Review result}
  I -->|review-passed| J[gvi:ready-for-approval]
  I -->|changes-required| K[gvi:blocked and gvi:review-fix]
  K --> L[Redispatch address-feedback up to retry limit]
```

GitVibe only pushes PR feedback fixes when the PR head branch belongs to the
same repository. Fork PR heads are blocked; see
[Security Boundaries](Security-and-Permissions#security-boundaries).

## Traceability

Generated artifacts link to each other through GitHub-native references and
hidden markers:

```mermaid
flowchart LR
  Discussion -->|decompose| DecompositionPlan[decomposition plan]
  DecompositionPlan -->|materialize| Issue
  Issue -->|develop| Branch[git-vibe/root issue branch]
  Branch -->|create-pr| PR
  PR -->|feedback| PRBranch[existing PR branch]
  ReviewMatrix -->|changes required| ReviewFix[gvi:review-fix issue]
  ReviewFix --> Branch
```

Result comments include workflow links when available. Runner stages delete
stale transient queued/running status comments for the same artifact while
keeping durable result and traceability comments.
