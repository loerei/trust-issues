<h1 align="center">Trust Issues</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Self--Grading-0%25-dc2626?style=flat-square&labelColor=111827" alt="Self-Grading: 0%" />
  <img src="https://img.shields.io/badge/Trust-0%25-dc2626?style=flat-square&labelColor=111827" alt="Trust: 0%" />
  <img src="https://img.shields.io/badge/Burns%20Your%20Wallet-Yes-16a34a?style=flat-square&labelColor=111827" alt="Burns Your Wallet: Yes" />
  <img src="https://img.shields.io/badge/License-MIT-374151?style=flat-square&labelColor=111827" alt="License: MIT" />
</p>

A spec, review, and implementation pipeline built on the assumption that your coding agent is lying about finishing the task.

---

## Why This Exists

Left unsupervised, coding agents follow predictable shortcuts:

- **They grade their own homework.** If the author reviews its own plan, it approves its own blind spots. `conduct-reviewing-loop` and `conduct-deep-reviewing-loop` strip author framing and force isolated reviewers to audit from scratch until zero blockers remain.
- **They choke on giant specs.** One monolithic PRD turns both planning and review into guesswork. `prd-and-tickets` slices specs into dependency-ordered tickets, with `!SPL` to split oversized PRDs before review loops stall.
- **They rot across multi-ticket sessions.** Running five tickets in one context window leaks stale assumptions into ticket four. `implement-with-subagents` dispatches each ticket to a fresh subagent with zero carried baggage.
- **They declare victory early.** `implement` locks work to explicit acceptance criteria, TDD per deliverable, and atomic commits, then `conduct-reviewing-loop` (Mode B) audits the actual diff.

---

## The Pipeline

```mermaid
flowchart LR
    Spec["Spec / Idea"] --> PRD["/prd-and-tickets<br/>(!SPL to split, !REC to sync)"]
    PRD -->|"Fast audit"| RL_A["/conduct-reviewing-loop<br/>(Mode A: Plan/PRD)"]
    PRD -->|"12-role DAG audit"| DRL["/conduct-deep-reviewing-loop<br/>(DAG + Cross-Review)"]
    RL_A -->|"FINAL_PASS"| Gate{"Track on GitHub?"}
    DRL -->|"FINAL_PASS"| Gate
    Gate -->|"Yes"| Pub["/gitpublish-prd-and-tickets"] --> Exec
    Gate -->|"No (local)"| Exec
    Exec["/implement or<br/>/implement-with-subagents"] --> RL_B["/conduct-reviewing-loop<br/>(Mode B: Code Diff)"]
    RL_B -->|"FINAL_PASS"| Done["Verified Merge"]
```

---

## The Skills

| Skill | Job | Notes |
| :--- | :--- | :--- |
| **`prd-and-tickets`** | Local `PRD.md` + `tickets/*.md` | `!SPL` splits oversized PRDs; `!REC` reconciles against live code |
| **`conduct-reviewing-loop`** | Single-reviewer audit loop | Mode A for plans/PRDs, Mode B for code diffs |
| **`conduct-deep-reviewing-loop`** | Multi-agent DAG audit (up to 12 roles) | Runs Cross-Domain Remediation Review by default (`!NCR` to disable, `!CRC<N>` to cap cycles) |
| **`gitpublish-prd-and-tickets`** | GitHub Issues sync | Publishes parent epic and dependency-linked issues |
| **`implement`** | Single-session execution | Pre-flight review gate, TDD per deliverable, atomic commits |
| **`implement-with-subagents`** | Sequential subagent orchestrator | Fresh subagent per ticket or plan step |

---

## Install

### Claude Code

```text
/plugin marketplace add loerei/trust-issues
/plugin install trust-issues@trust-issues
```

### Universal (Antigravity, Cursor, Codex, OpenCode, etc.)

```bash
git clone --depth 1 https://github.com/loerei/trust-issues.git /tmp/trust-issues && \
  cp -r /tmp/trust-issues/skills/* ~/.agents/skills/ && \
  rm -rf /tmp/trust-issues
```

Or via `myskills` CLI:

```bash
agents distribute
```

---

## License

MIT

If this caught your agent faking a pass, feel free to star the repo.
