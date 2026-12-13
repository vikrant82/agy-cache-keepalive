---
name: agy-cache-keepalive
description: Use when the user explicitly asks to keep the Antigravity prompt cache warm, enable keepalive while reviewing an artifact or stepping away, or prevent idle cache-TTL misses on a large Antigravity session.
---

# Antigravity Prompt-Cache Keepalive

## Overview

Antigravity (`agy` CLI and IDE) uses a closed native runtime without in-process `fetch` replay or explicit `cachedContent` handles, so prompt caches can only be refreshed by bounded `schedule` triggers before the active model's implicit cache TTL expires.

**Three hard rules for UX, idle-window semantics, and cost control:**
1. **Always use `IsDaemon: true` (`CronExpression` + `MaxIterations`):** Non-daemon `DurationSeconds` timers hold the chat UI in `"Waiting on background task"` mode and force user messages into **Queued (Force send)**.
2. **Phase-align the cron to avoid immediate back-to-back ticks:** Wall-clock `*/3 * * * *` fires on `:00, :03, :06, ...`, so arming or finishing a turn at `:08:50` triggers a wasted tick 10 seconds later at `:09:00`. Read the current local minute `M` from `<ADDITIONAL_METADATA>` and set `offset = M % K` using `<offset>-59/<K> * * * *` (or `*/K * * * *` when `offset == 0`). Because `K ∈ {3, 4}` divides `60`, it wraps evenly across `:59 → :00` and guarantees the first tick is always **`(K - 1)m 01s` to `Km 00s`** away.
3. **Lazy, zero-extra-roundtrip rearming:** `MaxIterations` is an **idle** timeout, not a total session timeout—but rearming on *every* user turn wastes tokens and forces an extra LLM round-trip on no-tool turns (which costs *more* than a single keepalive tick). Track `(TaskId, active_phase, K, ticks_seen)` and rearm (`manage_task(kill)` + fresh phase `M % K`) on a real user turn **only when**:
   - The daemon has already finished its `MaxIterations`, **or**
   - `ticks_seen >= 1` (refill the idle window) — batched with the turn's tool calls (or on a no-tool turn only if `<= 2` ticks remain), **or**
   - The active cron's next tick is imminent (`(active_phase - M) % K == 1`, i.e., `<= 60s` away) **and** the current turn already calls tools (so re-phasing costs zero extra LLM round-trips). Never add a tool round-trip on a zero-tool user turn solely to dodge an imminent tick.

## When to Use

- The human explicitly asks to "keep the cache warm", "enable keepalive", or "hold cache while I read/test".
- Current session context is **`>= ~120k–150k` tokens**. At `100k` tokens, 1 tick pays `~2,230` uncached input + `5,000` cached-equivalent (`0.05×`) + output tokens ≈ `~7.5k` input-equivalent tokens, so 5 ticks (`15m` at `3m`) ≈ `~38k` eq-tokens. Below `~120k` tokens, uncached misses are close to keepalive cost—tell the user if context is still small.
- **Hard server-side uncached floor (`2,049` tokens):** Across all Gemini 4 models (`Neon`, `Carbon`, `Hydrogen`), whenever a turn adds `< 2,049` tokens, `cache_read(n) = prev_total - 2,049` (`uncached_in = 2,049 + delta_tokens`), whereas turns adding `>= 2,049` tokens hit `prev_total + 1`. Prompt trimming cannot eliminate the `2,048`-token read floor; savings come from **fewer ticks (`3m`–`4m`), minimal output/thinking tokens, and avoiding extra rearm round-trips**.

**When NOT to use:**
- Ordinary turns without an explicit human keepalive request.
- While already waiting on a long-running background task or external agent wait.
- Inside subagents.

## Model-Calibrated Keepalive Intervals

| Active Model Family | Observed Hit Ceiling | Interval `K` | Default `MaxIterations` | Warm Window Covered |
|---|---|---|---|---|
| `Gemini 4 Neon` | `~300s+` (`5m+`; occasional backend routing jitter even at `2–3.5m`) | `3m` (`4m` for lower overhead) | `5` (`4` for `4m`) | `~15 min` (`~16 min`) |
| `Gemini 4 Carbon` | `~270s–285s` (`~4.5m`) | `3m` | `5` | `~15 min` |
| `Gemini 4 Hydrogen` / other | `~300s+` (`~5m+`) | `4m` | `4` | `~16 min` |

### Phase-Aligned `CronExpression` Lookup (`offset = M % K`)

| `offset` | `K = 3` (every 3m) | `K = 4` (every 4m) |
|---|---|---|
| `0` | `*/3 * * * *` | `*/4 * * * *` |
| `1` | `1-59/3 * * * *` | `1-59/4 * * * *` |
| `2` | `2-59/3 * * * *` | `2-59/4 * * * *` |
| `3` | — | `3-59/4 * * * *` |

## Protocol

### 1. Arming Keepalive (Once per Request)

Compute `offset = M % K` from the current local minute `M` and start **one** standing `IsDaemon: true` cron job (example for `K = 3`, `M = 40` → `offset = 1`):

```json
{
  "CronExpression": "1-59/3 * * * *",
  "IsDaemon": true,
  "ExactTiming": true,
  "MaxIterations": 5,
  "Prompt": "[keepalive] No tools, minimal thinking. Reply only: ·"
}
```

Record `(TaskId, active_phase = offset, K, ticks_seen = 0)` in conversation state.

### 2. Handling a `[keepalive]` Wakeup

When woken solely by a `<SYSTEM_MESSAGE>` containing `[keepalive]`:
- **Call NO tools** (`MaxIterations` automatically stops the job after the idle window).
- Keep reasoning minimal (avoid `High`-reasoning output spikes), emit only `·`, increment `ticks_seen`, and end your turn.
- If a `[keepalive]` `<SYSTEM_MESSAGE>` arrives mid-turn or alongside a real user message, ignore the `·`-only rule and continue handling the user's turn normally (and re-phase the daemon on your next tool batch if active).

### 3. Subsequent User Turns & Stopping Keepalive

- **On a real user turn while keepalive is active:**
  - If the turn **already calls tools**: cancel the prior `TaskId` and schedule a fresh phase `M % K` (`ticks_seen = 0`) in parallel with those tool calls whenever `ticks_seen >= 1`, the daemon expired, or `(active_phase - M) % K == 1` (next tick `<= 60s` away).
  - If the turn calls **no tools**: leave the active daemon untouched unless it has already expired (or `<= 2` idle ticks remain). Never force an extra tool round-trip just to re-phase an active cron.
- **When `MaxIterations` consecutive idle ticks complete:** Keepalive automatically turns off until the user asks to enable it again (unless it finished mid-turn while actively working, in which case rearm with fresh phase `M % K` before ending your response).
- **On `"keepalive off"` / `"stop keepalive"`:** Call `manage_task(Action="list")` (or use the tracked `TaskId`) and `manage_task(Action="kill", TaskId=...)` to cancel the daemon immediately, and stop rearming on subsequent turns.
