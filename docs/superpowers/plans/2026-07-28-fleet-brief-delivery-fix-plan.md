# Fix: worker mission briefs are truncated in delivery -- Plan

- **Date:** 2026-07-28
- **Status:** Ready to implement
- **Severity:** High. The brief+result contract is the core of orchestration-v2, and today a brief
  longer than one line does not reach the worker. This was found in live use: a ~2500-character
  `fleet_spawn` task arrived at the worker as the single token `"Implement`.

---

## 1. Root causes (two separate bugs, same symptom)

### Bug A -- `fleet_spawn`: the task is interpolated into a command line

`initial_prompt` is threaded from `fleet_spawn` through `pty::build_script` (POSIX) and
`pty::build_script_win` (Windows) into `adapter.build_invocation(...)`, which embeds it
**inline in the command that launches the agent**.

On Windows that command is handed to `cmd.exe /K`. `cmd.exe` treats a newline as a **command
separator**, so a multi-line prompt is cut at the first newline and the remainder is executed as
separate commands. The observed worker prompt was:

```
❯ "Implement
```

which is precisely the opening quote from `quote_arg` plus the first word, with `cmd.exe` having
terminated the command at the first `\n`. That is the whole bug, reproduced exactly.

There is a **second, already-known** limit on the same path. `fleet.rs` has this comment on
`write_persona_file`:

> File, not inline text: see `fleet::write_persona_file` for the Windows command-line-length
> reason. [...] keeping the persona out of it is what stays under cmd.exe's 8191 limit.

So the codebase **already discovered this class of bug for the persona and solved it by writing a
file and passing the path**. The task brief simply never got the same treatment. The fix is to
apply the existing, proven pattern to the brief.

### Bug B -- `fleet_send`: raw keystroke injection

`fleet_mcp.rs` (`"fleet_send"` arm) does:

```rust
// Trailing CR submits the prompt, as if typed by a human.
ctx.pty.write(id, &format!("{text}\r"))
```

This writes the text straight into the PTY as if typed. Consequences:

1. **Every `\n` in `text` is an Enter.** A multi-line message is submitted line by line, and every
   line after the first lands in whatever state the TUI is then in.
2. **No bracketed paste.** Terminal apps distinguish typed input from pasted input via bracketed
   paste mode (`ESC[200~` ... `ESC[201~`). Claude Code's TUI supports it; that is how a human can
   paste multi-line text without it submitting. Conduit does not use it, so it cannot.
3. **No chunking.** A single large write can exceed the tty line-discipline buffer (~4096 bytes on
   Unix canonical mode; ConPTY has its own limits). Excess is silently dropped, which is why long
   sends arrived truncated to their tail.
4. **The CR races the paste.** The submit byte is appended to the same write, so the TUI can still
   be processing the paste when it arrives. Observed live: sends sat unsubmitted in the prompt
   until a *subsequent* send's CR flushed them.

### Bug C -- the structured brief fields are recorded but never delivered

`fleet_spawn` accepts `objective`, `outputShape` and `boundaries`. Per the tool description these
are "recorded so peers can see what this worker was set out to do (`fleet_roster`)". Confirm
whether they are also delivered **to the worker itself**. If they are not, every worker is running
without the boundaries the Conductor set, which is a correctness and safety gap, not a nicety.

---

## 2. The fix

### Task 1 -- deliver the brief as a file (Bug A + Bug C)

In `fleet.rs`, add `write_brief_file(session_id, brief) -> Option<String>` mirroring
`write_persona_file` exactly (same `data_dir()`, same `Option` failure shape, same naming style:
`worker-brief-<session_id>.md`).

Compose the brief from **all** the structured fields, not just `task`, in a stable markdown shape:

```markdown
# Mission brief

## Task
<task>

## Objective
<objective>            (omit the section when absent)

## Expected result
<outputShape>          (omit when absent)

## Boundaries -- do not violate these
<boundaries>           (omit when absent)
```

Then choose the delivery mode:

