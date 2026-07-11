# Fix: Windows "The command line is too long." on fleet_spawn / initial prompt

**Date:** 2026-07-06
**Status:** Ready for implementation
**Author:** diagnosed by Conductor (Claude), to be implemented by an Antigravity (agy) worker

## Symptom

A Claude fleet worker (`theme-expansion`) spawned via `fleet_spawn` with a long,
detailed `task` brief (several KB — a full mission brief with objective/output
shape/boundaries, as the Conductor persona explicitly encourages) never started.
`fleet_peek` showed the terminal endlessly repeating:

```
The command line is too long.
```

This is a real, reproducible bug, not a one-off — any sufficiently detailed
`fleet_spawn` brief to a Claude/Codex/OpenCode worker on Windows will hit it.

## Root cause

`src-tauri/src/pty.rs::PtyManager::spawn` (Windows branch, `#[cfg(windows)]`)
routes every session through `cmd.exe /K "<inner>"`, where `<inner>` is built by
`build_script_win` → `adapter.build_invocation(session_id, projects_dir, flags,
initial_prompt)`.

`initial_prompt` is the fleet_spawn `task` text (see `src/components/Terminal.tsx`
line ~176: `initialPrompt: useStore.getState().takePendingPrompt(sessionId)`,
populated from `store.ts`'s `mergeSpawnedSession`). For the Claude, Codex, and
OpenCode adapters (`src-tauri/src/agent.rs`), `build_invocation` embeds this text
**inline as a quoted positional/flag argument in the command string** — and for
Claude/Codex/OpenCode it is embedded **twice** (once in the primary invocation,
once in the `|| <fallback>` branch), e.g.:

```rust
format!("claude{flags} --session-id {id}{prompt} || claude{flags}{prompt}")
```

`cmd.exe` has a hard ~8191-character limit on the line it's asked to run via
`/K`/`/C`. This exact class of bug was already hit and fixed once — for the
**system persona** (see `fleet::write_persona_file` and its doc comment) — by
writing the persona to a file and passing `--append-system-prompt-file <path>`
instead of the literal text. That fix does **not** cover `initial_prompt`, which
still rides the command line unfixed. A ~5-6 KB task brief (very normal for a
good fleet_spawn mission — the Conductor persona explicitly tells the Conductor
to write full briefs, not terse one-liners) comfortably exceeds 8191 chars once
duplicated for the `||` fallback.

Confirmed via `claude --help`: there is no `--prompt-file` or equivalent flag for
the initial interactive positional `prompt` argument (unlike
`--append-system-prompt-file`), so we cannot fix this the same way (file path
substituted for text in the same argument slot).

### Secondary bug found during diagnosis (same code path)

`AntigravityAdapter::build_invocation` (`src-tauri/src/agent.rs` ~line 505)
ignores `_initial_prompt` entirely and always returns the constant `"agy || agy"`.
This means an Antigravity fleet worker spawned via `fleet_spawn` **never receives
its task at all** today — it opens a bare `agy` session with nothing said to it.
Not the reported crash (agy doesn't crash — it just silently drops the prompt),
but the same root design gap: initial-prompt delivery is bolted onto each
adapter's command-line construction instead of being a first-class, agent-agnostic
mechanism.

## Fix

Stop delivering `initial_prompt` via the process spawn command line entirely.
Instead, deliver it exactly the way `fleet_send` already delivers follow-up
messages to a *running* session — a raw write to the PTY's stdin, which has no
command-line-length limit because it never goes through `cmd.exe`'s line parser
at all (see `PtyManager::write`, used by `fleet_send`'s handler in
`fleet_mcp.rs`: `ctx.pty.write(id, &format!("{text}\r"))`).

### Concretely

1. In `PtyManager::spawn` (`pty.rs`), always build the invocation with
   `initial_prompt: None` — i.e. every adapter's plain/no-prompt branch
   (`"claude{flags} --session-id {id} || claude{flags}"` etc.), regardless of
   whether a prompt was actually supplied. This keeps the command line short and
   the whole `initial_prompt`-in-argv path in every adapter's `build_invocation`
   can be deleted (simplifies `agent.rs` — one fewer parameter, one fewer
   duplicated-string hazard per adapter).
2. If an `initial_prompt` *was* supplied, after the child process spawns
   successfully, queue it for delivery once the session looks ready to accept
   input, then call the existing `self.write(&session_id, &format!("{prompt}\r"))`
   (same primitive `fleet_send` uses).
3. **Readiness signal** — the tricky part, needs a human/agy call on which is more
   robust in practice; document whichever is chosen:
   - Option A (simplest): a fixed delay (e.g. 800-1500 ms) on a spawned thread
     before the write. Same class of heuristic already used for terminal-fit
     timing (`Terminal.tsx`'s `window.setTimeout(() => scheduleFit(), 120)`).
     Risk: too short drops keystrokes into a not-yet-ready REPL; too long feels
     sluggish.
   - Option B (more robust, more work): poll `session.output` (the existing
     ring buffer used by `recent_output`/`fleet_peek`) for a known "ready" marker
     specific to the launched agent (e.g. Claude's prompt-box border chars) with
     a short interval + timeout, falling back to Option A's fixed delay if no
     marker is recognized (covers Codex/OpenCode/Antigravity, whose ready-state
     text isn't characterized yet).
   - Whichever is chosen, it must not block `spawn()` itself (spawn must still
     return immediately) — run the wait+write on its own thread, same pattern
     already used for the reader thread just below the spawn call.
4. This single change also fixes the Antigravity secondary bug for free — once
   delivery is agent-agnostic (a PTY write, not an adapter-specific argv/flag),
   `AntigravityAdapter::build_invocation` no longer needs an `initial_prompt`
   parameter opinion at all, and agy workers will actually receive their task.

### Explicitly NOT the fix

- Do **not** try to fix this by raising the length threshold, chunking the
  prompt across multiple `%ENV_VAR%` substitutions, or any other trick that
  keeps the prompt on the `cmd.exe` command line. The prompt text is arbitrary
  user/Conductor-authored prose — it can and will contain quotes, `%`, `&`, `|`,
  backticks, and newlines, none of which round-trip safely through cmd.exe's
  line parser at arbitrary length. The PTY-write approach sidesteps this
  category of problem entirely because it's just bytes into an already-live
  process's stdin, exactly like a human pasting text into the terminal — which
  is already proven to work today via `fleet_send` for follow-up messages of any
  length.
- Do **not** touch the POSIX (`#[cfg(not(windows))]`) path's command-line
  construction — `sh -c`'s ARG_MAX (~2 MB) was never actually hit, so it isn't
  broken. However, unifying initial-prompt delivery to always go through the
  post-spawn PTY write (both platforms) is still worth doing for one code path
  instead of two, and to fix the Antigravity gap uniformly — recommended but not
  strictly required if it turns out to be higher risk than doing a Windows-only
  fix. Use your judgment; note whichever choice is made and why.

## Files likely touched

- `src-tauri/src/pty.rs` — `PtyManager::spawn` (queue + deliver instead of embed),
  `build_script`/`build_script_win` (drop `initial_prompt` param, or keep but
  always pass `None` through to `build_invocation`).
- `src-tauri/src/agent.rs` — every `ProviderAdapter::build_invocation` impl:
  either drop the `initial_prompt` parameter from the trait entirely, or keep the
  signature (less churn) but have `pty.rs` always pass `None`. Prefer removing
  the parameter if the trait has few enough call sites — check first.
- Existing Rust unit tests reference `initial_prompt` behavior directly (e.g.
  `claude_appends_initial_prompt_as_quoted_positional`,
  `build_script_passes_initial_prompt_positional`,
  `opencode_appends_initial_prompt_via_prompt_flag`,
  `build_script_win_conductor_stays_under_cmd_line_limit`) — these will need to
  change to assert the NEW behavior (no prompt on the command line; a queued
  PTY write instead). Do not just delete coverage — assert the replacement
  behavior.

## Verification

1. `cargo test --manifest-path src-tauri/Cargo.toml` clean, including updated
   tests that assert `initial_prompt` no longer appears in the spawned command
   line/`build_invocation` output, and that a new test covers the queued-write
   path (e.g. a fake/mock PTY session receiving the write after the delay).
2. `cargo clippy --manifest-path src-tauri/Cargo.toml` clean.
3. Manual, in the running dev app (`CONDUIT_DATA_DIR_NAME=ConduitTauri-dev pnpm
   tauri dev` per CLAUDE.md): use the Conductor's `fleet_spawn` with a
   deliberately long (5+ KB) `task` string targeting a Claude worker on Windows
   — confirm the session starts (no "command line is too long") and the worker
   actually receives and begins acting on the full task text.
4. If Antigravity (`agy`) is installed, confirm a `fleet_spawn(agent:
   "antigravity", task: "...")` worker now actually sees the task typed into its
   terminal (previously silently dropped).

## Boundaries for whoever implements this

- Don't touch the persona-file mechanism (`fleet::write_persona_file`,
  `--append-system-prompt-file`) — that one's already correct, this is a
  different code path.
- Don't reintroduce a duplicated-prompt `||` fallback string once you refactor
  `build_invocation` signatures — that duplication was half the reason the old
  limit was so easy to hit.
- Keep-alive terminals are load-bearing (see root `CLAUDE.md`): never restructure
  spawn so a session gets reparented/re-spawned to deliver the prompt — it must
  be a write to the SAME already-spawned PTY, exactly like `fleet_send`.
- Commit on your own branch (`fix/windows-cmdline-too-long` or similar);
  do not push or merge to `main`.
