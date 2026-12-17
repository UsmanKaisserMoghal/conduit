# Memory Findings: Conduit Sessions on Windows

Investigation for `MEMORY_INVESTIGATION.md`, 2026-10-16, Conduit 0.42.1 (installed build,
`C:\Program Files\Conduit\conduit-tauri.exe`), Windows 11 build 26200.

Nothing in Conduit was changed. No settings were changed and no process was stopped. Two
files were added: this report and `scripts/measure-sessions.ps1` (read-only).

**Short version.** Most of the memory goes to live agent sessions, and nothing caps how
many are live on Windows. Each Claude session measured 0.8 to 0.96 GB private: about 0.62
to 0.82 GB for `claude.exe`, plus about 0.16 GB for the 3 stdio MCP servers it starts for
itself. Sessions start when a project is opened and keep running after their tab is closed.
The memory-pressure reaper that exists for macOS is compiled out on Windows. Stop, delete
and normal quit already kill the whole process tree. The orphan risk sits in the exit paths
that skip cleanup: crash, End task, update install, root-chat Stop. Those need the test below.

---

## 1. Architecture summary

**Stack.** Tauri 2.11 (Rust, `src-tauri/src/`), with a React 19 + TypeScript UI in WebView2
(`src/`, state in `src/store.ts`). Entry points: `src-tauri/src/main.rs` calls `lib.rs`
`run()`; the UI starts at `src/main.tsx` and `src/App.tsx`.

**How a session is spawned** (all seven agents use the same path):

1. The UI calls `pty_spawn` (`lib.rs:142`) from `Terminal.tsx` `spawnPty` (`Terminal.tsx:159-238`).
2. `PtyManager::spawn` (`pty.rs:319`) opens a ConPTY through `portable-pty` 0.8.1. Windows
   starts `conhost.exe --headless` as a **child of Conduit** to host it.
3. The child is `cmd.exe /K %APPDATA%\ConduitTauri\spawn-<sessionId>.cmd` (`pty.rs:401-434`;
   script written by `write_spawn_script`, `pty.rs:1163-1167`). The script holds the agent's
   invocation, for Claude
   `claude [--settings ..] [--mcp-config ..] [--plugin-dir ..] --resume <id> || claude ..`
   (`build_script_win` at `pty.rs:1344-1399`, `ClaudeAdapter::build_invocation` at
   `agent.rs:405-440`).
4. Environment (`pty.rs:498-588`): `TERM`, `COLORTERM`, `CONDUIT_SESSION_ID`,
   `CONDUIT_HOOK_PORT`, `CONDUIT_HOOK_ENDPOINT`, `CLAUDE_CODE_SSE_PORT` +
   `ENABLE_IDE_INTEGRATION` (IDE announce), `CONTINUITY_*` (board projects), the account
   redirect from `adapter.account_env` (HOME/USERPROFILE/config dir). `npm_config_prefix`
   is removed.
5. Inside Conduit each session costs a 256 KB output ring (`pty.rs:611`), two threads
   (reader + flusher, `pty.rs:655-745`), and for Claude a per-session IDE WebSocket listener
   (`lib.rs:585-616`).

Other `claude` processes Conduit starts, outside the PTY manager:

- **Titler:** `cmd.exe /C claude -p --model haiku` (`lib.rs:2335-2400`). It runs on the first
  prompt of any session still named "Session N" (`App.tsx:1083-1100`) and of every new root
  chat (`store.ts:2986-2993`).
- **Root chat:** `cmd.exe /C claude -p ... --strict-mcp-config`, one process per message
  (`root_chat.rs:31-190`, command at `root_chat.rs:425-445`).

**How MCP reaches a session.** By default Conduit adds nothing restrictive, so `claude.exe`
loads every server its account's config gives it: user and local scope in that account's
`.claude.json`, the project's `.mcp.json`, and enabled plugins. On top of that:

- `--mcp-config` adds the in-app fleet server (HTTP, no process) for a Conductor, a worker,
  or any session in a board-enabled project.
- `--strict-mcp-config` is added **only** when the session has an MCP allowlist from the
  New Session dialog (`lib.rs:337-392`, `pty.rs:1366-1373`).
