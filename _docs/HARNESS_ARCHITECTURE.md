# opencode Harness Architecture

A reference for the agentic workflow, tooling, system prompts, and supporting
machinery of the opencode harness. Describes the **live V1 runtime**
(`packages/opencode/src`) with notes on the in-progress **V2 runtime**
(`packages/core/src`).

> File references use repo-relative paths. "The loop" = `SessionPrompt.runLoop`
> in `packages/opencode/src/session/prompt.ts`.

---

## 1. Two runtimes

| | V1 (live) | V2 (in progress) |
|---|---|---|
| Location | `packages/opencode/src/session/*` | `packages/core/src/session/*`, `system-context/*` |
| Drives | TUI / HTTP server today | durable, event-sourced runtime |
| Status | production | flag-gated (`experimentalEventSystem` dual-write, `experimentalNativeLlm`) |
| Orchestration | `SessionPrompt` while-loop | `SessionExecution` + `SessionRunCoordinator` + `SessionRunner` |
| Context model | ad-hoc system-prompt assembly | System Context registry / Context Epochs (see root `CONTEXT.md`) |

V1 already emits V2 `SessionEvent.*` events as a migration bridge
(`EventV2Bridge`).

---

## 2. Request lifecycle (high level)

```mermaid
flowchart TD
  A[HTTP/TUI: session.prompt] --> B[SessionPrompt.prompt]
  B --> C[createUserMessage: resolve parts, persist user message]
  C --> D[loop = SessionRunState.ensureRunning]
  D --> E[runLoop: agentic while-loop]
  E --> F{task queue?}
  F -- subtask --> G[handleSubtask: spawn child session]
  F -- compaction --> H[compaction.process]
  F -- none --> I[ordinary provider turn]
  I --> J[SessionProcessor.create]
  I --> K[SessionTools.resolve]
  I --> L[assemble system prompt]
  J & K & L --> M[handle.process -> LLM.stream]
  M --> N[AI SDK streamText / native runtime]
  N --> O[Stream<LLMEvent>]
  O --> P[processor.handleEvent -> durable parts]
  P --> Q{tool call?}
  Q -- yes --> R[tool.execute: permission + plugin hooks + truncate]
  R --> E
  Q -- no, finished --> S[break -> return last assistant]
```

**Entry:** `server/routes/instance/httpapi/handlers/session.ts` →
`SessionPrompt.prompt(input)`.

`PromptInput`: `{ sessionID, messageID?, model?, agent?, parts[], format?, variant?, tools?, noReply? }`
where `parts` ∈ `text | file | agent(@mention) | subtask`.

---

## 3. The agentic loop (`SessionPrompt.runLoop`)

A `while (true)` loop; each iteration is one "turn". Crucially **stateless per
turn** — it re-derives everything from the durable message log each pass.

Per iteration:
1. `status.set(busy)`.
2. Project history: `MessageV2.filterCompactedEffect` (apply compaction cutoffs).
3. `MessageV2.latest(msgs)` → `{ lastUser, lastAssistant, finished, tasks }`.
   - `tasks` = `subtask` + `compaction` parts appearing **after** the last
     finished assistant message (`message-v2.ts:596`). These are the only
     durably-queued "work units".
4. **Exit condition:** last assistant `finish`ed with something other than
   `tool-calls`, has no pending tool calls, and is newer than last user → `break`.
5. `step++`; on step 1 fork **title** + **summary** generation (background).
6. Resolve model (`getModel`).
7. Drain task queue: `subtask → handleSubtask`, `compaction → compaction.process`.
8. Auto-compaction if last turn's tokens overflow the model context.
9. Resolve agent + `maxSteps`; apply `SessionReminders`.
10. Create assistant message → `SessionProcessor.create` → `handle`.
11. `SessionTools.resolve(...)` → tool map.
12. Assemble `system[]` = `[...environment, ...instructions, ...(skills?)]`
    (+ structured-output prompt if `format=json_schema`).
13. `handle.process({ user, agent, system, messages, tools, model, toolChoice })`
    → `"continue" | "stop" | "compact"`.
14. `break`/`continue` accordingly.

### Per-session serialization: the `Runner` FSM (`effect/runner.ts`)
`SessionRunState.ensureRunning` wraps the loop in a `SynchronizedRef` state
machine: `Idle → Running → Idle` (plus `Shell` / `ShellThenRun`).

