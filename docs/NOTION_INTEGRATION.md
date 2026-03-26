# Notion Integration Examples

How to set up and integrate Notion databases with your Telegram daily routine system.

## Database Schema

### 1. Daily Goals Database

**Purpose**: Log daily focus, gratitude, energy, and journal entries

**Fields**:

| Field | Type | Notes |
|-------|------|-------|
| Title | Text | Date (YYYY-MM-DD) |
| Highlight | Text | Main task from morning |
| Grateful | Text | What you're grateful for |
| Energizing | Text | What energized you |
| Draining | Text | What drained you |
| Journal | Rich Text | Combine Q1 (what you did) + Q5 (insights) |
| Home Link | Relation | Link to your "Home/Daily" area |
| Date | Date | Today's date |
| Mood | Select | Optional: Infer from journal (😊 / 😐 / 😞) |

**Example Entry**:

```
Title: 2024-03-26
Highlight: Complete project proposal
Grateful: Support from team
Energizing: Deep focus work
Draining: Too many meetings
Journal: Finished proposal draft after 4 hours of deep work.
         Realized I work best with uninterrupted blocks.
```

---

### 2. Notes Database

**Purpose**: Daily brain dump of all notes collected throughout the day

**Fields**:

| Field | Type | Notes |
|-------|------|-------|
| Title | Text | "Daily Notes — [YYYY-MM-DD]" |
| Content | Rich Text | Numbered list of all notes |
| Home Link | Relation | Link to "Home/Daily" area |
| Date | Date | Today's date |
| Note Type | Select | Quick Note / Web Clip / Task |
| Archived | Checkbox | Mark when processed |

**Example Entry**:

```
Title: Daily Notes — 2024-03-26

1. Buy groceries (milk, eggs, bread)
2. Call dentist for appointment
3. Read article: https://example.com/ai-trends
4. Follow up with Jane on proposal feedback
5. Schedule weekly 1:1 with team
```

---

### 3. Journal Database (Optional)

**Purpose**: Long-form reflection entries that can be searched and analyzed

**Fields**:

| Field | Type | Notes |
|-------|------|-------|
| Title | Text | Date + Summary |
| Content | Rich Text | Full journal entry |
| Date | Date | Date of entry |
| Mood | Select | Inferred mood |
| Tags | Multi-Select | Themes (gratitude, growth, struggle, etc.) |
| Week | Rollup | What week is this in |

**Example Entry**:

```
Title: 2024-03-26 — Proposal breakthrough
Content:
Finished the proposal draft today. Realized I was overthinking the
early sections. Once I just started writing, it flowed. This reminds me
of my pattern: action > perfection. Get it out, then refine.

Most energizing moment was when Jane gave me specific feedback — it
felt collaborative rather than critical.

Drained by the 5+ interruptions during my deep work block. Need to set
firmer boundaries or find a quiet space.

Growing: Learning to ask for specific feedback rather than general.
```

---

## Setup Instructions

### Step 1: Create Databases

1. Open Notion
2. Create three new databases:
   - "Daily Goals Database"
   - "Notes Database"
   - "Journal Database" (optional)

### Step 2: Configure Fields

For each database, add the fields listed above. Set property types:
- Text → Text
- Rich Text → Text or Rich Text
- Date → Date
- Relation → Link to a "Home/Daily" area
- Select → Create options (e.g., Mood: 😊 😐 😞)
- Multi-Select → Create tags

### Step 3: Create Templates (Optional)

In each database, create a template page to pre-populate fields:

**Daily Goals Template**:
```
Title: [Auto-populate with today's date]
Home Link: [Link to your Home area]
Date: [Today]
Highlight: [Ask for main task]
Grateful: [From evening Q2]
Energizing: [From evening Q3]
Draining: [From evening Q4]
Journal: [Q1 + Q5]
```

### Step 4: Connect to AI

Get the database/data source IDs from Notion:
1. Open database
2. Copy the ID from the URL: `notion.so/[DATABASE_ID]`
3. Use this ID in your AI integration

### Step 5: Set Up Automation

Use Claude Code's built-in CronCreate or similar tool to trigger updates at:
- 8:00 AM → Morning routine
- 8:00 PM → Evening reflection
- 11:59 PM → Daily goals + notes

---

## API Examples

### Example: Creating a Daily Goals Entry

```python
# Pseudo-code for creating a Notion page
create_page(
    database_id="your-daily-goals-db-id",
    properties={
        "Title": "2024-03-26",
        "Highlight": "Complete project proposal",
        "Grateful": "Team support",
        "Energizing": "Deep focus work",
        "Draining": "Too many meetings",
        "Journal": "Finished proposal after 4 hours...",
        "Date": "2024-03-26",
        "Home Link": ["url-to-your-home-area"]
    }
)
```

### Example: Creating a Daily Notes Entry

```python
create_page(
    database_id="your-notes-db-id",
    properties={
        "Title": "Daily Notes — 2024-03-26",
        "Content": "1. Groceries\n2. Call dentist\n3. Read article...",
        "Date": "2024-03-26",
        "Home Link": ["url-to-your-home-area"]
    }
)
```

### Example: Updating an Existing Entry

```python
# Check if page exists for today
existing = query_database(
    database_id="your-daily-goals-db-id",
    filter="Title = '2024-03-26'"
)

if existing:
    # Update existing page
    update_page(
        page_id=existing[0].id,
        properties={
            "Grateful": "New gratitude",
            "Energizing": "New energy",
        }
    )
else:
    # Create new page
    create_page(...)
```

---

## Relations & Rollups

### Link to Home Area

Create a "Home" or "Daily" area in Notion (a top-level page), then add a relation property to each database:

```
Daily Goals Database
├── Relation: "Home Link" → Points to your Home area
├── Rollup: "Week" → Aggregate by week
└── Filter: Show only recent entries

Notes Database
├── Relation: "Home Link" → Points to your Home area
└── Sort: By date descending
```

This makes it easy to see all your daily data in one place.

### Mood Tracking (Optional)

Add a formula property to calculate mood:

```
Mood = IF(
    contains(Journal, "grateful") OR contains(Journal, "amazing"),
    "😊",
    IF(contains(Journal, "drained") OR contains(Journal, "struggling"),
       "😞",
       "😐"
    )
)
```

---

## Views & Filtering

### Daily Goals Views

**Calendar View**: See your daily entries on a calendar
- Group by: Date
- Show: Highlight + Grateful

**Table View**: See all goals in a spreadsheet
- Sort: Date descending
- Filter: Last 30 days

**Board View**: Kanban-style with Mood
- Group by: Mood
- Show: Date, Highlight, Journal

### Notes Views

**List View**: Simple list of today's notes
- Filter: Today's date
- Sort: Creation order

**Table View**: All notes searchable
- Filter: Last 7 days
- Search: By note content

---

## Integration Checklist

- [ ] Create Daily Goals database
- [ ] Create Notes database
- [ ] Create Journal database (optional)
- [ ] Add all required fields
- [ ] Create templates
- [ ] Get database IDs
- [ ] Link to Home area
- [ ] Set up daily automation
- [ ] Test morning routine (8 AM)
- [ ] Test evening reflection (8 PM)
- [ ] Test daily goals + notes (11:59 PM)
- [ ] Customize fields/questions as needed

---

See `SETUP.md` for full setup walkthrough.