- Board-enabled projects also get the bundled continuity plugin via `--plugin-dir`, which
  starts one more stdio server, `node launch.mjs` (`lib.rs:286-320`,
  `resources/continuity-plugin/.mcp.json`).

**Session lifecycle on Windows**

| Event | What Conduit does | `cmd.exe` + `claude.exe` | MCP servers and other descendants |
|---|---|---|---|
| Create | On project select, every non-stopped session of that project spawns if "Restore sessions when opening a project" is on (default; `Terminal.tsx:689-703`, `store.ts:636-642`). Otherwise on first reveal (`Terminal.tsx:657-658`). | Starts. `claude.exe` inherits the ConPTY console. | Claude Code starts each stdio server in **its own hidden console**: a `conhost.exe` appears under every server (measured). |
| Run | Output ring; scrollback file rewritten every 20 s (`lib.rs:3150-3153`). | Grows with context. | Steady. |
| Idle | Nothing. No idle detection; `session_budget` is `#[cfg(not(windows))]` (`lib.rs:3093`, `session_budget.rs:21-24`). | Stays resident. | Stay resident. |
| Close tab | Layout edit only (`closeTab`, `store.ts:3629-3637`). The xterm stays mounted. | **Keeps running.** | **Keep running.** |
| Switch project | Nothing for the old project. The new project's sessions all spawn (if restore is on). | Old ones keep running. | Keep running. |
| Stop session / Stop idle sessions | `retire` runs `taskkill /T /F /PID <cmd.exe>`, then `kill` + `wait` (`pty.rs:919-943`; `lib.rs:2242-2290`). | Killed. | Killed, if still linked to a living parent at that moment. |
| Delete session | `kill`: the same tree kill, plus it removes the snapshot and IDE server (`lib.rs:2199-2211`). | Killed. | Same. |
| Agent exits by itself (`/exit`) | Nothing. `cmd /K` stays as an interactive prompt. | `claude.exe` gone; `cmd.exe` + ConPTY host remain (~6 MB). | Claude Code's own shutdown decides. |
| Quit (menu, last window close) | `ExitRequested` or `quit_app` call `kill_all`, which tree-kills each session (`lib.rs:3365-3367`, `lib.rs:2644-2647`, `pty.rs:991-1021`). | Killed. | Killed (same caveat). |
| Root chat Stop | `Child::kill()` on `cmd.exe /C` only (`root_chat.rs:198-207`). | `claude -p` **keeps running** to the end of its turn. | None (`--strict-mcp-config`). |
| Update install | Updater plugin built with no before-exit hook (`lib.rs:2914`). On Windows the updater exits the app itself to run the installer (documented Tauri behaviour). `kill_all` does not run. | Hypothesis: terminated when the ConPTY host goes away. | **Hypothesis: survive** unless they exit on stdin EOF. |
| Crash, panic, End task, Ctrl+C on the dev build | No cleanup code. No Job Object anywhere in `src-tauri`. | Same hypothesis. | Same hypothesis. |
| OS logoff | Windows ends every user process. | Ended. | Ended. |

## 2. Measurements

The snapshot was taken with `scripts/measure-sessions.ps1` at 16:04, 17 minutes after
Conduit started. Two more at 16:10 and 16:13 checked growth. Conduit had restored 6
sessions, all started in the same minute as Conduit itself.

| What | Processes | Private MB | Notes |
|---|---|---|---|
| Claude session, default account (x4) | 11 each | **795 to 871** each | `claude.exe` 624 to 700, MCP subtree 163 to 167, `cmd.exe` 4 |
| Claude session, Arlo account (x1, this investigation) | 5, plus transient tool calls | ~850 to 885 | `claude.exe` 789 to 823 (active), 1 MCP server ~56 |
| agy session (x1) | 2 | 221 | no children |
| WebView2 (Conduit UI) | 6 | **771 to 776** | GPU process **507**, renderer 202 to 206 |
| `conduit-tauri.exe` itself | 1 | 16.5 to 17.3 | |
| ConPTY hosts + 3 companion shells | 12 | 24 | ~1.5 MB per host |
| **Conduit total** | **73** | **5,305** | system committed 19.0 of 62.9 GB |
| Claude desktop app (not Conduit) | 8 | 956 | **its processes are also named `claude.exe`** |
| Orphans (watched names, parent gone) | 0 | 0 | only ~25 min of uptime, see section 4 |

