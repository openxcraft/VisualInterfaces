# Television Layout

Lean-back interfaces for screens viewed across a room: media browsing,
playback, and casual information. The layout assumes a simple remote as the
primary control, a viewer at room distance, and short, glanceable text.

## Classification

- Category: layouts / television

When to use:

- Media and entertainment surfaces navigated with a directional remote at
  room distance.

When to avoid:

- Tasks that need typing, precise selection, or dense comparison; hand
  those to a second device or a different surface.

## Elements and components

Shelves (horizontal rails) of posters or cards grouped by category, stacked
vertically under a featured hero row; a persistent section bar across the
top; a playback screen with transport controls that appear on demand; a
voice-search entry point beside a step-through on-screen keyboard.

## Layout and responsive rules

- Focus is the whole navigation scheme: exactly one element is focused at a
  time, drawn larger, brighter, or lifted off the surface; each direction
  press moves focus to the obvious neighbour in that direction. With no
  cursor, focus must be visibly highlighted at all times; grid arrangements
  make the next element in each direction predictable, and the layout lets
  a viewer glance away and return while still knowing their position.
- Arrange content as a grid or a stack of rows so every element has a clear
  neighbour in each direction; there are no focus traps anywhere.
- Set a default focus on every screen and restore it when returning; focus
  memory survives back-and-forth navigation.
- Design for 10-foot legibility: large high-contrast type, short lines of
  about 40 characters, generous spacing, no thin strokes or single-pixel
  details, and keep critical content inside safe margins that survive
  overscan. Type minimums are stricter than on nearer screens: roughly 12sp
  is an absolute minimum and 18sp the default, with about 24pt as the
  practical floor at a 3-metre viewing distance; avoid thin or light
  typefaces, which jag and flicker on television panels; prefer light text
  on dark backgrounds; break copy into short scannable chunks.
- Keep a margin of about 5% from every edge: legacy overscan crops edges,
  and a commonly used overscan-safe margin on 1080p is 27px top and bottom
  and 48px left and right. Gaze concentrates in the centre of the screen,
  so place primary content centrally and keep all critical content and
  controls inside the safe area.
- Actual viewing distance varies between households, so test type and focus
  indicators at several real distances rather than one nominal distance:
  test on a real set from around 3 metres and from several angles in the
  room. Avoid pure white surfaces and over-saturated reds; near-white
  values around #f1f1f1 reduce flicker and halation.
- Different remotes add pointer, touch-surface, or scroll-wheel behaviour
  on top of the directional pad, so plan navigation per input variant
  rather than assuming a plain directional remote.
- Prefer row-and-column grid navigation over nearest-element navigation:
  left and right move within a row, up and down move to the neighbouring
  row keeping the column, clamped to that row's length. Nearest-element
  jumps surprise viewers when rows hold items of uneven height; the grid
  arrangement never does.
- Back moves backward: pressing Back takes the viewer one step back
  through the experience, and never acts as a second select or a second
  toggle; every screen states where Back goes next.
- When pointer and directional input coexist, keep one logical focus:
  pointer movement highlights the element under the pointer without
  erasing the stored directional focus; scroll containers and overlays
  respond to both input modes; returning to directional buttons resumes
  from the stored focus, never from an unrelated element.
- Text entry is the weakest point: prefer spoken queries; complex flows such
  as account creation or payment hand off to a second device via a displayed
  code.
- Playback runs on its own screen: controls stay hidden until a button is
  pressed, transport controls are standard and consistent, subtitles and
  audio tracks are reachable, playback position is remembered, and
  interruptions are handled gracefully.
- Keep motion light and transitions cheap: room screens often run on slower
  hardware, so preload visuals and avoid heavy animated transitions.
- Keep one primary action reachable within a few presses; reduce the steps
  needed to reach the most-used content.

- A game overlay bar opens over the running game without leaving it, for
  example by a long press on a remote transport button while game mode is on
  or automatic. It gathers picture, motion, screen-ratio, and help controls
  beside a live status read-out of input lag, resolution, frame rate, high
  dynamic range state, and variable refresh rate, so the person can check
  performance and adjust settings in one place. A control the connected
  source cannot use appears dimmed rather than vanishing, an automatic
  option the set cannot offer is not listed at all, and a control governed
  by a central optimiser appears dimmed with its governed value shown, so
  dimmed, hidden, and governed states stay distinct. Supported overlay
  features also accept spoken commands, and a setting that cannot change
  while a game is running, such as screen ratio, says so before the person
  tries it.
- Automatic game optimisation can identify the game type and apply picture
  and motion settings for it from one central switch. An on-screen aiming
  reticle at the centre of the screen can then appear or hide as the game
  needs it, with its colour adjusted to on-screen conditions; the person
  still chooses the reticle colour, can switch automatic hiding off, and
  finds position editing off by default, so automatic help never removes the
  manual controls or moves the reticle unasked.
- A minimap zoom enlarges and repositions the in-game minimap for easier
  reading at room distance. Automatic detection finds the minimap's fixed
  location and zooms to it without manual adjustment, while the person can
  still move the zoomed area with the directional pad and resize it with
  select. Placement choices follow the screen ratio, such as left or right
  on a standard ratio and top or bottom on an ultrawide ratio, and any limit
  by ratio or connected source is stated where the control appears rather
  than after it fails.

## States

Every element and page in this group defines all seven states. Missing states are treated as incomplete work.

| State | Appearance | Behaviour |
| --- | --- | --- |
| Default | The television layout at rest, with full contrast and a clear label. | Ready for input or selection. |
| Hover | No pointer exists; the focused state carries the same role. | The focus indicator is always visible; focus alone conveys position. |
| Active | Pressed select feedback: the focused element confirms the press visibly within 100 ms. | Feedback appears within 100 ms of input. |
| Disabled | Reduced contrast; the item is skipped in focus order so navigation never lands on it. | Explain why it is unavailable nearby when the reason is not obvious. |
| Loading | Skeleton blocks or a progress indicator replace live content. | Keep layout dimensions stable so content does not shift. |
| Empty | An empty shelf shows a neutral prompt and one starting action. | Offer one clear next action and, where relevant, a reset for filters. |
| Error | A full-screen message states the failure and offers retry; entered data is kept. | Keep entered data, place the message next to the problem, and offer a retry. |

## Pre-publish checklist

The canonical publishing checklist lives in `../CONTRIBUTING.md`; the checks below are specific to this file.

- [ ] Ten-foot legibility, safe-area margins, and focus rules are documented.
- [ ] Remote input variants are covered or linked to catalog/interfaces.md.
- [ ] All seven states appear by name: default, hover, active, disabled, loading, empty, error.
