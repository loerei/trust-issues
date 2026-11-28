<h1 align="center">Trust Issues</h1>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  <img src="https://img.shields.io/badge/Skills-6-success.svg" alt="Skills: 6" />
  <img src="https://img.shields.io/badge/Claude%20Code-Plugin-8A2BE2.svg" alt="Claude Code Plugin" />
  <img src="https://img.shields.io/badge/Agent%20Skills-Open%20Standard-orange.svg" alt="Open Standard" />
</p>

A spec, review, and implementation pipeline built on the assumption that your coding agent is lying about finishing the task.

---

## The Premise

Agents love declaring victory. They skip edge cases in specs, grade their own implementation plans, bundle half-tested changes into one commit, and claim all acceptance criteria pass without running them.

**Trust Issues** wraps the full spec-to-code lifecycle in six composable skills that force separation of duties:

1. **Break specs into scoped, dependency-ordered tickets** (`prd-and-tickets`) before writing code, with `!SPL` to split oversized PRDs so review loops do not choke on context bloat.
2. **Audit plans and PRDs with isolated reviewers** (`conduct-reviewing-loop` or `conduct-deep-reviewing-loop`) that never see the author's framing and only pass when zero blockers remain.
3. **Optionally sync to GitHub Issues** (`gitpublish-prd-and-tickets`) once the spec survives review.
4. **Implement one deliverable at a time** (`implement` or `implement-with-subagents`) against explicit acceptance criteria, then audit the resulting code diff (`conduct-reviewing-loop` Mode B).

---

## How It Works

```mermaid
flowchart LR
    Spec["Spec / Idea"] --> PRD["/prd-and-tickets<br/>(!SPL to split, !REC to sync)"]
    PRD -->|"Fast audit"| RL_A["/conduct-reviewing-loop<br/>(Mode A: Plan/PRD)"]
    PRD -->|"Multi-role DAG audit"| DRL["/conduct-deep-reviewing-loop<br/>(12 Roles + Cross-Review)"]
    RL_A -->|"FINAL_PASS"| Gate{"Track on GitHub?"}
    DRL -->|"FINAL_PASS"| Gate
    Gate -->|"Yes"| Pub["/gitpublish-prd-and-tickets"] --> Exec
    Gate -->|"No (local)"| Exec
    Exec["/implement or<br/>/implement-with-subagents"] --> RL_B["/conduct-reviewing-loop<br/>(Mode B: Code Diff)"]
    RL_B -->|"FINAL_PASS"| Done["Verified Merge"]
```

---

## When to Use Which

| Skill | Role in Pipeline | Key Flags / Modes |
| :--- | :--- | :--- |
| **`prd-and-tickets`** | Turns specs into local `PRD.md` + `tickets/*.md`. | `!SPL` splits oversized PRDs into smaller epics; `!REC` reconciles tickets against live code. |
| **`conduct-reviewing-loop`** | Fast single-reviewer audit loop. | **Mode A** audits draft plans/PRDs; **Mode B** audits code diffs against specs. |
| **`conduct-deep-reviewing-loop`** | High-stakes multi-agent DAG audit (up to 12 specialist roles across 4 Tiers). | Runs Cross-Domain Remediation Review by default (`!NCR` to disable, `!CRC<N>` to cap cycles). |
| **`gitpublish-prd-and-tickets`** | Publishes and syncs local `PRD.md` and tickets to GitHub Issues. | Creates parent epic + dependency-linked issues. |
| **`implement`** | Single-session execution of a ticket, plan, or spec. | Enforces pre-flight review gates, TDD per deliverable, and atomic commits. |
| **`implement-with-subagents`** | Sequential subagent orchestrator for multi-ticket epics or multi-step plans. | Dispatches each unit to a fresh subagent so context rot never accumulates across tickets. |

---

## Install

### Claude Code

```text
/plugin marketplace add loerei/trust-issues
/plugin install trust-issues@trust-issues
```

### Universal (Antigravity, Cursor, Codex, OpenCode, etc.)

Clone the skills you need directly into your global skills directory (or `.agents/skills/`):

```bash
git clone --depth 1 https://github.com/loerei/trust-issues.git /tmp/trust-issues && \
  cp -r /tmp/trust-issues/skills/* ~/.agents/skills/ && \
  rm -rf /tmp/trust-issues
```

Or if you manage skills via `myskills` CLI:

```bash
agents distribute
```

---

## License

MIT

If this saved you from a confident hallucination, feel free to star the repo.
