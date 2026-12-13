# Product definition

## 1. The problem

People who use coding agents every day still interact with them like terminals:

- The agent lives in a tab; you must switch context to ask or hear anything.
- Long tasks finish silently; status is buried in a scrollback.
- Voice is an afterthought: no push-to-talk, no spoken summaries, no per-message pacing.
- Detailed output (addresses, numbers, code, checklists) is hard to hear and hard to find again.
- Context grows until quality drops; users manually decide when to compact or start over.
- Mobile access means opening a full session list, not a personal assistant.
- Everything is tied to one vendor's runtime and one machine.

Float treats the assistant as a **presence**, not a page.

## 2. Vision

A small, always-available personal assistant that:

- **hears** you through a microphone and **speaks** through your speakers;
- **interrupts only when it matters** (a message, a decision, a finished task);
- **remembers** through explicit files, not an opaque chat log;
- **acts** through your existing agent runtime, with your permissions;
- **stays local**: your keys, voice samples, and history remain on your machine;
- **travels** with you through an optional mobile PWA.

The assistant should feel like a competent chief of staff, not a chat interface.

## 3. Target users

### Primary: the agent power user
Uses Claude Code or Codex daily, runs multiple sessions, values keyboard shortcuts and local files, and wants a voice/desktop layer without giving up control.

### Secondary: the async operator
Works across time zones and devices, needs an inbox of status reports and decisions, and wants to reply by voice or a short text.

### Tertiary: the builder
Wants to fork the tool layer, add a different agent runtime, or build a domain-specific assistant (finance, research, operations) on the same primitives.

## 4. Core journeys

### J1 — Ask by voice, hear the answer
1. Press the mic button or a global hotkey.
2. Speak; local ASR transcribes.
3. The text goes to the active assistant session.
4. The reply arrives in the inbox; the assistant speaks it at a chosen rate.

Acceptance: end-to-end under 2 seconds after the user stops speaking on a modern laptop, with a clear fallback if ASR fails.

### J2 — Receive a report while away
1. A task session finishes and reports to the supervisor.
2. The supervisor pushes a concise spoken summary and, if needed, detailed text to the notepad.
3. The desktop plays a short cue and shows an unread badge.
4. The user taps once to hear; the message is marked read.

### J3 — Read the details on the notepad
1. The assistant writes a detailed message to *its* board.
2. The user opens the notepad; two tabs: **Assistant** and **Mine**.
3. Each board holds one current version; a new write replaces the old one.
4. The user can write on their board and send it to the assistant with one action.

Why not a chat log: the notepad is for the *current* detailed content, not a growing transcript. It is fast to scan and does not compete with the inbox.

### J4 — Run a long task without losing the thread
1. The supervisor opens a task session with a task card.
2. The task session works; at a checkpoint it updates the task card and handoff.
3. At the context threshold, the session compacts; if compaction stops working, a fresh session starts from the handoff.
4. The user sees only decisions and outcomes, not every tool call.

### J5 — Continue on the phone
1. The user opens the mobile assistant route.
2. It shows only the supervisor inbox and a text input — no session list.
3. Tap a message to hear it with the phone's TTS; type a reply; it goes to the supervisor.

### J6 — Stay in control of cost and context
1. The system records context size, compaction results, requests, and cost per session.
2. At soft/hard thresholds it checkpoints or compacts; after repeated ineffective compaction it rotates.
3. An independent audit checks whether the management was timely and effective.

## 5. Scope

### MVP (must have)
- Desktop assistant mode: grip, inbox, notepad, microphone.
- Global hotkeys: inbox, mic, notepad; right-side modifiers preferred.
- Inbox with unread state, tap-to-play, history, stop.
- Two-board notepad with one current version per board and a send action.
- Local ASR; TTS with configurable voice and per-message rate.
- MCP tools: inbox push/list/read, board read/write, speak, transcribe, session send.
- Claude Code plugin: installs MCP + skills/hooks; default supervisor template.
- Supervisor/task-session protocol with state file, task cards, handoff, context thresholds.
- Local-only storage; no bundled secrets.

### Later
- Mobile PWA assistant route and pairing.
- Voice profiles / cloning (consent, local).
- Codex adapter via `AGENTS.md` + MCP.
- Multi-machine relay and sync.
- Plugin marketplace packaging.
- Theme/voice packs; accessibility.

### Non-goals
- Training or serving a foundation model.
- A hosted multi-tenant SaaS.
- Replacing Claude Code/Codex with a new agent loop.
- Cloning public figures or voices without consent.
- Being a general-purpose chat UI.

## 6. Functional requirements (summary)

| Area | Requirement |
|---|---|
| Presence | Small always-on-top window; assistant mode hides session chrome; never steals focus while recording |
| Inbox | Append-only messages; unread/read/played; max length; atomic writes; cross-process lock |
| Notepad | Two owners; one current version each; overwrite semantics; no merge; send from user board |
| Voice | Push-to-talk; local ASR; TTS with rate; fallback chain; no audio upload by default |
| Hotkeys | Global, passive; do not swallow keys; configurable; graceful fallback |
| Agent boundary | MCP tools only; no direct imports between desktop and runtime |
| Context | 30% checkpoint, 40% compact, 3 compactions/2 ineffective → handoff/rotate |
| Audit | Objective metrics + independent weekly/3-day audit; no self-grading |
| Privacy | Local files 0600; no telemetry; BYO keys; consent for voice profiles |

## 7. Success metrics

- **Time to first useful message**: < 5 minutes after install.
- **Voice round trip**: p50 < 2s after speech ends; p95 < 4s.
- **Inbox engagement**: ≥ 70% of pushed messages played or read within 24h.
- **Context efficiency**: cost per completed task does not grow more than 2× after a policy change.
- **Quality**: independent audit ≥ 90; no repeated questions or cross-task routing errors.
- **Contributors**: at least 3 external contributors with merged PRs in the first 90 days.

## 8. Privacy principles

1. Audio is transcribed locally by default; cloud ASR is opt-in and clearly labeled.
2. Voice profiles are local, encrypted at rest where possible, and deletable.
3. No analytics or telemetry without explicit opt-in.
4. No keys in the repository; onboarding uses the user's existing CLI login or environment variables.
5. The mobile relay stores ciphertext/metadata only; no plaintext transcripts.
6. Voice cloning requires the speaker's consent; the UI must state this before enrollment.

## 9. Open product questions

- Should the notepad be local-only or synced to mobile? (Current: local, mobile has inbox/input only.)
- Should the inbox be append-only forever, or auto-prune? (Current: bounded, configurable.)
- Is the assistant one supervisor per machine, or multiple personas?
- How much autonomy should the supervisor have (spawn sessions, push messages, rotate) before asking?
- What is the default TTS: local model, Edge, or BYO cloud?
- Should the desktop app be Electron or Tauri for the public build?
