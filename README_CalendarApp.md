# Calendar & Reminder App

> CLI-based calendar and reminder manager with persistent JSON storage and date validation.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat)

---

## Overview

A terminal-based personal organizer that displays a monthly calendar and manages date-tagged reminders. Unlike most CLI apps that lose data when closed, this one persists all reminders to a local JSON file — so your data survives between sessions. Built with a focus on modularity, input validation, and clean UX within the constraints of a command-line interface.

---

## Features

- **Monthly calendar view** — renders any month/year with linked reminder dates highlighted
- **Persistent storage** — reminders saved to `reminders.json`, loaded automatically on start
- **Date validation** — all date inputs are parsed and validated before use; no silent failures
- **Today's reminders** — shown automatically on launch
- **Full CRUD** — add, view, delete reminders by date
- **View all** — sorted chronologically, with a `← today` marker on the current date
- **Clean-up on delete** — empty date keys are removed to keep the JSON tidy
- **Zero dependencies** — Python stdlib only (`calendar`, `json`, `os`, `datetime`)

---

## Tech Stack

| Layer       | Technology              |
|-------------|-------------------------|
| Language    | Python 3.10+            |
| Storage     | JSON flat file          |
| Date logic  | `datetime`, `calendar`  |
| I/O         | `input()` / `print()`   |

---

## Getting Started

```bash
git clone https://github.com/yourusername/calendar-reminder
cd calendar-reminder
python calendar_reminder.py
```

**Requirements:** Python 3.10+. No pip installs needed.

Reminders are saved to `reminders.json` in the same directory — include this in `.gitignore` if the repo is public.

---

## Example Usage

```
  ══════════════════════════════
    Calendar & Reminder App
  ══════════════════════════════

      March 2026
Mo Tu We Th Fr Sa Su
                    1
 2  3  4  5  6  7  8
 9 10 11 12 13 14 15
16 17 18 19 20 21 22
23 24 25 26 27 28 29
30 31

  ── Today's Reminders (31-03-2026) ──
    1. Submit project report

  ┌──────────────────────────────┐
  │  1. View Month Calendar      │
  │  2. Add Reminder             │
  │  3. View Reminders for Date  │
  │  4. View All Reminders       │
  │  5. Delete a Reminder        │
  │  6. Exit                     │
  └──────────────────────────────┘

  Choice (1-6): 2

  Enter date (DD-MM-YYYY): 05-04-2026
  Reminder text: Team standup call
  ✓ Reminder added for 05-04-2026.
```

---

## Project Structure

```
calendar-reminder/
├── calendar_reminder.py   # Main application
├── reminders.json         # Auto-generated on first run (gitignore this)
└── README.md
```

---

## Engineering Highlights

**Separation of concerns**
The app is split into clearly named function groups: persistence (`load_reminders`, `save_reminders`), validation (`parse_date`, `prompt_date`), calendar display (`show_calendar`, `view_month`), and CRUD (`add_reminder`, `view_reminders`, `delete_reminder`). Each does one thing.

**Validation before mutation**
`prompt_date()` validates user input with `datetime.strptime()` before it ever touches the reminders dict. This prevents malformed keys in the JSON file, which would be invisible until they cause a parse failure later.

**ACTIONS dispatch table**
The menu handler uses a dict-based dispatch table instead of a long `if/elif` chain:

```python
ACTIONS = {
    '1': view_month,
    '2': add_reminder,
    ...
}
action = ACTIONS.get(choice)
if action: action(reminders)
```

Adding a new menu item is now a one-line change instead of editing a conditional block.

**Atomic saves**
`save_reminders()` is called immediately after every mutation (add, delete). There's no "save on exit" risk — even a force-quit won't lose the last action.

**JSON key hygiene**
When a reminder is deleted and the list for that date becomes empty, the key is removed from the dict entirely. This keeps the JSON file clean and prevents accumulation of `"12-01-2026": []` ghost entries over time.

---

## Roadmap

- [ ] Recurring reminders (daily, weekly)
- [ ] Search reminders by keyword
- [ ] Export to `.ics` (iCalendar format)
- [ ] Colored terminal output with `colorama`
- [ ] Flask web interface
