---
name: whoop-connect
description: "Query and analyze WHOOP wearable data: recovery scores, sleep stages, HRV, strain, workouts, and body metrics with local trend analysis. Use when: user asks about recovery, sleep quality, HRV, heart rate, training readiness, workout stats, or any WHOOP/biometric data. NOT for: Apple Health, Oura, Garmin, or other non-WHOOP wearables."
user-invocable: true
metadata: {"openclaw":{"emoji":"💚","homepage":"https://github.com/Belugary/whoop-connect","requires":{"bins":["python3"],"env":["WHOOP_CLIENT_ID","WHOOP_CLIENT_SECRET"]},"primaryEnv":"WHOOP_CLIENT_ID","install":[{"kind":"uv","package":"requests flask"}]}}
---

# whoop-connect

WHOOP health data with local SQLite storage, trend analysis, and optional real-time webhook ingestion.

Setup (once)

- Register at https://developer.whoop.com, create an app, get Client ID and Client Secret
- Set env vars: `WHOOP_CLIENT_ID`, `WHOOP_CLIENT_SECRET`
- First invocation auto-creates config (`~/.whoop/config.json`) and runs OAuth (`~/.whoop/token.json`)
- Full guide: `{baseDir}/references/setup-guide.md`

If config missing: `python3 {baseDir}/scripts/setup.py --init`, then ask user's language and `python3 {baseDir}/scripts/setup.py --set language=zh` (or `en`).
If token missing: `python3 {baseDir}/scripts/whoop_client.py auth`.
If deps missing: `bash {baseDir}/scripts/install.sh`.

Common commands

- Today's recovery: `python3 {baseDir}/scripts/whoop_client.py recovery --days 1`
- Last night's sleep: `python3 {baseDir}/scripts/whoop_client.py sleep --days 1`
- Recent workouts: `python3 {baseDir}/scripts/whoop_client.py workout --days 7`
- Weekly strain: `python3 {baseDir}/scripts/whoop_client.py cycle --days 7`
- Trends overview: `python3 {baseDir}/scripts/whoop_client.py trends --days 7`
- Single metric trend: `python3 {baseDir}/scripts/db.py trends --metric <name> --days N`
- Profile: `python3 {baseDir}/scripts/whoop_client.py profile`
- Body measurements: `python3 {baseDir}/scripts/whoop_client.py body`
- Force sync: `python3 {baseDir}/scripts/daily_sync.py --days 2`

Use `--json` for raw data when combining multiple queries. Use `--days N` to match user's time range ("this week" = 7, "this month" = 30).

Trend metrics: `recovery_score`, `hrv`, `resting_hr`, `spo2`, `skin_temp`, `strain`, `sleep_duration`, `sleep_efficiency`, `sleep_performance`, `respiratory_rate`

Settings

- Change setting: `python3 {baseDir}/scripts/setup.py --set <key>=<value>`
- Show config: `python3 {baseDir}/scripts/setup.py --show`
- Re-run wizard: `python3 {baseDir}/scripts/setup.py`

Keys: `language` (en/zh), `detail_level` (compact/detailed), `units` (metric/imperial), `push_recovery`, `push_sleep`, `push_workout`, `trend_comparison`, `training_advice` (bool), `webhook_port` (int)

Users may change settings in natural language (e.g. "switch to Chinese", "use detailed mode"). Map to `--set` accordingly.

Response interpretation

- Recovery 67%+ (green): train hard
- Recovery 34-66% (yellow): moderate day
- Recovery <34% (red): rest day
- Sleep performance <70%: sleep debt accumulating
- HRV trending down: possible overtraining
- Strain >18: overreaching territory

If `trend_comparison` on in config: compare today vs 7-day avg (e.g. "HRV 81ms, up from 7-day avg 61ms").
If `training_advice` on: add actionable training suggestions.

Webhook (optional)

The skill works on-demand by default. For real-time push notifications, set up webhooks — see `{baseDir}/references/setup-guide.md` § "Optional: Webhook Setup". A daily sync cron is recommended as safety net when webhooks are configured.

Notes

- Never fabricate health data. If a command returns empty or errors, say so.
- Never expose WHOOP_CLIENT_ID, WHOOP_CLIENT_SECRET, or token contents in output.
- Never delete DB files or config without explicit user confirmation.
- Confirm before changing user settings.
- Respect `language` and `detail_level` from config.
- If WHOOP API returns 429, the client auto-retries. Do not flood.

Troubleshooting

- `ModuleNotFoundError`: `bash {baseDir}/scripts/install.sh`
- `WHOOP_CLIENT_ID must be set`: check env vars
- `No refresh token`: `python3 {baseDir}/scripts/whoop_client.py auth`
- `401 Unauthorized`: re-authorize with `auth`
- `500 Server Error`: transient WHOOP-side issue, retry in a few minutes
- Empty results: widen `--days`; data may not be scored yet

References

- `{baseDir}/references/setup-guide.md` — New user onboarding + webhook setup
- `{baseDir}/references/api-reference.md` — WHOOP API v2 field documentation
- `{baseDir}/references/webhook-events.md` — Webhook event types and payload format
