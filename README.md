# agy-cache-keepalive

An **Antigravity (`agy`)** skill and plugin that keeps implicit prompt caches warm during idle pauses (reviewing artifacts, testing changes, or stepping away) using bounded, phase-aligned `schedule` daemons.

---

## Why This Exists

On large Antigravity sessions (`120k–250k+` tokens), stepping away for a few minutes lets Gemini's implicit prompt cache expire—forcing the next turn to re-prefill the entire conversation uncached.

Because Antigravity runs a closed native runtime without in-process `fetch` replay or explicit `cachedContent` handles, the cleanest way to preserve cache warmth is a bounded, daemonized `schedule` cron job calibrated to each model's observed cache TTL.

---

## Key Design Choices

- **Non-blocking daemon schedules (`IsDaemon: true`):** Uses `CronExpression` + `MaxIterations` instead of `DurationSeconds`, so the Antigravity UI never locks into `"Waiting on background task"` or forces user replies into `"Queued (Force send)"`.
- **Phase-aligned cron (`<offset>-59/<K> * * * *`):** Wall-clock `*/3 * * * *` fires on `:00, :03, :06...`, causing wasted ticks seconds after a message finishes at `:08:50`. Computing `offset = current_minute % K` guarantees the first tick always lands **`(K - 1)m 01s` to `Km 00s`** later and wraps cleanly across `:59 → :00`.
- **Lazy, zero-extra-roundtrip rearming:** Treats `MaxIterations` as an idle timeout, but avoids killing and recreating the cron on every single user turn. Never adds a tool round-trip on a plain text turn just to re-phase (which costs more than letting a tick fire).
- **Minimal tick footprint:** Instructs the model to call no tools, keep reasoning minimal, and reply with a single `·` to avoid `High`-reasoning output spikes and minimize permanent context growth.

---

## Model-Calibrated Intervals

| Model Family | Observed Hit Ceiling | Interval `K` | Default `MaxIterations` | Warm Window |
|---|---|---|---|---|
| `Gemini 4 Neon` | `~300s+` (`5m+`, with occasional routing jitter) | `3m` (`4m` for lower overhead) | `5` (`4`) | `~15 min` (`~16 min`) |
| `Gemini 4 Carbon` | `~270s–285s` (`~4.5m`) | `3m` | `5` | `~15 min` |
| `Gemini 4 Hydrogen` / other | `~300s+` (`~5m+`) | `4m` | `4` | `~16 min` |

### Empirical Notes (Gemini 4 Implicit Cache Behavior)

- **Hard `2,049`-token server-side read floor:** Measured across `Gemini 4 Neon`, `Carbon`, and `Hydrogen` transcripts, whenever a turn adds `< 2,049` tokens (`delta_tokens`), `cache_read(n) = prev_total - 2,049` (`uncached_in = 2,049 + delta_tokens`). Turns adding `>= 2,049` tokens read `prev_total + 1`. Because the `2,048`-token trailing read floor is enforced server-side, cost savings come from **fewer ticks (`3m`–`4m`)**, **minimal output tokens**, and **avoiding extra rearm turns**.
- **Breakeven threshold (`>= ~120k–150k` tokens):** At `100k` context, 1 tick costs `~2,230` uncached input + `5,000` cached-equivalent (`0.05×`) + output ≈ `~7.5k` input-equivalent tokens (`~38k` over 5 ticks / 15 min). Below `~120k` tokens, letting an idle miss occur is usually cheaper than running keepalive.

---

## Installation

### Option 1: Install as an Antigravity Plugin

```bash
git clone https://github.com/vikrant82/agy-cache-keepalive.git ~/.gemini/config/plugins/agy-cache-keepalive
```

### Option 2: Install as a Standalone Antigravity Skill

```bash
mkdir -p ~/.gemini/config/skills/agy-cache-keepalive
curl -fsSL https://raw.githubusercontent.com/vikrant82/agy-cache-keepalive/main/skills/agy-cache-keepalive/SKILL.md \
  -o ~/.gemini/config/skills/agy-cache-keepalive/SKILL.md
```

### Option 3: Install via `skills` CLI

```bash
npx skills add vikrant82/agy-cache-keepalive
```

---

## Usage

Once installed, trigger it explicitly in any large Antigravity session:

- `"Keep the cache warm while I review this"`
- `"Enable cache keepalive"`
- `"Keepalive off"` / `"Stop keepalive"`

The daemon automatically expires after `MaxIterations` consecutive idle ticks if you forget to turn it off.

---

## Related

- [agy-token-stats](https://github.com/vikrant82/agy-token-stats) — CLI and live TUI to inspect Antigravity prompt-cache hit rates, uncached input tails, and token spend across IDE and CLI sessions.

---

## License

[MIT](LICENSE) © 2026 [vikrant82](https://github.com/vikrant82)
