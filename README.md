# Tend (working title)

A clickable v1 prototype of an ADHD-focused planner. The list itself is the single
focus point — and because it spans every life area, tending the list spreads attention
across the whole life. Motto: *anything worth doing is worth doing half-assed.*

## Run it

It's a single self-contained file. Either:

- **Double-click `index.html`** to open it in your browser, or
- Serve the folder and visit it: `python3 -m http.server 8753` → http://localhost:8753

No install, no build step, no accounts. All data lives in `localStorage` on this device.

## What's in here

- **Brain Dump** — the `+` button (always one tap away) captures a thought with zero
  required fields; it lands in the Inbox.
- **Sort Later** — `move` sends an item into a life area (Home / Work / Family / Self)
  or onto a day. Inbox items also carry **one-tap categorize** (area pills) and an
  **+ time** quick-schedule right on the row. Drag the grip (⋮⋮) on any list to
  **reorder**. Tasks can hold optional subtasks; a subtask shows its parent bracketed
  underneath and can be scheduled independently.
- **Week** — real calendar semantics (date, optional time, duration). Pick a day from the
  week strip; all-day vs. time-anchored items are visually distinct. **Drag a timed block
  to a new time slot, or pull its bottom edge to stretch the length** (15-min snap). The
  data model is structured so Google Calendar sync can be added in v2 without a redesign
  (no OAuth/sync in this prototype).
- **Auto-migration** — unfinished scheduled items quietly roll forward to today. No
  "overdue", no punishment.
- **Focus (Notecard Mode)** — one task, full screen. No count, no queue. Skip is silent;
  Done gives one warm line. A quiet `stuck?` link is always there. Enter it from the bottom
  **Focus** tab and choose a scope (Personal / Work / Everything), or tap the **focus chip**
  on any section header (Today, Inbox, or a life area) to focus just that section.
- **Floor Versions** — "the laziest version that still counts." Completing it earns the
  exact same celebration as the full version.
- **Anchors (pilot lights)** — modest daily anchors on a hearth, which the user sets
  themselves via the **+ anchors** chip on the hearth (add / rename / remove). Three is
  recommended; up to six allowed. Streaks attach only to these. A broken streak restarts
  silently — nothing scolds.
- **The Stuck Door** — opens to exactly one small, concrete offer at a time (first physical
  step, the 17-items game, a song contract, task roulette, the floor version, or hand-off).
  `something else` rotates across blocker types. Never offered proactively.
- **Views & Hide/Resurface** — Personal / Work / Everything filters everything instantly.
  Areas can rest on a schedule (see Settings → Resting; a demo clock lets you watch them
  rest and return without waiting). Hidden never means lost; switching to Everything
  always overrides the schedule.
- **The Gentle Question** — a task that's ridden ~30 days gets one soft, non-blocking
  prompt with four honest exits (Keep / Hide / Hand off / Let go). Appears once, never repeats.
- **Rewards** — small, warm, capped acknowledgments from a rotating pool. Touching a task
  older than 30 days earns a little extra warmth. No levels, points, or quotas.

Settings → **Data** exports/imports a JSON backup, and can reset to fresh demo data.

## Out of scope (per the brief)

Accounts, backend, real music/video, push notifications, payment, social features, and any
scrollable content feed. The stuck door never shows more than one thing at a time — this
app must not become the distraction it's rescuing people from.

## Tech notes

Single-page React (via CDN) compiled in-browser with Babel's *classic* JSX runtime.
Everything is in `index.html`, organized into commented sections (voice pools, date
helpers, storage/seed, logic, then components). `.claude/launch.json` is only there for
the local preview server.