Per MCP server, per session (default account):

| Server | Processes | Private MB |
|---|---|---|
| Blender (`mcp-for-blender.exe` console-script launcher, venv redirector, interpreter, conhost) | 4 | ~47 |
| Mixar (`mcp.py` on its bundled Python, conhost) | 2 | ~61 to 63 |
| AI Engineer (`aie_mcp.py`: venv redirector, interpreter, conhost) | 3 | ~56 |

Growth: the four idle sessions moved -14 to +1 MB over 9 minutes. The active session grew
34 MB (789 to 823). Long-run growth has not been measured.

## 3. Confirmed causes

**C1. The number of live sessions is unbounded on Windows. This is the dominant cost.**
Code: terminals are keep-alive and a tab close never stops anything
(`store.ts:3629-3637`). Opening a project spawns all of its sessions (`Terminal.tsx:689-703`,
default on). Switching projects stops nothing. The only automatic reaper is compiled out on
Windows (`lib.rs:3093`). The only count cap is the Conductor's `MAX_WORKERS = 8` for
`fleet_spawn` (`fleet.rs:302`). Measurement: 0.8 to 0.96 GB private per Claude session, so
28 live sessions is about 22 to 27 GB. That is enough to explain your 15.9 GB of
`claude.exe` plus 2.5 GB of `python.exe` with no other cause.

**C2. MCP servers are per session (N x M), and Windows launchers inflate the count.**
Measurement: each default-account session runs 3 stdio servers as 9 processes (5
`python.exe`, 3 `conhost.exe`, 1 launcher exe), 163 to 167 MB in all. The process count
runs ahead of the server count for three reasons:

- A venv `python.exe` is a ~1 MB redirector that starts the real interpreter.
- Console-script `.exe` launchers add another level.
- Every stdio server gets its own `conhost.exe`.

The mean python size measured here, 31.7 MB, is essentially the same as your 2.5 GB / 80
processes (31 to 32 MB), which fits about 16 sessions' worth of these servers. Code: no `--strict-mcp-config` unless
a session has an allowlist (`lib.rs:337-392`).

**C3. Conduit's own UI costs about 0.8 GB, most of it in the WebView2 GPU process.**
Measurement: 507 MB GPU process plus 202 to 206 MB renderer, with 9 terminals mounted.
Code: every session of every project in the window gets a mounted xterm
(`WorkspaceCenter.tsx:321-324`, `455-493`), running or not. Each has a 5,000-line scrollback
(`Terminal.tsx:249`) and a WebGL renderer by default (one GPU context per pane,
`terminalRenderer.ts`, `TerminalSettings.tsx`). That the 507 MB is WebGL specifically is a
**hypothesis** until the canvas A/B in section 4.

**C4. The normal stop, delete and quit paths do kill the whole tree.** Hypothesis 3 does not
hold for them. `tear_down` and `kill_all` run `taskkill /T /F` on the session's `cmd.exe`
before `child.kill()` (`pty.rs:929-939`, `pty.rs:1008-1015`). One caveat: `taskkill /T` only
reaches descendants still linked through living parents, so a process whose intermediate
parent already exited is missed.

**C5. Several exit paths skip cleanup entirely** (code-confirmed). What happens to the
children on these paths is still a hypothesis:

- Crash, panic, Task Manager End task, Ctrl+C on `pnpm tauri dev`: nothing ties children to
  Conduit's lifetime (no Job Object, no `KILL_ON_JOB_CLOSE`).
- Update install: no `kill_all` (`lib.rs:2914`). `store.ts:4007` assumes `relaunch()` tears
  the PTYs down, but on Windows the app has already exited by then.
- Root chat Stop kills only `cmd.exe` (`root_chat.rs:205`). Root-chat children are not part
  of `kill_all`.
- Titler: no timeout (`wait_with_output`, `lib.rs:2392`) and no cleanup tracking.

