# 💚 whoop-connect

OpenClaw skill for WHOOP health data — recovery, sleep, HRV, strain, workout tracking with trend analysis.

## Install

```bash
clawhub install whoop-connect
```

## Setup

1. Register at [developer.whoop.com](https://developer.whoop.com), create an app, get Client ID and Client Secret
2. Set environment variables:
   ```bash
   export WHOOP_CLIENT_ID="your_client_id"
   export WHOOP_CLIENT_SECRET="your_client_secret"
   ```
3. Use the skill — first run auto-creates config and handles OAuth

## What you can ask

- "How's my recovery today?"
- "How did I sleep last night?"
- "Show my workouts this week"
- "What's my HRV trend?"
- "Should I train hard today?"
- "Switch to Chinese" / "切换成中文"

## Features

- **Full WHOOP API v2** — recovery, sleep, workout, cycle, profile, body measurements
- **Local SQLite storage** — all data persisted in `~/.whoop/whoop.db`
- **Trend analysis** — 10 metrics with direction detection (improving/declining/stable)
- **Bilingual** — English and 中文
- **Smart interpretation** — not just numbers, actionable training advice
- **Real-time webhooks** — optional, for push notifications
- **Daily sync** — cron safety net for webhook reliability
- **Interactive setup** — config wizard with `--init` / `--set` / `--show`

## File structure

```
whoop-connect/
├── SKILL.md                    # OpenClaw skill definition
├── scripts/
│   ├── whoop_client.py         # API client (OAuth, pagination, auto-refresh)
│   ├── webhook_server.py       # Real-time event receiver
│   ├── db.py                   # SQLite storage + trend queries
│   ├── formatters.py           # Bilingual output formatting
│   ├── setup.py                # Config wizard
│   ├── daily_sync.py           # Cron safety net
│   └── install.sh              # Dependency installer
└── references/
    ├── setup-guide.md          # New user onboarding
    ├── api-reference.md        # WHOOP API v2 fields
    └── webhook-events.md       # Webhook event types
```

## License

MIT-0
