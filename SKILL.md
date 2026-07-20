---
name: qwen-subagent
user_invocable: true
description: Delegate work to the Qwen Token Plan (Alibaba MaaS) through the isolated `ccq` shell launcher for cheap bulk work, cross-model second opinions, and multimodal image/video generation. Read before using `ccq` so you preserve per-directory session context and prompt caching across multi-turn delegation.
metadata:
  type: reference
---

# qwen-subagent — delegate work to the Qwen Token Plan via `ccq`

`ccq` is a single shell launcher that runs Claude Code / Codex against Alibaba's MaaS (Qwen Token Plan) models. It is **isolated**: it only overrides the model backend via environment variables. Your real Claude/Codex auth and `~/.claude` config are left untouched. Nothing here changes how the agent authenticates to its native backend.

## Models

Text / chat (set with `CCQ_MODEL`):
- `qwen3.8-max-preview` — default; Qwen3, honors the thinking budget precisely.
- `qwen3.7-max`, `qwen3.7-plus`, `qwen3.6-flash` — other Qwen3 tiers (also honor the thinking budget; `flash` is the cheapest/fastest).
- `deepseek-v4-pro` — strong reasoning model; **reasons by default** (emits reasoning content).
- `glm-5.2` — capable general model; does **not** expose a separate thinking budget (reasons inline / different control — see Reasoning budget).

Multimodal:
- `wan2.7-image` / `wan2.7-image-pro` — text-to-image
- `happyhorse-1.1-t2v` / `-i2v` / `-r2v` — video (text- / image- / reference-to-video)

## Commands

- `ccq ask [--new|--end] [-s NAME] [--write] [--think N|--no-think] "<task>"` — non-interactive delegate; prints the result on stdout. The primary delegation primitive. **Read-only by default**; `--write` grants edit/exec; **thinking is on by default** (see "Reasoning budget"). `-s NAME` selects an independent thread (see multi-thread notes below).
- `ccq image [-o file] "<prompt>"` — text-to-image (uses `wan2.7-image`); `-o` saves the file (URLs expire).
- `ccq video "<prompt>"` — text-to-video; **async, billable**, prints a URL.
- `ccq` — interactive Claude Code on the Qwen backend.

Override the model per call via env (do not invent other flags):
- `CCQ_MODEL=glm-5.2 ccq ask "..."`
- `QWEN_IMAGE_MODEL=wan2.7-image-pro ccq image "..."`

---

## ⚠️ PRESERVING CONTEXT ACROSS MULTI-TURN DELEGATION (read this first)

`ccq ask` keeps **one resumable session per working directory**:

- The **first** `ccq ask` in a directory starts a session and stores its id under `~/.local/state/qwen-delegate/<cwd-hash>.session`.
- **Every later** `ccq ask` from the **same directory resumes** that session. The delegate remembers prior turns, **and** the stable prompt prefix stays cached (prompt caching) — so multi-turn work is both cheaper and coherent.

Rules for a back-and-forth:
- Keep issuing plain `ccq ask "<next step>"` from the **same cwd**.
- Do **NOT** pass `--new` between related turns — that drops the context **and** the cache.
- Use `ccq ask --new` **only** to start an unrelated task.
- Use `ccq ask --end` to reset the directory's session.

Multiple independent threads (for orchestrators):
- By default there is one thread per cwd. Use `-s NAME` (or `CCQ_SESSION=NAME`) to run **many independent, concurrently-resumable threads** — e.g. one per worker: `ccq ask -s reviewer "…"`, `ccq ask -s impl "…"`. Each keeps its own context + cache.
- Threads are also keyed by **cwd**, so parallel delegations from **different directories** don't collide even without a label.
- `--new` / `--end` act on the selected thread, e.g. `ccq ask -s reviewer --end`.

Timing:
- Caching is time-boxed (prefix TTL) — **rapid consecutive turns benefit most**; long gaps can let the cache lapse.

Worked example — a multi-turn delegation loop (all from the same cwd):

```bash
# Turn 1: starts the session, stores its id for this cwd
ccq ask "Draft a Python module for retry-with-backoff and explain the API."

# Turn 2: resumes — delegate remembers the module + keeps the cached prefix
ccq ask "Now add jitter to the backoff and update the docstrings."

# Turn 3: still the same session
ccq ask "Write pytest tests covering the jittered retry path."

# Done with this thread; start a clean slate for the next unrelated task
ccq ask --end

# Unrelated task from the same dir: start fresh explicitly
ccq ask --new "Summarize the CHANGELOG for the last release."
```

---

## When to delegate vs. stay on Claude/Codex

Delegate to `ccq` when:
- **Cheap bulk work** — many similar items (boilerplate, rewrites, extractions, bulk classification) where a lower-cost model is fine.
- **Cross-model second opinion** — you want an independent model's take on a diagnosis or implementation.
- **Multimodal** — you need image or video generation that the native backend doesn't provide.

