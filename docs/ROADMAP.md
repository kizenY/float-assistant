# Roadmap

The goal is not to ship a monolith. Each milestone should be independently useful and independently ownable.

## M0 — Design and contracts (this repository)

- Product definition, architecture, MCP contract, context policy.
- RFC process and issue templates.
- A reference prototype exists and will be upstreamed incrementally.

**Exit:** the interface contract is stable enough for an external contributor to implement `float-mcp` without reading the prototype.

## M1 — Tool layer + Claude Code plugin

**Goal:** an agent can push a message, read/write the board, speak, transcribe, and send to a session through MCP.

- `float-mcp`:
  - stdio transport + local HTTP;
  - `inbox_push`, `inbox_list`, `inbox_mark_read`;
  - `board_read`, `board_write`;
  - `speak`, `transcribe`, `session_send`, `health`;
  - atomic storage + lock; schema tests.
- Claude Code plugin:
  - MCP config; skills for “push a report”, “write the board”, “ask the user”;
  - hooks for session lifecycle (optional);
  - install/uninstall instructions.
- Minimal desktop bridge:
  - a headless CLI or tiny window that receives `inbox_push`;
  - no full UI required.

**Exit:** a Claude Code user can install the plugin and receive a spoken/printed message on the desktop from an agent session.

## M2 — Desktop app + voice

**Goal:** the assistant is usable every day.

- Assistant mode: grip + inbox + notepad + mic; 3 buttons; hotkeys.
- Two-board notepad: one current version per board; user board send.
- Inbox: unread, playback, stop, history.
- Local ASR worker; TTS adapter chain; per-message rate.
- Installer + onboarding: choose loop (Claude Code/Codex), import existing login, test mic/speaker.
- Packaging: Windows first; macOS/Linux community builds welcome.

**Exit:** a new user can install, grant mic permission, send a voice message, and hear a reply without a terminal.

## M3 — Supervisor template + mobile + adapters

- Agent template: `STATE.md`, task cards, supervisor protocol, handoff, context audit.
- Context manager: session scanner, checkpoints, compaction, rotation, independent audit.
- Mobile PWA assistant: inbox + input, pairing, no session list.
- Codex adapter: `AGENTS.md` + MCP config (no second runtime).
- Voice profiles (consent, local); optional local TTS models.
- Relay hardening: TLS, pairing, no open registration.

**Exit:** the assistant can run long tasks across sessions, survive context growth, and be used from a phone.

## Help wanted

| Issue | Scope | Skills | Size |
|---|---|---|---|
| `float-mcp` skeleton | Tool schemas, storage, tests | TypeScript | L |
| Claude Code plugin | MCP config, skills, packaging | Claude Code plugin API | M |
| Desktop assistant mode | 3-button bar, hotkeys, focus rules | Electron/Tauri | M |
| Two-board notepad | Two tabs, overwrite semantics, send | UI + IPC | S |
| Local ASR worker | Streaming/file transcription, idle timeout | Python/ONNX | M |
| TTS adapter chain | Local/Edge/OS fallback, rate control | Node/Python | M |
| Mobile assistant PWA | Inbox + input only, pairing | React/PWA | M |
| Context manager | Scanner, thresholds, audit | TypeScript/Python | M |
| Docs and examples | Onboarding, recipes, platform notes | Writing | S |

“S/M/L” is relative effort, not a deadline. Claim an issue by commenting with your plan; we will assign it.

## What we will not do

- Build a new foundation model.
- Host user history or keys.
- Ship a closed-source agent runtime.
- Add telemetry by default.
- Support voice cloning without consent.

## How to influence the roadmap

Open an RFC with the `rfc` label. Describe the problem, the proposal, alternatives, risks, and the smallest useful version. We prefer small, reversible changes over large rewrites.