- **Short and single-line** (`<= 400 chars` and contains no `\n` and no `\r`): keep today's inline
  behaviour exactly. This is the common case and must not regress.
- **Otherwise**: write the file and pass a short, single-line `initial_prompt`:
  `Read the mission brief at <path> and follow it exactly.`

The threshold and the newline test are the whole decision. Put that decision in **one pure
function** so it is unit-testable without a PTY:

```rust
pub enum BriefDelivery { Inline(String), File { path: String, prompt: String } }
pub fn plan_brief_delivery(brief: &str, session_id: &str) -> BriefDelivery
```

Clean up the brief file when the session is removed, alongside wherever the persona file is
cleaned up (find that first; if the persona file is never cleaned up, match that behaviour rather
than inventing a new lifecycle here, and note it).

### Task 2 -- make `fleet_send` deliver text intact (Bug B)

Replace the single `write` with a small, deliberate sequence in `PtyManager` (put it in `pty.rs`
as `write_pasted(session_id, text)` so `fleet_mcp.rs` stays a thin caller):

1. Normalize line endings to `\r` **only if** falling back to non-bracketed mode; in bracketed
   mode leave them alone.
2. If `text` contains a newline **or** exceeds 400 bytes, wrap it in bracketed paste:
   `ESC[200~` + text + `ESC[201~`. Otherwise write it plain (no behaviour change for short
   sends).
3. **Chunk** the payload into <= 1024-byte writes, flushing between each. Split on character
   boundaries, never mid-UTF-8-sequence -- use `char_indices`, not byte slicing.
4. Write the submitting `\r` as a **separate** write after a short delay (~50 ms), so it cannot
   race the paste.

**Risk to handle:** bracketed paste only works if the foreground app enabled DECSET 2004. If it
did not, the `ESC[200~` brackets are echoed as literal garbage. Claude Code's TUI does enable it,
but a plain shell may not. Gate bracketed mode on the session actually being an agent session
rather than a bare shell (`shell_only` is already tracked), and say so in a comment.

### Task 3 -- tests

Rust unit tests, no PTY required:

- `plan_brief_delivery` returns `Inline` for a short single-line brief (no regression).
- `plan_brief_delivery` returns `File` for any brief containing `\n`, and for a >400-char brief.
- The composed brief includes every provided section and omits absent ones.
- **`build_script_win` never receives a string containing `\n` or `\r`** once the fix is in.
  This is the regression test that actually pins Bug A; write it as an assertion over the value
  passed to `build_invocation`.
- Chunking splits a multi-byte UTF-8 string without corrupting a character.

---

## 3. Boundaries

- `fleet_mcp.rs` carries a documented, **not-yet-fixed** cross-project security leak (SPEC-0) and a
  caller-role guardrail gap in `dispatch_tool`. Do **not** attempt those here, and do not weaken
  the existing `resolve_pair` membership check or the `can_inject` trust gate in the `fleet_send`
  arm -- both must still run **before** any `ctx.pty` call. Adding a new write path must not
  create a second, ungated route into a worker's PTY.
- Do not change the MCP tool schemas or tool names.
- Do not touch the worker cap or the spawn-rate limit.
- No version bump, no CHANGELOG edit, no push, no PR, no merge to `main`.

## 4. Verification

- `cargo test --manifest-path src-tauri/Cargo.toml` (with the new tests).
- `cargo fmt` / `cargo clippy` (`--manifest-path src-tauri/Cargo.toml`). Note: running `cargo fmt`
  reformats pre-existing unformatted files across the crate; keep unrelated files at HEAD.
- `pnpm exec tsc --noEmit`, `pnpm build`.
- **End-to-end, by hand** (this is the only verification that actually proves the bug is fixed):
  launch with `CONDUIT_DATA_DIR_NAME=ConduitTauri-dev pnpm tauri dev`, spawn a worker from a
  Conductor with a **multi-line, ~2000-character** task including blank lines and a markdown list,
  and confirm the worker receives the whole brief. Then `fleet_send` a multi-line message and
  confirm it arrives complete and submits exactly once.
