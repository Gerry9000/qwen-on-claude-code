# qwen-on-claude-code

Run **Qwen** (Alibaba Model Studio "Token Plan") inside **Claude Code** via its
Anthropic-compatible endpoint — with the sharp edges already found and fixed.

Claude Code talks the Anthropic Messages API. The Token Plan exposes an
**Anthropic-compatible** endpoint, so you can point Claude Code straight at Qwen
with three env vars — **no translation proxy**. This repo is a working launcher
(`ccq`) plus a skill/reference doc, and — more usefully — a writeup of the
**non-obvious gotchas** so you don't rediscover them the hard way.

> Everything here is env-scoped: your real Claude/Anthropic auth and `~/.claude`
> config are never modified. Bring your own `QWEN_API_KEY`.

## The minimal setup

```bash
export ANTHROPIC_BASE_URL="https://token-plan.ap-southeast-1.maas.aliyuncs.com/apps/anthropic"
export ANTHROPIC_AUTH_TOKEN="$QWEN_API_KEY"
export ANTHROPIC_MODEL="qwen3.8-max-preview"        # or glm-5.2, deepseek-v4-pro, …
export ANTHROPIC_SMALL_FAST_MODEL="qwen3.6-flash"   # background/title tasks
claude   # now running on Qwen
```

Both `x-api-key` and `Bearer` auth work; the endpoint supports **streaming,
extended thinking, and prompt caching**.

## The gotchas (the actual value)

### 1. Claude Code can poison your global model → isolate the config
Claude Code persists the active model into `~/.claude/settings.json`. If you run
it with `ANTHROPIC_MODEL=qwen…`, a bare `claude` later reads that file, tries
`qwen…` against real Anthropic, and **the session dies** ("model not found").

**Fix:** run Qwen against an **isolated config dir** so it can't write your global
settings. `ccq` does this automatically — `CLAUDE_CONFIG_DIR=~/.config/ccq/claude`,
with `skills/` symlinked and your `~/.claude.json` MCP servers propagated, so
skills and MCP still work while your global config stays untouched.

### 2. Path grounding — pass ABSOLUTE paths for file writes
The `Write`/`Edit` tools require an absolute `file_path`. Given a bare filename
(`notes.txt`), Qwen grounds weakly in the system-prompt cwd and tends to write to
**`/tmp/notes.txt`** instead of your working directory. (The tool itself works
fine — verified — it just lands in the wrong place.)

**Fix:** give the delegate an **explicit absolute path** for anything it writes
(then it's reliable, 3/3 in testing), or have it return a diff as text and apply
it yourself. `Bash` writes (`printf … > file`) land in the cwd because they use
the shell's cwd, a separate mechanism.

### 3. Reasoning / thinking budget
Qwen is a thinking model and honors the Anthropic extended-thinking budget.
Qwen's own guidance: set it **> 1024** for a meaningful effect, **~8192 is a good
default** ("avoids overly verbose reasoning"), tune to acceptable latency.
`ccq` turns thinking on at **8192** by default (`CCQ_THINKING_BUDGET` / `--think`
map to Claude Code's `MAX_THINKING_TOKENS`). Output length (`max_tokens`) is a
separate cap — Qwen3 guidance suggests ~32k for most queries, up to ~81k for
competition-level math/code. Recommended sampling with thinking on:
**temperature 0.6, top_p 0.95**.

### 4. Read-only by default is safe
`ccq ask` runs delegates in **read-only (plan) mode** by default (`--permission-mode
plan`) — safe to fan out in parallel; `--write` opts into edits. Read-only analysis
(review, second opinion, research) is where Qwen delegation is strongest.

### 5. Prompt caching works on both routes
The Anthropic route honors `cache_control` breakpoints; the OpenAI-compatible route
(`/compatible-mode/v1`) does automatic prefix caching. Multi-turn work is cheaper
if you keep the prefix stable (and, for delegation, resume the same session).

## Files

- **`ccq`** — a single launcher: interactive chat, a resumable read-only delegate
  (`ccq ask`), and text-to-image/video. Drop it on your `PATH`, `chmod +x`, set
  `QWEN_API_KEY`. Run `ccq help`.
- **`SKILL.md`** — an agent skill (Claude Code / Codex format) documenting the
  above for autonomous agents.

## Notes

- Models on the Token Plan: text — `qwen3.8-max-preview` (default), `qwen3.7-max`,
  `qwen3.7-plus`, `qwen3.6-flash` (Qwen3, honor the thinking budget), `deepseek-v4-pro`
  (reasons by default), `glm-5.2` (no separate thinking budget); image —
  `wan2.7-image` / `-pro`; video — `happyhorse-1.1-t2v` / `-i2v` / `-r2v`.
  **Multimodal is verified working end-to-end** (incl. i2v):
  - **Image:** synchronous, returns a URL. Size = any `W*H` with total pixels
    **589,824–16,777,216** (~`768*768` to `4096*4096`, any ratio); default `1024*1024`.
  - **Video:** async (submit → poll → `.mp4` URL, ~1 min for a 5s 720p clip).
    `ccq video "<p>"` = text→video; `ccq video --image <url> "<p>"` = image→video;
    `ccq video --ref <url[,url2]> "<p>"` = reference→video (image inputs go as
    `input.media=[{"url": …}]`, must be a URL). Resolution **`720P`/`1080P`**,
    duration **3–15s** (default 5), optional ratio. No "effort" knob — quality =
    model variant + resolution.
  - See `SKILL.md` for the full parameter reference.
- Standalone `cod` (Codex) and OpenCode can also use the Token Plan — Codex via
  a profile/model on the OpenAI-compatible route, OpenCode natively (multi-model
  in one session).
- Bring your own API key. Nothing here contains credentials.

## License

MIT — see [LICENSE](LICENSE).