- A second prompt while `Running` **joins** the in-flight run
  (`awaitDone(existing)`) instead of racing.
- `cancel` = `Fiber.interrupt` the running fiber → loop's `onInterrupt`
  finalizes and returns the last assistant message.
- This is the *only* concurrency control; different sessions run concurrently.

---

## 4. Agents and sub-agents

### Built-in agents (`agent/agent.ts`)
| Agent | Mode | Notable permission posture |
|---|---|---|
| `build` | primary (default) | permissive; allows `question`, `plan_enter` |
| `plan` | primary | **denies all edits** (read-only); allows plan file + `plan_exit` |
| `general` | subagent | denies `todowrite`; for parallel multi-step work |
| `explore` | subagent | read-only: only `grep/glob/list/read/bash/webfetch/websearch` |
| `compaction` | primary, hidden | denies all tools; summarization only |
| `title` | primary, hidden | denies all tools; title gen |
| `summary` | primary, hidden | denies all tools; PR-style recap |

Custom agents come from config (`cfg.agent`); each agent has `mode`,
`permission` ruleset, optional `model`, `prompt`, `steps`, etc.

The **effective agent is per-message**: each user message records `agent`; the
loop reads `lastUser.agent`. Switching agents is just a new user message with a
different `agent` field (emits `AgentSwitched`).

### Sub-agents = child sessions via the `task` tool (`tool/task.ts`)
Two entry paths:
- **Model calls `task`** mid-turn (normal tool call).
- **User `@mentions` an agent** → `subtask` part → loop pops → `handleSubtask`.

`TaskTool.run`:
1. Permission `ctx.ask({ permission:"task", patterns:[subagent_type] })`
   (skipped when `bypassAgentCheck`).
2. `agent.get(subagent_type)`.
3. Create/resume **child session** (`parentID = ctx.sessionID`) with permissions
   derived by `agent/subagent-permissions.ts`:
   inherit parent's `deny` + `external_directory` rules, then default-deny
   `todowrite` + nested `task` unless the subagent allows them, plus
   `experimental.primary_tools` denies.
4. Model = `subagent.model ?? parent assistant model`.
5. **Recurse**: `ops.prompt({ sessionID: child, agent, parts, model })` re-enters
   `SessionPrompt.prompt` → full nested loop.
6. Foreground waits via `BackgroundJob`; `background=true` returns immediately and
   later `inject()`s the result into the parent as a synthetic user message.

**Context firewall:** the noisy sub-agent transcript lives in the *child* session;
only its final text returns to the parent as:
```
<task id="ses_..." state="completed"><task_result>…final text…</task_result></task>
```

---

## 5. Tooling

### Built-in tools (`tool/registry.ts`)
`read, write, edit, glob, grep, shell(bash), task, webfetch, websearch, todowrite,
skill, apply_patch, question, invalid, lsp?, plan?` + custom plugin tools
(loaded from `tool/*.ts` files and plugin `tool` exports).

Model-specific filtering: GPT-5/codex models get `apply_patch` instead of
`edit`/`write`; `websearch` only when `webSearchEnabled`.

### Tool wiring (`session/tools.ts` → `SessionTools.resolve`)
Builds the AI-SDK `Record<string, AITool>`. Each tool's `execute` bridges back to
Effect (`EffectBridge`) and constructs a `Tool.Context`:
```ts
{ sessionID, abort, messageID, callID, agent, messages,
  extra: { model, bypassAgentCheck, promptOps },
  metadata(...),   // live-updates the durable tool part
  ask(req) }       // permission gate; ruleset = merge(agent.permission, session.permission)
```
Execution order: plugin `tool.execute.before` → `item.execute(args, ctx)` →
plugin `tool.execute.after` → attach part IDs.

### Base tool wrapper (`tool/tool.ts`)
`Tool.define`/`wrap`: decodes args against schema (failure → `InvalidArgumentsError`
asking the model to rewrite input) → runs `execute` → **truncates** oversized
output via the `Truncate` service.

### Tool execution flow
```mermaid
sequenceDiagram
  participant M as Model (AI SDK)
  participant T as AITool.execute
  participant B as EffectBridge
  participant P as Permission
  participant I as item.execute
  M->>T: tool-call(args)
  T->>B: run.promise(Effect)
  B->>P: ctx.ask(permission, patterns)
  P-->>B: allow / (await reply) / DeniedError
  B->>I: execute(args, ctx)
  I-->>B: { title, metadata, output, attachments? }
  B->>B: Truncate.output (bound / spill to disk)
  B-->>M: tool-result
```

