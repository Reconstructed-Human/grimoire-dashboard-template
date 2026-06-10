# The Black Grimoire — Obsidian Command Interface

A dark, gold-accented dashboard for [Obsidian](https://obsidian.md/) that turns your vault into a mission control center. Built with [Dataview](https://github.com/blacksmithgu/obsidian-dataview) and vanilla JS — no extra plugins or CSS snippets required.

![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?logo=obsidian&logoColor=white)
![Dataview](https://img.shields.io/badge/Requires-Dataview-c9a44c)
![License](https://img.shields.io/badge/License-MIT-green)

<!-- Add your own screenshot here -->
<!-- ![Dashboard Preview](assets/preview.png) -->

---

## Features

- **Hero banner** with live clock, system status indicator, and custom title/seal
- **Mission Overview** — live note count, inbox queue, active projects, daily quote
- **Today's Priorities** — pulls open tasks from project notes, sorted by due date
- **Cycle Progress** — ring chart tracking any time-bound cycle (quarter, sprint, semester)
- **Domain cards** — 8-slot grid linking to your vault's top-level areas
- **Active Projects table** — status, progress bar, due dates, click-to-open
- **System Metrics rail** — gauge widgets for wins, deadlines, inbox depth
- **Weekly Review tracker** — last review date, open loop count
- **Quick Launch buttons** — 3-slot shortcut bar
- **Optional Creative Operation panel** — featured project with progress tracking
- **Fully self-contained** — all CSS is injected inline, no snippet files needed
- **Responsive** — adapts from wide desktop to narrow mobile

## Requirements

| Requirement | Details |
|---|---|
| [Obsidian](https://obsidian.md/) | v1.4+ recommended |
| [Dataview plugin](https://github.com/blacksmithgu/obsidian-dataview) | **DataviewJS must be enabled** in Dataview settings |

No other plugins, CSS snippets, or themes are required.

## Quick Start

1. **Download** `THE BLACK GRIMOIRE.md` from this repo
2. **Drop it** anywhere in your Obsidian vault
3. **Open the file** in Obsidian and switch to Reading View
4. **Edit the CONFIG block** at the top of the dataviewjs code block (lines 17-98) to match your vault

That's it. The dashboard renders immediately.

## Configuration

Everything you need to customize lives in the `CONFIG` section at the top of the code block. You never need to touch the engine code below it.

### Core Settings

```js
const DASH_TITLE    = 'THE BLACK GRIMOIRE';   // Main title
const DASH_SUBTITLE = 'Command Interface';     // Subtitle text
const SEAL_ICON     = '✶';                     // Icon in the seal circle
```

### Cycle Tracker (Quarter / Sprint / Semester)

```js
const CYCLE = {
  label: 'Q3 2026',
  start: '2026-07-01',
  end:   '2026-09-30',
  creditsDone: 0,       // milestones completed
  creditsTotal: 10,     // total milestones
};
```

### Domains

Edit the `DOMAINS` array to match your vault's folder structure. Each domain becomes a card in the grid.

```js
const DOMAINS = [
  { ico:'📥', name:'Inbox',    desc:'Capture & Triage', dot:'amber', folder:'00 - Inbox', file:'00 - Inbox/Inbox' },
  { ico:'💼', name:'Work',     desc:'Tasks & Deliverables', dot:'green', folder:'Work', file:'Work/Work Hub' },
  // ... add, remove, or reorder as needed
];
```

**Dot colors:** `green`, `cyan`, `amber`, `red`, `purple`, `muted`

### Project Tracking

The dashboard scans for project notes that have `dashboard: true` in their frontmatter:

```yaml
---
dashboard: true
status: working        # not-started | working | completed | on-hold
deadline: 2026-08-15
---
```

Set the folders to scan:

```js
const PROJECT_FOLDERS = '"Projects"';
// Multiple folders: '"Work/Projects" OR "Personal/Projects"'
```

### Optional Features

| Setting | Default | What it does |
|---|---|---|
| `QUOTES_FILE` | `null` | Path to a markdown file with bullet-list quotes (`- "Quote" — Author`) |
| `AI_LOG_FOLDER` | `null` | Folder of AI session logs to count in Mission Overview |
| `DEGREE_NOTE` | `null` | Note with `creditsDone`/`creditsTotal` frontmatter for live cycle tracking |
| `CREATIVE_OP_ENABLED` | `false` | Replaces "Recent Activity" with a featured project panel |
| `WEEKLY_REVIEW_FOLDER` | `'Weekly Reviews'` | Folder with dated review notes |

### Quick Launch

```js
const QUICK_LAUNCH = [
  { ico:'⚡', label:'Quick Capture', file:'00 - Inbox/Quick Capture' },
  { ico:'📦', label:'Archive',       file:'Archive/Archive Hub' },
  { ico:'🔬', label:'Research',      file:'Research/Research Hub' },
];
```

## Folder Structure Example

The dashboard works with any folder structure. Here's one example:

```
My Vault/
├── 00 - Inbox/
│   ├── Inbox.md            ← hub file
│   └── Quick Capture.md
├── Work/
│   ├── Work Hub.md
│   └── ...
├── Projects/
│   ├── Projects Hub.md
│   ├── Project Alpha.md    ← dashboard: true
│   └── Project Beta.md     ← dashboard: true
├── Weekly Reviews/
│   ├── Weekly Reviews Hub.md
│   └── 2026-06-08.md
└── THE BLACK GRIMOIRE.md   ← this dashboard
```

## Customization Tips

- **Change the color scheme:** Edit the CSS variables at the top of the `CSS` string (line ~107). All colors flow from `--gc-gold`, `--gc-cyan`, `--gc-green`, etc.
- **Add/remove domains:** Just edit the `DOMAINS` array. The grid auto-adjusts.
- **Hide panels you don't need:** Set optional features to `null` or `false` in the config.
- **Works with any theme:** The dashboard forces its own dark background and colors, so it looks the same regardless of your Obsidian theme.

## Troubleshooting

| Issue | Fix |
|---|---|
| Blank page | Make sure DataviewJS is enabled: Settings → Dataview → Enable JavaScript Queries |
| Error message in note | Check the browser console (Ctrl+Shift+I) for details. Usually a folder path typo in CONFIG. |
| Dashboard looks cramped | Switch to Reading View. The dashboard forces full-width, but Source View can fight it. |
| Projects not showing | Ensure project notes have `dashboard: true` in frontmatter and are in a folder listed in `PROJECT_FOLDERS` |

## License

MIT — use it, fork it, share it.

---

*Built by [Reconstructed Human](https://github.com/Reconstructed-Human)*
