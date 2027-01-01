# Watch Layout

Glanceable single-action surfaces for wrist-worn screens, designed for
2–5 second tasks, with the paired phone app as the overflow for anything
longer.

## Classification

- Category: layouts / watch

When to use:

- Wrist-worn screens and other tiny always-worn displays where the
  person checks one datum or makes one decision.

When to avoid:

- Multi-step forms, long reading, or any task needing more than two
  taps; those belong on the phone companion surface.

## Elements and components

One key metric or one decision per screen; a single primary action;
progress shown as rings, arcs, or edge-hugging indicators; secondary
information follows the screen edge rather than stacking as text; an
explicit overflow button for secondary actions; haptic confirmation for
actions so the person need not look at the screen.

## Layout and responsive rules

- Glance-first: the essential datum is visible with no scrolling; a
  typical interaction lasts 3–5 seconds.
- One screen, one action: centre the single most important datum and
  action; keep micro-tasks only — check, accept/decline, start/stop,
  confirm.
- Two-tap rule: if a task needs more than two taps on the watch,
  relocate it to the phone companion app.
- Define margins as percentages of screen size on round displays so
  nothing clips at curved edges; add vertical constraints on
  non-scrolling views so central content fills the available area; round
  displays offer roughly a fifth less usable space than square ones.
- Size targets to the finger: minimum touch targets around 38–48dp
  spaced at least 8pt apart; treat the rotating crown or bezel as the
  primary scroll mechanism rather than fine swipes; favour full-screen
  swipes for navigation, long-press for context menus, and edge-based
  gestures.
- Visible overflow, never hidden gestures: provide an explicit overflow
  button for secondary actions; do not rely on gestures that demand
  memorisation.
- Confirm actions with haptic feedback first, so confirmation arrives
  without needing to look.
- Staged disclosure for sensitive notifications: a notification about
  sensitive content first shows only a generic alert — the kind of
  event, without the content itself — and reveals the detail only
  after a deliberate action, such as a tap on the alert. A wrist raise
  alone never reveals sensitive detail, and the ambient, always-on
  variant never shows it either. The generic alert still carries
  enough context to decide whether to reveal, dismiss, or move the
  task to the phone companion app.
- Prefer dark interfaces with minimal background work to protect battery
  life.
- Composable glance tiles: a watch face layer may combine small
  fixed-size tiles (for example 2×1 or 2×2) instead of one full-screen
  card per datum; each tile still carries one datum and one action,
  touch targets stay at the 38–48dp minimum, and tiles never shrink
  below legibility just to fit more data on the layer.
- Persistent live-activity anchor: an ongoing activity (a timer, a
  route, a workout, a delivery) keeps one persistent tracker anchored
  in a single place — at the bottom of the face layer and at the top
  of the notification list — so the person can return to it without
  hunting; the anchor shows current status and progress only, detail
  opens on tap, and it clears when the activity ends.
- Proactive surfacing: when time, place, or current activity makes one
  item clearly relevant, surface it at that moment instead of waiting
  for the person to open the app and look for it; the surfaced item
  still shows one datum and one action, it appears only while it stays
  relevant and leaves when it no longer does, and the person can
  dismiss it or switch the surfacing off without losing the underlying
  content.
- Complications first: the watch-face complication (or tile) is the
  primary surface, not the app itself — most checks happen there, so
  offer one for the most-checked datum, showing the current value with
  a tap that opens the app at that datum; a datum with no complication
  is a datum people must hunt for.
- Quick dismiss by gesture: a short turn of the wrist away and back
  dismisses a notification, call, or alarm; it is available only on
  hardware that supports it, and a visible on-screen dismiss is always
  present beside it — the gesture is never the only way to dismiss.
- Sleep-detected quiet state: where the device can tell the wearer
  has fallen asleep, it enters quiet on that signal rather than on a
  clock schedule alone — the display dims or turns off, raise- or
  tilt-to-wake is disabled so movement in sleep does not light the
  screen, and calls and notifications are muted while alarms stay
  active. The state ends on its own when the wearer wakes or
  dismisses an alarm, and a manual exit is always reachable for a
  false detection; what was held is summarised on waking rather
  than delivered as a burst. State plainly, in settings, what the
  detection silences and what it never silences — an alarm the
  person set is never muted by sleep detection. This differs from
  a scheduled focus mode, which runs to stated hours whether or
  not the person is asleep.
- Per-tile text size: let the wearer set the text size tile by tile,
  not only once for the whole watch, so a tile read outdoors or at a
  glance can carry larger type while a denser tile keeps its detail.
  A tile whose text no longer fits at the chosen size drops its
  secondary line rather than shrinking the type back or clipping the
  main datum, the chosen size survives a face change, and the setting
  is reachable from the tile itself as well as from settings, with a
  preview at the size the wrist will actually show.
- Face choice in the companion: choosing and customising a watch
  face belongs in the paired phone app, where the gallery can show
  each face at a readable size with its complications named, rather
  than as a long scroll on the wrist. Recommendations in the gallery
  state why a face is suggested in plain words and can be switched
  off, applying a face keeps the complications and tile order the
  wearer already set unless the new face cannot hold them — in which
  case what will move or drop is stated before applying — and the
  previous face stays one action away until the new one is kept.
- Ambient display follows the wrist: the always-on variant switches
  off entirely when the device is removed from the wrist, instead
  of showing the time to an empty room, and returns when it is worn
  again; removal is stated as the reason if the person checks why
  the face is dark.

## States

Full state definitions live in `../catalog/states.md`. The watch
layout's additions are below.

| State | Watch-specific note |
| --- | --- |
| Default | The watch surface at rest; one datum, one action, full contrast. |
| Hover | No hover on watches; designs that work without it. |
| Active | Immediate haptic pulse on press; feedback within 100 ms of input. |
| Disabled | Reduced contrast, still readable on small bright screens. |
| Loading | Compact progress ring around the datum; never a full-screen spinner. |
| Empty | A single starting action that sets up the datum being watched. |
| Error | One-line failure note with retry or exit; no long explanations. |

Every watch screen also ships an independent ambient, always-on
variant: no animation, reduced colour palette, low brightness, and the
critical datum (time, current value) still visible. Ambient and active
are separate layouts, not the same layout dimmed.

## Pre-publish checklist

- [ ] One datum and one action per screen; no scrolling needed to see them.
- [ ] Two-tap rule verified: longer tasks point at the phone companion.
- [ ] Round-display margins use percentages; nothing clips at curved edges.
- [ ] Ambient, always-on variant designed as a separate layout.
- [ ] All seven states defined with watch-specific notes: default, hover, active, disabled, loading, empty, error.
- [ ] Text is neutral, short, and free of names of persons and organisations in editorial prose.
- [ ] No references appear outside the resources files.
- [ ] No secrets, contact details, local filenames, or system paths are present.
- [ ] Internal links resolve and headings follow a consistent order.
