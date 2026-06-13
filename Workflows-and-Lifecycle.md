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
  Validation --> ReadyToMaterialize: validated
  ReadyToMaterialize --> Materialize: approved label or materialize command
  Materialize --> Development: implementation issue created

  Development --> PullRequest: implement, validate, create or update PR
  PullRequest --> ReviewMatrix: automatic or git-vibe:review
  ReviewMatrix --> PullRequestReady: review passed
  ReviewMatrix --> FeedbackInvestigation: changes required

  PullRequestReady --> FeedbackInvestigation: trusted change request or feedback command
  FeedbackInvestigation --> PullRequestReady: no fixes needed
  FeedbackInvestigation --> FeedbackImplementation: fixes required
  FeedbackImplementation --> ReviewMatrix: update existing PR branch

  PullRequestReady --> HumanMerge: human review and merge
  HumanMerge --> [*]
```

## Workflow Reference

| Workflow               | Triggered by                                                           | Main target                               | Writes code?                    |
| ---------------------- | ---------------------------------------------------------------------- | ----------------------------------------- | ------------------------------- |
| `investigate.yml`      | `/git-vibe investigate` or `git-vibe:investigate`                      | Issue, or PR feedback investigation mode  | No                              |
| `validate.yml`         | `git-vibe:validate`                                                    | Issue or Discussion                       | No                              |
| `materialize.yml`      | `git-vibe:approved` or `/git-vibe materialize` on validated Discussion | Discussion to implementation issue drafts | No code changes                 |
| `develop.yml`          | `git-vibe:approved` on investigated issue                              | Issue branch, then pull request           | Yes, on `git-vibe/{root-issue}` |
| `review.yml`           | `git-vibe:review` on an existing PR                                    | Pull request review matrix                | No                              |
| `address-feedback.yml` | Trusted `changes_requested` review or `/git-vibe address-feedback`     | Existing PR branch                        | Conditional                     |
| `ai-smoke.yml`         | Manual workflow dispatch                                               | Runner/provider setup                     | No repository changes           |

Reusable workflows install Node `22` and pnpm `10.33.3`, then build and run the
source-backed composite action for each stage.

Every reusable workflow starts with a no-AI `security-review` job before any
planner, role-group member, finalizer, or stage LLM job starts. It builds the
target context, normalizes content into scan units, scans overlapping chunks,
and blocks high-risk prompt-injection content with `gvi:blocked`. The runner
keeps the same gate before each LLM call, including validation repair and
role-group synthesis, and runs a post-output gate before privileged state
advancement or write-capable stages.

If a maintainer applies `git-vibe:accept-risk`, only the `security-review` job
uses that label to accept pre-cutoff prompt-injection input for one rerun. It
still scans all context created or edited after the label. Once that job passes,
review-matrix finalization should not carry the old security block message into
the synthesizer or repost the same accepted prompt-injection question.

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

## Feature Validation And Materialization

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
  Maintainer->>Discussion: Add git-vibe:approved or comment /git-vibe materialize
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
  F --> G[create-pr job]
  G --> H[review-matrix job on PR]
  H --> I{Review result}
  I -->|review-passed| J[PR gvi:ready-for-approval]
  I -->|changes-required| K[PR gvi:blocked]
  K --> L[address-feedback.yml can update PR branch]
  J --> M[Human PR review]
```

The review matrix is a PR-scoped gate after `develop.yml` creates or updates the
pull request. Required fixes are posted on the PR and can be handled by
`address-feedback.yml`; `develop.yml` does not wait for review to pass before PR
creation.

GitVibe reconciles its own inline review findings across review runs. Inline
findings carry a hidden `git-vibe:review-finding` id marker. When the same issue
still applies, the next review reuses that `finding_id` and GitVibe replies to
the existing thread instead of opening a duplicate inline comment. When a
completed, non-blocked review no longer reports a prior GitVibe finding, GitVibe
replies that the finding is outdated and resolves the thread. Blocked review
outputs do not mark prior findings outdated.

For role-group review, GitVibe plans matrix members, runs member jobs, and then
uses one finalizer to synthesize a single `review-matrix.v1` result. The
finalizer receives configured role definitions and successful role outputs. It
does not receive the standalone `security-review` result as review evidence.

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
  I -->|changes-required| K[gvi:blocked]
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
  Discussion -->|materialize| Issue
  Issue -->|develop| Branch[git-vibe/root issue branch]
  Branch -->|create-pr| PR
  PR -->|review| ReviewMatrix
  ReviewMatrix -->|changes required| Feedback[address-feedback.yml]
  Feedback -->|fixes| PRBranch[existing PR branch]
```

Result comments include workflow links when available. Runner stages delete
stale transient queued/running status comments for the same artifact while
keeping durable result and traceability comments.
