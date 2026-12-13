# Technical architecture

## 1. Principles

1. **Local-first**: the desktop app and local storage are the source of truth.
2. **MCP is the only contract** between the desktop app and the agent runtime.
3. **No custom agent loop**: reuse Claude Code, Codex, or any MCP client.
4. **Explicit state**: files (state, task cards, handoffs, logs) are part of the architecture.
5. **Small core, replaceable edges**: audio, mobile, and TTS are adapters.
6. **Fail visible**: every silent failure gets a log line and a user-visible fallback.

## 2. System overview

```mermaid
flowchart TB
  subgraph Desktop[Desktop app]
    UI[Pet / assistant mode]
    INBOX[Inbox store]
    BOARD[Two-board notepad]
    AUDIO[Audio engine]
    HOTKEY[Global hotkeys]
    STORE[(~/.float)]
  end

  subgraph Tool[float-mcp]
    PUSH[inbox_push]
    LIST[inbox_list]
    READ[inbox_mark_read]
    BR[board_read]
    BW[board_write]
    SP[speak]
    TR[transcribe]
    SS[session_send]
  end

  subgraph Runtime[Agent runtime]
    CC[Claude Code]
    CX[Codex / other MCP client]
  end

  subgraph Template[Agent template]
    STATE[STATE.md]
    TASKS[Task cards]
    CTX[Context policy]
    AUDIT[Audit]
  end

  UI --> PUSH
  PUSH --> INBOX
  INBOX --> AUDIO
  BOARD --> BR
  BW --> BOARD
  AUDIO --> TR
  TR --> SS
  SS --> CC
  CC --> CX
  CC --> Template
  Desktop --> STORE
  Tool --> STORE
```

## 3. Components

### 3.1 Desktop app

Responsibilities:

- Always-on-top presence (pet or compact assistant bar).
- Assistant mode: grip + inbox + notepad + microphone; no session tray.
- Inbox rendering, unread badges, playback queue, read state.
- Two-board notepad; user board editing and send action.
- Audio capture, playback, TTS fallback chain.
- Global hotkeys (passive; do not swallow keys).
- Local storage and atomic writes.
- Optional local HTTP/MCP bridge.

Reference: Electron. A Tauri port is welcome; the MCP boundary must stay identical.

### 3.2 `float-mcp`

A standalone MCP server. It owns no reasoning and no UI. It exposes stable tools and a small, auditable state model.

- Transports: stdio (default for Claude Code), local HTTP (for desktop and mobile bridge).
- Auth: local-only by default; bearer token for HTTP; no network exposure without TLS and pairing.
- Errors: structured `{ok:false, code, message}`; never leak secrets.
- Versioning: `apiVersion` in the server manifest; additive changes preferred.

### 3.3 Agent runtime

Default: Claude Code. It owns the reasoning loop, permissions, and tool calls.

- Claude Code integration: plugin with skills + hooks + MCP config.
- Codex integration: `AGENTS.md` + MCP server config; no separate runtime.
- Any MCP client: the tool layer is enough; the template is optional.

### 3.4 Agent template

A set of prompts and files, not code:

- `STATE.md`: active tasks, sessions, pending decisions, config, known issues.
- Task cards: scope, owner session, acceptance, status.
- Supervisor protocol: route, report, relay, escalate; never do the task itself.
- Context policy: checkpoint/compact/handoff thresholds and audit rules.
- Handoff template: what was done, next step, files, tests, blockers.

## 4. MCP tool contract

All tools accept/return JSON. Text is UTF-8. Timestamps are ISO-8601 with timezone.

| Tool | Input | Output | Notes |
|---|---|---|---|
| `inbox_push` | `text`, `title?`, `rate?`, `kind?` | `{id, unread}` | Append-only; atomic; max entries |
| `inbox_list` | `unreadOnly?`, `limit?` | `{messages[]}` | Newest first |
| `inbox_mark_read` | `ids[]` or `all` | `{updated}` | Idempotent |
| `board_read` | `owner: assistant\|user` | `{title, text, updatedAt}` | One current version |
| `board_write` | `owner`, `title?`, `text` | `{updatedAt}` | Overwrite; no merge |
| `speak` | `text`, `rate?`, `profile?` | `{played}` | Desktop adapter decides engine |
| `transcribe` | `audio` (path/base64), `language?` | `{text, confidence?}` | Local by default |
| `session_send` | `sessionId`, `text` | `{delivered}` | Same path as UI input |
| `session_list` | `activeOnly?` | `{sessions[]}` | Read-only metadata |
| `health` | — | `{ok, version, engines}` | For diagnostics |

Design rules:

- Tools are **idempotent where possible**; `inbox_push` returns a stable id.
- Never expose raw filesystem paths in responses unless explicitly requested.
- Large payloads are rejected with a clear error; use a file/attachment tool.
- Every write uses temp file + rename; cross-process lock for shared JSON.

## 5. Data model

### Inbox message

```json
{
  "id": "m-...",
  "at": "2026-12-14T03:00:00+08:00",
  "title": "optional",
  "text": "spoken/readable text",
  "read": false,
  "playedAt": null,
  "rate": 1.0,
  "kind": "report|question|notice"
}
```

### Board

