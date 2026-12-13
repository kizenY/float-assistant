# Context management

Long-running assistants fail in a predictable way: the context grows, recall drops, cost rises, and the model starts repeating or contradicting itself. Bigger windows do not solve this; **every irrelevant token is a tax on the relevant ones**.

This document defines the default policy for the supervisor and task sessions. It is intentionally conservative and configurable.

## 1. What the research says

- **Anthropic, Effective Context Engineering for AI Agents**: context rot; compaction, structured note-taking, and sub-agent summaries; compaction is lossy, so avoid repeatedly compressing the same session.
- **Claude Code context-window docs**: auto-compaction happens near the limit; `/compact` can take a focus; `/context` shows usage; after compaction only recently modified files are re-read; root `CLAUDE.md` rules survive better than nested ones.
- **Practitioner consensus (2026)**: compact proactively at **40–60%** of the window; 60–80% is caution; 80%+ is wrap-up/rotate. Write a handoff at **50–75%** while the context is still intact. Prefer a fresh session with a handoff over a fourth compaction.
- **Context Rot (Chroma)**: retrieval quality degrades with input length well before the advertised window limit.

For a 1M-token window: 30% = 300k, 40% = 400k, 50% = 500k.

## 2. Default policy

| Object | 30% checkpoint | 40% compaction | Rotation |
|---|---|---|---|
| Supervisor | refresh `STATE.md`/task cards | `/compact` with a focus, max 3 | 3 compactions, or 2 consecutive ineffective → rotate |
| Task session | write/refresh a handoff | `/compact` with a focus, max 3 | 3 compactions, or 2 consecutive ineffective → handoff + fresh session |

- **Do not compact below 30%** unless the context is stale and the task is long; compaction is lossy.
- A compaction is **ineffective** when `postTokens > max(150k, preTokens/2)`.
- If the task is near completion, **finish and rotate** instead of compacting.
- Thresholds are percentages of the model window and must be configurable.

## 3. Checkpoint and handoff

At the 30% checkpoint, refresh a short handoff:

```markdown
# Handoff — <task>
- Done:
- Next:
- Files:
- Tests:
- Blockers:
```

At rotation, the new session reads the task card and handoff first. It must be able to answer three questions without the old transcript:

1. What is the current goal?
2. What is the next concrete step?
3. Which files/tests matter?

If it cannot, the handoff is incomplete.

## 4. Compaction

- Use a directed compaction: `compact focus: current task, open bugs, changed files, next step`.
- After compaction, verify:
  - `postTokens` actually dropped;
  - root project rules are still present;
  - the task card/handoff is readable;
  - the most recent files are accessible.
- Never compact mid-chain-of-thought or while the model is waiting on a tool result; wait for a turn boundary.
- If compaction fails twice in a row, rotate instead of trying a third time.

## 5. Structured notes and sub-agents

- Keep durable facts in files (`STATE.md`, task cards, `NOTES.md`), not in the chat.
- Delegate large reads/searches to a sub-agent; require a short summary (1–2k tokens) back.
- Do not paste large tool outputs into the main session; store them and reference the path.
- Prefer observation masking (trim tool output) before summarization when possible.

## 6. Self-audit

The system must not grade itself. Use three layers:

### 6.1 Machine metrics
- Timeliness: a session over 40% is handled within one hour.
- Effectiveness: compaction post-size ≤ max(150k, pre/2).
- Handoff completeness: new session answers three questions.
- Cost per completed task vs 7-day median.
- Duplicate sessions / rework count.
- Requests per task/milestone vs baseline.

### 6.2 Task outcomes
Tests green, task card updated, no rework, no repeated questions, new session can continue without re-explanation.

### 6.3 Independent audit
An external audit session reads the logs (context, rotation, session status) and asks three hard questions:

1. Any session over 40% left unhandled for more than an hour?
2. Any two consecutive ineffective compactions without rotation?
3. Do sampled rotations pass the three-question handoff test?

Any failure = context-management audit failure. Two consecutive failures or visible rework → rotate the supervisor.

## 7. Metrics to record

```json
{
  "at": "ISO-8601",
  "sessionId": "...",
  "role": "supervisor|task",
  "promptTokens": 0,
  "compactions": [{"trigger": "auto|manual", "pre": 0, "post": 0}],
  "costToday": 0.0,
  "action": "ok|checkpoint|compact|handoff+rotate"
}
```

Keep logs local; do not include message text.

## 8. References

- [Anthropic — Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Claude Code — Context window](https://code.claude.com/docs/en/context-window)
- [Claude Cookbook — Context engineering](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools)
- [Chroma — Context Rot](https://research.trychroma.com/context-rot)
- [Agentic Engineering — Context strategies](https://github.com/jayminwest/agentic-engineering-book/blob/main/chapters/4-context/2-context-strategies.md)
- [Compact or hand off](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/interviews/questions/agents/compact-or-hand-off.md)