### Tool output contract
`{ title, metadata, output: string, attachments?: FilePart[] }`.
Oversized output (>2000 lines or >50 KB, configurable via `tool_output`) is
written to a managed temp file; the model sees a bounded preview + a recovery
hint (delegate to `explore` / grep the file).

---

## 6. Permissions (`permission/index.ts`)

`ctx.ask(req)` → `Permission.ask`:
- For each `pattern`: `evaluate(permission, pattern, ruleset, approved)` →
  `allow | deny | ask`.
- `deny` → `DeniedError` (tool fails; model sees rejection).
- `ask` → publish `permission.asked`, **await a `Deferred`** until UI replies.
- Reply `once` (proceed once), `always` (append to `approved`, auto-resolves
  matching pending), `reject` (`RejectedError`/`CorrectedError` with feedback).
- Effective ruleset = `merge(agent.permission, session.permission)`.

**Plan mode is enforced here**, not in the loop: the `plan` agent's ruleset
denies `edit/write/patch`, so every edit tool call is denied at the gate. Exiting
plan mode (`plan_exit`) writes a synthetic `agent:"build"` user message; the next
turn loads build's permissive ruleset.

Special: `doom_loop` — 3 identical consecutive tool calls trigger a permission
ask (`session/processor.ts`).

---

## 7. The provider turn (`processor.ts` + `llm.ts`)

`handle.process(streamInput)`:
- `llm.stream(streamInput)` → `Stream<LLMEvent>`, drained via `handleEvent`,
  `takeUntil(needsCompaction)`.
- Wrapped in retry (`SessionRetry`), interrupt handling, error `halt` (records
  error; context overflow → compaction), and `cleanup` (settle dangling tools).

`LLM.stream` (`llm.ts`):
- `LLMRequestPrep.prepare` builds `{ system, messages, tools, params, headers }`.
- Default: AI SDK `streamText({...})` (SDK owns provider I/O **and** tool
  dispatch); `fullStream` normalized to `LLMEvent` via `LLMAISDK.toLLMEvents`.
- Alt paths: native runtime (`experimentalNativeLlm`); GitLab DWS WebSocket.

`LLMEvent` → durable message parts:
| Event | Becomes |
|---|---|
| `text-start/delta/end` | `text` part |
| `reasoning-*` | `reasoning` part |
| `tool-input-*` | `tool` part (pending → running) |
| `tool-call` | run tool (+ doom-loop guard) |
| `tool-result` / `tool-error` | complete/fail tool part |
| `step-start` | `step-start` part + fs snapshot |
| `step-finish` | usage/cost, `step-finish` part, fs `patch` part, overflow check |

Return: `needsCompaction → "compact"`, `blocked|error → "stop"`, else `"continue"`.

---

## 8. Finding things efficiently

1. **One native engine:** `glob`/`grep`/`find` all use the shared `Ripgrep`
   service (`core/src/ripgrep.ts`) shelling to `rg`. Streaming with
   `take(limit+1)` early termination; `--glob=!**/.git/**` + `.gitignore`
   pruning; JSON grep with 64 KB record cap, 100 submatch cap, 2000-char line cap.
2. **Bounded outputs:** grep/glob cap 100 results then tell the model to narrow;
   `read` caps 2000 lines / 50 KB / 2000-char lines with `offset/limit`
   pagination; everything else via `Truncate`.
3. **Spill-to-disk** (`tool/truncate.ts`): oversized output → temp file +
   preview; hint to "delegate to explore agent" if the agent can spawn tasks.
4. **`explore` sub-agent:** read-only, runs in a child session (context
   firewall), tunable thoroughness, parallelizable.
5. **Progressive disclosure:** skills (names only, body via `skill` tool); nested
   `AGENTS.md` attached on read; files read on demand.
6. **Recovery/anti-waste:** `read` "did you mean?" fuzzy suggestions; LSP warm-up
   + symbol-range reads; doom-loop breaker; read/grep/glob default-`allow`.

---

## 9. Fetching documents & websites

### `webfetch` (`tool/webfetch.ts`) — direct URL, plain HTTP GET (no browser/JS)
- Effect `HttpClient` GET with spoofed Chrome UA + weighted `Accept` by `format`.
- Redirects followed by `fetch`; **Cloudflare 403 `cf-mitigated: challenge`**
  retry with `User-Agent: opencode`.
