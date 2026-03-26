# Personal AI Journal & Goal Tracking System (via Claude Channel: Telegram + Notion MCP)

A complete template for building a Telegram-based personal journal, note-taking system, and daily goal tracker powered by Claude AI, Notion, and automated scheduling.

## What This Is

A production-tested system for:
- **Daily Goal-Setting** (8 AM): Calendar integration + task prioritization
- **Evening Reflection** (8 PM): Five guided questions for journaling and mood tracking
- **Notes & Daily Summary** (11:59 PM): Brain dump compilation + goal logging

All through Telegram, stored in Notion, powered by Claude with a customizable personality.

## Quick Start

1. Read **SETUP.md** for step-by-step instructions (~1-2 hours)
2. Follow **DAILY_ROUTINE_FRAMEWORK.md** to understand how it works
3. **Copy the Notion template databases** (see below)
4. Customize **memory/telegram_operating_manual.md** for your needs
5. Deploy using Claude Code or your automation tool of choice

## Notion Templates

Ready-to-use Notion database templates. Click the links below and select "Duplicate" to copy to your workspace:

- **[Daily Goals Database Template](https://www.notion.so/08eb69ce930783d48861812f05d1c540?v=31fb69ce93078377871b08b25c0a0e65&source=copy_link)** — Logs daily focus, gratitude, energy, and reflections
- **[Notes Database Template](https://www.notion.so/ba4b69ce930782de9932017f4b4376d4?v=d9fb69ce9307836a9e15088bbd61ff26&source=copy_link)** — Brain dump of daily notes and tasks

Once copied, use the database IDs in your `telegram_operating_manual.md` configuration.

## Key Features

✅ **Three Daily Routines** (8 AM, 8 PM, 11:59 PM)
✅ **Persistent Memory System** (survives across conversations)
✅ **Customizable AI Personality** (voice guide)
✅ **Notion Integration** (structured databases)
✅ **Google Calendar Sync** (daily planning)
✅ **Email Integration** (optional note distribution)
✅ **Mood & Pattern Tracking** (identify trends)
✅ **Template Repository** (ready to fork and customize)

## System Architecture

```
Telegram (User Interface)
    ↓
Claude AI (with custom personality & memory)
    ↓
Notion Databases (persistent storage)
    ↓
Google Calendar (daily events)
```

## Files

| File | Purpose |
|------|---------|
| SETUP.md | Complete setup walkthrough |
| DAILY_ROUTINE_FRAMEWORK.md | How the three daily routines work |
| NOTION_INTEGRATION.md | Notion database setup & schemas |
| memory/telegram_operating_manual.md | AI operating rules |
| memory/MEMORY_github.md | Memory system architecture |
| memory/voice_guide_template.md | Customize AI personality |
| memory/life_operating_system_template.md | Document your profile |

## The Three Routines

### 1. Morning Routine (8:00 AM, Weekdays)
- Pull today's calendar events
- Ask about your to-do list
- Help prioritize to ONE main task
- Check alignment with goals

### 2. Evening Reflection (8:00 PM, Daily)
Ask five sequential questions:
1. What did you do today?
2. What are you grateful for?
3. What energized you?
4. What drained you?
5. What insights did you discover?

Get back a synthesized reflection that weaves together themes and patterns.

### 3. Daily Goals + Notes (11:59 PM, Daily)
- Compile all notes from the day into one brain dump
- Log daily goals entry with highlight, gratitude, energy levels
- Create both in Notion, linked to your home area

## Customization

This is a **template**, not a fixed system. You can customize:

- **Questions** in evening reflection (adapt to your goals)
- **Schedule** (change times for your timezone/routine)
- **AI Personality** (use the included voice guide template)
- **Notion Structure** (add fields, create views, build analytics)
- **Integrations** (add Slack, email, webhook triggers, etc.)

## Requirements

- **Telegram**: Free account + bot setup (~5 min)
- **Claude Code**: Or direct API access
- **Notion**: Free account (pro features optional)
- **Google Calendar**: Any Google account
- **Automation**: CronCreate (built into Claude Code) or external scheduler

## Example Use Cases

- **Career Planning**: Track daily progress toward quarterly goals
- **Health & Fitness**: Log energy levels, mood, and activities
- **Creative Work**: Capture insights and build on them over time
- **Personal Development**: Identify patterns and refine goals
- **Mental Health**: Daily journaling + mood tracking in one place

## Privacy & Data

This template is designed for **personal use**. All data stays in:
- Your Notion workspace (you own it)
- Your Telegram account (no messages forwarded)
- Your Google Calendar (you control access)

No third-party storage or analytics.

## Getting Started

### 1. Clone or Fork This Repo

```bash
git clone https://github.com/[user]/personal-ai-journal
cd personal-ai-journal
```

### 2. Read the Setup Guide

Open `SETUP.md` and follow the phases:
1. Understand the framework
2. Set up Notion
3. Configure Telegram bot
4. Customize your system
5. Set up automation
6. Test everything
7. Refine and iterate

### 3. Deploy

Use Claude Code's CronCreate, Zapier, or a custom script to trigger the three routines at specific times.

### 4. Refine

Adjust questions, timing, and structure based on what works for you.

## Contributing

This is a template for personal use. If you:
- Find improvements, document them
- Create new features, test them thoroughly
- Discover bugs, fix them
- Build cool extensions, share the pattern

Feel free to extend and customize as needed.

## Support

Stuck? Check:
1. **SETUP.md** — Step-by-step troubleshooting
2. **NOTION_INTEGRATION.md** — Database setup issues
3. **DAILY_ROUTINE_FRAMEWORK.md** — Logic and flow questions
4. **memory/telegram_operating_manual.md** — Rules and configuration

## License

MIT — Use freely for personal or commercial projects.

## Acknowledgments

Built with Claude AI, Notion API, Telegram Bot API, and Google Calendar API.

---

**Ready to build?** Start with `SETUP.md` → 🚀
