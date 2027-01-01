# Automotive Layout

Interfaces used while driving: cluster displays, centre-stack screens, and head-up projections. Every rule here serves one goal — the driver's eyes return to the road quickly.

## Classification

- Category: layouts / automotive

When to use:

- In-vehicle interfaces where the person using them is also driving.

When to avoid:

- Passenger-only or parked-only screens, which follow the standard
  platform rules instead of glance budgets.
- Treating this as a styling exercise; the budgets below are the layout.

## Elements and components

Stable information zones (speed, warnings, navigation each in a fixed place); glance-sized content cards; physical controls for essential functions; day and night themes; interruption and resumption of non-driving tasks.

## Layout and responsive rules

- Two-second glance budget: every screen must be readable and its state
  understandable within a single glance of about two seconds; a full task
  totals no more than about twelve seconds of eyes-off-road time.
- Design for glances, not taps: one glance answers one question
  completely — assembling meaning across several glances is unsafe, so
  never split one answer across two screens.
- Positions are stable: the same information always appears in the same
  place, and warnings always appear in the same zone; the eye learns
  positions, and learned positions are the cheapest glance reduction.
- Input responses land within 0.25 seconds; when content needs longer to
  load, show that the device is responding rather than a dead screen.
- Touch targets are at least 76 x 76 dp with at least 23 dp spacing;
  primary text is at least 32 dp, secondary at least 24 dp; keep text
  brief, on the order of 120 characters per message.
- Essential functions stay on physical controls; core functions are never
  touchscreen-only. Well-structured touch flows may serve the rest when
  menus are shallow, responses fast, and common tasks short.
- Five safety-critical functions keep physical controls: indicators,
  hazard lights, windscreen wipers, horn, and emergency call.
  Safety-rating protocols in force from 2026 award their top rating
  only when these are physical; offering them through touchscreen
  menus alone loses the rating.
- Choose the control by the task: urgent or frequent actions use
  physical controls; complex but non-urgent tasks such as calls, music,
  and route entry use voice, so eyes stay on the road and hands stay on
  the wheel; touch serves the rest through shallow menus with fast
  responses. Voice always has a non-voice alternative, and a
  misunderstood command fails visibly with a retry rather than
  silently.
- Show voice-assistant state in the periphery, not in the centre of
  the glance zone: a soft ambient colour change at the screen edge
  or around the display — listening, working, done — tells the
  driver the assistant heard without demanding a look at text.
  Keep head-up text to essential keywords only, never rely on
  colour alone to carry meaning, and always pair the visual state
  with an audio cue, since peripheral feedback supports but never
  replaces spoken confirmation.
- Head-up projections show only the highest-priority content — speed, the
  next manoeuvre, and critical warnings — and nothing else; overlays that
  annotate the road stay fixed to what they mark and never cover hazards
  or sightlines; brightness adapts to ambient light so the projection
  stays readable without washing out the view.
- Day mode uses dark text on light surfaces and night mode uses light
  text on dark surfaces; contrast stays at least 4.5:1 in both.
- Driving-relevant content wins: non-driving tasks can be interrupted and
  resumed, and other audio ducks while navigation prompts are spoken.
- Suppress distraction while moving: restrict games and browsing, mark
  unavailable features visually rather than hiding them, never use video
  or auto-scrolling text, and pause notifications mid-manoeuvre.
- Never present a data-consent decision while the vehicle is moving:
  privacy and data-sharing choices need reading and comparison, and a
  driver working to a two-second glance budget cannot give them that
  attention. Defer every consent, data-sharing, and privacy-setting
  decision to a parked state, and keep a plain route to the data
  settings from the parked screen. Check in-vehicle consent flows
  against the deceptive design patterns row as well as this layout:
  steering that is subtle — a pre-selected sharing option, a refusal
  buried a level deeper than acceptance, a prompt timed to appear
  mid-journey — is the hardest to notice and the most likely to be
  accepted without reading, so audit the flow as built rather than as
  specified, and treat a prompt that appears while driving as a defect
  even when its wording is neutral.
