# Complete Setup Guide

Step-by-step instructions for setting up your personal Telegram-based journal and goal-tracking system.

## Overview

This system combines:
- **Telegram**: Your interface for daily check-ins
- **Claude AI**: Your assistant with a customizable personality
- **Notion**: Your database for persistence and review
- **Google Calendar**: Integration for daily planning
- **Automation**: Scheduled routines (8 AM, 8 PM, 11:59 PM)

Total setup time: ~1-2 hours

---

## Prerequisites

- [ ] Telegram account
- [ ] Claude Code access (via claude.ai or API)
- [ ] Notion account (free tier works)
- [ ] Google Calendar (any Google account)
- [ ] Git (optional, for version control)

---

## Phase 1: Understand the Framework (15 min)

Read these files in order:

1. **DAILY_ROUTINE_FRAMEWORK.md** — What the three routines do
2. **NOTION_INTEGRATION.md** — How Notion databases work
3. **memory/telegram_operating_manual.md** — Detailed operating rules
4. **memory/MEMORY_github.md** — How the memory system works

---

## Phase 2: Set Up Notion (30 min)

### Step 2a: Create Databases

1. Go to notion.so
2. Create three new databases:

**Database 1: Daily Goals**
- Add properties:
  - Title (text) — for date YYYY-MM-DD
  - Highlight (text) — main task
  - Grateful (text) — gratitude
  - Energizing (text) — energy source
  - Draining (text) — energy drain
  - Journal (rich text) — full reflection
  - Home Link (relation) — link to home area

**Database 2: Notes**
- Add properties:
  - Note (text) — "Daily Notes — YYYY-MM-DD"
  - Content (rich text) — numbered list
  - Home Link (relation) — link to home area

**Database 3: Journal** (optional)
- Add properties:
  - Title (text) — date + summary
  - Content (rich text) — full entry
  - Mood (select) — 😊 / 😐 / 😞
  - Tags (multi-select) — themes

### Step 2b: Create a Home Area

1. Create a top-level page called "Home" or "Daily"
2. This becomes a hub for all your daily data
3. Link your three databases to this page

### Step 2c: Get Database IDs

For each database, get the ID from the URL:
```
notion.so/[DATABASE_ID_HERE]?v=abc123
```

Copy and save these IDs — you'll need them for automation.

---

## Phase 3: Set Up Telegram Bot (15 min)

### Step 3a: Create a Telegram Bot

1. Open Telegram
2. Search for @BotFather
3. Type `/newbot`
4. Follow prompts to create a bot
5. Copy your bot token (you'll need this)

### Step 3b: Configure Claude Code (if using)

1. In Claude Code settings, go to "Telegram"
2. Paste your bot token
3. Save configuration
4. Check that the bot is running

---

## Phase 4: Customize Your System (30 min)

### Step 4a: Edit telegram_operating_manual.md

Make a copy for your local use:

```yaml
- Timezone: [YOUR TIMEZONE, e.g., America/Chicago]
- Email: [YOUR EMAIL]
- Database IDs: [Paste your Notion database IDs here]
```

### Step 4b: Create a Voice Guide (Optional)

If you want a custom personality, create `voice_guide.md`:

```yaml
Name: [Your AI's name]
Personality: [Traits: warm, sarcastic, formal, casual, etc.]
Communication Style: [Examples of how they should write]
```

### Step 4c: Create your Life Operating System (Recommended)

Create a file documenting:
- Your goals (weekly, quarterly, annual)
- Your values and priorities
- Your decision-making framework
- Personal patterns you want to track
- Strengths and weaknesses

---

## Phase 5: Set Up Automation (30 min)

### Option A: Claude Code (Recommended)

Using Claude Code's CronCreate:

```
Routine 1 (8 AM, Weekdays)
- Pull Google Calendar
- Ask about daily to-do list
- Help prioritize to ONE task

Routine 2 (8 PM, Daily)
- Ask five reflection questions
- Log responses to Journal database
- Send closing reflection

Routine 3 (11:59 PM, Daily)
- Compile notes into Daily Notes page
- Update Daily Goals entry
- Send confirmation
```

### Option B: External Scheduler

Use Zapier, IFTTT, or similar:
1. Trigger: Time of day (8 AM, 8 PM, 11:59 PM)
2. Action: Send Telegram message + trigger API call
3. Then: Update Notion database

### Option C: Manual

Send daily prompts yourself at set times. Less magical, but still works.

---

## Phase 6: Test the System (30 min)

### Test 1: Morning Routine

1. At 8 AM (or now, for testing): Open Telegram
2. You should see your calendar for today
3. System asks: "What's on your to-do list?"
4. Type a few tasks
5. System prioritizes one as your highlight
6. Check that it saved to Daily Goals database ✓

### Test 2: Evening Reflection

1. At 8 PM (or now): System sends first question
2. Answer all five questions
3. System sends closing reflection
4. Check that entries saved to Journal database ✓

### Test 3: Daily Goals + Notes

1. Send a note during the day: "Buy milk"
2. System acknowledges: "📝 Note saved"
3. At 11:59 PM: System compiles notes to Daily Notes page ✓
4. System updates Daily Goals entry ✓

---

## Phase 7: Refine & Iterate (Ongoing)

### Weekly Review

Each Sunday:
1. Read your week of journal entries
2. Look for patterns (mood, energy, themes)
3. Adjust questions if needed
4. Update your goals if they've changed

### Monthly Review

Last day of month:
1. Read all journal entries
2. Identify major themes and growth areas
3. Update your "Permanent Summary"
4. Prune old notes

### Continuous Feedback

As you use the system, save observations:
- "I like it when..." → Update voice guide
- "I hate it when..." → Adjust operating manual
- "I forgot to..." → Add a reminder
- "This helped me realize..." → Save to memory

---

## Troubleshooting

### "Calendar isn't pulling"
- Check Google Calendar API is enabled
- Verify timezone is correct
- Check that bot has permission to read calendar

### "Notes aren't saving to Notion"
- Verify database IDs are correct
- Check that relation properties exist
- Ensure bot has write permission to Notion

### "Reflection questions aren't showing"
- Check automation schedule is set for your timezone
- Verify Telegram bot is running
- Test manual trigger first

### "I'm not getting notifications"
- Check Telegram notification settings
- Verify bot has permission to send messages
- Test by manually messaging the bot

---

## Next Steps

1. **Customize**: Edit voice guide, life operating system, questions
2. **Integrate**: Connect all three pieces (Telegram, Claude, Notion)
3. **Test**: Run through one full cycle (morning, evening, night)
4. **Refine**: Adjust based on what works for you
5. **Build**: Add more features as you get comfortable

---

## File Structure Reference

```
your-repo/
├── README.md                            ← Start here
├── SETUP.md                             ← This file
├── DAILY_ROUTINE_FRAMEWORK.md           ← How the routines work
├── NOTION_INTEGRATION.md                ← Notion setup & schemas
├── memory/
│   ├── MEMORY_github.md                 ← Memory system overview
│   ├── telegram_operating_manual_github.md ← Operating rules (sanitized)
│   ├── voice_guide_template.md          ← Custom personality (optional)
│   └── life_operating_system_template.md ← Your profile (optional)
├── scripts/
│   └── [Any automation scripts]
└── examples/
    └── [Example Notion pages]
```

---

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review the detailed docs (NOTION_INTEGRATION.md, etc.)
3. Read the memory system overview
4. Adjust your setup based on your use case

Good luck! 🚀
