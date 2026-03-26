# Daily Routine Framework

A three-point daily routine that integrates Telegram, scheduled automation, and Notion databases for reflection, planning, and tracking.

## Overview

The system runs three automated routines at specific times:

```
8:00 AM  → Morning Routine (Weekdays)
8:00 PM  → Evening Reflection (Daily)
11:59 PM → Daily Goals + Notes Compilation (Daily)
```

Each routine integrates with your Notion databases and uses Telegram as the interface.

---

## 1. Morning Routine (8:00 AM, Weekdays)

**Purpose**: Set intention for the day, prioritize focus, align with goals

**Steps**:
1. Pull today's calendar events from Google Calendar
2. Display events in Telegram clearly
3. Ask: "What's on your to-do list for today?"
4. Wait for user response
5. Help user prioritize to **ONE main task** (the highlight)
6. Check against user's goals (weekly/quarterly/annual)
7. Flag any misalignment and ask if they want to reconsider

**Output**:
- Telegram message with calendar and prioritized task
- (Optional) Save to Notion Daily Goals database

**Timing**: Weekdays only, 8:00 AM [your timezone]

---

## 2. Evening Reflection (8:00 PM, Daily)

**Purpose**: Process the day, identify patterns, log emotional state

**Steps**:
1. Ask Question 1: "What did you do today?"
   - Wait for full response
2. Ask Question 2: "What are you grateful for?"
   - Wait for full response
3. Ask Question 3: "What energized you?"
   - Wait for full response
4. Ask Question 4: "What drained you?"
   - Wait for full response
5. Ask Question 5: "What insights did you discover today?"
   - Wait for full response
6. Synthesize a brief closing reflection (3-5 sentences)
   - Weave together themes from answers
   - Connect to recent patterns/mood history
   - End with one thoughtful question for overnight reflection

**Output**:
- Log all five responses as journal entries
- Save reflection to memory
- (Optional) Extract mood data and save to mood tracker

**Timing**: Daily, 8:00 PM [your timezone]

---

## 3. Daily Goals + Notes Compilation (11:59 PM, Daily)

**Purpose**: Log the day's goals and compile all notes into a single daily entry

### Part A: Notes Compilation

- Throughout the day, user sends notes via Telegram
- System acknowledges each with: "📝 Note saved."
- At 11:59 PM, compile all notes collected
- Create or update "Daily Notes — [YYYY-MM-DD]" in Notes Database
- Format as: clean numbered list
- Link to "Home" or "Daily" area in Notion

### Part B: Daily Goals Entry

- Create or update entry for today's date (YYYY-MM-DD)
- Fields to populate:
  - **Highlight**: Main task from morning routine
  - **Grateful**: Response to evening Q2
  - **Energizing**: Response to evening Q3
  - **Draining**: Response to evening Q4
  - **Journal**: Combine Q1 (what you did) + Q5 (insights)
- Link to "Home" or "Daily" area in Notion

**Output**:
- Daily Notes page in Notion
- Daily Goals entry in Notion
- Confirmation message in Telegram

**Timing**: Daily, 11:59 PM [your timezone]

---

## Implementation Guide

### Automation

Use a job scheduler (e.g., `CronCreate` in Claude Code, or external tools like Zapier):

```
0 8 * * 1-5  → Morning Routine
0 20 * * *   → Evening Reflection
59 23 * * *  → Daily Goals + Notes
```

### Notion Setup

Create three databases:

1. **Daily Goals Database**
   - Title: Today's date (YYYY-MM-DD)
   - Highlight (text)
   - Grateful (text)
   - Energizing (text)
   - Draining (text)
   - Journal (text/rich text)
   - Link to Areas/Home

2. **Notes Database**
   - Title: "Daily Notes — [YYYY-MM-DD]"
   - Content: numbered list
   - Link to Areas/Home

3. **Journal Database** (optional)
   - Store full reflection entries
   - Tag with date and mood
   - Search and review patterns

### Telegram Setup

Configure your AI to:
- Respond to scheduled prompts at set times
- Parse user responses and format for Notion
- Acknowledge notes with emoji
- Send confirmation messages

---

## Customization

### Questions

Edit the evening reflection questions to match your values:

- "What challenged you today?"
- "What progress did you make on [goal]?"
- "Who did you connect with?"
- "What did you learn?"

### Timing

Adjust the schedule to fit your timezone and routine:

- Earlier morning (6 AM) for early risers
- Later evening (9 PM) for night owls
- Different days for weekends vs. weekdays

### Output Format

Customize how data is saved to Notion:

- Email a daily summary instead
- Post to a Slack channel
- Generate a weekly digest
- Create a habit tracker from notes

---

## Tips for Success

1. **Consistency**: Run at the same time every day for habit formation
2. **Brevity**: Keep responses short (1-3 sentences) for sustainability
3. **Honesty**: Answer reflections truthfully — this is for you, not anyone else
4. **Review**: Read weekly/monthly summaries to spot patterns
5. **Iterate**: Change questions or timing based on what works

---

## Example Flow

```
8:00 AM
User receives: Calendar events + "What's on your to-do list?"
User responds: "emails, proposal, call with Jane"
System: "Your main task: Proposal. Does that align with your goals?"
User: "yes"
System: Saved to Daily Goals database ✓

8:00 PM
System: "Q1: What did you do today?"
User: "finished the proposal draft, emailed with 5 people"
System: "Q2: What are you grateful for?"
User: "that Jane gave me good feedback"
[...continues through Q5...]
System: [Sends closing reflection with insights]

11:59 PM
System: Compiles day's notes and creates "Daily Notes — 2024-03-26"
System: Updates "Daily Goals — 2024-03-26" with all data
System: Sends confirmation to Telegram ✓
```

---

See `SETUP.md` for detailed implementation steps.