Measured fact that shapes the hypothesis: `claude.exe` shares the ConPTY console, and every
MCP server has its own console. If the console host dies with Conduit, `claude.exe` should
go with it, but the MCP servers get no console signal. They live on unless they exit when
their stdin closes. Servers holding a socket to Blender or Mixar are the likeliest to linger.

**C6. The titler starts a full Claude with every MCP server to produce a 2 to 5 word
title.** Code: `claude -p --model haiku` with no `--strict-mcp-config` (`lib.rs:2357`), run
under Conduit's own environment (default account) and working directory. On this machine
that means `claude.exe` plus 9 MCP processes, briefly, per new session. Not captured in a
snapshot yet (no new session was started); test step 2 catches it.

**Not confirmed, or not observed**

- Session memory growth (H4): flat over 9 minutes for idle sessions. Not yet measured over
  hours; that is test step 6.
- Subagents spawning processes: none seen. No `claude.exe` was nested under another.
  Background shells an agent starts would appear in its subtree.
- Conduit buffers (H5): the Rust side is bounded (256 KB ring per PTY, `pty.rs:66`) and
  `conduit-tauri.exe` is 17 MB. The reader-to-flusher queue (`pty.rs:659`) is unbounded but
  only grows if the flusher stalls; no evidence of that.
- Leaked handles (minor): on Windows the ConPTY output pipe does not close while Conduit
  holds the pseudoconsole. The reader's self-reap after an agent exits (`pty.rs:735-742`)
  therefore probably never fires, and with `/K` the shell stays anyway. Cost: about 6 MB
  plus 256 KB per exited agent until the session is stopped. The frontend disposes xterm,
  renderer and listeners on unmount (`Terminal.tsx:568-585`).
- Side finding, not memory: every live terminal's scrollback is rewritten every 20 s
  whether or not it changed (`lib.rs:3150-3153`, `scrollback.rs:67-73`). That is up to
  256 KB per terminal per 20 s, about 1.1 GB/day per busy terminal, into Roaming AppData,
  and Defender scans each write.

## 4. Reproducible test (you run it; it ends processes, so I have not)

```powershell
$dir = "$env:TEMP\conduit-mem"; New-Item -ItemType Directory -Force -Path $dir | Out-Null
$m = 'C:\Users\UsmanKaisser\ALL DATA\CODE\conduit\scripts\measure-sessions.ps1'
$state = "$env:APPDATA\ConduitTauri\state.json"   # optional: labels sessions by name
# each step: powershell -NoProfile -ExecutionPolicy Bypass -File $m -Label '<step>' -JsonPath "$dir\<n>.json" [-BaselinePath "$dir\<earlier>.json"] -StatePath $state
```

1. **Baseline.** Conduit open with no project selected (or an empty one). Save `0.json`.
2. **N sessions.** In a test project, open 1 session, wait 2 minutes for its MCP servers to
   settle, save `1.json`. Repeat for 3 sessions (`3.json`) and 5 sessions (`5.json`).
   Per-session cost is in the "Agent sessions" table. Send the first prompt to a new
   "Session N" and snapshot while it is titling to catch the `claude -p (titler)` row.
3. **Close all tabs.** Save `6.json` with `-BaselinePath "$dir\5.json"`. Expected: every
   process survives, because tabs do not stop sessions. Then right-click the project, choose
   **Stop idle sessions**, and snapshot again against `5.json`. Expected: no survivors in
   those agent-session groups.
4. **Quit through the UI.** Reopen the 5 sessions, save `pre-quit.json`, quit from the menu,
   then run the script with `-BaselinePath "$dir\pre-quit.json"`. Expected: 0 survivors,
   0 orphans.
5. **Abnormal exits.** For each one, reopen the 5 sessions, save `pre-X.json`, do it, then
   compare against `pre-X.json`. In the survivor table, `Orphaned` > 0 or rows under the
   agent-session groups are the leaks.
   - a. Dev build: `$env:CONDUIT_DATA_DIR_NAME='ConduitTauri-dev'; pnpm tauri dev`, then
     Ctrl+C. If the installed app is also open, pass `-ConduitPid`.
   - b. Task Manager, Details, `conduit-tauri.exe`, End task.
   - c. Install an update with sessions running (when one is available).
