# Memory Index

A persistent, file-based memory system that persists across Claude conversations. This system organizes context into discrete types so that important information (user profile, behavioral guidance, current projects) is always available without wasting tokens in every conversation.

## System & Processes
- [telegram_operating_manual.md](telegram_operating_manual.md) — Complete operating system for Telegram-based journal, notes, daily routines, and goal tracking
- [voice_guide.md](voice_guide.md) — Communication style guide (optional custom personality for your AI)

## Behavioral Guidance
- [feedback_*.md](feedback_example.md) — Rules and patterns for how the AI should behave (e.g., "auto-save insights to memory", "no markdown in emails")

## User Profile & Framework
- [life_operating_system.md](life_operating_system.md) — Comprehensive personal profile: values, strengths/weaknesses, decision framework, career fit requirements
- [current_state.md](current_state.md) — Rolling state: emotional state, active projects, open questions (prune monthly)

---

## Memory Architecture

### Types

1. **User**: Information about you (role, preferences, knowledge, communication style)
2. **Feedback**: Guidance on how to interact with you (what works, what to avoid)
3. **Project**: Current work, goals, initiatives, deadlines
4. **Reference**: Pointers to external systems (Linear, Slack, Notion)

### Loading

- `MEMORY.md` (this file): Always loaded at conversation start
- Individual memory files: Loaded on-demand by the AI
- **Why**: Efficient token usage — index is small, full files only loaded when relevant

### Updating

- When you share important info, the AI saves it to appropriate memory files
- Use explicit commands: "remember this" or "save to memory"
- Or set up feedback: "from now on, auto-save [X]"

### Pruning

- Monthly: trim `current_state.md` to remove stale information
- Quarterly: review and consolidate memory files
- Annually: archive old project/reference files

---

## Getting Started

1. **Customize `telegram_operating_manual.md`** with your timezone, email, Notion IDs
2. **Create `voice_guide.md`** if you want a custom personality (optional)
3. **Build `life_operating_system.md`** with your profile (optional but recommended for context)
4. **Set up feedback files** as you work with the AI (what works, what doesn't)

See `SETUP.md` for detailed instructions.
