# Orchestration v2 — Implementation Plan

> Companion to `docs/superpowers/specs/2026-07-04-orchestration-v2-design.md`.
> Status: **proposal**. Date: 2026-07-04. Not started.
> Each phase ships standalone value; the security fix lands first. Line numbers
> are anchors as of this date — verify against the tree before editing.
>
> **2026-07-05 update:** Phase 0 and Phase 1 below (SPEC-0, SPEC-1/C/D) are
> **unchanged — execute them exactly as written here**, with **one addition**:
> SPEC-C now carries a mandatory amendment (see the callout inside that
> section) closing a caller-role/depth-cap gap a second audit pass found —
> read it before implementing SPEC-C. Phase 2 onward is
> **superseded** by
> `docs/superpowers/plans/2026-07-05-orchestration-v2-scope-expansion.md`,
> which covers all five adapters (tiered), the mailbox built in v1, and the
> per-adapter usage meter, per the owner's three locked-in decisions in
> `docs/superpowers/specs/2026-07-05-orchestration-v2-scope-expansion-design.md`.
> Do not implement this doc's Phase 2/3/4 sections (Codex/Gemini/Antigravity
> deferred, mailbox deferred) — they reflect the superseded recommendation.

## Phasing at a glance

| Phase | Specs | Ships | Effort |
|---|---|---|---|
| 0 — Seal the perimeter | SPEC-0 | leak closed; safe to add sharing | S |
| 1 — Real results, not scrapes | SPEC-1, SPEC-C, SPEC-D | typed hand-back + event-driven fleet | M+M+M |
| 2 — Heterogeneous, cost-aware | SPEC-A, SPEC-B | route bulk to $0 local models | M+M |
| 3 — Awareness (+ opt-in) | SPEC-E (SPEC-F deferred) | mission board + capability cards | M |
| 4 — Cost governor + routing | SPEC-G, SPEC-H | honest usage bar + guardrailed routing | L+M |
| X — Windows meter | (part of SPEC-G) | subscription bar works on Windows | S–M |

Windows credential work is pulled forward out of Phase 4 (owner is on Windows;
the subscription meter cannot connect there today).

---

## Phase 0 — SPEC-0: close the cross-project leak — ✅ DONE (2026-07-05)

**Change.** In `fleet_mcp.rs`, both `fleet_peek` (124–150) and `fleet_send`
(195–228): resolve the target id against
`ctx.store.fleet_snapshot(conductor_id).sessions` **unconditionally**; return
`session-not-found` before any `ctx.pty.*` call. Keep `can_read`/`can_inject`
(under `private_mode`) layered on top. Mirror the pattern `fleet_stop` already
uses at 241–245.

**Implemented as:** a new `resolve_pair(store, conductor_id, target_id)` helper
in `fleet_mcp.rs` that resolves both caller and target against the caller's own
`fleet_snapshot`, deny-by-default (`session-not-found` on any foreign/unknown
id). Both `fleet_peek` and `fleet_send` call it before touching `ctx.pty`, with
`can_read`/`can_inject` layered on top exactly as before. Extracted as a pure
function (no `Ctx`/`AppHandle` needed) so it's directly unit-testable —
`Store::for_test` was widened to `pub(crate)` for this.

**Tests (Rust, `#[cfg(test)]`).** — all passing:
- [x] `resolve_pair_rejects_id_from_a_foreign_project` — `fleet_peek`/`fleet_send`'s shared gate on an id not in the conductor's project snapshot → `session-not-found`.
- [x] `resolve_pair_rejects_a_completely_unknown_id`.
- [x] `private_mode_still_denies_a_siloed_in_project_target_via_can_read` — membership resolves (same project) but the `can_read` overlay still denies.
- [x] `resolve_pair_allows_a_legitimate_in_project_worker` — regression guard.

**Verify manually.** Two projects, a running session in each; Conductor in A can
no longer peek/send B's session id. Ship as a security fix, no other coupling.
**Not yet done by the implementing agent** — requires a live two-project desktop
session; flagged for the human to confirm before merge (see CLAUDE.md: don't
PR/push until personally tested).

---

## Phase 1 — typed results over a project-scoped store

### SPEC-1: blackboard store
- **`store.rs`:** `BoardRecord { id, project_id, author_session, kind:
  Mission|Result|Note, payload, created_at }`; per-project bounded ring;
  `board_append` / `board_query(project_id, kind?)`. **Storage: a separate
  per-project file (or in-memory + periodic flush), NOT `state.json`.**
- Every `board_query` filters each record by `can_read(caller, author)` +
  silo/clearance.
- serde camelCase, `#[serde(default)]` throughout for back-compat.
- **Tests:** append/query round-trip; ring eviction; a siloed author's records
  hidden from an over-clearance reader; no global (project-less) query path exists.

### SPEC-C: structured result hand-back
- **`fleet_mcp.rs`:** `fleet_spawn` input schema (48–80) gains
  `objective` + `output_shape` + `boundaries` (a **mission brief**, not free
  text). New `fleet_result(status, summary, artifact_paths[], tokens?)` and
  `fleet_results()` reader arms in `dispatch_tool` (90–264).
