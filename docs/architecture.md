# Architecture

ORVEX-Agent runs as one application process with one scheduler loop and one active development task. SQLite is the source of truth, so the agent can restart and continue from its recorded state.

## Components

| Component | Responsibility |
|---|---|
| **Scheduler** | Chooses eligible work, sets daily appointments and enforces attempt limits |
| **Development engine** | Runs a task from source selection to a validated change |
| **LLM client** | Sends bounded context, streams the response and parses structured edits |
| **Publication policy** | Detects secrets, risky operations and unsafe credential handling |
| **Lint guard** | Runs repository lint inside a restricted environment |
| **Git and GitHub clients** | Manage branches, worktrees, pull requests, merges and cleanup |
| **Evidence store** | Records which acceptance criteria are proven, and by which merged files |
| **Recovery** | Classifies failures and decides when work can resume |
| **API** | Provides health, status, monitoring, and pause and resume controls |
| **Watchdog** | Reads the monitoring feed and sends Slack notifications |

## Life of a change

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant E as Engine
    participant L as LLM
    participant G as GitHub
    participant D as SQLite
    S->>D: Read roadmap and current state
    S->>E: Start one eligible task
    E->>L: Send task and selected source
    L-->>E: Return structured edits
    E->>E: Validate paths, scan and lint
    E->>D: Record intent to publish
    E->>G: Push branch and open pull request
    E->>G: Merge
    E->>G: Read back the merged commit
    E->>D: Save verified receipt
```

## Scheduling

Each task declares its dependencies. The scheduler gives priority to unfinished publications and validated changes, then to new work.

The day has three phases: normal, priority recovery and deadline. Later phases allow a small number of extra attempts. The total stays capped, and the counts survive a restart.

## Publication and completion

These are tracked separately:

- **Publication** means a useful change was merged and verified.
- **Completion** means the task's original acceptance criteria are proven by files on the default branch.

This lets the agent ship a safe partial change without marking the whole task as done. If a later change affects the supporting files, the evidence can be invalidated.

## Monitoring

The Watchdog runs in a separate container limited to 0.1 CPU and 64 MiB of memory. It reads a consistent, read-only snapshot and reports:

- verified publications and completed tasks
- changes to the development plan
- incidents and recoveries
- a daily summary