```json
{
  "assistant": {"title": "", "text": "", "updatedAt": ""},
  "user": {"title": "", "text": "", "updatedAt": ""}
}
```

One current version per owner. `board_write` replaces, never appends. `user` may be edited by the desktop; `assistant` is written by the agent.

### Task card

Plain Markdown with front-matter:

```yaml
---
id: task-2026-12-14-001
ownerSession: <id>
status: active|blocked|done
created: 2026-12-14
---
Scope, acceptance, handoff, blockers.
```

### Voice profile

```text
~/.float/voices/<name>/
  ref.wav        # 3-15s, clean, single speaker
  ref.txt        # transcript matching the audio
  meta.json      # engine, embedding path, consent flag, created
```

No profile leaves the machine. Deletion removes the directory.

## 6. Storage layout

```text
~/.float/
  settings.json
  inbox.json
  board.json
  state/
    STATE.md
    tasks/
  voices/
  models/
  logs/
  cache/
```

- Files are `0600` where possible; directories `0700`.
- JSON writes: temp + atomic rename; a lock file for cross-process readers.
- Logs rotate; no message text in logs by default.
- Model files are downloaded on demand; never bundled in the repository.

## 7. Flows

### 7.1 Voice input

```mermaid
sequenceDiagram
  participant U as User
  participant D as Desktop
  participant V as ASR worker
  participant A as Agent
  U->>D: press mic / hotkey
  D->>V: audio stream
  V-->>D: transcript
  D->>A: session_send(text)
  A-->>D: reply (later, via inbox)
  D-->>U: cue + unread badge
```

### 7.2 Report push

```mermaid
sequenceDiagram
  participant A as Supervisor
  participant M as float-mcp
  participant D as Desktop
  A->>M: inbox_push(text, rate)
  M-->>D: inbox.changed
  D-->>D: cue (assistant mode only)
  D-->>D: badge / optional auto-play
```

### 7.3 Two-board notepad

- Assistant calls `board_write(owner="assistant", text)`.
- Desktop writes `board_write(owner="user", text)` on save/send.
- The user's "send" action calls `session_send(supervisor, text)` and keeps the text on the board.

### 7.4 Supervisor/task sessions

- Supervisor owns routing and state; task sessions own execution.
- Every task session has a task card and a handoff at milestone boundaries.
- The supervisor never edits code; it schedules, reviews, and relays.

## 8. Context management

The full policy is in [CONTEXT-MANAGEMENT.md](CONTEXT-MANAGEMENT.md). Summary:

- **30%** of the window: checkpoint (refresh state/task card/handoff).
- **40%**: compact with a directed focus.
- After **3 compactions**, or **2 consecutive ineffective** compactions: handoff and rotate to a fresh session.
- Structured notes and sub-agent summaries are preferred over repeatedly compacting.
- An independent audit checks timeliness, compaction effectiveness, and handoff completeness.

## 9. Audio pipeline

- **ASR**: local first (SenseVoice / faster-whisper / platform speech). Worker process with idle timeout; no network by default.
- **TTS**: adapter chain:
  1. user-configured local engine (Piper / Kokoro / Qwen3-TTS async);
  2. Edge TTS or another free online voice (optional, BYO; subject to provider terms);
  3. OS speech synthesis as the final fallback.
- **Rate**: per-message rate from the supervisor; preview in the app; never changes pitch unexpectedly.
- **Voice cloning**: local profiles only; consent flag required; no cloud upload; a clear warning before enrollment.

## 10. Security and privacy

- No secrets in the repository. Onboarding uses the user's existing CLI login or env vars.
- Local HTTP bridge binds to loopback with a per-process token.
- Mobile relay uses device pairing + TLS; no open registration.
- Telemetry is off by default; any opt-in must be explicit and documented.
- Voice samples and transcripts are user data; export/delete must be supported.
- Plugins and extensions are code execution; require explicit trust and show capabilities.

## 11. Deployment and packaging

- Desktop: signed installer (Windows/macOS/Linux) with auto-update; portable zip as fallback.
- MCP: `npx float-mcp` or a bundled binary; stdio by default.
- Claude Code plugin: marketplace-style install; plugin contains MCP config and skills.
- Mobile: static PWA served by the relay or any static host; pairing required.
- Relay: optional; single-owner, SQLite, Caddy TLS; no plaintext history.

## 12. Technology decisions and alternatives

| Decision | Choice | Alternative | Why |
|---|---|---|---|
| Desktop shell | Electron | Tauri | Fastest path, existing reference; Tauri welcome |
| Tool boundary | MCP | custom HTTP API | Ecosystem compatibility |
| Default loop | Claude Code | Codex, custom | Richest hooks/skills/MCP today |
| State | Markdown + JSON | database | Auditable, portable, human-editable |
| ASR | local SenseVoice/Whisper | cloud ASR | Privacy, cost |
| TTS | adapter chain | single vendor | User choice, offline fallback |
| Mobile | PWA + relay | native app | No app-store gate, same auth |

## 13. Open architecture questions

- Should `float-mcp` run as one process per user or one per agent session?
- How to sync the notepad to mobile without leaking plaintext to the relay?
- What is the minimal capability model for third-party desktop extensions?
- Should the supervisor be a plugin skill or a separate long-lived session?
- How to package a local ASR/TTS worker across Windows/macOS/Linux?