6. **Long run.** During normal work, every few hours:
   `-NoTree -JsonPath "$dir\day-<time>.json" -StatePath $state`. This tracks live versus
   known sessions and per-`claude.exe` growth.
7. **Renderer A/B.** With the same sessions mounted, snapshot, switch Settings, Terminal to
   Canvas, restart Conduit, snapshot again. Compare the `webview2` row and the
   `--type=gpu-process` line.

How to read the output:

- Count MCP servers by interpreter lines or by `conhost.exe 0x4` children, not by raw
  `python.exe` count.
- Rows labelled "Claude desktop app" are not Conduit.

## 5. Recommended optimizations (ranked)

Savings use the measured per-session numbers. Effort: XS is under an hour, S is under a
day, M is a few days, L is longer.

| # | Change | Est. savings | Effort | Risk |
|---|---|---|---|---|
| 1 | Lazy restore on Windows | ~0.85 GB per session spawned but not used | S | Low |
| 2 | Auto-hibernate idle, hidden sessions | ~0.85 GB per retired session (28 down to 8 live: ~17 GB) | M | Medium |
| 3 | Project-level MCP allowlist (or scope servers per project, see quick wins) | ~110 MB and 6 processes per session for Blender + Mixar (~3 GB at 28) | M | Low |
| 4 | Titler: no MCP, with a timeout | one full `claude` + 9 MCP processes per new session, and one orphan path | XS | Very low |
| 5 | Job Object per session (Windows) | whatever orphans accumulate (test 5 sizes it) | M | Low-medium |
| 6 | Updater before-exit cleanup + root-chat tree kill | orphan prevention on update and Stop | XS | Low |
| 7 | WebGL only on visible panes | up to the ~500 MB GPU process (A/B first) | S-M | Low |
| 8 | Closing a session's last tab offers Stop | ~0.85 GB per closed session | S | UX |
| 9 | Shared MCP servers over HTTP | (N-1) x server size, e.g. ~1.5 GB for one 55 MB server at 28 sessions | L | Medium |
| 10 | Rewrite scrollback only when changed | disk and AV load, not memory | XS | Very low |

1. **Lazy restore.** On Windows every restore is a cold `claude --resume`; there is no tmux
   reattach to make it cheap. Either default `restoreSessionsOnOpen` off on Windows
   (`store.ts:636-642`), or restore only sessions that have a tab in the project's layout
   (gate in `Terminal.tsx:689-703`). macOS is unchanged if the default is per-platform.
   *Verify:* open a 5-session project. The script should show only the clicked sessions live.
2. **Auto-hibernate.** Reuse the existing `stop_session` / `retire` path, which already
   tree-kills on Windows and resumes with scrollback. Policy: never retire `running` or
   `needsInput`; retire sessions that are hidden and idle past a threshold, or under memory
   pressure (`GlobalMemoryStatusEx` via a small kernel32 FFI, no new crate), or above a
   live cap. Keep `session_budget`'s planner (grace, batch, convergence) and feed it Conduit
   visibility instead of tmux attachment. Settings toggle to opt out. It works on macOS too,
   where the existing budget only covers detached tmux sessions.
   *Trade-off:* a retired session loses background processes the agent started (dev
   servers) and pays a resume.
   *Verify:* step 6 shows live sessions bounded; a resumed session continues its conversation.
3. **Project-level MCP allowlist.** Store a per-project default list and fall back to it in
   `pty_spawn` when a session has none. The generated `--mcp-config` + `--strict-mcp-config`
   machinery, including the continuity carry-over, already exists (`lib.rs:337-392`).
   *Verify:* the `Breakdown` column per session.
4. **Titler.** Add `--strict-mcp-config` (no `--mcp-config` means zero servers, the same
   pattern root chat uses), plus a ~20 s timeout with a tree kill (`lib.rs:2355-2392`).
   *Verify:* step 2's titler row shows `claude 1` and no python.