- 30s timeout (max 120s), 5 MB cap.
- Decode: HTML→markdown (**Turndown**), HTML→text (**htmlparser2**), raw html,
  or image → base64 `data:` attachment.
- No headless browser anywhere ⇒ client-rendered SPAs return only the shell.

### `websearch` (`tool/websearch.ts` + `mcp-websearch.ts`) — remote crawl
- Provider selection: `OPENCODE_WEBSEARCH_PROVIDER` env → flags → deterministic
  `checksum(sessionID) % 2` (Exa vs Parallel).
- JSON-RPC `tools/call` over HTTP to `mcp.exa.ai` / `search.parallel.ai`
  (`Accept: application/json, text/event-stream`, 25s). Parses JSON or SSE.
- `livecrawl` delegates real rendering/anti-bot to the remote service.
- `{{year}}` interpolated into the description.

### Other document paths
- **MCP resources:** `createUserMessage` calls `mcp.readResource(client, uri)` →
  inlined synthetic parts.
- **Local files/PDFs:** the `read` tool (paginated text / `data:` attachments).

---

## 10. System prompts

### Composition for a normal build turn
```
system[] = [
  <model-family base prompt>,      // §A
  <environment block>,             // §E (generated)
  <AGENTS.md instructions>,        // §E (generated)
  <available skills block>,        // §E (generated)
  (+ STRUCTURED_OUTPUT prompt if json),
]
message stream += mode reminders (§C) + max-steps (§D)  // synthetic/assistant msgs
tool definitions carry tool descriptions (§T)
```

### A. Model-family base prompts (`session/system.ts` `provider()`, one selected)
| File | Selected when model id… | Engineering focus |
|---|---|---|
| `default.txt` | fallback | terse CLI charter, "<4 lines", no comments, `file:line` |
| `anthropic.txt` | `claude` | heavy TodoWrite, "professional objectivity", delegate via Task |
| `beast.txt` | `gpt-4`/`o1`/`o3` | "keep going" autonomy, mandatory web research |
| `gpt.txt` | `gpt` (non-codex) | commentary/final channels, "smallest correct change" |
| `codex.txt` | `gpt…codex` | apply_patch-centric, CLI styling/file-link rules |
| `gemini.txt` | `gemini-` | "Core Mandates" + numbered workflows, absolute paths |
| `kimi.txt` | `kimi` | action-bias, FS-safety framing, AGENTS.md explainer |
| `trinity.txt` | `trinity` | like default + "exactly one tool per message" |

### B. Specialized agent prompts (`agent/agent.ts`)
`explore.txt`, `compaction.txt`, `summary.txt`, `title.txt`, plus
`agent/generate.txt` (meta-prompt to author new agents). `build`/`plan`/`general`
use the model-family base prompt.

### C. Mode reminders (injected as synthetic parts; `session/reminders.ts`)
`plan.txt` (read-only enforcement), `plan-mode.txt` (5-phase plan workflow,
`${planInfo}`), `build-switch.txt` (plan→build).

### D. Inline turn-control (`session/prompt.ts`)
`max-steps.txt` (final-step, text-only), `STRUCTURED_OUTPUT_SYSTEM_PROMPT`.

### E. Dynamic context (`system.ts` + `instruction.ts`)
Environment block (model/cwd/worktree/git/date/references), available-skills list,
aggregated `AGENTS.md`.

### T. Tool descriptions (`tool/*.txt`)
`read/edit/write/grep/glob/task/todowrite/webfetch/websearch/apply_patch/lsp/
skill/question/plan-exit/shell`. The `task` description gets a runtime
"Available agent types" list appended (`describeTask`).

### Command templates (`command/index.ts`)
`command/template/initialize.txt` (`/init`), `review.txt` (`/review`).

### Dormant (present, not wired in V1)
`copilot-gpt-5.txt`, `plan-reminder-anthropic.txt`, `tool/plan-enter.txt`.

