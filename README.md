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
- **They declare victory early.** `implement` locks work to explicit acceptance criteria, TDD per deliverable, and atomic commits, then `conduct-code-validation` audits the actual diff against the approved spec.

---

## The Pipeline

```mermaid
flowchart LR
    Spec["Spec / Idea"] --> ZO["/zoom-out<br/>(Optional, !PAR panel)"]
    ZO --> PRD["/prd-and-tickets<br/>(!SPL to split, !REC to sync)"]
    PRD -->|"Fast audit"| RL["/conduct-reviewing-loop<br/>(Draft plans / PRDs)"]
    PRD -->|"12-role DAG audit"| DRL["/conduct-deep-reviewing-loop<br/>(DAG + Cross-Review)"]
    RL -->|"PASS"| Gate{"Track on GitHub?"}
    DRL -->|"FINAL_PASS"| Gate
    Gate -->|"Yes"| Pub["/gitpublish-prd-and-tickets"] --> Exec
    Gate -->|"No (local)"| Exec
    Exec["/implement or<br/>/implement-with-subagents"] --> CV["/conduct-code-validation<br/>(Code Diff vs Spec)"]
    CV -->|"PASS"| Done["Verified Merge"]
```

---

## The Skills

| Skill | Job | Notes |
| :--- | :--- | :--- |
| **`zoom-out`** | Read-only problem framing check | Challenges problem framing and direction before committing to a spec (`!PAR` runs a parallel panel) |
| **`prd-and-tickets`** | Local `PRD.md` + `tickets/*.md` | `!SPL` splits oversized PRDs; `!REC` reconciles against live code |
| **`conduct-reviewing-loop`** | Single-reviewer draft audit loop | Plans, PRDs, RFCs, and specs before coding; archives rounds to an external trace vault |
| **`conduct-deep-reviewing-loop`** | Multi-agent DAG audit (up to 12 roles) | Runs Cross-Domain Remediation Review by default (`!NCR` to disable, `!CRC<N>` to cap cycles) |
| **`gitpublish-prd-and-tickets`** | GitHub Issues sync | Publishes parent epic and dependency-linked issues |
| **`implement`** | Single-session execution | Pre-flight review gate, TDD per deliverable, atomic commits |
| **`implement-with-subagents`** | Sequential subagent orchestrator | Fresh subagent per ticket or plan step |
| **`conduct-code-validation`** | Code diff audit loop | Audits implemented diffs and tests against the approved spec |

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

## Platform Compatibility

`conduct-deep-reviewing-loop` and `implement-with-subagents` are natively built for **Antigravity** and bind to its subagent, messaging, and session-telemetry primitives (`define_subagent`, `invoke_subagent`, `send_message`, `manage_subagents`, and `chronicle:get_session_benchmarks`) so the protocol stays deterministic.

- **Optional MCPs:**
  - [patchitRIGHT](https://github.com/loerei/patchitRIGHT) (cross-platform, recommended): stricter file-editing MCP with guarded line ranges, exact occurrence assertions, and atomic multi-file patches.
  - [chronicle-mcp](https://github.com/loerei/chronicle-mcp) (Antigravity): lets `implement-with-subagents` verify subagent context headroom before reusing a session; on runtimes without `chronicle`, it falls back to spawning a fresh subagent per work unit.

If you are running Claude Code, OpenAI Codex, or another agent harness with nested/stateful subagents, paste the prompt below into your agent after installing to rewrite the local skill files for your platform's native tools:

<details>
<summary>Prompt: Adapt <code>conduct-deep-reviewing-loop</code> to your platform</summary>

```text
Inspect the installed `conduct-deep-reviewing-loop` skill directory (specifically `SKILL.md`, `REVIEW-HOST-GUIDE.md`, `CR-Guide.md`, and `*-REVIEWER-GUIDE.md`).

It was authored natively for Antigravity and references Antigravity-specific subagent primitives (`define_subagent`, `invoke_subagent`, `send_message`, `manage_subagents`) and timer/wakeup mechanics.

Rewrite ONLY those tool/runtime bindings in my local copy so they map cleanly to your platform's native subagent, nested-agent, inter-agent messaging, and termination/lifecycle equivalents.

Do NOT weaken or remove any of these invariants while adapting:
1. Anti-anchoring air-gap (Layer 2 Host and Layer 3 Reviewers must not receive author framing, round numbers, or prior conclusions).
2. Topological DAG tier execution and `Gated` remediation rounds.
3. Ephemeral Cross-Review (`CR-Guide.md`) with clean-slate cross-reviewers and immediate teardown after completion.
4. External trace vault archival and `State.md` / `Analyzation.md` gate outputs.
```

</details>

---

## License

MIT

a star on GitHub would be nice if you find it useful