- On spawn, write a `Mission` record; pass objective+boundaries as the worker's
  initial prompt via `seed_memory`.
- **`fleet.rs`:** teach `CONDUCTOR_PERSONA` (88–107) the brief+result contract and
  "call `fleet_result` before you finish."
- Keep `fleet_peek` as a rare, now-membership-gated debug fallback.
- **Schema honesty:** label `tokens` and any confidence best-effort; routing must
  not treat them as ground truth.
- **Tests:** spawn requires a brief; `fleet_result` writes a `Result` record;
  `fleet_results` returns summaries scoped to the project; missing-result flagged.

> **2026-07-05 amendment — do not skip.** The moment ANY worker (not just the
> Conductor) can call `fleet_result`, that worker's session necessarily holds
> a live fleet-MCP connection — and `dispatch_tool` today has **no caller-role
> check at all**, so the same connection can also call `fleet_spawn` /
> `fleet_send` / `fleet_stop` / `fleet_peek` / `fleet_list`. That breaks
> invariant 5 (§10 of the design doc: "a worker cannot spawn workers, enforced
> in code + tests") the instant this phase ships, not later. Implement the
> caller-role gate described in
> `docs/superpowers/specs/2026-07-05-orchestration-v2-scope-expansion-design.md`
> §2.0 as part of THIS phase (it is written up there as "Phase 2, Task 0" for
> sequencing convenience, but the underlying gap originates here in SPEC-C —
> do it now if Phase 2 hasn't started yet; do it retroactively, before Phase 2,
> if this phase already shipped without it).

### SPEC-D: reactive fleet
- **`hooks.rs:109`** is the single point every worker hook is seen. On a worker
  `stop` **or `needsInput`**, resolve the owning **same-project** Conductor
  (reuse SPEC-0 membership resolve) and **wake** it.
- **Wake safely (critique-driven):** do **not** blindly write to the Conductor
  PTY. Only inject when the Conductor is **idle and no human input is pending**;
  otherwise enqueue and let the Conductor drain on its next turn. Debounce
  start/stop storms.
- Reuse the `FleetStatus` map (`fleet.rs:157`) as a Magentic-One-style progress
  ledger `{worker, mission, last_result, status}`. Drop the timer poll.
- **Tests:** stop event resolves the correct same-project Conductor; a
  foreign-project worker never wakes it; debounce collapses a rapid stop/start;
  wake suppressed while human input pending (unit-test the guard predicate).

---

## Phase 2 — heterogeneous, cost-aware fleet (Claude + OpenCode/local)

> Scope decision (design §8): **Claude + OpenCode/local only** for v1.
> Gemini/Codex/Antigravity workers deferred.

### SPEC-A: heterogeneous spawn
- **`fleet_mcp.rs`:** `fleet_spawn` gains `agent`; drop the `AgentId::Claude`
  literal (171–180). Gate worktree on `adapter.supports_worktree()`
  (`agent.rs:52`) — Claude keeps `--worktree`; OpenCode/local workers run in
  project root (read-only/specialist roles first — low-risk).
- **`agent.rs`:** add trait capability methods (`supports_initial_prompt`,
  `cost_tier`, `supports_local`). OpenCode already carries a task via config; no
  `build_invocation` rewrite needed for the deferred adapters.
- **`store.rs`:** `add_session` already takes `agent`; thread it from the tool.
- **Frontend:** `App.tsx` / `store.ts` fleet-spawn round-trip (113–120 / 798–822)
  already merges a backend-created session — verify it renders a non-Claude glyph.
- **Depth guard (critique):** test that a **Worker-role** spawn attaches **no**
  fleet MCP config, and `fleet_spawn` refuses a caller resolving to a Worker.
- **Tests:** spawn an OpenCode worker end-to-end (config injected, runs local
  model); Claude worker unchanged; worker gets no fleet config.

### SPEC-B: account/model routing
> **2026-07-05 research integration (execute with this section, at scope-expansion
> Phase 6):** add an `effort` spawn field (`low|medium|high|xhigh|max`, `xhigh`
> Opus-only) and fill the `model_tier`→model table with pinned IDs — see
> scope-expansion design §7.2/§7.5 and plan Phase 6. Encode **Gemini 3 Flash >
> Pro** for coding.
- Activate the dead fields: `fleet_spawn` gains `model_tier` + `account_id`,
  written onto the Session at creation.
- **`agent.rs`:** map `model_tier` → concrete model per adapter — for OpenCode,
  derive a **per-session** config from `build_opencode_config` (465–521) instead
  of the single global `OpenCodeSettings`; for Claude, `model_tier` picks
  opus/sonnet/haiku. Routing is a heuristic `task_type → tier` table first (no
  trained router).
- User-facing **cost mode** threshold biases bulk work toward local.
- **Tests:** `model_tier` selects the right model per adapter; per-session
  OpenCode config overrides the global one; account_id pins the right config dir
  (Claude).

---

## Phase 3 — collective awareness

### SPEC-E: mission board + capability cards
- **`fleet_mcp.rs`:** `fleet_roster()` (peers' `Mission` mandates — identity +
  objective + status, **not** transcripts) and `fleet_capabilities()` (static
  per-`AgentId` cards). Both project-scoped.
- **`agent.rs`:** capability-card JSON per agent (net-new; each names the
  native-subagent boundary from design §3).
- **`fleet.rs`:** persona teaches "consult roster + capabilities before spawning."
- **Tests:** roster returns only same-project missions; a non-opted-in custom
  session does **not** appear; capabilities are static and complete.

### SPEC-F: horizontal mailbox — **DEFERRED** (design §8)
Held pending a concrete use case. If picked up: `fleet_note(channel, text≤512B)` /
`fleet_inbox(channel)` over `Note` records + `channels`; `shareInProject` opt-in
on custom sessions; every read gated by `can_read`/silo; append-only, data-only,
no control transfer. This phase is where the "keep the mailbox" decision (design
§8) slots in without reworking earlier phases.

---

## Phase 4 — cost governor + autonomous routing

### SPEC-G: usage meter (honest, cross-platform token half first)
- **`transcript.rs`:** extend `parse_line` (35–77) to capture
  `message.usage {input, output, cache_*}` from each `<id>.jsonl` (already tailed
  by the bridge) → real per-session Claude **token tally** keyed by `Session.id`,
  rolled up per agent/account and project-cumulative. **Cross-platform.**
- **`claude_usage.rs`:** keep `/api/oauth/usage` window % + `resets_at` (curl
  only). **Windows credential path** (`~/.claude/.credentials.json` / Credential
  Manager) so the subscription bar connects on Windows — **do this early**.
- **`store.ts`:** reshape the single global `claudeUsage` (363) into a map keyed
  by `(project_id, agent, account_id, session_id)` + cumulative summary.
- **UI:** bottom bar, one segment per active agent/account. Subscription-backed
  Claude → window-% + reset countdown; token-metered → cumulative count; local →
  "$0"; others → "unmetered". Cumulative roll-up **never aggregates across
  projects**. Reuse the `Meter` component (`ClaudeUsagePanel.tsx:23`).
- **Do not** build a per-agent subscription % by default (design §8) — offer as
  opt-in for distinct-account-per-agent setups.
- **Tests:** token tally matches a known transcript; roll-ups are project-scoped;
  unmetered/`$0` rows render without fabricated numbers; Windows token path works.

### SPEC-H: routing intelligence + guardrails
> **2026-07-05 research integration (execute with this section, at scope-expansion
> Phase 10):** the `CONDUCTOR_PERSONA` rewrite must add the native-subagent-first
> rule (Haiku via `CLAUDE_CODE_SUBAGENT_MODEL`), the effort-first cascade
> (effort before model; `xhigh` Opus-only), the task-type→agent heuristics, and
> the prompt-cache/Batch hints — see scope-expansion design §7.2/§7.3/§7.5/§7.6
> and plan Phase 10.
- **`fleet.rs`:** rewrite `CONDUCTOR_PERSONA` — heterogeneous roster framing;
  **the native-subagent hard rule (design §3)**; coding-calibrated effort ladder
  (0–2 workers default); mission-brief requirement; capability + roster
  consultation before spawn; cheap-first cascade escalating on **objective**
  signals (tests/exit/no-result), not self-confidence; remaining budget as a
  **soft** spawn input.
- **`fleet_mcp.rs`:** hard guardrails in `fleet_spawn` — keep `MAX_WORKERS=8`;
  enforce **spawn-depth cap = 1** in code; **spawns-per-window** limiter;
  extend the human-confirm handshake to gate threshold-crossing spawns.
  Budget signal is advisory; hard limits are the deterministic local counters.
- **Tests:** over-cap spawn refused; a worker-role caller refused; spawn-rate
  limiter trips; persona rules paired with a hard check where cost/safety matters.

---

## Cross-cutting test & safety notes

- **Recursion:** the depth cap must be a code-enforced test, not an assumption
  about config plumbing (critique).
- **Fail-open policy:** when `/api/oauth/usage` is unavailable, show "unavailable"
  and **do not** hard-halt spawns.
- **No new deps:** all HTTP via `curl` subprocess (arch gotcha); no
  `reqwest`/`tokio`.
- **`cargo fmt` drift:** main is not whole-crate rustfmt-clean; format only
  touched files.
- **Frontend has no test runner:** verify UI by `tsc --noEmit` + `pnpm build` +
  launching the dev app with `CONDUIT_DATA_DIR_NAME=ConduitTauri-dev`.

## Open decisions (owner)

1. Keep or defer the horizontal **mailbox** (SPEC-F)? *Rec: defer.*
2. v1 heterogeneity = **Claude + OpenCode/local**, or all five adapters?
   *Rec: Claude + OpenCode/local.*
3. **Per-agent subscription %** (needs distinct Claude accounts) or one shared
   pool + per-session token counts? *Rec: shared pool + token counts; per-agent
   as opt-in.*
4. Wake-on-stop: visible line in the Conductor PTY (human sees it) or a quieter
   queue the Conductor drains? *Rec: queue + idle-gated inject.*
5. Cost-mode / budget units — window % or token counts (no $ obtainable for
   subscription agents)?