- Adapt to the driver's state without moving anything while driving:
  under higher cognitive load, touchscreen selections slow by about a
  fifth and glances get shorter and more frequent, so the interface
  should simplify rather than rearrange. Keep a few fixed anchors — the
  controls the driver uses most — in the same place at all times.
- Split adaptation in two: long-term layout follows the driver's own
  use, with the most-used functions in the easiest places, chosen from
  measured selection times; short-term changes under load only change
  emphasis, never position — a likely next control gains a stronger
  highlight, a small animation, or a clearer label, while everything
  else stays where it was.
- Larger targets help under load — selection is about 0.3 seconds
  faster — but they take more pages, so enlarge only the controls
  needed for the current task and keep the rest compact; never enlarge
  by adding pages the driver must hunt through.
- Gestures are one-handed; no driving-time gesture may require two hands,
  including map movement.
- Note the December 2026 in-vehicle redesign now in staged beta
  (touchscreen cars first, rotary-only and touchpad cars in a later
  beta, stable release in 2027): light, dark, and automatic themes
  replace a dark-only screen, though automatic does not yet follow
  sunrise and sunset; a quick-settings panel opens from the status
  bar with theme, do-not-disturb, and battery-saver toggles; the map
  runs edge to edge and adapts to wide, tall, and irregular displays,
  with the dashboard card swiped away for full-screen navigation; and
  the status bar carries phone state such as battery percentage and
  dual-SIM signal. Practical stance: treat the theme choice as a
  readability control, not a styling one — bright surfaces for direct
  sun, dark surfaces against night glare, and a manual override that
  stays reachable while parked; keep quick settings to a few large
  toggles that finish in one glance, never a settings tree; let the
  map use the full display only while the next manoeuvre, speed, and
  warnings keep their fixed zones above it; and stage new layouts by
  input type, since a layout proven on touch is not proven on a
  rotary dial, where focus order replaces reach. The same beta
  floats the media player and other controls over the map instead
  of giving them a separate permanent pane, keeps the voice
  assistant's listening waveform inside the navigation bar rather
  than covering the map, and holds back the previewed glanceable
  widgets — shortcuts and information meant to stay reachable
  while navigating — because their behaviour while driving is
  still being worked out, with no arrival date announced.
  Practical stance: a floating layer earns its place only while
  it can be dismissed in one gesture and never covers the next
  manoeuvre, speed, or warnings; assistant state belongs in the
  bar or the periphery, never as an overlay on the route; and
  glanceable widgets are a driving-safety decision before they
  are a convenience one — ship them only once their glance cost
  while moving is measured, and say plainly that they are held
  back rather than letting drivers hunt for a missing feature.

## States

Every element and page in this group defines all seven states. Missing states are treated as incomplete work.

| State | Appearance | Behaviour |
| --- | --- | --- |
| Default | The automotive layout at rest, with full contrast and a clear label. | Ready for input or selection. |
| Hover | Pointer-only highlight: subtle background or border change. | No change on touch devices; hover never carries essential information alone. |
| Active | Pressed or selected appearance while interaction is in progress. | Feedback appears within 100 ms of input. |
| Disabled | Reduced contrast, no pointer response, still readable. | Explain why it is unavailable nearby when the reason is not obvious. |
| Loading | Skeleton blocks or a progress indicator replace live content. | Keep layout dimensions stable so content does not shift; never leave a dead screen. |
| Empty | Show the layout structure with an explanation and one action that adds or finds content. | Offer one clear next action and, where relevant, a reset for filters. |
| Error | Keep navigation in place, show the failure in the content area, and offer retry. | Keep entered data, place the message next to the problem, and offer a retry. |

## Pre-publish checklist

The canonical publishing checklist lives in `../CONTRIBUTING.md`; the checks below are specific to this file.

- [ ] Glance budgets, input-response timing, and target sizes are documented with numbers.
- [ ] Stable positions, physical controls, and distraction-suppression rules are present.
- [ ] All seven states appear by name: default, hover, active, disabled, loading, empty, error.