5. **Job Object per session.** After `spawn_command` (`pty.rs:601-604`), create a job with
   `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, assign `cmd.exe`, and keep the handle in
   `PtySession`. On teardown, `TerminateJobObject` also reaches reparented descendants. If
   Conduit dies, the OS closes the handle and kills the tree. Do the same for titler and
   root-chat children.
   - *Caveats:* there is a small window before assignment where `cmd.exe` could already
     have started a child. Closing it fully needs `PROC_THREAD_ATTRIBUTE_JOB_LIST`, which
     `portable-pty` does not expose.
   - Python launchers that create their own jobs nest fine (Windows 8 and later).
   - `#[cfg(windows)]`, so only the Windows CI leg compiles it.
   - *Verify:* step 5b leaves 0 survivors.
6. **Updater and root chat.** Register the updater plugin builder's before-exit hook
   (`on_before_exit`; verify the name in tauri-plugin-updater 2.10.1) to call `kill_all`.
   Make `root_chat_stop` and quit tree-kill root-chat children (`root_chat.rs:198-207`).
   *Verify:* steps 5c and 3.
7. **WebGL only on visible panes.** Attach the WebGL addon on reveal and drop to canvas or
   no renderer when hidden. The swap is already in place and PTY-safe (renderer effect in
   `Terminal.tsx`, `attachRenderer`). Run step 7 first to confirm the size of the prize.
8. **Close-tab semantics.** In `closeTab`, when the closed ref is a session that no longer
   appears in any group and is idle, offer Stop (or follow a setting).
9. **Shared MCP over HTTP.** Run a stateless server once on `127.0.0.1` (streamable HTTP)
   and reference it as `{"type":"http","url":...}`. Optionally Conduit hosts these and
   writes them into each session's `--mcp-config`. Blender and Mixar drive a single app
   instance, so sharing suits them. Servers must tolerate concurrent clients.
10. **Scrollback writes.** Keep a generation counter in `RingBuffer` and skip unchanged
    saves (`pty.rs:855-866`).

## 6. Quick wins you can apply today (no code)

1. **Stop what you are not using.** Right-click a project and choose **Stop idle
   sessions**, or right-click a session and choose **Stop session**. Each frees about
   0.85 GB, and the conversation resumes on click. Closing a tab frees nothing.
2. Settings, General: turn off **Restore sessions when opening a project**. Sessions then
   start only when you click them.
3. **Trim MCP per account.** Move Blender and Mixar out of user scope in the default
   account into the projects that use them, and check the IOTA and Voxera accounts the same
   way. For sessions that need no tools, untick servers in the New Session dialog. Saves
   about 110 MB and 6 processes per session.
4. Quit Conduit from the menu or by closing the window, never with End task, so `kill_all`
   runs. Before installing an update, stop sessions first.
5. After any crash, forced kill or update, run the script. Its Orphans section lists
   leftovers by PID, so you can decide what to end.
6. Try Settings, Terminal, **Canvas**, and compare the WebView2 GPU process with the script.
7. Optional: the Claude desktop app measured about 0.95 GB in 8 processes.

## 7. Open questions

1. How many sessions are in your sidebar across projects, and how many are usually live?
   Running the script with `-StatePath "$env:APPDATA\ConduitTauri\state.json"` answers it.
   I did not read that file; it is outside the paths this profile may read without asking.
2. Was the 28 / 80 count taken by image name in Task Manager? The desktop app's 8 processes
   are also `claude.exe`. As a check, 20 CLI sessions at the measured ~0.75 GB plus the
   desktop app's ~0.95 GB comes to about 15.9 GB.
3. Did Conduit stay up for the whole 2 days, or were there updates, crashes or End tasks in
   that window (section 3, C5)?
4. Which MCP servers do the IOTA and Voxera accounts load, and are any launched through
   `npx` or `uvx`? Those shims add `cmd.exe` and Node layers and are more orphan-prone than
   the launchers seen here.
5. For auto-hibernate: what policy is acceptable? Options are hidden and idle for N
   minutes, memory pressure only, or a cap on live sessions. Is it fine that a hibernated
   session's background dev servers stop?
6. pwsh 7 is not installed on this machine, so the script was run with Windows PowerShell
   5.1. It is written to run on both. Keep it that way, or should I target pwsh only?