Stay on Claude/Codex when:
- The task needs your native backend's specific capabilities, tools, or account state.
- Tight, latency-sensitive integration with the current session and its context.

## Read-only vs write delegates

`ccq ask` runs the delegate **read-only (plan mode) by default**: it can read and analyze the tree (Read/Grep/Glob) but **cannot edit files or run mutating commands**. This is what makes wide parallel fan-out safe.

- **Use the default (read-only) for the common cases** — research, code review, cross-model second opinion, summarization, "list the edge cases", analysis, planning. Fan these out freely; they cannot touch the tree.
- **`ccq ask --write "<task>"`** grants full edit/exec access (`--dangerously-skip-permissions`). Use only for deliberate edit tasks. When running write-delegates in parallel, give each a **disjoint file scope** — raw shell-outs have no file-reservation coordination, so overlapping write-delegates can clobber each other.
- **Edits — the real gotcha is PATH resolution, not tool reliability:** `--write` grants real write permission and qwen's **Write/Edit tools work reliably** (the tool executes and reports success). The catch: given a **bare filename** (e.g. `foo.txt`), qwen tends to write it to **`/tmp/foo.txt`**, not the working directory — the Write schema needs an absolute path, and qwen grounds weakly in the system-prompt cwd and falls back to `/tmp`. So: **always give the delegate an explicit absolute path** for anything it writes/edits — then it lands exactly there (verified 3/3). Pass bare filenames and expect them in `/tmp`. (Bare-filename `Bash` writes like `printf … > foo.txt` land in the cwd because they run in the shell's cwd — a separate path mechanism.) Safest of all for edits: have the delegate **return the diff/code as text and apply it yourself**, since you control the path.

## Reasoning budget (thinking)

qwen is a thinking model (Qwen3-style) and honors a thinking-token budget; when the budget is reached it stops reasoning and answers immediately. `ccq` turns thinking **on by default at 8192 tokens** and lets you tune it:

- `CCQ_THINKING_BUDGET=<tokens> ccq …` — whole invocation.
- `ccq ask --think <n> "<task>"` — per call.
- `ccq ask --no-think "<task>"` (or `CCQ_THINKING_BUDGET=0`) — disable.

**What Qwen actually recommends** (official guidance):
- **Thinking budget:** set it **above 1024** for a meaningful effect; **~8192 is a good default** ("avoids overly verbose reasoning"); **tune to the latency you can accept**. Qwen does **not** publish a per-task budget table.
- **Output length (`max_tokens`) — a separate cap, not the thinking budget:** Qwen3 guidance suggests **~32,768** for most queries and up to **~81,920** for competition-level math/coding. This caps the *total* response (thinking + answer), so raise it alongside a larger thinking budget for hard problems — don't confuse it with `thinking_budget`.
- **Sampling:** **temperature 0.6 / top_p 0.95** when thinking is on (ccq/Claude Code manage sampling; relevant for OpenCode/direct-API use).

**Practical per-task heuristic** (a mapping onto the above — *not* official Qwen values):
- **0 (`--no-think`)** — mechanical/trivial: bulk edits, formatting, simple extraction/classification, short summaries.
- **~2,000–4,000** — light analysis: small-diff review, focused question, edge-case listing, categorization.
- **~8,192 (default)** — multi-step reasoning: debugging, design review, comparing approaches, cross-model second opinion.
- **~16,000–32,000** — hard problems: complex architecture, tricky root-cause, deep audit, math/coding.

More thinking = more tokens, latency, and cost — match the budget to the task; it pays off on genuine reasoning and is overhead on mechanical work. (In an interactive `ccq` chat you can also say "think hard" / "ultrathink" and Claude Code maps that to the budget.)

**Per-model reasoning support** (measured): the thinking-budget control (`MAX_THINKING_TOKENS` / `thinking_budget`) is honored **precisely by the Qwen3 models** (`qwen3.8-max-preview`, `qwen3.7-max`, `qwen3.7-plus`, `qwen3.6-flash`). **`deepseek-v4-pro`** reasons **by default** (emits reasoning content) but doesn't map cleanly to the budget. **`glm-5.2`** does **not** produce a separate reasoning trace via the budget (it reasons inline). So the budget knob above applies mainly when `CCQ_MODEL` is a Qwen3 model.

## Running many delegates in parallel (orchestrators)

`ccq ask` is a plain shell process, **not** a native Agent/Task subagent — so the harness's subagent-count limits don't apply to it. The real ceiling is **RAM**: each delegate is a Claude Code process capped at **3 GB heap** (`CCQ_ASK_HEAP_MB`, default 3072).

