# WorkTracker

A small macOS app that measures **how much you're actually working** — not how long your laptop was on.

![WorkTracker dashboard](screenshots/dashboard-native.png)

> Apple Silicon (M1–M4) · macOS 11+ · everything stays on your Mac

---

## Install

### Option A — direct download (no Homebrew needed)

1. Download **[WorkTracker.dmg](../../releases/latest)** from the latest release
2. Open it and drag **WorkTracker** into **Applications**
3. Run this once in Terminal, then open the app normally:

```bash
xattr -cr /Applications/WorkTracker.app
```

> **Why step 3?** The app isn't notarized by Apple (it's a personal project, not
> a paid developer account), so macOS quarantines it and refuses to open it
> until that flag is cleared. Skip it and you'll get a scary warning — the app
> is fine, it's just unsigned.

**Updates are automatic from here on.** When a new version ships, an
**⬆︎ Update to vX.Y.Z** button appears in the app — one click downloads and
installs it, then relaunches. No re-downloading, no Terminal, no Gatekeeper
prompt (updates the app fetches itself aren't quarantined).

### Option B — Homebrew (recommended: one-command updates)

```bash
brew tap alontzukerman/worktracker
brew trust --cask alontzukerman/worktracker/worktracker
brew install --cask worktracker
xattr -cr /Applications/WorkTracker.app
```

Then every future update is just:

```bash
brew upgrade --cask worktracker
```

---

## What it does

**Tracks real work, automatically.** Every 15s it asks macOS how long since your
last input. Actively using the machine counts; idle past 2 minutes doesn't. No
keylogging — it never sees *what* you type.

**Counts meetings as work.** Log a meeting and it counts even though you weren't
typing. Time spent working *during* a meeting is never double-counted.

**Asks about the time you were away.** Step away for a while and a small card
drops under the menu-bar icon when you get back: one tap files it as **Meeting ·
Gym · Food · Poop**, with an optional title and the measured times ready to trim.
A meeting logged this way counts toward the day, so the hour you spent in a room
finally shows up. The card never takes focus, so it can't eat the keystroke you
came back to. Closing the lid counts too — a Mac that sleeps through a meeting is
offered the gap on wake. Set which gaps are worth asking about in Settings,
anywhere from 5 minutes to 4 hours, or switch it off entirely.

**Pause when you're not working.** Watching something on the commute? Hit
**Pause** at the foot of the sidebar or on the menu-bar card, and pick **30 min · 1 hour · until tomorrow ·
until I resume**. Everything but the last auto-resumes when it expires, so a
forgotten pause can't swallow your day.

**Log life, too.** Gym and food are tracked and charted, but never counted as work.

**Knows which days are yours.** Pick your working days in Settings — Sun–Thu,
Mon–Fri, a four-day week, whatever you actually work — and only those days count
toward your average. A day under an hour doesn't count either, so vacation, sick
days and holidays drop out on their own with nothing to mark.

**Fix a day after the fact.** Forgot to pause on a day off, or only worked half
of it? Pick the day and tap **Mark day**: **Full day**, **Half day** or **Not
worked**. A half day counts as half a day — four hours on it reads as on pace —
and a day you weren't working drops out of your averages. Its hours still show
in every total; a mark only changes how the day is averaged.

---

## The dashboard

- **Daily goal dial** — pick a target (2–14h) and see how far along the day is
  at a glance
- **Today · Yesterday · Last 7 days · Last 30 days · All time**, plus any
  custom date range
- **Pace** — how much is left today, and what time you'll reach the goal at this rate
- **Live session** — how long this stretch of work has been going, and in which app
- Activity **by hour, by day or by month**, as **bars or a heatmap**, with
  anything you logged drawn as bands behind today's hours
- Your top apps and your logged events in a full-height side panel — hide it
  from the toolbar when you want the chart wider
- **Snapshot** — export a shareable card of whatever range you're looking at (below)
- Remembers its size and position between launches

### Laid out like a Mac app

A floating sidebar runs the full height of the window, with the window controls
inside it: the dashboard, Stats, the Throne Room and settings, today's progress ring at
the top and the pause button at the foot — on every screen. The content sits
between it and a side panel that runs flush to the edge, like Apple Music's, and
the toolbar's buttons float over the content the way Finder's do, with no title
bar at all. Make the window narrower and the content gives up room first, then
the side panel, and then it stops — nothing ever reflows into a cramped layout.

### Settings, with room to breathe

Settings is a screen, shaped like System Settings — General, Tracking and
Appearance in the sidebar, each opening with its own header card, and back /
forward in the toolbar. Every control has room for a line saying what it actually
does, the break-detection range labels every stop on its scale, and the palettes
are named instead of being six anonymous swatches.

![Settings](screenshots/settings-screen.png)

### Bars or heatmap

Flip any chart between plain bars and a heatmap from a toggle in its header. A
single day becomes a 10-minute grid; a multi-day range a **day-by-hour** matrix
that shows *when* you actually work; all time a calendar. It fills the panel at
any window size and remembers which you prefer.

**Meetings are drawn hollow**, stacked on your focused time, so you can see when
they happened and the chart always adds up to the total above it.

![The dashboard as a day-by-hour heatmap](screenshots/dashboard-heatmap.png)

### Stats

The dashboard tells you how much you worked. **Stats** tells you how: when you
usually start and finish, which weekdays run heaviest, how much of your time
lands in long deep-work blocks versus five-minute fragments, how often you hop
between apps, and how each week tracks against your goal. A Records panel keeps
your bests — longest day, best week, longest session, earliest start, goal
streaks — and every number follows the same range picker as the dashboard, with
a chip comparing it to the period before.

It reads the same numbers the dashboard does, so the two never disagree, and it
only ever reads: nothing on the screen can change your data. Minute-level detail
(sessions, start times, switching) covers the last 100 days; past that, totals
and trends still reach back to your first day.

![The Stats screen](screenshots/stats-screen.png)

### From the menu bar

A deliberately minimal card: today's total, progress toward the goal, the
focused / meetings split, and a **Pause** / **Resume** button. Log event and quit
live in the tray's right-click menu; `⌥⌘P` pauses and `⌥⌘N` logs an event from anywhere.

<img src="screenshots/menubar-card.png" width="346" alt="The menu-bar card" />

### When you get back

Away past your threshold and this is waiting under the menu-bar icon. The times
are what the tracker measured, editable before you commit them, and the range
that triggers it is yours to set.

<img src="screenshots/welcome-back.png" width="346" alt="The welcome-back card" />

### Themes

**Light, dark, or follow the system** — and twelve palettes (Synthwave, Tide, Grape, Lava, Lemonade and Noir are new) that retint the entire
app, including exported snapshots. Amber is the default. Light mode is derived
from whichever palette you pick, so each one keeps its own character rather than
collapsing to the same white.

| Amber · light | Pride · dark | Espresso · dark |
|---|---|---|
| ![Amber in light mode](screenshots/dashboard-light-amber.png) | ![Pride](screenshots/dashboard-pride.png) | ![Espresso](screenshots/dashboard-espresso.png) |

### Snapshot

Export a shareable card of the range on screen — working hours, how much of them
was focused time and how much was meetings, how it compares to your all-time
average, the chart and your top apps. A single day shows its hours; a span leads
with the total and the average working day behind it.
Captured at 2× and saved wherever you like.

<img src="screenshots/day-snapshot.png" width="400" alt="An exported snapshot card" />

---

## Privacy

Everything is local. No account, no telemetry, nothing uploaded — ever.

Your data lives in `~/Library/Application Support/WorkTracker/`:

| File | Contents |
|---|---|
| `activity.json` | per-minute activity samples |
| `events.json` | meetings / gym / food you logged |
| `settings.json` | your preferences |

Delete that folder and it's all gone. Uninstall completely with
`brew uninstall --zap --cask worktracker`.

### Permissions

On first launch macOS asks for two, both optional:

- **Automation (System Events)** — to read the frontmost app name, for the
  "top apps" breakdown
- **Notifications** — to tell you when a pause has ended

Decline them and time tracking still works; you just lose those two features.

---

## Notes

- Apple Silicon only right now. Open an issue if you need an Intel build.
- Screenshots use sample data.
