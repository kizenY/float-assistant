# RFC 0001 — A local-first personal assistant for existing agent runtimes

- **Status:** Draft
- **Date:** 2026-12-14
- **Authors:** Float contributors
- **Discussion:** open an issue with the `rfc` label

## Summary

Build a desktop personal assistant and a stable MCP tool layer that turn Claude Code, Codex, or any MCP client into an assistant that can hear, speak, remember, and act. The project does not implement a new agent loop. It standardizes the **tool boundary**, a **desktop presence**, and a **supervisor template** for long-running work.

## Motivation

Agent runtimes are powerful but are still presented as terminals or chat tabs. Users need:

- voice input/output without switching context;
- asynchronous messages that arrive while they are away;
- a detailed, scannable notepad rather than a growing chat log;
- long-running tasks that survive context growth;
- local control of keys, voice samples, and history;
- portability across runtimes and devices.

Current tools either lock the assistant into one vendor, require a cloud service, or leave the user to assemble voice, UI, state, and context management themselves.

## Proposal

Four layers:

1. **Desktop app** — presence, assistant mode, inbox, two-board notepad, audio, hotkeys.
2. **`float-mcp`** — stable tools: `inbox_push`, `inbox_list`, `inbox_mark_read`, `board_read`, `board_write`, `speak`, `transcribe`, `session_send`, `health`.
3. **Agent runtime** — Claude Code by default via a plugin; Codex via `AGENTS.md` + MCP; no custom loop.
4. **Agent template** — `STATE.md`, task cards, supervisor protocol, context policy, handoff, audit.

The desktop app and the runtime communicate only through MCP. The tool layer owns local storage and exposes no reasoning. The template is plain files, so it survives model and runtime changes.

## Interfaces

See [ARCHITECTURE.md](../ARCHITECTURE.md) for the full tool table. Key invariants:

- Inbox is append-only and bounded; reads are idempotent.
- Board has exactly two owners (`assistant`, `user`); each has one current version; writes replace, never merge.
- `session_send` uses the same path as the UI input.
- All writes are atomic (temp file + rename) with a cross-process lock.
- No secrets in responses or logs.

## Context management

Long sessions degrade. Default policy:

- 30% checkpoint; 40% compaction; 3 compactions or 2 ineffective → handoff/rotation.
- Prefer a fresh session with a handoff over repeated compaction.
- Structured notes and sub-agent summaries keep the main context small.
- Independent audit checks timeliness, effectiveness, and handoff completeness.

See [CONTEXT-MANAGEMENT.md](../CONTEXT-MANAGEMENT.md).

## Alternatives considered

1. **A standalone agent runtime.** Rejected: duplicates scheduling, permissions, cost tracking, and tool loops; too much to maintain.
2. **A pure skill / prompt pack.** Rejected: cannot provide desktop presence, audio, notepad, or mobile.
3. **A hosted SaaS.** Rejected: conflicts with local-first and BYO keys.
4. **A single-vendor plugin.** Rejected: MCP keeps the tool layer runtime-agnostic.
5. **One giant Electron app with embedded agent.** Rejected: couples UI and runtime; impossible to test independently.

## Risks

- **MCP fragmentation** across clients; mitigate with a small, versioned contract.
- **Audio latency and platform differences**; mitigate with a local worker and OS fallback.
- **Security of extensions/plugins**; require explicit trust and capability display.
- **Voice cloning abuse**; require consent, local-only profiles, and deletion.
- **Context policy over/under-fitting**; make thresholds configurable and audit outcomes.
- **Maintainer burnout**; keep milestones independently ownable and document decisions.

## Open questions

- One `float-mcp` per user or per session?
- Should the notepad sync to mobile, and if so, with what encryption?
- What is the minimal extension capability model?
- Electron or Tauri for the public desktop build?
- Which local TTS is the default: Piper, Kokoro, or Qwen3-TTS (async)?
- How to package ASR/TTS workers across platforms without a 5GB install?

## Adoption plan

1. Publish this RFC and the interface contract.
2. Implement `float-mcp` with schema tests and a fake desktop client.
3. Package the Claude Code plugin and a headless bridge.
4. Build the desktop assistant mode and voice pipeline.
5. Add the supervisor template, context manager, mobile PWA, and Codex adapter.

## How to help

Comment on this RFC, claim an issue from [ROADMAP.md](../ROADMAP.md), or open a counter-proposal. Small, testable PRs are preferred over large rewrites.
