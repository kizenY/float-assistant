# Float Assistant

> A local-first, voice-first personal assistant that lives on your desktop and works with the agent runtime you already use.

**Status:** RFC / design draft · **Looking for contributors and maintainers**

Float is not another chat window. It is a small desktop companion plus a stable tool layer that lets an existing agent runtime — Claude Code, Codex, or any MCP client — become a personal assistant that can **hear, speak, remember, and act**, while keeping your data and keys on your own machine.

## Why

Agent runtimes are powerful, but they are still shaped like terminals and chat tabs. A personal assistant needs different primitives:

- **Voice first**: talk to it, hear it back, without alt-tabbing.
- **Always-on presence**: a small desktop widget, not a browser tab.
- **Asynchronous inbox**: reports and questions arrive while you are away.
- **A notepad, not a chat log**: detailed text that is easy to scan later.
- **Long-running work**: a supervisor session that manages task sessions, context, and handoffs.
- **Local-first**: your keys, voice samples, and history stay on your machine.
- **No vendor lock-in**: the tool layer is MCP; the loop is replaceable.

## What it does

- Desktop pet / **assistant mode**: grip + inbox + notepad + microphone, with global hotkeys.
- **Inbox**: messages pushed by the assistant; tap to hear, history and read state.
- **Two-board notepad**: the assistant writes to *its* board; you write to *yours*; one current version each, no history stacking.
- **Voice**: local ASR, configurable TTS, per-message speaking rate; optional voice profiles with consent.
- **Supervisor + task sessions**: one session schedules, others execute; a shared state file, task cards, context compaction, handoff, and audit.
- **Mobile continuity**: an optional PWA assistant view with only the inbox and a text input.
- **MCP-native**: `push`, `inbox`, `board`, `speak`, `transcribe`, `session_send` are tools, not UI code.

## Architecture

```mermaid
flowchart LR
  U[You] -->|voice / text| D[Desktop App]
  D -->|local MCP| M[float-mcp]
  M --> A[Agent runtime]
  A --> P[Plugin / skills]
  A --> T[Agent template]
  D -->|optional| R[Relay]
  R --> MO[Mobile PWA]
```

Four layers, each replaceable:

| Layer | Responsibility | Reference choice |
|---|---|---|
| Desktop app | Presence, assistant mode, inbox, notepad, audio, hotkeys | Electron |
| `float-mcp` | Stable tool boundary; no agent logic | TypeScript, stdio + HTTP |
| Agent runtime | Reasoning and tool loop | Claude Code default; Codex via MCP |
| Agent template | State, task cards, supervisor protocol, context policy, audit | Plain files + prompts |

Read the full design:

- [Product definition](docs/PRODUCT.md)
- [Technical architecture](docs/ARCHITECTURE.md)
- [Context management](docs/CONTEXT-MANAGEMENT.md)
- [Roadmap](docs/ROADMAP.md)
- [RFC 0001](docs/RFC/0001-personal-assistant.md)

## What we are **not** building

- A new LLM or a model-training project.
- A hosted SaaS that holds your keys and history.
- A closed agent runtime that competes with Claude Code or Codex.
- A cloud voice-cloning service.
- A replacement for your editor or terminal.

## Help wanted

This repository starts with the design and interface contracts. A reference prototype exists and will be upstreamed incrementally. We are looking for people who want to own a piece:

| Area | What is needed | Skills |
|---|---|---|
| `float-mcp` | Tool schemas, stdio/HTTP transport, tests | TypeScript / Node |
| Claude Code plugin | Skills, hooks, MCP config, packaging | Claude Code plugin API |
| Desktop app | Assistant mode, two-board notepad, hotkeys, packaging | Electron / Tauri |
| Voice | Local ASR/TTS, worker lifecycle, low-latency playback | Python / ONNX / audio |
| Mobile | PWA assistant view, pairing, relay auth | React / PWA |
| Context manager | Metrics, compaction, handoff, audit | TypeScript / Python |
| Docs & testing | RFC review, platform testing, examples | Any |

Open an issue with the `help wanted` label or start an RFC. We review proposals on substance, not credentials.

## Design principles

1. **Local-first by default.** No telemetry, no hosted history, no bundled keys.
2. **MCP is the contract.** The desktop app and the agent runtime never import each other.
3. **No custom agent runtime.** Reuse Claude Code / Codex; add tools, state, and a template.
4. **Explicit state beats memory.** `STATE.md`, task cards, handoffs, and logs survive model swaps.
5. **Small core, composable edges.** Audio, mobile, and TTS are optional adapters.
6. **Consent before cloning.** Voice profiles are opt-in, local, and deletable.

## Development status

There is no installable release yet. The next milestone is **M1: float-mcp + Claude Code plugin + a minimal desktop bridge**. See [ROADMAP.md](docs/ROADMAP.md).

## 中文简介

Float 是一个本地优先、语音优先的个人助手：桌面小挂件 + 收件箱 + 两块板写字板 + 麦克风，背后用 MCP 把 Claude Code / Codex 变成能听、能说、能记、能做事的主管。设计目标是让个人助手不再是一个聊天窗口，而是一套可替换、可审计、数据留在本机的工具层。仓库目前是设计与接口草案，欢迎认领 `float-mcp`、Claude Code 插件、桌面端、语音、移动端、上下文管理等模块。

## License

Apache-2.0. See [LICENSE](LICENSE).

Float is an independent project, not affiliated with or endorsed by Anthropic, OpenAI, or Microsoft. Claude Code and Codex are trademarks of their respective owners.