### Cross-cutting prompt-engineering patterns
1. Per-model re-engineering of one charter (counter each model's failure mode).
2. Override anchoring for safety modes ("overrides ALL instructions… ZERO exceptions").
3. Context frugality ("use Task to reduce context", pagination, "don't re-read").
4. Tool routing prompts ("when NOT to use" lists).
5. Few-shot shaping (verbosity, TodoWrite, titles, wrong-year search).
6. Output-shape locking (title ≤50 chars; summary 2-3 sentences).
7. Negative constraints (no comments, no new files, only commit when asked).
8. Templating (`${planInfo}`, `{{year}}`, `${os/shell/tmp}`, `$ARGUMENTS`).

---

## 11. Context management

- **System context** assembled per turn (model base + env + instructions + skills).
- **Instructions** (`session/instruction.ts`): aggregated `AGENTS.md` (global +
  project, upward discovery); nested `AGENTS.md` attached as `<system-reminder>`
  when reading into a subtree.
- **Skills:** names/descriptions in context; bodies loaded lazily via `skill` tool.
- **Reminders** (`SessionReminders.apply`): mode reminders + system-reminders for
  mid-flight user messages.
- **Compaction** (`session/compaction.ts`): on overflow, the `compaction` agent
  summarizes old history (anchored-summary merge); starts a new context epoch.
- **Truncation** (`tool/truncate.ts`): bounds tool output, spill-to-disk.

---

## 12. The "planning" model (important nuance)

There is **no planner component and no task object**.
- The loop is a stateless-per-turn reducer over durable messages; the only queued
  "tasks" are `subtask` + `compaction` parts.
- `todowrite` is a **SQLite scratchpad** (`session/todo.ts`, delete-all +
  reinsert with position, emits `todo.updated`); **the loop never reads it** — it
  has zero control-flow effect, it's advisory state for the model + UI.
- "Plan mode" = `plan` agent's permission denies + injected reminder text;
  `plan_exit` = a synthetic `agent:"build"` message. No separate plan state.

So planning is **emergent/opt-in**, never forced.

---

## 13. Persistence & events

- **Messages/parts:** durable per session (V1 `SessionV1` schema); the loop
  always re-projects from storage.
- **Todos:** `TodoTable` keyed by session (`core/src/session/sql.ts`).
- **Snapshots/patches:** `Snapshot` service captures fs state; `step-finish`
  produces a `patch` part (diff of changes).
- **Truncation files:** managed temp dir, 7-day retention, searchable.
- **Events:** `EventV2Bridge` publishes V2 `SessionEvent.*` (Prompted, Step.*,
  Tool.*, AgentSwitched, ModelSwitched, todo.updated, permission.asked/replied…)
  consumed by the TUI and the V2 migration path.

---

## 14. Key files index

| Concern | File |
|---|---|
| Orchestration / loop | `session/prompt.ts` |
| Per-turn engine | `session/processor.ts` |
| Provider call | `session/llm.ts` (+ `session/llm/*`) |
| Tool wiring | `session/tools.ts` |
| Tool registry | `tool/registry.ts`; base wrapper `tool/tool.ts` |
| Sub-agent tool | `tool/task.ts`; perms `agent/subagent-permissions.ts` |
| Agents | `agent/agent.ts` |
| System prompt | `session/system.ts`; instructions `session/instruction.ts` |
| Reminders | `session/reminders.ts` |
| Permissions | `permission/index.ts`, `permission/evaluate.ts` |
| Search engine | `core/src/ripgrep.ts`; tools `tool/grep.ts`,`glob.ts`,`read.ts` |
| Truncation | `tool/truncate.ts` |
| Fetch | `tool/webfetch.ts`, `tool/websearch.ts`, `tool/mcp-websearch.ts` |
| Run serialization | `session/run-state.ts`, `effect/runner.ts` |
| Todos | `tool/todo.ts`, `session/todo.ts` |
| Compaction | `session/compaction.ts` |
| V2 runtime | `core/src/session/*`, `core/src/system-context/*`, `CONTEXT.md` |

---

## 15. End-to-end trace (assumed responses)

> User: "refactor X" →
> `prompt` persists user message (agent=build) →
> `Runner.ensureRunning` forks `runLoop` →
> turn 1: project history, no queued tasks, build tools + system, `llm.stream` →
> model streams text + `task(explore, "very thorough")` call →
> `task` tool creates child session, runs nested loop (glob/grep/read, each
> permission-checked; one big output spilled to disk) →
> child returns 5-line summary → wrapped as `<task_result>` →
> parent loop `continue` → model streams `edit` calls (permission allow on build) →
> `step-finish` records patch parts → model emits final summary, `finish:"stop"`,
> no tool calls → loop **breaks** → return last assistant message.
