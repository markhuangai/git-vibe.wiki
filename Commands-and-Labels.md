# Commands And Labels

This page owns the public command surface and managed labels. Permission rules
are documented in [Security and Permissions](Security-and-Permissions).

## Command Parsing

GitVibe only reads the first line of a comment. The supported prefix is:

```text
/git-vibe
```

`@git-vibe` is intentionally unsupported so commands do not look like GitHub
account mentions.

```mermaid
flowchart TD
  A[New issue, discussion, or PR comment] --> B{First line starts with /git-vibe?}
  B -->|no| Z[Ignore]
  B -->|yes| C{Actor has write, maintain, or admin?}
  C -->|no| D[Reject with 403]
  C -->|yes| E{Command has dispatch rule?}
  E -->|yes| F[Add rocket reaction if possible]
  F --> G[Dispatch workflow with source-comment metadata]
  E -->|no| H[Log no matching dispatch rule]
```

## Public Commands

| Command                      | Surface                           | Workflow               | Notes                         |
| ---------------------------- | --------------------------------- | ---------------------- | ----------------------------- |
| `/git-vibe investigate`      | Issue comment                     | `investigate.yml`      | Bug investigation only        |
| `/git-vibe address-feedback` | Pull request conversation comment | `address-feedback.yml` | Manual PR feedback retry path |
| `/git-vibe materialize`      | Discussion comment                | `materialize.yml`      | Manual materialization retry  |

Accepted comment commands get a `rocket` reaction before dispatch. If the
reaction fails, GitVibe posts a queued workflow comment instead.

## Public Trigger Labels

| Label                  | Surface                                                          | Effect                                                                                                              |
| ---------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `git-vibe:investigate` | Issue                                                            | Dispatches `investigate.yml`, removes stale blocked state, adds `gvi:investigating`, then removes the trigger label |
| `git-vibe:validate`    | Issue or Discussion                                              | Dispatches `validate.yml`, removes the trigger label, and posts a queued workflow comment                           |
| `git-vibe:approved`    | Investigated issue                                               | Dispatches `develop.yml`                                                                                            |
| `git-vibe:approved`    | Validated Discussion                                             | Dispatches `materialize.yml` after `gvi:validated` exists                                                           |
| `git-vibe:review`      | Pull request                                                     | Dispatches `review.yml`, removes stale ready/blocked state, and marks the PR `gvi:reviewing`                        |
| `git-vibe:accept-risk` | Issue, Discussion, or pull request with a blocked GitVibe result | Accepts prompt-injection input risk for one run, then GitVibe removes the label                                     |

For issues, `git-vibe:approved` is valid only after `gvi:investigated` exists.
If approval is added too early, GitVibe removes the approval label and comments
with the required investigation step.

`git-vibe:accept-risk` is only for trusted maintainers handling a blocked
prompt-injection safety result. GitVibe binds the acceptance to the current
workflow run, accepted stage, artifact, and pull request head SHA when present.
The next `security-review` treats context before the label as accepted risk,
scans only context created or edited after the label, removes the label, and
lets downstream jobs run only if the delta is safe.

## Internal Runtime Labels

| Label                    | Meaning                                                            |
| ------------------------ | ------------------------------------------------------------------ |
| `gvi:needs-discussion`   | Feature issue should move to Discussion                            |
| `gvi:story`              | Implementation issue materialized from a Discussion                |
| `gvi:investigating`      | Investigation or PR feedback investigation is running              |
| `gvi:investigated`       | Investigation completed and approval is allowed                    |
| `gvi:ready-for-approval` | GitVibe believes a PR or issue is ready for human approval         |
| `gvi:validating`         | Issue or Discussion validation is running                          |
| `gvi:validated`          | Discussion validation completed and materialization is allowed     |
| `gvi:blocked`            | GitVibe needs more information or cannot proceed safely            |
| `gvi:reviewing`          | Pull request review matrix is running                              |
| `gvi:in-progress`        | Implementation or feedback remediation is running                  |
| `gvi:pr-opened`          | GitVibe opened or updated a pull request                           |
| `gvi:pr-approved`        | Trusted reviewer approved a GitVibe PR                             |
| `gvi:pr-merged`          | GitVibe PR was merged while source issue still needs closure state |
| `gvi:review-fix`         | Internal issue review-fix continuation marker                      |

Maintainers should not add `gvi:` labels manually. GitVibe creates missing
managed labels on app startup or the first webhook seen for a repository.

## Label Flow

```mermaid
flowchart TD
  Bug[Bug issue] -->|git-vibe:investigate| Investigating[gvi:investigating]
  Investigating -->|ready| Investigated[gvi:investigated]
  Investigating -->|not ready| Blocked[gvi:blocked]
  Investigated -->|git-vibe:approved| Develop[develop.yml]
  Develop --> InProgress[gvi:in-progress]
  Discussion[Feature Discussion] -->|git-vibe:validate| Validating[gvi:validating]
  Validating -->|ready| Validated[gvi:validated]
  Validated -->|git-vibe:approved or /git-vibe materialize| Materialize[materialize.yml]
  InProgress -->|create-pr completed| PROpen[Source issue gvi:pr-opened]
  PROpen -->|auto review| PRReviewing[PR gvi:reviewing]
  ReviewLabel[PR git-vibe:review] -->|review.yml| PRReviewing
  PRReviewing -->|review passed| PRReady[PR gvi:ready-for-approval]
  PRReviewing -->|changes required| PRBlocked[PR gvi:blocked]
  PRReady -->|trusted approval| PRApproved[gvi:pr-approved]
  PRReady -->|changes requested| PRInvestigating[PR gvi:investigating]
  PRBlocked -->|address-feedback| PRInvestigating
  PRInvestigating -->|fixes required| PRProgress[PR gvi:in-progress]
  PRInvestigating -->|no fixes needed| PRReady
  PRInvestigating -->|blocked| PRBlocked[PR gvi:blocked]
  PRProgress -->|review starts| PRReviewing
```

## Unauthorized Label Handling

```mermaid
sequenceDiagram
  participant User
  participant GitHub
  participant App as GitVibe app

  User->>GitHub: Add git-vibe:* or gvi:* label
  GitHub->>App: labeled webhook
  App->>GitHub: Check collaborator permission
  alt untrusted actor
    App->>GitHub: Remove label
    App->>GitHub: Post audit comment
  else trusted actor and valid trigger
    App->>GitHub: Dispatch workflow or accept runtime label
  end
```

For token permissions and trust boundaries, see
[Security and Permissions](Security-and-Permissions).
