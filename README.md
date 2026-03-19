# 💚 whoop-connect

Query and analyze WHOOP wearable data with your AI agent — recovery, sleep, HRV, strain, workouts, and trends, all stored locally.

[English](#install) | [中文](#安装)

---

## Install

```bash
clawhub install whoop-connect
```

## Setup

1. Go to [developer.whoop.com](https://developer.whoop.com) — sign in, create an app, get your Client ID and Client Secret
2. Set environment variables:
   ```bash
   export WHOOP_CLIENT_ID="your_client_id"
   export WHOOP_CLIENT_SECRET="your_client_secret"
   ```
3. Start using it — first run handles config and OAuth automatically

## What you can ask

- "How's my recovery today?"
- "How did I sleep last night?"
- "Show my workouts this week"
- "What's my HRV trend?"
- "Should I train hard today?"
- "Switch to Chinese" / "切换成中文"

## Features

- **Full WHOOP API v2** — recovery, sleep, workout, cycle, profile, body measurements
- **Local SQLite storage** — `~/.whoop/whoop.db`, your data stays on your machine
- **Trend analysis** — 10 metrics with statistical trend detection
- **Bilingual** — English and 中文, switchable anytime
- **Smart interpretation** — actionable training advice, not just numbers
- **Real-time webhooks** — optional push notifications when data is ready
- **Daily sync** — cron safety net for webhook reliability
- **Zero-config start** — auto-setup on first use

## File structure

```
whoop-connect/
├── SKILL.md                    # OpenClaw skill definition
├── scripts/
│   ├── whoop_client.py         # API client (OAuth, pagination, auto-refresh)
│   ├── webhook_server.py       # Real-time event receiver
│   ├── db.py                   # SQLite storage + trend queries
│   ├── formatters.py           # Bilingual output formatting
│   ├── setup.py                # Config wizard (--init / --set / --show)
│   ├── daily_sync.py           # Cron safety net
│   └── install.sh              # Dependency installer
└── references/
    ├── setup-guide.md          # New user onboarding + webhook setup
    ├── api-reference.md        # WHOOP API v2 fields
    └── webhook-events.md       # Webhook event types
```

## License

MIT-0

---

# 💚 whoop-connect 中文说明

用 AI agent 查询和分析你的 WHOOP 数据 — 恢复、睡眠、HRV、Strain、运动，全部本地存储。

## 安装

```bash
clawhub install whoop-connect
```

## 配置

1. 前往 [developer.whoop.com](https://developer.whoop.com)，登录并创建应用，获取 Client ID 和 Client Secret
2. 设置环境变量：
   ```bash
   export WHOOP_CLIENT_ID="你的_client_id"
   export WHOOP_CLIENT_SECRET="你的_client_secret"
   ```
3. 直接使用 — 首次运行自动完成配置和授权

## 你可以这样问

- "今天恢复怎么样？"
- "昨晚睡得好吗？"
- "这周有什么运动？"
- "HRV 趋势如何？"
- "今天适合高强度训练吗？"
- "切换成英文" / "Switch to English"

## 功能特点

- **完整 WHOOP API v2** — 恢复、睡眠、运动、日周期、个人资料、身体数据
- **本地 SQLite 存储** — 数据保存在 `~/.whoop/whoop.db`，不上传任何地方
- **趋势分析** — 10 项指标，自动检测上升/下降/稳定趋势
- **中英双语** — 随时切换
- **智能解读** — 不只是数字，给出可执行的训练建议
- **实时 Webhook** — 可选，数据就绪时主动推送
- **每日同步** — 定时兜底，确保数据完整
- **零配置启动** — 首次使用自动引导设置