- **Cap how many you run at once.** Pick a per-host worker cap for memory-heavy parallel processes (a common default is ~14, but scale to **available** RAM at spawn time — not total, and not a frozen number). `CCQ_ASK_HEAP_MB` (3 GB) is a worst-case per-process ceiling, not typical resident usage, and delegates rarely peak simultaneously — so the safe fan-out is usually higher than `free_RAM / heap` suggests. Do **not** launch an unbounded fan-out: over-subscribing RAM causes OOM kills that take down other agents.
- Give each parallel worker a distinct `-s NAME` so contexts stay separate.
- Raise `CCQ_ASK_HEAP_MB` for a single delegate that must load very large context; lower it to pack more small delegates in parallel.
- The Qwen endpoint's own concurrency/rate limit is a separate ceiling — heavy fan-out can return HTTP 429; back off and retry if you see it.

## Cross-harness launching (mixing Claude, qwen, and Codex agents)

A `ccq` session is a full Claude Code agent, so it can shell out to launch other harnesses — but mind **env inheritance**. A `ccq` session has `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL` set to qwen, and **Claude-family tools inherit them**.

- **`ccq` → `cod` (Codex) or `oc` (OpenCode):** clean — they use their own auth and ignore `ANTHROPIC_*`.
- **`ccq` → real Claude:** you must **strip the env**, or it loops back to qwen:
  ```
  env -u ANTHROPIC_BASE_URL -u ANTHROPIC_AUTH_TOKEN -u ANTHROPIC_MODEL cc "<task>"
  ```
- **`cc` (real Claude) → `ccq`:** clean — `ccq` re-sets its own qwen env.
- **`cod` (Codex) → BOTH `cc` and `ccq`, concurrently:** clean. Codex sets no `ANTHROPIC_*`, so it is the natural orchestrator when you need real-Claude and qwen agents running side by side.

**To run both paths at once**, drive the orchestration from **Codex** (or any non-Claude shell): `cod` can fan out `cc` (Claude) and `ccq` (qwen) delegates concurrently with no env tricks. Bound total concurrency by memory (`cc` ~9 GB heap each, `ccq ask` ~3 GB).

> **Config isolation (handled automatically):** `ccq` runs Claude Code against an isolated config dir (`~/.config/ccq/claude`; skills symlinked and your MCP servers propagated), so it **cannot** write a qwen model into your global `~/.claude/settings.json`. You do not need to guard against that when using `ccq`. The only way to still poison the global config is to **bypass `ccq`** — i.e. hand-set `ANTHROPIC_MODEL=qwen…` yourself and launch a bare `claude` against the shared `~/.claude`. Don't; use `ccq`, or the env-strip pattern above to reach real Claude.

## MCP compatibility

`ccq` propagates your `~/.claude.json` MCP servers into the isolated config, so **HTTP/token-based MCP servers keep working** under the Qwen backend (e.g. a coordination/messaging MCP). Only **claude.ai-login connectors** are unavailable, because the env auth takes precedence over the claude.ai login.

## Multimodal: image & video (parameters)

Image and video are plain REST calls (not chat models); `ccq image` / `ccq video` wrap them. Both are verified working. There is **no "effort" knob** — quality is set by the model variant and the size/resolution.

**Image — `ccq image [-o file] "<prompt>"`** (`wan2.7-image`; `QWEN_IMAGE_MODEL=wan2.7-image-pro` for higher quality):
- **Size** (`QWEN_IMAGE_SIZE`, default `1024*1024`): any `W*H` whose **total pixels are 589,824–16,777,216** — i.e. ~`768*768` up to ~`4096*4096`, any aspect ratio in that range (e.g. `1024*1024`, `1280*720`, `720*1280`, `1536*1024`).
- Synchronous; the returned URL **expires**, so pass `-o <file>` to save it.

**Video — `ccq video [--image URL | --ref URL[,URL2]] "<prompt>"`** (`happyhorse-1.1`, all three modes wired):
- **Modes:** `ccq video "<p>"` → **text-to-video** (t2v). `ccq video --image <url> "<p>"` → **image-to-video** (i2v; the image is the first frame). `ccq video --ref <url[,url2]> "<p>"` → **reference-to-video** (r2v). The right `-t2v`/`-i2v`/`-r2v` model is picked automatically; image inputs are passed as `input.media=[{"url": …}]` (must be a reachable URL, not a local path).
- **Resolution** (`QWEN_VIDEO_RESOLUTION`, default `720P`): **`720P` or `1080P`**.
- **Duration** (`QWEN_VIDEO_DURATION`, default `5`): **3–15 seconds**.
- **Ratio** (`QWEN_VIDEO_RATIO`, optional): e.g. `16:9`, `9:16`, `1:1`.
- **Async & billable:** submit → poll → `.mp4` URL (~1 min for a 5s 720p clip). Don't fire speculatively.
- Note: the endpoint does **not strictly validate** resolution/duration (it silently accepts out-of-range values), so stick to the ranges above.

**Reminder:** `ccq` only overrides the model backend via env — your Claude/Codex auth and `~/.claude` config are untouched.
