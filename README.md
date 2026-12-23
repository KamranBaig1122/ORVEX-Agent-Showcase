# ORVEX-Agent

**A self-hosted autonomous software development agent.** It plans work from a 365-task roadmap, writes code with an LLM, checks the result, opens a pull request, merges it, and verifies what landed on GitHub.

ORVEX-Agent develops three private product repositories: a backend, a web app and a mobile app. It runs in one locked-down Docker container, and a separate Watchdog service reports its activity to Slack.

The source code is private. This showcase documents the architecture and engineering decisions.

## At a glance

| | |
|---|---|
| **Roadmap** | 365 tasks with dependencies and 730 acceptance criteria |
| **Production snapshot** | 27 verified publications from 45 starts over six days, December 7–12, 2026 |
| **Codebase** | About 7,400 lines of Python |
| **Persistence** | SQLite in WAL mode, with 15 versioned migrations |
| **Deployment** | Docker Compose on Ubuntu, managed with Coolify |

A *verified publication* is a merged pull request whose resulting commit and file tree the agent has checked against GitHub.

## How it works

```mermaid
flowchart TB
    R["365-task roadmap"] --> S["Scheduler"]
    S -->|"one eligible task"| E["Development engine"]
    E -->|"selected source context"| L["LLM on NVIDIA inference"]
    L -->|"structured edits"| G["Safety and scope checks"]
    G --> T["Sandboxed lint"]
    T --> P["Feature branch and pull request"]
    P --> M["Rebase merge"]
    M --> V["Verify commit, tree and ancestry"]
    V --> D[("SQLite state and receipts")]
    D --> S
    D -->|"read-only feed"| W["Watchdog"]
    W --> K["Slack"]
```

1. **Choose.** The scheduler picks one task whose dependencies are ready.
2. **Generate.** The model receives a bounded selection of source code and returns structured edits as JSON.
3. **Check.** The agent validates paths, scans for secrets and risky operations, and runs the repository's existing lint script in a sandbox where one applies.
4. **Publish.** It pushes a feature branch, opens a pull request and merges it.
5. **Verify.** It compares the merged result with what it approved, then records a receipt.

More detail is in [Architecture](docs/architecture.md).

## Engineering highlights

- **The model cannot approve its own work.** Task completion depends on verifiers owned by the agent, which read the merged files. A claim from the model is not accepted as proof.
- **Recovery without duplicate work.** Each push, pull request and merge is journaled before it happens. If a response is lost, the agent checks GitHub before it tries again.
- **Kernel-level sandboxing.** Lint runs in a disposable copy of the source, restricted with Linux Landlock and seccomp.
- **Failures are classified.** A provider outage triggers a cooldown and does not use up the task's attempts. A repeated code failure puts that approach on hold.
- **One blocked task does not stop the rest.** The scheduler can move to independent work while a dependency is unresolved.
- **Independent monitoring.** The Watchdog has its own container, state and read-only token. It queues Slack messages on disk so they survive a restart.

The reasoning behind these choices is in [Engineering notes](docs/engineering-notes.md).

## Security design

| Area | Control |
|---|---|
| **Container** | Non-root user, read-only root filesystem, all Linux capabilities dropped, CPU, memory and process limits |
| **Repository access** | Fixed allowlist that excludes the agent's own repository |
| **Generated code** | Path validation, secret scanning of staged files and outgoing commits, checks for destructive and host-level operations |
| **Lint execution** | Landlock file restrictions and seccomp syscall filtering, with network sockets blocked |
| **API** | Separate admin and monitoring tokens, private network only |

## Technology

Python 3.12 · FastAPI · asyncio · HTTPX · SQLite · Git · GitHub REST API · NVIDIA-hosted LLM inference · Docker Compose · Coolify · Landlock · seccomp · Slack webhooks

## Documentation

- [Architecture](docs/architecture.md)
- [Engineering notes](docs/engineering-notes.md)

---

Built by [Kamran Baig](https://github.com/KamranBaig1122). The implementation source is private. Inquiries about interviews and collaboration are welcome.
