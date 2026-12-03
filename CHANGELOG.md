# Daily Debrief — version history

## v2.5 — 2026-12-03
- Live updates: adding an event or blocking a task now shows it on the
  timeline right away — no page reload. The new event is put straight
  into the timeline even if it falls outside the loaded date range, and
  the screen refreshes itself instead of skipping the redraw while a
  field is focused. Things added from the phone or Google Calendar now
  appear within about a minute (the background refresh went from every
  5 minutes to every minute). There is also a ↻ Refresh button in the
  header for an instant manual update.

## v2.4 — 2026-12-03
- Alarm fix for the always-on TV: Google's sign-in token lasts about an
  hour, and the old code dropped back to the sign-in screen when it
  expired, which also wiped the loaded events and stopped the alarms. The
  app now refreshes the token in place instead (and keeps the last loaded
  events if a refresh fails), and sign-in asks Google for offline access
  so the token can keep renewing. One re-sign-in is still needed to pick
  up the offline access: Settings → Reconnect Google. Also: if the
  browser can't play sound at all, the alarm no longer dies silently —
  the full-screen overlay still shows, and the header button says so
  plainly instead of pretending sound is on. Also: the alarm used to try
  to play its sound before the browser had actually switched sound on,
  which is the usual reason it showed on screen but stayed silent. It
  now waits for sound to be ready first, and if sound still can't start
  it says so right on the alarm screen.
- Add event form is now a single column, so Start sits directly above End.
- The "+ Add event" button now keeps showing "✓ Added: <event>" after an
  add (it survives reloads too) until the form is opened again.
- Month calendar is bigger: wider side column, taller card, larger day
  numbers and event lines.

## v2.3 — 2026-12-03
- Closer to Structured's look: timeline blocks are now fully soft-colored
  rounded blocks with the icon in a circle on the left and the time range
  above the title (no more side time column or left border); cards and
  blocks are rounder; free time is a small quiet line instead of a dashed
  box; the event happening right now gets an accent outline and a "Now"
  chip; inbox rows show an icon per task.
- Add event is now a single "+ Add event" button that expands the form
  when tapped (with a Cancel button); after adding, it folds back to the
  button, which briefly confirms the event was added.

## v2.2 — 2026-12-03
- "Add event" card: title, date, start and end times, all-day toggle,
  repeat (daily / weekly / monthly), reminder, location, and notes. It
  creates a real event in Google Calendar, so it shows up on the phone and
  everywhere else the calendar does — and the timeline jumps to that day so
  the new event is visible right away. The date defaults to the day being
  viewed (picking a date by hand keeps it). Needs the calendar permission
  widened to read-and-write; if it is still read-only, the card says so
  plainly instead of failing quietly.

## v2.1 — 2026-12-03
- Tapping a calendar day now switches the main timeline to that day instead
  of opening a popup. The day being viewed is outlined in the month
  calendar, and when it is not today a banner at the top of the timeline
  says so plainly ("You're viewing ... — this is not today") with a
  "Back to today" button. The calendar's Today button also returns the
  timeline to today. The old day popup is gone.

## v2.0 — 2026-12-03
- Full redesign in Structured's style, built for a TV: today is one vertical
  timeline of big color-coded blocks with icons and times on the left, with
  all-day tasks in a row at the top and free-time gaps labelled on the day.
- Inbox panel for untimed Google Tasks, with a Block control on each task
  that creates a real Google Calendar event for it in the next free gap
  (needs the calendar permission widened to read-and-write; if it is still
  read-only, the app says so plainly and does not crash).
- "Leave on time" card above the timeline: next alarm and leave-by time,
  active-alarm chips, Enable Sound, Keep TV Screen Awake (Wake Lock),
  and Test Alarm.
- Per-event alarms: a Set alarm control on every timeline event with preset
  intervals before the event (at start, 5, 10, 15, 30, 45, 60, 90, 120
  minutes) plus a box to type an exact number of minutes (0–1440). Alarms
  are saved back to the event's Google Calendar reminder when permitted;
  otherwise they are kept on the page only for the session and the app says
  so. No focus timer.
- TV size toggle that scales all type up for across-the-room reading.
- Month calendar card kept: tap any day to see that day's timeline.
- Sign-in, allowed-email check, Calendar + Tasks reads, and the existing
  alarm behavior (Google-reminder matching, full-screen ringing overlay,
  Snooze 5 min, Test alarm) are unchanged from v1.1.

## v1.1 — 2026-11-21
- Tap any calendar day to see that day's full event list (tap outside the list or Close to dismiss).

## v1.0 — 2026-11-21
- First working version: Google sign-in, Calendar + Tasks, alarms, layout editing.

## How to fall back
Older versions live in `versions/` (e.g. `versions/index-v1.0-2026-11-21.html`).
To go back: open the older file, copy it over `index.html` in the repo root
(or ask Muse to restore it). GitHub also keeps every commit, so any earlier
version can be restored from the commit history.
