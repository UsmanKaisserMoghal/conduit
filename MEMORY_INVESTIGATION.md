# Memory Investigation: Conduit Sessions on Windows

> **For Claude:** You're working in the Conduit repo. Investigate why running sessions through Conduit consumes excessive RAM on Windows, then propose optimizations. **Do not change code until I approve a plan.** Investigate, measure, and report first.

## Background

Host machine: Lenovo Legion 5 16IAX10, Intel Core Ultra 9 275HX, 32 GB DDR5, Windows 11 Business (build 26200), managed corporate laptop (Defender for Endpoint, Memory Integrity/VBS on). Docker Desktop (WSL2) is installed but no longer auto-starts and is capped at 6 GB.

System-level diagnosis is already done. The NPU, drivers and hardware reservations were ruled out. A clean idle boot sits at about 11 GB in use. The problem appears during working sessions.

### Observed after ~2 days of uptime with normal Conduit usage

| Item | Count | Private memory |
|---|---|---|
| `claude.exe` (signed "Anthropic PBC", i.e. likely the Claude Code CLI, not the desktop app) | 28 processes | **15.9 GB** (≈600–1,200 MB each) |
| `python.exe` | **80 processes** | 2.5 GB |
| Committed memory | | 48.7 GB on 31.4 GB RAM (heavy paging and compression) |

For comparison, the Claude **desktop** app is signed "Anthropic" and runs as ~8 Electron processes totalling ~700 MB. So the 28 heavy processes are almost certainly Claude Code sessions launched via Conduit.

### Working hypotheses (verify, don't assume)

1. **Too many live sessions.** Sessions/tabs stay alive after the work is done, each holding a full Claude Code process and its context.
2. **MCP servers multiplied per session.** Each Claude Code process starts its own copy of every configured stdio MCP server. N sessions × M servers produces numbers like 80 Python processes.
3. **Orphaned process trees on Windows.** On Windows, killing a parent process does **not** kill its children. If Conduit terminates a session with a plain `kill`/`TerminateProcess` (or Node's `child.kill()`), the Claude Code process's grandchildren (MCP servers launched through `npx`, `uv`, `uvx`, `python`, `cmd.exe` shims) survive as orphans and accumulate across the day.
4. **Session memory growth.** Long-running sessions grow with context size; subagents spawn additional processes.
5. **Conduit's own overhead.** Buffers for streaming output, unbounded scrollback/history, or per-tab renderers that are never released.

## What I need from you

### 1. Map the architecture
- Identify the stack (language, runtime, UI framework) and the entry points.
- Find exactly where and how Conduit spawns agent processes (Claude Code, Codex, Gemini). Note the API used (e.g. `std::process::Command`, `child_process.spawn`, `pty`/ConPTY), the arguments, and the environment passed.
- Trace the full session lifecycle: create → run → idle → close tab → app exit → app crash. For each, state what happens to the child process **and its descendants**.
- Note how MCP configuration reaches each session (global `~/.claude.json`, project `.mcp.json`, CLI flags, or a Conduit-managed config).

### 2. Measure (Windows, PowerShell)
Write a small, read-only measurement script (e.g. `scripts/measure-sessions.ps1`) that, given Conduit's PID or by default, prints:
- the full process tree under Conduit (name, PID, parent, working set, private bytes, start time, command line with anything resembling a key/token masked)
- totals per session (session process + all descendants)
- orphans: `claude`, `node`, `python`, `uv`, `uvx`, `npx`, `bun` processes whose parent is no longer running

Then design a reproducible test and tell me the steps to run it:
1. Baseline with Conduit idle.
2. Open N sessions (e.g. 1, 3, 5) and record memory per session.
3. Close all tabs and confirm whether **every** descendant exits.
4. Quit Conduit and check for orphans again.
5. Repeat close/quit via the UI, via `Ctrl+C`, and by killing Conduit from Task Manager.

Helpful snippet as a starting point:

```powershell
$all = Get-CimInstance Win32_Process
$byId = @{}; $all | ForEach-Object { $byId[[int]$_.ProcessId] = $_ }
$all | Where-Object { $_.Name -match '^(claude|node|python|pythonw|uv|uvx|npx|bun)' -and -not $byId[[int]$_.ParentProcessId] } |
  Select-Object Name, ProcessId, ParentProcessId, CreationDate,
    @{n='PrivMB';e={[math]::Round((Get-Process -Id $_.ProcessId).PrivateMemorySize64/1MB)}}
```

### 3. Review the code for these specific risks
- **Process-tree cleanup on Windows.** Is there a Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, or a `taskkill /T /F` equivalent? If not, this is likely the orphan source.
- **Cleanup on every exit path.** Tab close, app quit, panic/crash, window close, OS logoff.
- **Resource caps.** Is there a limit on concurrent sessions? Is there any idle-session handling (suspend, or end and resume later with `claude --resume`)?
- **Output buffering.** Is scrollback/history bounded? Are streaming buffers freed when a tab closes?
- **MCP duplication.** Could sessions share MCP servers (e.g. through a single gateway or HTTP/SSE transport) instead of each spawning its own stdio copies? Can MCP servers be scoped per project so a session only loads what it needs?
- **Leaked handles/listeners/timers** that keep closed sessions alive.

### 4. Report back
Write `MEMORY_FINDINGS.md` with:
1. **Architecture summary.** How sessions and their children are spawned and terminated (short; include file/function references).
2. **Confirmed causes**, each backed by a measurement or a code reference. Mark anything unconfirmed as a hypothesis.
3. **Recommended optimizations**, ranked by expected memory saved vs. effort and risk. For each: what to change, where, estimated savings, and how to verify.
4. **Quick wins I can apply as a user today** (settings, configuration, habits) without code changes.
5. **Open questions** for me.

Then stop and wait for my go-ahead before implementing anything.

## Constraints
- Read-only investigation until I approve. No refactors, dependency upgrades, or config changes on my machine.
- Don't kill processes you didn't start. If a test needs to kill something, ask me first.
- Keep measurement scripts read-only, and mask secrets in any command lines you print or log.
- Windows is the priority platform, but don't break macOS/Linux behavior in any proposal.
