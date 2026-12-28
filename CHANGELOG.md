# Changelog

All notable changes are recorded here. Format: newest first, grouped by
version, with Added, Changed, and Fixed sections where they apply.

## [Unreleased]

### Added

- Storage scan meter primitive added in `catalog/primitives.md` —
  a disk-usage card with space drawn as category blocks,
  capacity, used, and free space stated in figures, a
  deliberate scan that counts only measured totals and
  stamps when it was taken, removable space marked apart
  from kept space with the reclaimable amount stated
  before clearing, clearing that removes only removable
  blocks and restates what was actually freed, and a
  plain category list carrying the same facts.
  1 new source record.

- Deploy status card primitive added in `catalog/primitives.md` —
  one card following a deploy from queued to ready, with the
  environment, change, and branch named in the header, each
  step carrying its own status word and duration, a live log
  tail under the running step that pauses when read back,
  honest elapsed totals without invented percentages, polite
  announcements for standing changes only, cancel and retry
  with their scope stated, and the resulting address as a
  real link once ready.
  1 new source record.

- Feature reach petals primitive added in `catalog/primitives.md` —
  one petal per feature with a pale outer petal for everyone
  who tried it and a fuller inner petal for those who still
  use it, counts and share kept stated in figures, one
  feature opened week by week with pausable week play,
  plan or group switching that restates every count,
  untried and no-longer-used features stated plainly,
  keyboard stepping and escape return, and a plain feature
  table carrying the same facts.
  1 new source record.

- Review theme seeds primitive added in `catalog/primitives.md` —
  one cluster per review topic with one seed mark per
  review, a complaint-share ring with counts stated in
  figures, a topic opened to read its reviews one by one,
  month narrowing by drag or by typed start and end,
  ungrouped reviews kept in their own labelled cluster,
  and a plain topic table carrying the same facts.
  1 new source record.

- Wallet stack primitive added in `catalog/primitives.md` —
  overlapping cards fanned in a stack with a stated count,
  each named in text with its masked ending, one card
  lifted to show its recent activity in a fixed place,
  keyboard lifting and escape return, frozen or expired
  cards stated in words, a plain list of the same cards
  always reachable, and reduced-motion instant movement.
  1 new source record.

- Activity grid primitive added in `catalog/primitives.md` —
  one square per day in week columns with a less-to-more
  legend and stated shade thresholds, nothing-recorded
  kept distinct from no-data and future days, one tab stop
  with arrow keys moving a day or a week and each landing
  announced with date and count, the same readout for hover,
  tap, and focus, today marked beyond colour, and a table
  or list carrying the same days without colour.
  1 new source record.

- Source stack primitive added in `catalog/primitives.md` —
  a compact stack of source marks with a stated count,
  opening previews that name each source in text with a
  real link to the full source, keyboard and touch access
  equal to hover, escape returning focus, an honest empty
  state, and reduced-motion instant opening.
  2 new source records.

- Key reveal primitive added in `catalog/primitives.md` —
  a masked secret value with a visible identifying prefix
  or suffix, hold-to-reveal or timed click-to-reveal with
  a countdown, escape and focus-loss hiding, copy that
  works while masked with a polite confirmation, hidden
  characters kept out of the page while masked, and
  reduced-motion instant reveal. 2 new source records.

- Context meter primitive added in `catalog/primitives.md` —
  a compact pill or ring stating the share of a fixed token
  budget in use in words, opening a panel with one stacked
  bar split by kind, a legend listing each part and what
  sits in it, the amount left, and a deliberate compact
  action that says what it will summarise, reports how
  much it freed and what was kept, and can be undone.
  2 new source records.

- Activity ribbon primitive added in `catalog/primitives.md` —
  a compact line chart read by scrubbing from sample to
  sample, with the readout naming a real timestamp, its
  value and unit, and the change from the previous sample
  in words, gaps shown as breaks with no reading carried
  forward, one-tab-stop keyboard stepping, a pinnable
  reading, and the same readings available as a plain list.
  1 new source record.

- Stock runway primitive added in `catalog/primitives.md` —
  many steadily used supplies compared on one day axis from
  today, with stock on hand, arrivals extending cover or
  leaving a hatched empty gap, the last safe order day and
  today's landing day marked, status in words on every row,
  urgency sorting, one-tab-stop keyboard selection, and the
  same figures available without the bar.
  1 new source record.

- Draggable cash runway sentence pattern added in
  `catalog/patterns.md` — how long money lasts stated as one
  plain sentence whose hiring, growth, and spending values can
  be dragged, typed, or stepped, with month bars and the end
  date moving together, month detail in words, the end date
  pullable to a target with the changed assumption named, a
  kept earlier plan for comparison, and exhausted, no-spending,
  and never-runs-out states named.
  1 new source record.

- Evidence-first identification pattern added in `catalog/patterns.md` —
  a living thing named only as precisely as the visible evidence
  supports, with the subject boxed first, marks seen and not seen
  shown beside the answer, alternatives with confidence in plain
  words, the one further photo that would settle it, the person's
  own identification kept first, indirect signs capped at a broader
  name, and an offline first look marked unconfirmed while the
  fuller reading queues.
  1 new source record.

- Preflight dialog pattern added in `catalog/patterns.md` —
  live checks before a hard-to-reverse action, with the exact
  target named first, blockers, knock-on effects, and warnings
  kept in separate labelled groups, confirm blocked while a
  blocker stands with the reason announced, long groups folded
  behind a counted show-all control, a failed check retried
  rather than confirmed past, and a reversible fallback offered
  in the same dialog.
  2 new source records.

- Token input primitive added in `catalog/primitives.md` —
  multi-line editable text with inline tokens for references
  such as a person, file, tag, or skill, the value kept as
  ordered text and token parts with kind, value, and label
  apart, each token moving, copying, and deleting as one
  piece under a stated deletion rule, insertion through a
  trigger menu or an outside control without moving the
  caret, selected, pending, and unresolved states stated in
  words, and the submit and new-line keys stated and kept
  consistent with the form.
  1 new source record.

- Schedule year primitive added in `catalog/primitives.md` —
  twelve small month grids for one year with a dot under each
  busy day and the reason in its spoken name, pressing a day
  opening that day and a month name opening that month, each
  month one tab stop with arrow keys carrying across month
  boundaries, weekday order and spoken dates following the
  reader's locale, and chosen day and today kept distinct
  from busy marks.
  1 new source record.

- Inspection sheet pattern added in `catalog/patterns.md` —
  one decision record inspected with its verdict first in a
  pinned callout stated in words, facts grouped in flat
  hairline sections with key and value pairs, an approval
  timeline with completed steps solid and upcoming steps
  hollow, dashed, and labelled, the same record inline or
  in a slide-over sheet with focus kept inside and returned
  on close, decision actions kept apart from reset, verdict
  changes announced without moving focus, and motion only
  when a step resolves after the sheet is shown.
  1 new source record.

- Slot matrix board primitive added in `catalog/primitives.md` —
  fixed row slots crossing ordered columns with a multi-line
  entry at each crossing, both axes pinned while cells scroll,
  every cell named by its column and slot, editing and
  read-only forms keeping the same widths so switching modes
  shifts nothing, unsaved edits marked per cell against the
  saved entries with a filled count per column, validation
  problems inside their own cell with a route that moves focus
  straight there, add controls after the cells in tab order,
  and stacked cards with visible slot labels on narrow screens.
  1 new source record.

- Trigger menu primitive added in `catalog/primitives.md` — a
  typed trigger character opens caret-anchored suggestions that
  narrow as typing continues, each trigger listing its own kind
  of item, choosing replaces the trigger and query as one undo
  step, focus stays in the field with arrow-key highlight,
  Escape dismisses a match with a shortcut to reopen it,
  start-only command triggers ask for arguments in order,
  loaded items keep last results while newer queries cancel
  older loads, counts and loading are announced through a
  polite status, and changes from elsewhere never open it.
  1 new source record.

- Focus group primitive added in `catalog/primitives.md` — one
  Tab stop for a set of related controls with arrow-key movement
  inside, behaviour declared for toolbar, tab list, radio group,
  list box, menu, and menu bar forms, inline or block axis
  following writing direction, wrapping or edge-stopping stated,
  last-focused memory or a marked fixed entry, disabled and
  hidden items skipped, nested groups kept independent, opted-out
  segments staying Tab-reachable, inferred roles not carrying
  selected or pressed state, and a scripted or native-control
  fallback kept while support stays limited.
  1 new source record.

- State-explaining control animation pattern added in
  `catalog/patterns.md` — each control answers with a brief
  movement that maps literally to its outcome, such as a
  deleted row leaving the list with undo in place, a save
  settling into its saved state, and publishing held to
  confirm, always paired with a plain text status, real
  keyboard-operable controls, sound only after interaction
  with a mute and quiet setting, a distinct failure
  response, room reserved so effects are not clipped, and
  a reduced-motion landing on the final state.
  1 new source record.

- Sunburst chart primitive added in `catalog/primitives.md` — a
  centre root with one ring per hierarchy level and arcs sized by
  share of parent, breadcrumb drill path with centre to zoom back
  out, tiny siblings folded into a named remainder that still
  opens in a synced branch list, search stating match count with
  ancestors kept in view, one tab stop moving between siblings
  and rings with path, value, and share announced, focus restored
  after zoom, and reduced-motion landing without ring movement.
  2 new source records.

- Bump chart primitive added in `catalog/primitives.md` — one
  line per item across named period columns with first place
  at the top and evenly spaced rank rows that show order, not
  gap size, ranks or scores ranked per column with a stated
  tie rule, names level with each last point, one line picked
  out with the rest muted, gaps where an item was unranked,
  a standings table following the column being read with
  places gained or lost, one tab stop walking lines and
  periods with each step announced, and reduced-motion
  landing without draw-in. 2 new source records.

- Scatter chart primitive added in `catalog/primitives.md` — one
  dot per item placed by two named measures with units, sized
  dots for a third value with its scale in words, distinct dot
  shapes past two groups with further groups folded into a named
  remainder, surface rings on overlapping dots, nearest-dot
  pointing with dashed guides to both axes, one tab stop with
  arrow keys walking dots left to right and each announced with
  name, group, and values, legend toggles always leaving one
  group shown, a summary naming direction, strength, and any
  outlier, and a full data table. 2 new source records.

- Morse code copy practice and keying trainer, Juggling trick steps
  and practice journal, and Fly fishing day log, hatch calendar, and
  fly box pattern rows added in `catalog/patterns.md` — code learnt
  by ear at full character speed from two characters with wider gaps,
  mistakes returning more often, head-copy grading after the word,
  and keying timed from the touch; juggling steps animated from the
  same notation that catalogues the trick, self-rated attempts, and a
  review-before-rusty home view; and day and fish records kept apart
  so a blank day still teaches, the fly picked from the person's own
  box, a hatch calendar per water, and a tie-or-buy list from stock
  against target. Three new roadmap actions added for locksport
  practice, yo-yo trick progression, and backyard flock keeping.
  2 new source records.
- JSON viewer primitive added in `catalog/primitives.md` — a
  collapsible tree of a structured data value for reading
  rather than editing, opening one or two levels at first
  with the person's own folds winning afterwards, folded
  branches showing kind and child count, types told apart
  by quotes and literal words as well as colour, search
  marking hits and opening branches that hold one without
  overriding hand-folded branches, a copyable path from a
  named root confirmed in place, one row in the tab order
  with arrow, home, end, enter and space keys, long values
  truncated with the full value reachable, and very large
  values paged or rendered by visible rows only.
- Meter primitive added in `catalog/primitives.md` — a
  measurement against a known maximum where too high or too
  low can matter, kept apart from task progress and from
  values the person sets, with the amount and limit in real
  text as the spoken value, the best end named, poor and
  critical standings carried by distinct shape marks and
  words rather than colour alone, honest low and high
  threshold marks, over-limit readings stated with the
  excess, stacked parts in legend order with every part
  listed in text, a read-only bar that is not a tab stop,
  tabular numbers, no bar animation under reduced motion,
  and fill and track kept apart in forced-colour settings.
  1 new source record.
- Rating primitive added in `catalog/primitives.md` — native
  single-choice group underneath so it submits under its name
  with one tab stop and arrow keys moving by one step, each
  step named in words, fill up to the chosen step with a
  pointer preview that restores on leave, half steps as two
  full-size targets per shape named in words, clearing by
  pressing the chosen step again or with Backspace and Delete
  only where no score is valid and with an empty value still
  submitted, no pre-filled score, a word label beside the row
  following hover, focus, and choice, read-only averages such
  as 4.3 shown by clipping the last shape and named as one
  image with the number and rating count in real text, a
  compact single-shape form for lists, filled and empty kept
  apart by outline and fill together, and the row mirrored in
  right-to-left layouts. 2 new source records.
- Diff viewer primitive added in `catalog/primitives.md` — earlier
  and later sides named in the header and column headings, totals
  stated in words, added and removed carried by marker, underline
  or strike-through, and a spoken prefix rather than colour alone,
  word highlights only inside paired replacement lines with unequal
  runs staying at whole-line marking, a few unchanged lines kept
  around each change and longer runs folded behind a counted
  button that resets when the text changes, previous and next
  change controls wrapping and announcing position, plain text or
  document blocks compared rather than raw markup, whitespace
  ignored only for matching while original text stays on screen,
  a stated comparison cap falling back to whole-block replacement
  with a notice, unified view wrapping on narrow screens and split
  view degrading to unified below its minimum width, one tab stop
  with row, page, and fold keys, and identical or empty sides
  stated without an empty table structure. 2 new source records.
- Transfer list primitive added in `catalog/primitives.md` — two
  standing panes for the items not chosen and the items chosen,
  each with a task-worded heading, a checked-of-total count, and
  its own filter once a pane grows past a dozen items, checked
  kept distinct from chosen, move-checked and move-everything
  controls in both directions with move-everything respecting
  the filter, double-click or Enter moving one item, disabled
  items staying put with the reason stated, one tab stop per
  pane with range checking and focus held on the nearest
  remaining item after a move, every move announced by item or
  count and destination, a stated order rule for the chosen
  pane, one submitted entry per chosen value with reset and
  disabled-fieldset behaviour, and panes stacking with
  horizontal controls on narrow screens. 2 new source records.
- Wheel picker primitive added in `catalog/primitives.md` — turning
  columns of ordered rows around one centre selection band for a
  time, duration, quantity, or year, with linked columns and unit
  words, looped only where values wrap, momentum settling exactly
  on a row, the value reported once at rest rather than per row
  passed, disabled rows visible yet skipped by every input,
  linked-column clamping, each column named and announced as one
  adjustable control, and reduced-motion settling without the
  long glide. 2 new source records.
- Filter builder primitive added in `catalog/primitives.md` — rule
  rows of field, comparison, and value, with comparisons matched to
  the field type (text contains or starts with, number more or less
  than or between, date before or after or between by whole day,
  choice any of or none of, yes-or-no, and empty or not empty with
  no value control), one all-or-any joining word holding for its
  whole group, nested groups in their own box starting with two
  rules and the opposite word and removed with their last rule,
  nesting capped at a stated depth, a value kept on field change
  only when the type stays the same, unfinished rules letting every
  row through so the list never flashes empty while typing, and one
  plain summary sentence under the builder with brackets around
  multi-rule groups, units after numbers, and choice labels rather
  than stored values. 1 new source record.
- Org chart primitive added in `catalog/primitives.md` — hierarchy
  drawn as cards joined by connector lines, accepting nested
  children, a flat list naming each parent key, or both, with
  several roots side by side, shared cards for people holding one
  post together, collapse toggles showing the child count, children
  loading on first opening, bounded zoom with fit and reset, panning
  that never traps page scrolling, full keyboard movement to parent,
  child, and siblings with a reveal action, and the same hierarchy
  offered as a nested list or table on narrow screens. 1 new source
  record.
- Phone input primitive added in `catalog/primitives.md` — calling
  code shown in digits beside the field and never as a flag alone,
  country list searchable by localised name, two-letter code, and
  calling code with accents ignored, preferred countries pinned
  without leaving the full list, digits grouped in the chosen
  country's usual form with a stable caret, a pasted international
  number switching the selector by longest calling code while shared
  codes keep the current country, trunk zero kept only where it
  belongs to the number, one stored international form of at most
  fifteen digits, shape-only validation that never marks an empty
  optional field invalid, telephone autofill, and full keyboard
  handling with focus returning to the selector on Escape and moving
  to the number field on choice. 2 new source records.
- Weekly hours editor pattern added in `catalog/patterns.md` — all
  seven days shown at once with open or closed stated in words,
  aligned 24-hour coverage bars on one scale, several split shifts
  per day with overlap, reversed, and past-midnight guards flagged in
  place without discarding fields, a stated overnight rule, copy to
  weekdays naming exactly which days change, typed times in the
  reader's hour form with noon and midnight as words, dated
  exceptions kept apart from the recurring rule, the time zone named
  where readers may be elsewhere, and a plain summary line that
  updates as fields change. 1 new source record.
- Disappearing messages pattern extended — the timer states whether time
  runs from sending or from viewing and what each choice does to a
  message sent to a device that is off, notification previews stay free
  of message text while the timer is on, older messages keep the rule
  they were sent with, and turning the timer off never brings back
  anything that already vanished; in a group, who may change the timer
  is stated before anyone relies on it and each member's copy expires on
  its own without showing the sender who still holds one; a default
  timer for new chats is a separate, plainly labelled choice, turning a
  timer on prompts a warning to save anything needed later, and the
  kept-copy warning names quoted replies, backups taken before expiry,
  and offline linked devices beside screenshots and second-device
  photos; photos, videos, and voice messages may carry their own shorter
  timer or view-once rule, stated separately. Three new improvement
  actions added (923 disappearing messages extension, implemented in
  this run, 924 pass and ticket display extension, and 925 service
  status notice extension), the thinnest rows without an open action.
  Coverage matrix unchanged. 3 new source records (2752 total), opened
  and verified live.

- Field map markup and digitising panel pattern added in
  `catalog/patterns.md` — freehand lines, areas, and points sketched
  over a field map in named collections beside the layer list, each
  sketch anchored to map coordinates with an editable description,
  sketching allowed on read-only projects, a digitising panel naming
  the layer and shape kind being drawn into with an in-place layer
  switcher, restricted-area entry warnings by vibration, alarm, or
  spoken area name with a context-filtered restricted set, honest
  pending-upload history with sync badges and per-change undo before
  upload, and open-format export of a collection.
- Uptime chart primitive added in `catalog/primitives.md` — one bar
  for each day oldest first with working, slow, down, and not
  measured states in words, a trouble segment whose height grows
  with how long trouble lasted without being to scale, not-measured
  days kept out of the share, the share rounded down so it never
  reads as the whole time after an outage, a day detail card by
  pointer, finger slide, or arrow keys with jumps between days
  with trouble, and still bars under reduced motion.
- Inbox shortcut link primitive added in `catalog/primitives.md` — a
  destination-labelled link on the check-your-email step that reads
  the provider from the entered address domain, opens the inbox
  already searched for the sender across all folders where the
  webmail supports a shared search address, opens it plainly where
  it does not, and falls back for unknown, custom, or work domains
  to the address used, a copyable sender address, a spam prompt,
  and the resend and change-address routes, resolved on the device
  with no address or domain sent to a lookup service.
- Progress list primitive added in `catalog/primitives.md` — a
  non-interactive ordered list of named steps for a multi-step
  process, each step carrying its status in words (completed,
  current, upcoming, skipped, or blocked) as well as by marker,
  the position stated as a count, upcoming steps kept readable,
  a compact form on narrow screens that keeps the full list
  reachable, and step changes announced without moving focus;
  navigation between steps stays with the wizard pattern.
- Password field primitive added in `catalog/primitives.md` — a
  masked entry field with a labelled show and hide toggle that
  never moves focus, clears the value, or submits the form,
  re-hiding on submit and returning to its starting visibility
  on reset, with paste left unblocked, requirements stated
  before typing, and the value never echoed into helper text,
  errors, summaries, or logs.
- Flow band chart primitive added in `catalog/primitives.md` — stages
  of named nodes joined by bands whose width carries the quantity,
  with node names and totals labelled directly, a summary before
  the chart, keyboard movement between bands announcing source,
  target, value, and share, whole-path highlighting beyond colour
  alone, small flows combined into a named remainder, unbalanced
  stage differences shown as their own band, a flow table of every
  band, and a plain no-data state.
- Waterfall chart primitive added in `catalog/primitives.md` — an
  opening total, floating signed step bars joined by connectors, and
  a closing total worked out from the steps, with signed labels on
  every step, direction carried by sign and texture as well as
  colour, a printed caveat where step order is editorial rather
  than sequential, an optional dashed comparison total, keyboard
  movement between bars, a table view of change and running total,
  and a plain no-data state.
- Treemap chart primitive added in `catalog/primitives.md` — one
  rectangle divided into tiles sized by share of the whole, group
  headings with their share, smallest groups combined into a named
  remainder past a small number, labels and values kept reachable
  where a tile is too small to hold them, stable group colours and
  order, a table view of every tile, and a plain no-data state.
- Foldable window handle and floating bubble promotion pattern
  added in `catalog/patterns.md` — one handle at the top of the
  window moving the current app between full screen, split
  screen, and a floating bubble by tap menu or drag, with the
  second app chosen in place, state preserved across every
  rearrangement, bubble promotion and dismissal rules, and
  unavailable arrangements stated rather than failing silently.
- Confetti burst primitive added in `catalog/primitives.md` — one
  shared drawing surface over the view with centre, side-cannon,
  and firework bursts in themed colours and shapes, fired only for
  a completed positive outcome, never covering or intercepting
  what must be read or tapped, hidden from assistive technology
  with the outcome stated in words, replaced under reduced motion,
  switchable off, short and self-ending with no loops, replays, or
  stacking, and capped for small screens and low-power devices.
- Exact-landing setback and lowest-total scoring pattern added in
  `catalog/patterns.md` — one keypad for the whole round in seating
  order, a shared progress track with marked totals, an automatic
  25-point drop on landing exactly on 50 or 100, the game ending
  when any total passes 100 with the lowest total winning,
  tie-breaker or shared tie, team sums, correction re-applying the
  rules from that round, and undo even after the finish.
- Foldable home screen spatial continuity pattern added in
  `catalog/patterns.md` — cover layout locked to one inner half in
  the same physical place, half-millimetre alignment calibration,
  the revealed half given to widgets, a continuous wallpaper
  across the hinge, and a local backup file.
- Foldable standby clock by pose pattern added in
  `catalog/patterns.md` — each folded pose keeping its own clock
  face chosen from hinge angle, in-place clock editing under the
  live clock, thin dim idle state within chosen night hours, large
  snooze and stop controls under a ringing alarm, call answering
  without leaving the clock, and an optional soft light under the
  tent pose.
- Voice-state orb and listening pill pattern added in
  `catalog/patterns.md` — one compact resting control opening in
  place into a pill, a bar wave tied to the actual voice level, a
  plain state label for listening, working, and speaking, separate
  stop and mute controls, a correctable transcript line, permission
  and no-microphone states with a typing route, and a steady
  reduced-motion form.
- Snorkelling site log and marine life collection pattern added in
  `catalog/patterns.md` — snorkelling kept as its own activity type
  beside deeper diving, species collection with first and last
  sighting dates and a not-seen-yet view, offline logging and site
  pages, secret sites, per-entry visibility, and a full-copy export.
- Figure skating attempt log and practice plan pattern added in
  `catalog/patterns.md` — session planned by element and repetition,
  one-tap honest attempt outcomes at the boards, code, name, and base
  value per element, clean-rate progress, program run-through, and
  blade hours with a sharpening reminder.
- Seed tray cell map and germination tick-off pattern added in
  `catalog/patterns.md` — the tray itself as a cell grid matching the
  physical tray, day-zero sowing record with honest germination
  windows, per-cell tick-off, the record following the plant to
  harvest, and a seed bank beside the tray.

- Listbox primitive added in `catalog/primitives.md` — an
  always-visible scrollable option list for choices worth comparing
  without opening a popup, one tab stop with arrow, type-ahead, and
  page keys, active highlight kept distinct from the selected mark,
  selection-on-move versus explicit confirmation stated plainly,
  multiple-select toggling and ranges with a chosen count, grouped and
  disabled options explained, stable empty and loading frames, and a
  caution where a library still marks the primitive as a preview.
- Hold-to-delete with timed undo pattern added in `catalog/patterns.md`
  — a sustained hold with a sweeping fill and changed label replacing
  the confirmation dialog for one valued item, early release cancelling
  quietly, keyboard hold driving the same fill, undo emerging from the
  same control with a five-second countdown ring while the item is
  genuinely held back, undo reversing in place, and stated boundaries
  against bulk deletion and truly permanent actions.
- Checkbox tree with
  running total
  pattern added in `
  catalog/patterns.m
  d` — whole
  branches or single
  end items ticked
  with mixed branch
  marks, a running
  count and weight
  total kept visible
  while the tree
  scrolls, a summary
  sentence whose
  branch names jump
  to each branch,
  search and only-
  chosen views,
  must-stay items
  with their reason
  kept in the total
  and in what is
  sent, lazy
  branches carrying
  counts until
  loaded with
  loading and retry
  lines, chosen
  items in unloaded
  branches counted
  and sent, and
  required, error,
  and disabled
  states with locale
  formatting.
- Resizable split pane
  primitive added in
  `catalog/primitives.md` —
  sizes held by the
  surrounding view so undo
  and presets are named
  size sets, every size
  reported together when a
  change ends, space taken
  from further panes once a
  neighbour reaches its
  minimum, each divider a
  named separator with
  position and limits,
  dragging and keys
  following reading
  direction, and stacking
  instead of shrinking
  below a readable minimum
  on narrow screens.
- Number field primitive
  added in
  `catalog/primitives.md` —
  typing and paste as the
  primary route with
  steppers as a secondary
  nudge, unit, step, and
  bounds stated beside the
  field, locale formatting
  for reading with lenient
  parsing on commit, empty
  kept distinct from zero,
  out-of-bounds values kept
  visible with the crossed
  bound named rather than
  silently clamped, and
  native form behaviour for
  submission, reset, and
  disabled fieldsets.
- Scroll-marker carousel
  controls primitive added
  in `catalog/primitives.md`
  — scrollable row built
  first as a plain list,
  paging arrows and marker
  dots added only where
  supported, dots as links
  for multi-item rows and
  as tabs only for
  single-slide views,
  scripted fallback where
  support is absent, named
  arrows and dots checked
  by announcement, current
  dot shown beyond colour,
  focus kept when an arrow
  disables, and a separate
  pause control where the
  row moves on its own.
- Announcement bar primitive
  added in
  `catalog/primitives.md` —
  slim strip above the main
  content for one short
  notice, rotating messages
  that pause on hover, focus,
  and reduced motion, every
  message reachable through
  controls, reserved height
  so content does not jump,
  and dismissal remembered
  per message with a route
  back.
- Copy tile primitive
  added in
  `catalog/primitives.md` —
  whole-tile button for a
  labelled value copied as a
  whole, one tab stop, other
  actions kept outside the
  tile, confirmation shown
  inside the tile without
  moving neighbours, full
  value copied where the
  tile shortens it, masked
  secret form, and a plain
  value with separate copy
  control where part of the
  value must be selected.

- Floating scroller primitive
  added in
  `catalog/primitives.md` —
  viewport-pinned synced
  horizontal scrollbar for
  tall wide tables, shown only
  while the region's own
  scrollbar is off screen,
  two-way sync with wheel,
  touch, and keyboard
  scrolling, space reserved so
  rows and pinned bars stay
  uncovered, and removal where
  the layout wraps instead.

- Ten-phase meld ladder and
  leftover-card scoring row
  added in `catalog/patterns.md`
  — up to six players, advance
  mode chosen before play
  (complete to advance, all
  advance, or free order),
  current phase and requirement
  per player, leftover-card
  scores entered apart from the
  phase-completed mark, board
  ordered by phase then points,
  tenth-phase finish with
  early-stop settlement,
  correction, saved history, and
  offline terms stated.

- Tile rack zero-sum scoring
  and blocked-pool difference
  row added in
  `catalog/patterns.md` — two
  to four players, tile chips
  one to thirteen with joker
  at thirty, winner collects
  other rack totals, round
  balances to zero, blocked
  pool scored by difference
  from the lowest rack,
  correction and saved game.

- Meld-minus-hand target
  scoring row added in
  `catalog/patterns.md` — two
  to eight players, target of
  three hundred, five hundred,
  one thousand, or custom,
  signed meld-minus-hand entry
  with negative rounds kept,
  live totals, leader, and
  distance to target, finish
  only with one leader, table
  mode, correction, guarded
  undo, on-device history,
  share options, and offline
  terms stated.

- Rotating wild rank and
  leftover card scoring row
  added in `catalog/patterns.md`
  — eleven rounds labelled with
  cards dealt and wild rank,
  leftover-card chips with the
  wild rank at twenty and joker
  at fifty, went-out marker
  locking zero, pinned names
  and totals with live rank,
  dealer tracking, correction,
  early finish, shared-win or
  tiebreak handling, and offline
  terms stated.

- Exact-bid trick game, dealer
  rule, and deal ladder scoring
  row added in `catalog/patterns.md`
  — seating-order names, ladder
  up and back down with the
  trump-card cost, dealer bidding
  last with the forbidden bid
  blocked and explained, tricks
  checked against cards dealt,
  exact-bid bonus and per-trick
  miss penalty re-scored across
  all rounds when changed, seat
  and rank views, manual entry,
  and limits stated.

- Gin rummy knock, deadwood,
  and undercut scoring row
  added in `catalog/patterns.md`
  — target and bonuses agreed
  before play, hand entered
  from both deadwood counts
  with the defender after
  laying off, knock, gin, big
  gin, undercut, and dead hand
  worked out with preview,
  box and game bonuses as
  named lines, correction and
  undo, and limits stated.

- Spades partnership bids, nil,
  and bag tally scoring row
  added in `catalog/patterns.md`
  — seating-order names with
  partners opposite, bids saved
  before the hand, tricks
  checked to thirteen, combined
  side contract with preview,
  nil and blind nil scored
  apart, bag tally carried and
  warned near ten, correction
  and undo, and limits stated.

- Canasta canastas, red threes,
  and opening minimum scoring
  row added in
  `catalog/patterns.md` — game
  preset with usual values
  filled in, two-layer hand
  entry of tapped bonuses and
  typed card points, red-three
  sign shown before commit,
  first-meld minimum per side
  shown and never checked,
  nobody-went-out control,
  just-type-the-totals path,
  correction and undo, and
  limits stated.

- Pinochle bid, meld, and counters
  scoring row added in
  `catalog/patterns.md` — deck and
  number-scale preset, four-number
  hand entry with the other side's
  counters filled in, made or set
  stated in words, no-counter meld
  loss, threw-it-in and just-type-
  the-scores paths, run-and-
  marriage overlap, correction and
  undo, shared table code, and
  limits stated.

- Hearts penalty total
  and shoot-the-moon scoring
  row added in
  `catalog/patterns.md` —
  target and house rules
  agreed before play, lowest
  total wins, moon rule stated
  in advance with both results
  previewed when the shooter
  may choose, hand checked
  against twenty-six entered
  so far, pass direction and
  dealer shown, correction
  and undo, saved game, and
  limits stated.

- Euchre makers, march,
  and lone-hand scoring
  row added in
  `catalog/patterns.md` —
  target and defending-alone
  variant agreed before play,
  each hand entered as makers
  plus outcome so a euchre
  lands on the defenders,
  march and lone-hand values
  priced beside the choices,
  preview line before
  committing, thrown-in hand
  given nothing to enter,
  correction and undo
  including after the win,
  and limits stated.

- Farkle bank-or-bust turn,
  hot dice, and final round
  row added in
  `catalog/patterns.md` —
  target, entry threshold,
  and scoring table agreed
  before play since published
  forms differ, one-tap
  combination pad tracking
  dice used, unbanked pile
  shown apart from banked
  score, bust as an explicit
  control, hot-dice reset
  with the banking question
  stated, final round opened
  in the open with turns
  remaining named, correction
  and undo including from
  the winner screen, and an
  end-of-game recap.

- Bunco head-table bell,
  partner rotation, and
  personal tally row added
  in `catalog/patterns.md` —
  table count, sets, target,
  and rotation variant agreed
  before play, random first
  seating with a named ghost
  seat, round target shown
  large, team tally kept
  apart from personal wins,
  losses, and bunco counts,
  only the head table ringing
  the ending bell, winning
  pairs confirmed before
  anyone moves, and the next
  seating given as a movement
  list with partners split.

- Five-dice scorecard,
  upper bonus, and joker
  placement row added in
  `catalog/patterns.md` —
  single or triple-column
  card and the joker rule
  agreed before play, upper
  boxes entered by count,
  fixed boxes scored or
  zero, typed dice totals
  checked against the dice,
  distance to the 63 bonus
  line shown with a par
  view, repeat five-of-a-kind
  bonuses counted apart
  from the box, and joker
  placement guided step
  by step.

- Word-tile scorekeeper,
  challenge settlement, and
  unseen-tile tracker row
  added in `catalog/patterns.md` —
  word list and challenge rule
  agreed before play, bonus and
  blank marks entered per tile,
  cross words scored as named
  words, no checking while
  typing so a word is looked up
  only on challenge, a failed
  challenge removing the whole
  play, unseen tiles tracked
  apart from the bag, and
  leftover settlement previewed
  before it is applied.

- Book club pick vote and meeting,
  Backpacking gear library and
  pack weight, and Tide pool zone
  guide and stamp logbook rows
  added in `catalog/patterns.md` —
  suggestions collected before a
  counted vote with personal
  progress kept apart from the
  club finish, pack weight split
  into base, consumables, worn,
  and total from one gear library,
  and shore zones drawn at the
  current sea height with a go
  signal and a stamp logbook that
  never gives away the place.
  Roadmap actions 917 to 919 added
  (seed tray cell map, climbing
  route logbook, radio-control
  aircraft hangar).

- Dominoes pip count,
  blocked round, and
  partnership scoring row
  added in
  `catalog/patterns.md` —
  variant and target settled
  before play, seat-ordered
  remaining-pip entry with a
  tile-by-tile counter,
  went-out and blocked
  settlement previewed with
  the arithmetic named,
  partnership totals and
  lowest-hand tie handling,
  all-fives difference and
  final-result rounding kept
  apart from last-play
  points, and round history
  corrected entry by entry.

- Riichi mahjong han, fu,
  and table points row added
  in `catalog/patterns.md` —
  table rules settled before
  the first hand, quick han
  and fu entry showing what
  each player pays, fu
  walkthrough by set, pair,
  and wait with every item
  explained, winning-pattern
  helper with concealed-only
  patterns disabled for an
  open hand, payment table
  checked both ways, and
  table tracker moving
  points, sticks, repeat
  counters, and the deal in
  one confirmed step with
  draw settlement and undo.

- Duplicate bridge movement,
  traveller, and matchpoint
  scoring row added in
  `catalog/patterns.md` — field
  size, movement, and sit-out
  settled before the first
  board, printed table cards and
  travellers with pairs filled
  in, entry by contract and
  tricks with preview or by
  typed score with impossible
  scores warned, special scores
  named in words, provisional
  standings with percentages and
  shared ties while final
  rankings wait for every
  result, and correction history
  kept.

- Backgammon match score,
  doubling cube, and shared
  board row added in
  `catalog/patterns.md` —
  match length and cube
  availability at match point
  stated before the first
  roll, plain, gammon, and
  backgammon wins read from
  the final position at the
  cube value, legal landings
  marked with hit rings and
  bear-off tray state, undo
  until the turn is confirmed,
  and shared-board dice and
  cube offers held in one
  record both sides read,
  with a visitor link that
  watches without a seat.

- Online air hockey match
  clock, referee fouls, and
  room entry row added in
  `catalog/patterns.md` —
  ranked, room-code, practice,
  and one-phone entry kept
  apart, goal width, puck
  count, and length set before
  play, the chosen minutes
  mapped onto a nought-to-
  ninety clock with sudden
  death on a tie, corner-
  holding escalating to a ten-
  second freeze and then a
  free shot, a warned growing
  goal for camping, and only
  ranked matches writing to
  rating and history.

- Candlepin and duckpin
  three-ball scoresheet row
  added in
  `catalog/patterns.md` — game
  chosen and locked before
  play so candlepin deadwood
  and duckpin swept pins never
  share averages, one tap per
  ball capped at pins standing,
  strike, spare, and ten-box
  marks kept distinct because
  only the first two earn
  bonuses, running totals
  filled in once bonus balls
  are known, tenth box always
  three balls with a fresh rack
  after a strike or spare, and
  a third ball recorded even
  when it misses.

- Nine-pin skittles hand and
  leg scoring row added in
  `catalog/patterns.md` — form
  chosen and locked before
  play, thrown form scored by
  throws taken with a single
  left pin adding one and five
  for pins standing after four
  throws, three-ball form
  scored by plain pin sum with
  an early clearance resetting
  the diamond toward a 27
  hand, front-pin-first rule
  settled and shown on the
  sheet, and pin-setter duty
  kept in rotation.

- Table football goal, serve,
  and possession-clock scoring
  row added in
  `catalog/patterns.md` — goal
  target and win-by-two variant
  agreed before play, own goals
  and bounce-out goals counted
  as entered, conceding side
  shown as next server,
  midfield and other-rod
  possession clocks with expiry
  as a possession change,
  timeouts counted per game,
  spin and dead-ball restarts
  entered as events, and rod
  duties named for doubles.

- Disc-and-bottle drop scoring
  and catch defence row added
  in `catalog/patterns.md` —
  only the throwing side scores
  and only for what the defence
  fails to catch, dropped disc,
  dropped bottle, and both
  entered by outcome, one-point-
  per-drop variant kept apart,
  finish and bust rule agreed
  before play, low-disc and
  live-bottle edge rules settled
  in advance, cap, skunk, and
  head-start options stated
  plainly, and shared scoreboard
  viewing kept apart from entry.

- Washer toss cup-and-box
  cancellation scoring row added
  in `catalog/patterns.md` —
  scoring variant and finish rule
  locked before play, cup, box,
  and outside counts entered after
  every washer is thrown, matched
  washers cancelled in pairs with
  the remainder awarded to one
  side only, scoring side throwing
  first at the next end, exact-21
  and two-clear finishes, three-
  hole board values kept apart,
  and a setup and safety card for
  distance and standing places.

- Roundnet fixed serve-order
  scoreboard row added in
  `catalog/patterns.md` —
  one-tap rally winner with
  one-tap undo, serve order fixed
  before the first serve with a
  four-player loop and rotation
  reminders, winner-serves and
  hidden-serving choices, win by
  two with optional hard cap and
  deuce serving, best of three,
  serve against receive point
  split, and a sunlight-readable
  offline court layout.

- Tchoukball event-log scoreboard
  and shared match sheet row added
  in `catalog/patterns.md` —
  detail level from final score
  alone to point-by-point chosen
  before play, only teams and a
  chronological log stored with
  score, period, and phase derived
  from it, point scored kept apart
  from point given by a fault,
  corrections appended rather than
  history rewritten, replay to any
  moment, versioned open sheet
  with a checking schema, unknown
  fields ignored, draft status
  stated plainly, and offline hall
  use with export between tools
  without retyping.

- Gateball and golf croquet hoop
  and clock scoring row added in
  `catalog/patterns.md` — branch
  between ten balls through three
  gates and a goal pole and
  hoop-by-hoop golf croquet agreed
  before the first stroke, each
  point entered by ball and gate
  or hoop, 30-minute match and
  10-second stroke clocks with
  spoken and wrist cues, foul,
  out-ball and absence log with
  undo, time-up, extension and
  tiebreak handling stated before
  play, tactics board and saved
  plays kept apart from the live
  score, offline rule cards and
  glossary, and offline and
  no-account terms stated plainly.

- Quoits and ring toss ringer and
  leaner scoring row added in
  `catalog/patterns.md` — branch
  between a single hob and a
  numbered peg board agreed before
  the first ring, each ring entered
  by outcome, end scoring worked
  out from the rings with stacked
  ringers and cancellation at the
  hob and a live leaner knocked
  home by a later ring on the
  board, impossible scores refused
  with the reason, house rules as
  non-contradictory switches,
  set-up drawing with distances
  and substitutes, argument
  answers, undo even after the
  winning end, result card, and
  offline and no-account terms
  stated plainly.

- Disc deflection goal scoring and
  instant slot win row added in
  `catalog/patterns.md` — finish and
  bust rule agreed before the first
  throw, each throw entered by named
  outcome rather than bare points,
  the instant slot win kept on its
  own confirmed control apart from
  the 0 to 3 entry, points still
  needed and bust-triggering outcomes
  named near the finish, the bust
  rule applied on the board or its
  absence stated plainly, undo and
  past-throw correction, shared
  viewing or scoring by scanned
  code, and offline, no-account,
  affiliate-link, and no-affiliation
  terms stated plainly.

- Crokinole round scoring and
  centre-hole 20s row added in
  `catalog/patterns.md` — scoring
  branch agreed before the first
  disc, dedicated centre-hole
  controls tapped as 20s are sunk,
  ring entry with line-touching
  discs scoring lower, round
  differential and match points
  shown before confirming,
  alternating starter, large
  landscape table display, undo
  and past-round correction,
  history and head-to-head counts,
  live spectating terms, offline
  scoring, and price, advertising,
  and data-use terms stated
  plainly.

- Mölkky pin-tap scoring and
  exact-50 finish row added in
  `catalog/patterns.md` — fallen pins
  tapped as the entry, one pin scoring
  its number and several scoring the
  count, exact finish and drop-back
  shown before confirming, miss streak
  warned at two, house rules agreed
  before the first throw, play on for
  second and third, sunlight theme,
  undo, history counts, result sharing,
  and advertising and data-use terms
  stated plainly.

- Kubb pitchside tap scoring and
  king-last finish row added in
  `catalog/patterns.md` — the half
  being thrown at fills the screen,
  fallen kubbs tapped where they
  stood, turn, batons left, and
  toss-back tracked, field before
  baseline before king with an
  early-king warning, optional
  thrower detail, undo and past-turn
  correction, plain-text score
  sheet, replay, and limits stated
  plainly.

- Ladder toss rung scoring and
  exact-21 finish row added in
  `catalog/patterns.md` — rounds scored
  only once every bola has been thrown,
  hanging bolas counted by rung with the
  bonus shown separately, count-all or
  cancellation and the finish agreed
  before the first throw, bust and
  overtime handling stated, round log,
  undo, and limits stated plainly.

- Cribbage pegging, hand and crib count
  order row added in
  `catalog/patterns.md` — points pegged
  as they happen during play, hand and
  crib counts entered separately, strict
  count order with an immediate finish
  at 121 or 61, skunk lines flagged
  rather than weighted silently, house
  rules agreed before the first deal,
  match tally, editable past scores,
  undo, on-device saving, and limits
  stated plainly.

- Petanque and bocce end scoring and
  held-end points row added in
  `catalog/patterns.md` — only the side
  holding the end scores, one point for
  each of its balls inside the other
  side's closest ball, count capped at
  the balls thrown, format agreed first
  (petanque to 13, bocce to 12 or 16),
  board locking at the target, end log
  with whole-end undo, and limits
  stated plainly.

- Horseshoe ringer cancellation scoring
  and exact-landing bust row added in
  `catalog/patterns.md` — shoes marked
  as ringer, closer, or miss rather than
  points entered, ringers cancelling one
  for one with only the net difference
  scoring, a tied inning decided only by
  a single unmatched closer shoe, game
  to 21 or the longer count-all match
  agreed first, must-land-exactly bust
  as a switch where an overshooting
  inning adds nothing, whole-inning
  scoring and undo for both players
  together, and limits stated plainly.

- Cornhole cancellation scoring and
  bust house rule row added in
  `catalog/patterns.md` — bags entered
  as hole and board counts rather than
  points, round totals cancelled so
  only the difference is added and an
  equal round is a wash, hole plus
  board capped at the four bags thrown,
  target of 21 reached or passed by
  default, exact-21 bust back to 15 as
  a house-rule switch left off by
  default, rule changes starting a new
  game while renaming keeps the score,
  round history with undo reversing any
  bust reset, and limits stated plainly.

- Table shuffleboard frame scoring and
  hammer turn row added in
  `catalog/patterns.md` — table game
  stated apart from the deck game, target
  of 15 or 21 agreed first, only the side
  with the furthest puck scores and only
  for pucks beyond the opponent's best,
  zone values with the lower zone on a
  touched line and 4 for a hanger, blank
  frames entered deliberately, hammer
  passing to the side that did not score
  and switching after a blank frame,
  frame history with correction and undo,
  read-only live link, and league
  standings kept apart by target and
  format.

- Crossword solving, pencil mode, and check or reveal, Sudoku notes,
  candidates, and teaching hints, and Dollhouse scale conversion and
  cut list rows added in `catalog/patterns.md` — checking stays free
  while revealing shows its hint cost before the spend, a sudoku hint
  teaches the move before giving the digit, and scale conversion
  works in both directions with the nearest named scale and its
  deviation stated. Roadmap actions 914 to 916 added (tide pool zone
  guide, snorkelling site log, figure skating attempt log).

- Ultimate game clock, pull countdown,
  calls, and spirit scoring row added in
  `catalog/patterns.md` — rule preset or
  custom times named before the first pull,
  one-screen board with game clock, score,
  call timers, pull, and timeouts,
  automatic pull countdown with audible
  marks paused by a pre-pull timeout, eight
  explained call categories recorded with a
  resume timer and plain wording that the
  board decides no penalties in a
  self-officiated game, one-tap goals with
  optional assist and scorer, timeout quota
  renewed at halftime, global pause,
  scoresheet export, event fixtures with
  import review, take-over between devices,
  corrected results updating fixture and
  table, live public link publishing scorer
  and assist names only, and five-category
  spirit scoring after the final point with
  per-game code, offline saving, live
  spirit table, low-score alerts, comment
  visibility choice, and self-score beside
  opponents' scores.
- Roller derby jam clock, penalty box, and
  crew stations row added in
  `catalog/patterns.md` — bout setup with
  teams and rosters checked before the first
  jam, six-character code joining separate
  scoreboard, jam timer, scorekeeper,
  penalty, lineup, and penalty box stations
  without an account, period, jam, and
  lineup clocks in one sequence with lead
  and call-off state, score per jam and per
  scoring pass with correction and undo,
  blocker and jammer box seats apart with
  stand warning, jammer swap, and carry-over
  between jams, bench countdowns and next-
  jam lineup planner, venue and stream
  displays and read-only spectator follow
  from the same state, brief connection-drop
  tolerance with queued entries and stale
  figures marked, and no personal
  information collected from volunteers.
- Dragon boat crew lineup, balance, and
  session tracking row added in
  `catalog/patterns.md` — roster with role,
  preferred and excluded side, weight, and
  power rating, pending entries until claimed,
  recurring sessions with one-tap replies,
  answer deadlines, guests, and absences,
  ten- and twenty-paddler seating by drag
  and drop with left-right and bow-stern
  balance updating on every move,
  position-weighted trim, automatic lineup
  from those attending with excluded sides,
  stroke seats, and pinned seats held,
  saved lineups per boat, seating chart
  shared without weights, live distance,
  pace, stroke rate, and metres per stroke
  with wrist heart rate and splits, route
  and split review beside the lineup that
  paddled, interrupted recording recovery,
  race calendar with lanes, results, and a
  start notice, club roles, emergency
  contacts, and wind safety level.
- Canoe polo match clock, shot clock, and
  card exclusion board row added in
  `catalog/patterns.md` — match, team, and
  player details imported and checked before
  the opening sprint, two halves of up to ten
  minutes with shorter club lengths named
  ahead, five on the water from a squad of
  up to ten, sixty-second shot clock with a
  forty-second reset after a kept shot and a
  free-shot flag on expiry, five-second
  possession reminder kept apart from the
  team clock, green, yellow, red, and black
  cards entered by player with two-minute
  sit-out timers, early return on the
  qualifying goal, substitute release after a
  red card, whole-game short-handed state and
  next-game absence after a black card,
  bench-card reduction of the on-water count,
  rolling substitution check at the
  substitutes area, live time, score, period,
  and penalties sent to the tournament record,
  pitch display with two shot clocks, break
  screen kept apart from match state, and a
  training shape controlled from a phone or
  tablet.
- Sepak takraw set scoring, three-serve turn,
  and tekong rotation row added in
  `catalog/patterns.md` — format picker for regu
  three a side, doubles two a side, or quadrant
  four a side named before the first serve,
  rally scoring to twenty-one won by two up to a
  cap of twenty-five with two sets winning the
  match, serve changing every three points with
  the remaining serves shown and changing after
  each point at deuce, tekong serving every turn
  in regu or players taking turns named before
  the turn changes, first server of each set and
  how it was settled recorded with a
  change-of-ends prompt in a deciding set,
  substitutions counted per set with a line-up
  carry-over choice between sets, red card
  logged with its point and sending-off scope,
  classic side-out, quick single-set, and
  rally-winner-serves shapes kept apart by name,
  team-event regu order attached to the series
  of regus, rally log undo restoring score,
  serve turn, and server together, spectator
  link, television display, and stream overlay
  driven from the same state, and the free
  no-account ground stated plainly.
- Korfball match clock, two-goal zone switch,
  and match log row added in
  `catalog/patterns.md` — match formats of
  two by twenty-five, four by ten, or two
  by twenty minutes for schools set before
  the first throw-off and kept on the log,
  goals counted across both teams towards
  the zone change with the running count
  shown beside the score, switch-zones
  reminder raised on the second goal and
  kept visible until the bench confirms,
  switch written into the log at that
  minute, goals and penalty goals recorded
  with scorer name or number and match
  time, yellow card as warning and red
  card as sent off with sent-off players
  out of later scorer picks, extra time
  and golden goal as separate closing
  states for a level knockout match,
  six-character match code attaching the
  result to its draw or league log, stream
  overlay driven from the same state,
  browser use with nothing to install, and
  the free ground stated plainly.
- Floorball match clock, penalty queue, and
  secretariat sheet row added in
  `catalog/patterns.md` — period formats of
  three by twenty, three by fifteen, or two
  by twenty minutes set before the first
  face-off and kept on the sheet, countdown
  with tenths in the final minute beside
  elapsed match time, intermission countdown
  with quick skip, thirty-second timeout
  countdown with buzzer, goals and assists
  by jersey number validated against the
  roster, every penalty kind with player
  number and searchable infraction code, at
  most two bench penalties running per team
  on a full court and one on a small court
  with a visible deferred queue ordered
  shortest or hardest first, coincident
  penalties paired automatically, running
  penalty clocks agreed across control
  screen, hall display, and local-network
  stream overlay, one match sheet with
  officials by role, a second-page annex for
  incidents and protests, signatures
  captured on the sheet, one-tap printing
  and portable export, fully offline working
  with state saved at every event, no
  account, advertising, or tracking, and the
  price ground stated plainly.
- Rocket apogee prediction, recovery sizing,
  and flight log row added in
  `catalog/patterns.md` — offline field use
  with no account, predicted apogee and top
  speed always shown with their error band,
  altitude and velocity charts over time,
  parachute sizing both ways with a safe-band
  check in words and a wind-drift estimate,
  field elevation and temperature refinement
  with inputs shown, certified motor list held
  on the device and date-stamped, flight log
  with predicted beside measured apogee and
  motor taken from inventory, landing place,
  highest and fastest flight, total impulse,
  certification progress, ground tracking
  estimate that does not replace an onboard
  altimeter, one-page proof report with
  assumptions printed and labelled
  self-reported, safety code wording, and free
  rocket and flight counts stated before the
  renewing paid terms.
- Freezer inventory, use-first order, and
  printed label scan row added in
  `catalog/patterns.md` — every freezer with
  its own compartments and colour, item record
  with quantity, unit, photograph, category,
  notes, and expiry date, use-first grouping
  by expiry priority with compact counts
  following search and filters, expiring-soon
  and expired marks in words, reminders on
  the day or 1, 3, or 7 days ahead at a
  chosen time, printed scannable labels for
  bags and containers with a typed fallback,
  product barcode scan recognised next time
  beside equal hand entry, household sharing
  showing who took what, sync under an
  account or offline keeping with no account,
  backup, export, import, and permanent
  deletion, metric or imperial units, and
  free terms with no advertising or
  subscription stated plainly.
- Brick set completion, loose piece scan, and
  parts to buy row added in
  `catalog/patterns.md` — piece in hand scanned
  for number, name, and colour with consent for
  recognition stated and withdrawable, box number
  read on device, missing-from matches with
  counts, progress to a dated completion, one
  parts-to-buy list grouped by set, colour, or
  type excluding loose stock, piece search with
  its limit stated, loose pieces held apart with
  set ideas and bin leftovers, find-a-set from a
  few pieces, figure completeness, imported
  parts lists tracked like sets, sell-a-set
  summary with own price entry, store price
  comparison with shipping excluded and
  commission stated, offline catalogue, and free
  limits counted plainly beside renewing and
  lifetime terms.
- Perfume wardrobe, scent diary, and wishlist
  pipeline row added in `catalog/patterns.md` —
  bottle record with note pyramid and searchable
  notes, quick-fill with hand entry, decant split
  tracking volume in both, finished-bottle
  archive, daily pick from the person's own shelf
  with reasons shown, rotate prompt, two-tap wear
  log with backdating and a later staying-power
  check-in, monthly diary by scent family, cost
  per wear and projected empty date, wishlist
  buying pipeline from curious to verdict with
  sample wears, shelf-fit warning, layering
  recipes with spray ratio, and the free bottle
  limit, advertising, renewing terms, and sync
  scope stated plainly.
- Fishing catch log row extended in
  `catalog/patterns.md` — live session from a
  spot with a running bar showing elapsed time
  and fish count, one-thumb logging of casts,
  bites, missed bites, and lost fish with the
  bite graph kept in view, ending a session
  opening what was caught, a closing report of
  what caught, what blanked, and what to change
  with the first report free, next-session
  planning from the angler's own log with up to
  three venues compared and starter questions
  where history is thin, a net of small fish
  logged as one catch, peg history kept per
  peg, spreadsheet and photograph import with
  undo, river level and bite windows per spot
  with alerts and close-season reminders, and
  the free spot limit stated as a number.
- Candle pour, cure, and burn test record row
  extended in `catalog/patterns.md` — how many
  candles can be made right now from the shelf
  with the limiting supply named, a planned
  batch checked against every supply before
  pouring, completed batches moving into
  finished stock under their lot code with
  cured, ready, sold, and shipped counts kept
  separate, sales summarised by week, month,
  or year beside expenses and event costs, a
  to-ship list sorted by ship-by date with
  tracking numbers saved, price tiers and the
  free ground stated plainly beside renewing
  terms, and on-device use without an account
  with optional sync and deletion.

- River paddle float-time, gauge, and daylight
  planner row added in `catalog/patterns.md`
  — float time as an honest range from current
  flow, wind, stops, and portages with stretch
  times and own-pace calibration stated, every
  gauge number carrying source and age with
  plain flow bands, latest launch and turn-back
  times worked back from darkness with a live
  daylight margin, offline launches, portages,
  and dams with low-head dams highlighted where
  mapped, a private float plan with overdue
  alert and one press-and-hold off-water
  confirmation, and safety features never
  placed behind payment.

- Surf session journal and board quiver row
  added in `catalog/patterns.md` — a finished
  surf saved from the spot name alone with gear,
  rating, and conditions optional, suggested
  recent gear reviewed before saving, resumable
  drafts, an elapsed-time timer labelled as such,
  board comparison only from rated single-board
  sessions at one spot with no winner from thin
  samples, conditions fetched only when asked, a
  best-window aid withheld when evidence is thin,
  and ride figures labelled estimates that never
  override corrections on re-import.

- Barbecue smoker cook log and serving-time
  planner row added in `catalog/patterns.md`
  — a plan worked backwards from serving time
  by cut, weight, and how hot the pit runs,
  cut templates with pit range, target, wrap,
  rest, and wood, pit and internal readings
  on one curve, stall detection across three
  flat readings over twenty minutes with an
  adjustable window and wrap reminder, a
  trim-to-carve checklist adapted to the cut,
  stage alerts, finished cooks kept with curve
  and stage history, and the paid boundary
  stated before the first cook is set up.

- Home canning batch, tested process timer, and
  pantry shelf row added in `catalog/patterns.md`
  — batches shown as the jars they made on one
  shelf, processing times quoted only from tested
  tables with the source shown and altitude and
  gauge adjustment, no invented times, a step
  timer that restarts processing after a pressure
  drop, a seal check before jars count as stock,
  printed labels with scannable codes, eat-first
  flags for the oldest jars, next-season targets
  from actual use, and a shared household shelf.

- Disc golf round scorecard row extended in
  `catalog/patterns.md` — points scoring with a
  picked-up hole scoring nought, one private note
  per saved hole, putting games beside the round,
  swapping a score typed for the wrong player,
  what players behind need to tie on the last
  three holes, format rules changed mid-round
  with scored holes kept, a day summary and
  badges from finished rounds, spoken next-hole
  and throwing order, plain-text treatment of
  text from files and other devices, merge and
  replace restore that never lose the card, and
  league tables that stay honest when a player
  leaves.

- Bonsai collection and care log row extended in
  `catalog/patterns.md` — frost, heat, and heavy-rain
  warnings for outdoor trees from a chosen city and
  alert time rather than continuous location, a home
  screen widget naming trees due today, soil and
  fertiliser inventory with its free cap stated,
  free guides in every category with the paid
  boundary marked ahead, reminders without guilt
  wording, portrait journal photographs shown in
  full, and a free archive export with a printable
  card and original photographs per tree, with free,
  one-time, and renewing limits stated plainly.

- Tea journal, steep timer, and tasting log row
  added in `catalog/patterns.md` — a suggested
  temperature, time, and leaf per tea that follows
  the person's own numbers after two overrides in a
  session, a lock-screen steep timer whose stop
  logs the real elapsed time, shortcut starts, a
  collection recording source, price paid, brewing,
  and taste, origin stamps for varieties actually
  brewed, habit and year summaries with counts
  behind them, a share card that never carries
  notes or photographs, and plain free, paid, and
  data-linking terms.

- Amateur radio contact log row extended in
  `catalog/patterns.md` — confirmation chances
  ranked by the country, band, or grid credit they
  would add, stable incoming-request history matched
  on request-time and same-day evidence with a review
  and recovery path, manual sync waiting on active
  log work and naming its holder, no overlapping
  workflows changing the active log mid-sync, paged
  journal import with a saved cursor and read-only
  token, and preview limits stated ahead of use.

- Miniature railway layout planner and stock roster
  row extended in `catalog/patterns.md` — track
  drawn on a room outline with walls, aisles, and a
  room photograph, several decks with height,
  ceiling clearance, reach from the aisle, and
  hide or lock, out-of-reach and too-close findings
  shown against their limits, a plan summary with
  named versions compared side by side, and joiners,
  feeders, and risers counted with an open spare
  allowance.

- Aquarium care and water log row extended in
  `catalog/patterns.md` — a dosing history with each
  product tied to the values it affects, dosing shown
  on a second chart axis as a daily average, pump-head
  amounts read over the home network or reminder
  tick-offs recording the scheduled dose, backdated
  readings and a previewed spreadsheet import that
  skips duplicates, shared photographs stripped of
  location data, and watch-level caps for slow-moving
  values.

- Soap batch, mould, and cure record row extended in
  `catalog/patterns.md` — the working behind every lye
  figure shown oil by oil, water stated three
  interchangeable ways, bar qualities previewed before
  pouring, acids counted in the lye, similar-oil swaps
  recalculated, a bench weigh mode with a correction
  entry for mis-weighed ingredients, soap-day planning
  across batches, recipe sharing without an account,
  and a fault guide keyed to the cured bar.

- Street book exchange box,
  Plant swap event, and
  Jigsaw puzzle swap and loan
  rows added in
  `catalog/patterns.md` —
  taking a book requires
  nothing in return, swap
  fairness is stated in the
  invitation before anyone
  arrives, and every puzzle
  box carries its condition
  on a slip. Roadmap actions
  911 to 913 added (dollhouse
  scale conversion, book club
  pick vote, backpacking pack
  weight).

- Rowing ergometer live split, stroke metronome, and pace race row
  added to `catalog/patterns.md` — live split, rate, distance, and
  heart rate from the machine, a drive-and-recovery metronome with
  the target rate adjustable mid-piece, pace zones derived from a
  2,000 metre test, and races against a best time, the last
  session, or a pace boat.

- Pool drill cards, coach walkthrough, and weakness stats row
  added to `catalog/patterns.md` — each drill dealt as layout,
  cue ball, and rule cards set up on a real table, a skill
  rating set from the first drills, a shot-by-shot coach
  walkthrough on request, and stats by skill area showing
  which part of the game is costing frames.

- Scale kit shelf, build stages, and paint bench check row added
  to `catalog/patterns.md` — each kit in one shelf state by
  category and scale, builds moving through ten named stages
  with sub-assemblies and editable cure timers, paint bottles
  checked before a stage starts, and on-device terms stated plainly.

- Magnet fishing haul log and scrap disposal record row added
  to `catalog/patterns.md` — each session tied to its water,
  access point, and permission note, every haul sorted into
  kept, scrapped, handed in, or left for collection, disposal
  destination and weight removed recorded, and dangerous finds
  treated as a stop with the place marked from a safe distance.

- Queen rearing graft, cell calendar, and emergence window row added
  to `catalog/patterns.md` — a series planned from the transfer
  date and brood age, with laying worked out backwards, dated
  acceptance, capping, distribution, and emergence milestones,
  emergence shown as an estimate window rather than a deadline,
  and calendar export labelled a snapshot.

- Herbarium press, bench queue, and mounted sheet row added
  to `catalog/patterns.md` — each specimen in one plain state
  with home counts for total, under press, on the bench, and
  mounted, days-in-press beside its place, a dated almanac for
  checking, turning, and paper changes that keeps overdue jobs
  visible, and a ready-to-mount queue ordered by waiting time.

- Backyard poultry egg count, flock groups, and incubator log row added
  to `catalog/patterns.md` — a simple free count that grows into
  group and species records without re-entry, egg stock beside the
  daily collection, bird cards with a stated leaving reason, feed
  stock with days remaining, unpaid and pre-order notices, and an
  incubator timeline held offline.

- Cave survey shots, sketch, and way-out guide row added
  to `catalog/patterns.md` — instruments kept apart by role,
  agreeing shots grouped into legs with splays and backsights
  attached, plan and profile sketched with a fixed symbol set,
  a dark station screen showing the way out and nearest leads,
  and the whole cave pack held offline.

- Paddling session logbook, route plan, and shore contact row added
  to `catalog/patterns.md` — one-button start by craft, conditions
  sentence labelled as a forecast, plotted route with off-course
  alerts, live sharing to named shore contacts with an overdue time,
  logbook with splits and an editable forgotten finish, and a year
  review counted from recorded sessions.

- Miniature railway throttle, track plan, and decoder workshop row added
  to `catalog/patterns.md` — roster with named function keys, one-tap
  emergency stop, tappable track plan, blocks and routes with a test
  run, read-first decoder programming with backups, and an import
  report before trains run.

- Streaming household viewer profiles pattern extended — the four layers
  named separately, every default inspected rather than assumed low, the
  exceptions stated beside the control they weaken, and the setup check
  playing a title rather than only reading the profile list; roadmap
  action 905 corrected to describe the crossword row its title already
  named, and actions 908 to 910 added to the roadmap plan.

- Ant colony diary,
  worker count, and
  nest-move prompt row
  added to
  `catalog/patterns.md` —
  each colony kept by
  species and setup,
  numbered photo and
  video counts checked
  before saving, and a
  plain prompt when a
  test-tube colony is
  ready for a nest.

- Vinyl pressing catalogue,
  shelf value, and spin log
  row added to
  `catalog/patterns.md` —
  exact pressing found by
  barcode, catalogue
  number, or dead-wax
  markings, value by
  condition grade beside
  price paid, wantlist
  target prices, and an
  offline owned check for
  the record shop.

- Espresso shot and brew
  dial-in log row added to
  `catalog/patterns.md` —
  live ratio as dose and
  water are typed, one
  named change from the
  tasted cup, grind advice
  in the person's own
  clicks, and a bean shelf
  with a freshness clock
  and grams remaining.

- Astrophotography framing,
  exposure plan, and
  integration log row added
  to `catalog/patterns.md` —
  sensor drawn to scale on
  the star chart, sampling
  verdict with the binning
  that fixes it, untracked
  exposure rules beside a
  drift slider, clean
  stretches marked on the
  dusk-to-dawn timeline, and
  integration totalled per
  target across sessions.

- Watch accuracy, wear
  rotation, and service
  log row added to
  `catalog/patterns.md` —
  rate measured three ways
  against atomic time with
  a confidence score on
  listening readings,
  timing runs charted as
  worn, wear logged by
  swipe, and service warned
  ahead from years since
  the last visit and the
  rate trend together.

- Fountain pen ink
  rotation, flush
  reminder, and swatch
  library row added to
  `catalog/patterns.md` —
  every loaded pen listed
  with its ink and day
  count, a flush-soon flag
  at a threshold the owner
  chooses, swatches drawn
  the way the ink behaves,
  and a colour wheel that
  shows where the shelf
  is thin.

- Dog agility course map,
  build list, and timed
  runs row added to
  `catalog/patterns.md` —
  course drawn to scale
  with the dog's path and
  its length, rule-book
  findings kept as hints,
  a build list measured
  from two sides of the
  ring, and runs timed
  with faults and refusals
  on the shared map.

- Falconry weight,
  feeding, and hunt log
  row added to
  `catalog/patterns.md` —
  separate flying and moult
  targets, tomorrow's weight
  estimated from the bird's
  own records, and a
  morning weigh-in that
  names birds still to weigh.

- Letterboxing clue,
  itinerary, and stamp find
  log row added to
  `catalog/patterns.md` —
  clues saved offline,
  boxes reordered into a
  day itinerary, word-of-
  mouth boxes kept beside
  listed ones, and finds
  recorded at the box.

- Amateur radio contact log
  row extended in
  `catalog/patterns.md` —
  a station spotted on the
  tuned frequency fills the
  entry in one tap, typing
  shows place, distance,
  heading, and new-country
  standing, and contacts
  others logged wait for
  one-tap import, confirmed
  only when both records
  match.

- Deep-sky observing planner
  and log row extended in
  `catalog/patterns.md` —
  picks are fitted to the
  person's own telescopes
  and eyepieces with field
  and exit pupil drawn to
  scale, the red surface
  carries its own keyboard
  and voice capture with no
  white flash, and programme
  exports are checked
  against each programme's
  rules before submission.

- Orienteering course with
  virtual controls row
  extended in
  `catalog/patterns.md` —
  the watch shows the next
  code and the clocks but
  no arrow and no distance,
  punching is a deliberate
  press, and a course can
  be recorded by walking it
  or typed in with every
  unreadable line named.

- Bouldering session log row
  extended in
  `catalog/patterns.md` —
  grades stay in the system
  logged, a pyramid and a
  plain-words half-send level
  sit beside the attempt
  history, and every try on
  a project reads on one
  chart from first fall to
  send.

- Candle pour, cure, and
  burn test record row
  extended in
  `catalog/patterns.md` —
  the whole fill weight is
  split into wax, fragrance,
  and dye so the pour lands
  on the line, each batch
  keeps a lot code and an
  unchanging recipe
  snapshot, and a label
  prints a burn time only
  from the maker's own
  burn tests.

- Seed library borrowing and
  return, Clothing swap event,
  and Community choir joining
  and trial rehearsal rows
  added in
  `catalog/patterns.md` —
  returning seed is encouraged
  and never required, swap
  fairness is named in the
  invitation before anyone
  packs, and a trial rehearsal
  comes before any choir
  commitment. Roadmap actions
  905 to 907 added
  (crossword solving, sudoku
  teaching hints, miniature
  railway control).

- Origami diagram step
  tracker and fold replay
  row added in
  `catalog/patterns.md` —
  one fold fills each
  screen, the saved resume
  point survives looking
  back, and a clip, where
  one exists, covers that
  step alone.

- Speedcubing scramble,
  inspection timer, and
  session averages row
  added in
  `catalog/patterns.md` —
  scramble kind and holding
  orientation are stated,
  inspection penalties apply
  in words, and progress is
  judged by trimmed
  averages with the solve
  count behind each figure.

- Bookbinding signature
  planning, imposition, and
  creep check row added in
  `catalog/patterns.md` —
  pairing restarts in each
  section, blanks and padding
  are placed explicitly, and
  creep and collating marks
  are checked before printing.

- Woodturning bowl blank
  drying, weight plateau, and
  weighing queue row added in
  `catalog/patterns.md` —
  repeated weights form a loss
  curve, a plateau across
  readings flags readiness, and
  the queue ranks blanks by
  days unweighed and loss rate.

- Stained glass panel pattern,
  materials, and glass rack row
  added in `catalog/patterns.md`
  — pieces are numbered and
  measured at panel size, foil
  and came come from piece
  edges, and the rack is checked
  against other active projects
  before cutting.

- Kiln-formed glass
  compatibility, fusing
  schedule, and anneal log row
  added in `catalog/patterns.md`
  — expansion figures are
  checked before the kiln
  closes, thickness sets the
  anneal soak and cool rate,
  and the thickest piece
  governs a shared load.

- Spinning wheel twist, draft
  length, and plyback sample row
  added in `catalog/patterns.md`
  — a counted ratio check beats
  the diameter figures, twist is
  worked forwards and backwards
  from one measured draft, and
  single and ply targets stay
  separate.

- Terrarium climate, species
  compatibility, and shared
  care row added in
  `catalog/patterns.md` — each
  enclosure's readings are shown
  against the range its residents
  share, a compatibility check
  runs before a new species
  arrives, and shared management
  is by invitation only.

- Calligraphy tracing worksheet
  and hardest-letter practice
  sheet row added in
  `catalog/patterns.md` — any
  typed word becomes a ruled
  tracing sheet at the chosen
  style's slant, each trace is
  scored on named parts, and
  the hardest letters retune
  the next day's practice sheet.

- Freediving breath-hold tables,
  dive log, and discipline
  records row added in
  `catalog/patterns.md` — each
  table is built from the current
  longest hold with its round
  changes stated first, dry and
  in-water modes repaint the
  whole screen, and every dive
  keeps its own discipline,
  depth or distance, and place
  with bests never merged.

- Fly tying bench inventory,
  recipe check, and hook
  equivalence row added in
  `catalog/patterns.md` — every
  material carries its size,
  colour, quantity, and drawer,
  each recipe is checked against
  stock with the missing items
  named, and a missing hook finds
  its closest equivalent with an
  already-owned flag before any
  purchase.

- Paragliding vario, flight
  logbook, and live tracking row
  added in `catalog/patterns.md`
  — recording starts and stops
  itself at take-off and landing,
  the vario speaks in sound and
  touch, wind stays labelled an
  estimate, and every flight
  replays over terrain with its
  gear hours and contest score.

- Fermentation temperature and
  pressure controller dashboard row
  added in `catalog/patterns.md`
  — one status line over day count,
  gravity fall, and pressure, a
  chart with heating, cooling, and
  venting marked beneath the curve,
  the whole set-up as one live
  connections picture, and control
  that stays on the device when the
  connection drops.

- Rotary laser engraving setup,
  calibration, and wrap check row
  added in `catalog/patterns.md`
  — the item chooses how it is
  held, diameter and circumference
  stay linked, movement per full
  turn is proven with a one-turn
  test and a tape test shape, and
  a full wrap is checked at the
  seam before the real piece is
  marked.
- Machine embroidery design check,
  hoop fit, and format conversion
  row added in `catalog/patterns.md`
  — a bought pack opened as it
  arrived, every design shown in
  true colour order with stitch
  count, jumps, and trims, fit
  answered in words against the
  maker's own hoops, thread numbers
  matched from machine makers'
  charts, a true-size template with
  a printed ruler, and conversion
  read back and refused if any
  stitch would move beyond a small
  stated tolerance.
- Resin casting mould volume, mix
  ratio, and cure timer row added
  in `catalog/patterns.md` — each
  mould listed by shape and
  quantity, the ratio kept as its
  label states it by weight or by
  volume with both densities, part
  A and part B shown in grams and
  millilitres with waste and
  pigment allowances, deep pours
  split into recoat-spaced layers,
  and pot life, demoulding, and
  full cure laid out as clock
  times from the pour.
- Weaving draft, warp plan, and
  loom step tracker row added in
  `catalog/patterns.md` — threading,
  tie-up, and treadling painted on
  one canvas with a live cloth
  preview, warp worked out by
  colour with reed sleying and the
  actual sett shown, and warping,
  threading, and weaving kept as
  separate step modes advanced
  hands-free at the loom.
- Cross-stitch chart marking, symbol
  highlight, and thread stash row
  added in `catalog/patterns.md` — an
  owned chart imported with the grid
  snapped or lined up by hand, every
  cell marked by tap or drag with live
  completion and per-symbol counts,
  backstitch kept on its own line,
  thread needs combined into one buy
  list, and progress merged cell by
  cell across devices so no session
  overwrites another.
- Quilt block layout, cutting
  list, and fabric stash ledger
  row added in
  `catalog/patterns.md` — the
  whole quilt seen before any
  fabric is cut, a greyscale
  value check, finished and cut
  sizes kept apart, yardage
  checked against the stash so
  only the shortfall is bought,
  reserved and used fabric as
  separate reversible states,
  true-size templates, real
  stages with a photo journal,
  and quilts private by default
  with export at any time.
- Pickleball rally scoring,
  server, and side board row
  added in `catalog/patterns.md`
  — one tap per rally working
  out score, serve, server
  number, and standing places,
  side-out and rally scoring
  kept apart, the spoken call
  order shown with a small
  court, and undo restoring
  serve and places with the
  score.
- Ice fishing trip, hole map,
  and winter catch diary row
  added in `catalog/patterns.md`
  — trip conditions kept apart
  from catch lines, hole depth
  and ice thickness never merged,
  a hand-sketched lake with
  numbered holes labelled as a
  sketch, no past measurement
  presented as certifying ice
  as safe, and own-history
  summaries showing the number
  of trips behind each claim.
- Firewood seasoning stack and
  winter fuel log row added in
  `catalog/patterns.md` — batches
  kept apart by species, storage
  place, and split date, a batch
  split without creating or losing
  wood, moisture readings against
  a hand-set target with coverage
  shown, readiness confirmed by
  the keeper alone, seasoning wood
  hypothetical in the winter plan,
  burns logged per batch with
  no-entry days unknown rather
  than zero, and a ledger where
  mistakes are reversed, never
  deleted.
- Maple sugaring season and
  boil log row added in
  `catalog/patterns.md` — one
  record per sugarbush set by
  hand without location
  permission, a season spanning
  the turn of the year, a
  freeze-thaw flow outlook
  paused outside the tapping
  season and labelled a planning
  aid, collections with sugar
  readings checked but saved as
  typed, boils with grade and a
  derived sap-to-syrup ratio,
  yield predictions labelled
  estimates, and recorded costs
  kept separate by currency.
- Seed lot and germination test
  log row added in
  `catalog/patterns.md` — lots
  kept apart by crop, variety,
  and harvest year with storage
  history, a counted test sample
  taken from stock once,
  cumulative daily sprout counts
  with abnormal and mouldy seed
  apart, a finished rate shown
  with its 95 percent range,
  sowing counts at the observed
  and lower-bound rates,
  exploring spending nothing
  until a sowing is confirmed,
  and a grow-out list ranked by
  years left above the keeper's
  threshold.
- Repair café session row added in
  `catalog/patterns.md` — booking
  or drop-in stated with the
  repair kinds available that day,
  sign-in with house rules and no
  promised result, owner stays and
  takes part, turned-away list and
  what to bring named, free repair
  with optional donation and parts
  paid by the owner, and a
  diagnosis with a return date
  when the item leaves unfixed.
- Toy library membership and
  borrowing row added in
  `catalog/patterns.md` — tiers by
  toys out at once with prices and
  deposit terms before sign-up,
  catalogue filters with high-
  demand limits, reservation lead
  time and horizon cap, exchange
  booking, inspection and cleaning
  before recirculation, damaged-
  or-lost terms in plain words,
  and break, cancellation, and
  tier-change rules.
- Community fridge sharing row
  added in `catalog/patterns.md` —
  free taking with no voucher,
  referral, or proof of income,
  door rules shown before
  donating, best-before against
  use-by explained in place, host,
  hours, problem contact, and fill
  pattern shown, and the
  temperature, daily tidy, and
  weekly clean routine stated so
  trust rests on visible upkeep.
- Leather hide, project cost, and
  stock deduction log row added in
  `catalog/patterns.md` — each
  hide and supply recorded with
  source, type, thickness, finish,
  colour, stock, and unit price,
  project and ordered process
  steps with photos and durations,
  material cost from linked unit
  prices beside labour at a stated
  rate, suggested selling price
  with margin, shipping, and fees
  shown separately, stock deducted
  only on completion with the
  deduction named first, pattern
  files kept with the build, tool
  condition and wishlist records,
  one-action spec card and
  copyable spec list, on-device
  records with no account, table
  and full-archive export with
  import, free ground and one-time
  payment stated ahead, and
  entered-figure limits stated
  plainly. 1 new source record
  (2572 total), opened and
  verified live.
- Locked action row added in
  `catalog/primitives.md` —
  button-shaped control that
  stays keyboard and pointer
  reachable while unavailable,
  lock named in words, exact
  reason and unlock route in
  tooltip and plain text,
  attempt changes nothing and
  answers with the reason,
  brief refusal movement that
  stops under reduced motion,
  separate real unlock control,
  readable contrast and
  announced state, lock removed
  whole when access is granted,
  and secrecy and unseen-
  prerequisite limits stated.
  1 new source record (2571
  total), opened and verified
  live.
- Futsal accumulated fouls,
  timeout, and short-handed
  board row added in
  `catalog/patterns.md` — two
  20-minute halves with stopped
  or running clock named before
  kick-off, one tap per goal
  with scorer number and
  own-goal and penalty or
  10-metre routes, accumulated
  fouls per team per half with
  warning at five and the
  10-metre kick flagged from
  the sixth, fouls reset at
  half time and carried into
  extra time, one one-minute
  timeout per team per half
  removed once used and none
  in extra time, cards by shirt
  number with second yellow
  becoming a sending-off,
  two-minute short-handed timer
  ended early by the qualifying
  goal, players-on-court count,
  extra time and kick-by-kick
  shoot-out beside the score,
  match log half by half, and
  free ground stated ahead.
  1 new source record (2570
  total), opened and verified
  live.
- Field hockey quarter clock,
  penalty corner, and card
  suspension board row added in
  `catalog/patterns.md` — four
  15-minute quarters with
  settable length and overtime,
  one tap per goal with
  take-back for a disallowed
  goal, penalty corner and shot
  counters beside each score,
  card counters kept apart from
  suspension timers, 2, 5, and
  10 minute countdowns anchored
  to the game clock and carried
  across quarters, red treated
  as permanent, player-up
  marker, full-screen display,
  swap sides at half time, live
  view link with no account,
  shoot-out recorded beside a
  level score, and free ground
  stated ahead. 1 new source
  record (2569 total), opened
  and verified live.
- Lacrosse quarter clock, shot
  clock, and penalty release
  board row added in
  `catalog/patterns.md` — format
  set before the first face-off
  or draw with four quarters
  plus overtime and a shot clock
  of 80, 52, or 30 seconds by
  format, started on the whistle
  rather than with the game
  clock and reset on a change of
  possession, numbered penalty
  countdowns with man-up and
  two-man-up strength,
  releasable penalties ended by
  a second goal button in one
  tap while the plain goal
  button leaves them running and
  non-releasable penalties
  always run full time, one
  switch to green, yellow, and
  red card rules with settable
  card times and draw-control
  counts, timeouts kept visible
  on the narrow layout, saved
  team presets, wide, narrow,
  compact, and full-screen
  layouts, shared second-scorer
  control, venue screen by short
  code and stream overlay from
  one link, and free and paid
  ground stated ahead. 1 new
  source record (2568 total),
  opened and verified live.
- Netball centre-pass scoring,
  quarter clock, and scoresheet
  board row added in
  `catalog/patterns.md` —
  paper-style scoresheet and
  digital board as switchable
  views of one match, each goal
  written as the next running
  total crossed over the last
  with scribble-out repair,
  centre pass moving on every
  goal with odds and evens
  worked out per quarter and
  press-and-hold correction,
  buzzer at quarter and interval
  end even when locked,
  full-screen centre-pass and
  scores-agreed prompts, score
  buttons locked while paused,
  one to seven periods of up to
  20 minutes, live broadcast by
  short code with nothing to
  install, locked-screen score,
  courtside big-screen board,
  saved results with goal order,
  and free and paid ground
  stated ahead. 1 new source
  record (2567 total), opened
  and verified live.
- American football down-and-
  distance, play clock, and
  timeout board row added in
  `catalog/patterns.md` — rule
  preset chosen before kick-
  off (youth, high school,
  college, professional, flag)
  or own quarters, halves, and
  minutes, plain score, clock,
  and quarter board first with
  the full board turned on
  when the table can keep it,
  tap-a-score keys for
  touchdown, field goal,
  safety, and the one- or two-
  point try as separate taps,
  one-button game clock moving
  to the next quarter,
  overtime, or a new game at
  the horn, ball spotted by
  tapping the field with first
  downs and goal-to-go
  following, play clock as its
  own timer with a 40-second
  tap, 25-second hold, and
  whistle at zero, timeouts
  per half and possession on
  the same board, undo, and
  free and paid ground stated
  ahead. 1 new source record
  (2566 total), opened and
  verified live.
- Tennis point-by-point
  scoring, serve side, and
  live scoreboard row added in
  `catalog/patterns.md` —
  format chosen before the
  first serve (best of three
  or five, pro set, no-ad,
  tiebreak, match tiebreak)
  loading its own scoring, one
  tap per point with deuce,
  advantage, games, and sets
  worked out, server and serve
  side always shown with
  changeovers prompted and
  timed, per-partner serving
  in doubles, optional fault,
  ace, and error tags, undo
  for any point with repair
  from the point log, pauses
  recorded with their reason
  and suspended matches
  resuming at the exact score,
  one live link watched in any
  browser with nothing to
  install, spoken score,
  statistics and replay from
  the point log, and free and
  paid ground stated ahead. 1
  new source record (2565
  total), opened and verified
  live.
- Rugby match clock, sin-bin
  countdowns, and bench minutes
  board row added in
  `catalog/patterns.md` — code
  chosen before kick-off
  (fifteen-a-side, sevens, tens,
  league, touch, junior
  non-contact) loading its own
  scoring buttons, half length,
  sin-bin length, and substitution
  rules, only the taps that code
  can award, score, clock, cards,
  and minutes on one one-handed
  screen, a yellow card starting
  that player's sin-bin countdown,
  on-field minutes, points, and
  cards beside a bench strip with
  waiting time, minimum-play
  warnings while there is still
  time to act, offline tap queue
  with undo, second-person scoring
  on a larger screen, box score
  and final-result notice at full
  time, and free and paid ground
  stated ahead. 1 new source
  record (2564 total), opened and
  verified live.
- Cricket ball-by-ball
  scorecard, wagon wheel, and
  pitch map row added in
  `catalog/patterns.md` — match
  shape chosen before the toss
  (limited overs, multi-day,
  single wicket, box), one tap per
  ball with strike rotation,
  partnerships, and run rates
  following from the taps, optional
  pitch and shot placement taps
  building a wagon wheel and pitch
  map, batter-versus-bowler filter,
  undo across innings with past-ball
  repair, local rules set before
  play, live scorecard link with no
  login to view, stream overlay,
  and free ground stated ahead. 1
  new source record (2563 total),
  opened and verified live.
- Baseball pitch-by-pitch
  scorebook, count, and base-runner
  board row added in
  `catalog/patterns.md` — one large
  one-handed tap per pitch with the
  count, outs, and base runners
  following from the taps, every pitch
  journaled on the device the moment
  it is tapped so a quit or flat
  battery restores the exact state,
  instant undo, live box score with
  season totals, wrist clicker and
  dugout display, fully offline
  working with no account, one-page
  printable summary, and stated
  limits. 1 new source record (2562
  total), opened and verified live.
- Basketball game clock, shot
  clock, and team foul board row
  added in `catalog/patterns.md` —
  rule preset named before tip-off,
  game and shot clocks run together
  from one fixed control with tenths
  in the last minute, full and short
  shot-clock resets labelled by how
  possession changed, shot clock
  blanking below the game clock and
  its own higher buzzer, +1/+2/+3
  scoring with take-back, team fouls
  with penalty or bonus marker,
  timeouts stopping both clocks,
  possession arrow, typed clock
  correction, undo, separate display
  window, on-device saving from the
  wall clock, and stated limits. 1 new
  source record (2561 total), opened
  and verified live.
- Ice hockey period clock, penalty
  clocks, and power-play strength
  board row added in
  `catalog/patterns.md` — rule lengths
  named before the first face-off,
  countdown period clock with penalty
  time running only while it runs and a
  separate hold through a whistle,
  minor, double-minor, major, and
  misconduct penalties by shirt number
  and infraction, power-play goal
  releasing the shortest releasable
  penalty or dropping a double minor
  to two minutes while majors and
  misconducts keep running, at most
  two running penalties per team with
  a third waiting at full length,
  skater strength shown beside the
  score, shots on goal, one
  thirty-second timeout per team, goal
  and penalty log with line score by
  period, and free and paid limits
  stated ahead. 1 new source record
  (2560 total), opened and verified
  live.
- Handball match clock, suspension
  timers, and team timeout board row
  added in `catalog/patterns.md` — rule
  preset named before throw-off, senior
  and youth half lengths with count-up or
  countdown clock, one-tap goals with
  take-back, numbered two- and
  four-minute suspensions served in full
  whatever the score does, one-minute
  team timeouts checked against the half
  and closing-minutes limits, extra time
  then seven-metre throws, remote and
  hall-screen views kept apart with
  code-joined extra screens, buzzer and
  keep-awake warning, and free watermark
  and advert limits stated ahead. 1 new
  source record (2559 total), opened and
  verified live.
- Water polo quarter clock, exclusion
  timers, and man-up board row added in
  `catalog/patterns.md` — match shape and
  level-game route chosen before the first
  sprint, four eight-minute quarters on a
  countdown clock stopped on every whistle,
  one tap per single goal with goals by
  quarter, exclusion countdown per player
  with a man-up badge and the timer length
  named, third personal foul flagged
  definitive with the penalty-foul counting
  limit stated, violent action as a
  four-minute team penalty and penalty
  shots noted apart, shoot-out attempts in
  order, live public link and big-screen
  view with no account, and free
  single-game ground with tournaments
  elsewhere stated ahead. 1 new source
  record (2558 total), opened and verified
  live.
- Squash rally scoring, service box, and
  hand-out control row added in
  `catalog/patterns.md` — scoring system
  chosen and named before the first rally,
  point-a-rally to eleven or fifteen beside
  hand-in and hand-out scoring to nine with
  the set one or set two choice at
  eight-all, first server and opening box
  recorded with one tap to switch box, court
  diagram marking serving side and box with
  the receiver dimmed, one gesture per rally
  with the box alternating through a serving
  run, game ball and match ball stated with
  the hand-out limit that only the server
  can stand on game ball, undo replayed from
  the rally log, warm-up and ninety-second
  interval timers, summary and capped recent
  history with rematch, and limits for
  referee calls and single-device unlock
  stated ahead. 1 new source record (2557
  total), opened and verified live.
- Volleyball set scoring, rotation, and
  libero control row added in
  `catalog/patterns.md` — format and rule
  set chosen before the toss and locked at
  the first point, deciding set with its own
  toss and change of ends at eight, per-set
  line-up in serving order with up to two
  liberos and a plain-scoreboard fallback
  where no line-up is given, court zones
  turning clockwise on winning the serve
  back with the server marked, one tap per
  rally with set and match point stated,
  time-outs counted with a thirty-second
  clock, six substitutions with the return
  rule and exceptional substitutions outside
  the count, libero replacements checked for
  a completed rally, front row, and serve,
  sanctions recorded by what they cost,
  rotation and positional faults put right
  by rule, log-based undo and earlier-line
  correction, entries saved on the device
  first with an offline waiting count and a
  choose-a-log prompt, hall display from the
  same record, and limits stated ahead. 1
  new source record (2556 total), opened and
  verified live.
- Badminton rally scoring, service court, and
  interval prompts row added in
  `catalog/patterns.md` — scoring system
  chosen and named before the first rally,
  games to twenty-one with cap thirty beside
  the incoming games to fifteen with cap
  twenty-one and its changeover date, one tap
  per rally with the point and next serve
  going to the rally winner, service court
  read from the serving side's score with
  server and receiver named, doubles partners
  swapping courts only on a serving-side win,
  game and match point and the two-point-lead
  phase stated, interval, between-game break,
  and change-of-ends prompts at eleven or
  eight, undo replayed from the rally log
  across game boundaries, match saved on the
  device after every rally with share and
  export, and limits for faults, lets, and
  official sheets stated ahead. 1 new source
  record (2555 total), opened and verified
  live.
- Lawn bowls end scoring, shot counting, and
  rink aggregate row added in
  `catalog/patterns.md` — format and rink
  chosen first with ends, shot target, sets,
  or a time limit, only one side scoring per
  end from the bowls nearer the jack than the
  other side's nearest, drawn and dead ends
  kept apart, a measured-distance counter for
  a close head copied in only on confirm,
  running totals per rink beside the team
  aggregate, delivery order and deciding ends
  marked, earlier ends correctable with totals
  and aggregate worked out again, wrist and
  clubhouse board from one record with no
  double-counted end on reconnect, and
  offline, keeping, and price ground stated
  ahead. 1 new source record (2554 total),
  opened and verified live.
- Curling end scoring, hammer, and club board
  row added in `catalog/patterns.md` — format
  and length chosen first from ready-made six,
  eight, and ten end games with extra-end,
  concession, delivery, and wording rules
  changeable, first hammer by side or coin toss,
  only one side scoring per end from the stones
  nearer the button than the other team's best,
  blank and tied-measure ends kept apart, hammer
  moved by the format's rule with the mixed
  doubles power play once per team, line score
  and club board shown from one record, stones
  left and next to throw beside the score,
  earlier ends correctable with totals, hammer,
  steals, and blanks worked out again, steal,
  force, and hammer-conversion counts under a
  definition stated where shown, optional stone
  ratings kept apart from the end score, and
  no-account and account ground stated ahead.
  1 new source record (2553 total), opened and
  verified live.
- Tenpin frame scoring, league average, and
  handicap record row added in
  `catalog/patterns.md` — ball-by-ball entry from
  the pins left standing with strikes, spares,
  splits, and fouls worked out by the frame rules,
  provisional totals while bonus balls are owed,
  the tenth frame handled as its own case,
  final-score-only lines marked as such, earlier
  balls correctable with totals, series, average,
  and handicap worked out again, maximum-possible
  and needed-per-frame figures during play, league,
  tournament, and practice lines kept apart with
  practice out of the book average, same-night
  series grouping, truncated league average with
  handicap basis and share named, a look-ahead for
  tonight, leave board and conversion shares from
  frame detail, ball and lane-condition notes, and
  free and paid ground stated ahead with offline
  scoring and export.
  1 new source record (2552 total), opened and
  verified live.
- Pool race, straight-pool sheet, and league
  scoresheet scoring row added in
  `catalog/patterns.md` — every game scored by its
  own rules rather than one generic counter, racks
  to a per-player handicap race or straight-pool
  points to a target with foul deductions and
  re-racks, one tap per rack or ball by ball, the
  league scoresheet reproduced with innings,
  defensive shots, and time-outs, big totals
  readable across the room, undo and repair of any
  earlier entry with totals and the winner worked
  out again, every tap saved on the device,
  several unfinished games and one-tap rematch,
  small tournaments with self-filling standings, a
  tonight card in history, and free and paid ground
  stated ahead with no account needed.
  1 new source record (2551 total), opened and
  verified live.
- Kitesurf spot verdict, session log, and season
  review row added in `catalog/patterns.md` — every
  spot on one map with a seven-day verdict, the day
  scrubbed hour by hour with wind arrow, tide state,
  and offshore flag together, and the tide window as
  kiteable, marginal, and no-go bands ending at
  sunset; live station readings beside the forecast
  with distance, reading time, and a
  forecast-versus-actual archive; sessions recorded
  or imported with duplicate recordings counted once,
  beach pauses excluded, and sessions away from
  kiteable water left out of totals by default with
  a restore choice; runs, tacks, speeds, planing
  time, and track-estimated wind per session; jump
  figures typed, scanned, pasted, or imported as a
  table and kept through track export and re-import;
  private, link-shared, or listed spots with a
  nearby-duplicate check; offline-queued wind
  reports; and a season review from the rider's own
  log with chosen highlights, name, and photos.
  1 new source record (2550 total), opened and
  verified live.
- Allotment plot application and waiting list, home exchange listing and
  swap agreement, and language exchange partner matching patterns added
  — who runs each allotment site and where its application goes stated
  first, with per-site waiting position, viewing before accepting, rent
  and concessions, and tenancy rules before signing; exchange type named
  before any home swap request with no rent between members, nothing
  agreed until both sides confirm the written checklist inside the
  service, and insurance and lease checks before the first swap; and
  language exchange profiles matched on schedule and goal, sessions
  split by the clock with a correction setting the learner chooses, and
  safety rules designed in. Three new improvement actions added (899
  seed library borrowing and return, 900 clothing swap event, 901
  community choir joining and trial rehearsal), three gaps with no
  existing row. Coverage matrix updated (Full 612, Gap 67). 3 new source
  records (2549 total), opened and verified live.

- Snooker frame scoring and break display row
  added in `catalog/patterns.md` — only the balls that
  are on offered, in ball colours with values written
  on the pads, colours in order once the reds have
  gone; break and points remaining always shown, with
  snookers needed stated when the frame cannot be won
  on what is left; fouls of four to seven in one tap,
  free ball and re-spotted black handled, break editing
  and undo for mistakes; match shape, red count, and
  first break set before play; ball-tap, keypad, and
  slider-board entry kept equal; frames won, highest
  break, and timers on every screen, a player check
  after a pause, and the match remembered across
  closing; wrist scoring, television scoreboard, and a
  spectator link; offline and no-account statements
  with the free, trial, and paid ground stated before
  scoring.
  1 new source record (2546 total), opened and verified live.
- Table tennis match scoring and umpire display row
  added in `catalog/patterns.md` — one tap per rally on
  large score pads with serve switching every two points
  and every point at deuce, game formats and changing
  ends stated before play, and any early-win rule named
  as optional; undo for any point even after the match,
  shown at once on every display; wrist scoring apart
  from a phone or television scoreboard, with switchable
  gesture entry tuned against accidental firing; a game
  break with an explicit next-game control; timed
  timeouts, voice announcements, and haptic confirmation;
  saved matches with game scores and times, history, and
  one-tap rematch tally; workout recording, no-account
  and no-data-collection statements, and price stated
  before scoring.
  1 new source record (2545 total), opened and verified live.
- Fencing bout scoring and competition day running row
  added in `catalog/patterns.md` — individual and team
  bouts scored for each weapon with clock, cards,
  priority, and relay progress beside the touches, the
  current season's rule set named and organiser
  responsibility for rules and official results stated;
  events, pools, and direct elimination managed with
  access shared by code or link, referees seeing only
  assigned bouts; publishing separated from starting
  pools, with check-in by one tap and an undo for
  starting too early; elimination bouts, barrages, and
  round-robin finals planned onto pistes with a referee
  for every bout and opt-in next-bout alerts; withdrawal
  effects shown before confirming and a broken piste
  moved without losing score or time; wrong scores
  corrected only on organiser acceptance; a short-name
  follower view apart from official controls; and free
  hosting limits stated where events are listed.
  1 new source record (2544 total), opened and verified live.
- Archery scorecard and arrow plotting row extended in
  `catalog/patterns.md` — voice entry by holding to speak
  the end, checked arrow by arrow before saving, on phone
  and watch; a sight-mark chart per bow and distance with
  practice sight advice stated in clicks that moves the
  stored mark only when accepted; standard rounds listed
  with arrows, distances, and maximum beside custom
  rounds; a shot clock and a ghost race against a past
  session, current form, or a chosen level with its basis
  named; set, cumulative, and team match formats with
  brackets, round robins, and match days, and leaderboards
  segmented by round format and bow division; wind and
  conditions attached in one tap and graphs split by week,
  bow, distance, wind, or how the archer felt; training
  plans that ramp and taper toward an event, guided mental
  exercises with check-ins, and tuning records in each bow
  style's own terms; coach access granted to exactly the
  data picked and revocable at any time; and free ground
  stated for good with plain-file export, in-app account
  deletion, and analytics opt-in and off by default.
  1 new source record (2543 total), opened and verified live.
- Coffee roasting log and repeat profile row extended in
  `catalog/patterns.md` — the hand-written route kept
  first-class where no probe is fitted, with typed
  temperatures, one large crack button landing a dot at
  that second with undo, screen kept awake, and a plain
  statement that the log records what happened without
  picking a level, scoring the batch, or naming ideal
  numbers; fan and power changes in one tap drawn as
  stepped lines in their own lanes and repeated as a card
  table, dials renamed with ranges set to the machine,
  phase shares from yellowing and end-of-first-crack
  marks, a practice roast replayed in a fraction of the
  time with practice batches kept out of statistics and
  overlays, several earlier batches stacked on one curve
  with a replay guide beside the timer, no streaks or
  missions, single-file export and re-import, one control
  that wipes everything, no unneeded permission requests,
  and one-off paid tools with what is free staying free.
  1 new source record (2542 total), opened and verified live.
- Sourdough starter feeding log row extended in
  `catalog/patterns.md` — discard logged at each feeding
  with a discard jar running total and oldest-discard age,
  rising, peak, and falling checks at any time without a
  feeding, a peak window predicted from the keeper's own
  temperature and feeding history and labelled an estimate,
  a large-type hands-free kitchen mode for floury fingers
  with screen kept awake and a feeding helper showing keep,
  discard, flour, and water amounts, reorderable recipe
  steps with a timer on any step, bake diary notes by stage
  and time, running timers on a widget, live bake phases on
  the lock screen, tracking started straight from a plan
  with a start reminder, feeding edits noted in a change
  log, and free ground stated as running counts with export
  free on every plan.
  1 new source record (2541 total), opened and verified live.
- Orchid check-before-watering and bloom journal row added in
  `catalog/patterns.md` — each plant kept in its own record
  with photo, genus, pot, and medium, first reminders from
  genus and season with hemisphere chosen and intervals
  adjustable, reminders labelled a starting point, a watering
  check of medium moisture, roots, new growth, and rest that
  can answer wait or check further, care logged only once
  done, repotting and bloom history with a bloom calendar,
  flower-photograph genus suggestion with confidence and a
  manual choice when uncertain, genus and symptom guides, a
  rough camera light estimate, due care on home and lock
  screens, and an offline journal on the keeper's own devices
  with optional private sync and free ground stated ahead.
  1 new source record (2540 total), opened and verified live.
- Beekeeping hive inspection log row extended in
  `catalog/patterns.md` — opt-in swarm-call dispatch with a
  travel radius, an arrival answer, and the exact address
  shown only after the keeper is picked and confirms, a
  collected swarm logged and turned into a hive in the same
  flow, the local beekeeping year from a postcode with main
  flow, summer dearth, fall flow, and forage plants, one-,
  two-, and three-mile forage rings with acreage and a
  satellite view, a forage calendar for apiaries outside the
  home region, working sums and guides beside the record,
  and free ground stated ahead with an optional contribution
  unlocking nothing.
  1 new source record (2539 total), opened and verified live.
- Homebrew fermentation batch and gravity log row added in
  `catalog/patterns.md` — each batch kept by drink type with
  its own stages, two-tap gravity readings with strength and
  status previewed before saving, editable readings with
  figures following, done only when gravity holds for three
  days, step-fed honey and sugar counted toward strength,
  stage and bottle-burping reminders, a bottling check of
  expected gas against bottle rating, priming sugar per
  bottle, printed labels, flavour splits with ratings,
  brew-again copies, on-device offline records with free
  backup and spreadsheet export, and free and paid ground
  stated ahead.
  1 new source record (2538 total), opened and verified live.
- Worm bin feeding, tower, and castings harvest log row added in
  `catalog/patterns.md` — each bin and stacking tower kept
  separate with feeding, resting, and ready trays marked,
  two-tap feeding entry with bedding in the same step, weekly
  amount following worm weight and what they actually finish,
  moisture and temperature against the bin's range, dated
  harvest steps with castings recorded by weight, castings
  traced to the plants or beds they fed, value summary with
  its price stated, on-device offline record with own-storage
  backup, and free and paid ground stated ahead.
  1 new source record (2537 total), opened and verified live.
- Piano performance readiness and practice proof log row added in
  `catalog/patterns.md` — work backwards from the performance
  date with one sentence for what would pass today, per-
  requirement freshness windows where proofs expire, readiness
  only on fresh at-target proof, tempo recorded as beat rate
  with subdivision and compared only when subdivisions match,
  weakest-first bench view with both-hand fingering and a tap
  lock, studies kept apart from pieces and never finished,
  scale and chord reference with forms attached separately,
  minutes practised never counting as proof, printable
  readiness sheet, expiry projection line, private record with
  no syllabus shipped, and free and paid ground stated ahead.
  1 new source record (2536 total), opened and verified live.
- Chess training, game review, and repertoire drill row added in
  `catalog/patterns.md` — move labels by winning chance given up
  with plain-words reasons and the reply drawn, retrying own
  mistakes, rated puzzles by theme with daily, sprint, and
  streak runs and rating effect stated first, mistake puzzles
  returning after 1, 3, 7, 14, and 30 days, weak-spot profile
  by phase, theme, and opening over 30-day windows, opening
  explorer with spaced repertoire drill, optional named helps,
  program opponents stated with rating and style, import by
  username or notation with variant kept, position editor,
  on-device working with cached puzzle bands, and three daily
  goals. 1 new source record (2535 total), opened and verified
  live.
- Butterfly, moth, and caterpillar field journal row added in
  `catalog/patterns.md` — three likely species with match share
  and telling-apart notes, life-stage label, genus-level and
  mystery saves, adult form with host and nectar plants and a
  touch-safety label, rearing cup with stage day ranges,
  spring-waiting mark, and release log, journal list and map
  with kind filters, this-month flight list, garden plant
  marks, offline identification queue, on-device journal with
  location stripped before identification, and stated coverage
  and free limits.
- Sewing pattern and fabric stash row extended in
  `catalog/patterns.md` — construction and stretch beside
  fibre, price and source, remnants and machine settings,
  total length and stash value, brand, number, sizes
  owned and views made, envelope barcode filled from a
  shared catalogue with fields shown for correction,
  envelope-back and fabric photographs reading length
  tables, colours, print style and scale, queued capture
  of a stack with allowance stated, fabric matched by
  construction, width, and length for size and view,
  garment preview on a dress form with lookbook, capsule
  moodboard, edits saved as new looks, and look turned
  into a project, make checklists, journal, planning
  sheet and focus view, length taken off on finishing,
  wear log with cost per wear, measurement profiles
  showing pattern size, notions tracked, offline working
  with later sync, shopping list, and spreadsheet import
  as well as export. 1 new source record (2533 total),
  opened and verified live.
- Aquarium care and water log row extended in
  `catalog/patterns.md` — test sheet built for the tank
  kind across more than thirty values, entry in the unit
  the kit itself reads with the entered figure kept beside
  the converted one, stability judged apart from range
  with daily change and swing warnings, daily consumption
  of alkalinity, calcium, and magnesium from tests, doses,
  and water changes, calcium-against-alkalinity and
  nitrate-to-phosphate balance views, laboratory results
  pasted in one step with unmatched values shown for
  placing by hand, correcting doses split safely over
  days with the keeper's own products, supply forecasts
  in water changes left, losses and rehomes archived
  and never deleted, hospital tank treatment courses
  with an observation period, expenses by month and
  year, daily backups optionally locked with a
  passphrase, and the free ground complete for one tank
  including backups and export. 1 new source record
  (2532 total), opened and verified live.
- Pottery piece, glaze layer, and kiln firing journal row
  added to `catalog/patterns.md` — each piece followed
  through greenware, bisque, glazed, and fired stages
  with stage photos and a before-and-after view, glaze
  layers recorded from the bottom up with no limit by
  kind, area, application, coats, and dip seconds, search
  by ordered combination and filters across glaze, clay,
  cone, atmosphere, kiln, stage, rating, tags, and dates,
  each firing holding many pieces with kiln, target cone,
  atmosphere, witness cones, and a ramp schedule timed
  segment by segment, recipes with base materials scaled
  to one hundred percent and additions on top, a batch
  calculator whose rounding adds up to the target, and
  versions side by side, daily and weekly backup
  snapshots, a trash recovery window, complete export
  always free, the free piece limit and what passing it
  stops stated plainly, and calculated figures marked as
  estimates with no food-safety claim from the journal
  alone. 1 new source record (2531 total), opened
  and verified live.
- Fossil find log and specimen catalogue row added to
  `catalog/patterns.md` — a find logged in under a minute
  with photos, date, finder, locality, formation, and
  period with its era, identification tentative until
  sure, automatic or own specimen numbering, private
  sites left out of exports unless switched on for that
  export with coordinate precision from exact to region
  only and location never read, search, group and period
  filters, sorting by geologic age, printable, spreadsheet,
  and museum exchange catalogues that repeat exactly,
  loan-condition checkpoints with a custody chronology
  flagging gaps and time reversals, corrections kept as
  corrections, damaged-save recovery, labelled samples,
  and a plain boundary against identifying, dating,
  authenticating, or valuing specimens. 1 new source
  record (2530 total), opened and verified live.
- Foraging spot map, season call, and outing journal row
  added to `catalog/patterns.md` — every find pinned on a
  private colour-coded spot map grouped into zones, each
  outing kept as a session with track, finds, and notes,
  custom species beside the catalogue, the season read
  from recent local weather crossed with each species'
  pattern with its tuning named and a longer wait after
  drought explained, when-to-go notice per zone, one-tap
  lock-screen logging for up to three pinned species,
  offline zone maps with relief, back-to-start guidance
  with distance, direction, and height change, a warning
  in time to return before dark, past-years reminders
  around the same dates, a season picture with no map or
  locations, reference pages with look-alikes and toxic
  warnings, a tracker-not-identifier boundary with deadly
  look-alikes named, private storage choices, and free
  and paid ground named ahead. 1 new source record
  (2529 total), opened and verified live.
- Aurora hunt forecast, alerts, and sighting log row added
  to `catalog/patterns.md` — one plain tonight call weighing
  activity, cloud, and darkness together, viewing score and
  best time with reasons one tap away, hourly cloud, moon,
  and sunset for the chosen place, approximate location by
  default and any place searchable for a trip, forecasts
  worded as probabilities never promises, storm, flare,
  ejection, and viewing-window alerts set apart with sound,
  vibration, and pop-up per kind, live readings secondary
  with source, freshness, and plain-language guides, every
  hunt logged seen or not with photos, notes, and the
  conditions at that moment, one-file backup export and
  import, and free and paid ground named ahead.
  1 new source record (2528 total), opened and verified
  live.
- Caving trip logbook and camp record row added to
  `catalog/patterns.md` — cave, objective, depth, and time
  underground first, six objectives chosen up front and
  never assumed, surveyed length opened only where it
  belongs, date and cave enough to save, pitches, rope,
  progression, rigging, gear, water level, and form under
  a more-details fold, role played that day, cave class as
  a teaching benchmark rather than a grade or guarantee,
  dated teaching certificates, camp grouping with nights
  underground, early exit and cancelled before entry worded
  as decisions, next-trip chaining without copying depth
  or survey, every figure stating its trip count with the
  trips behind a chart one tap away, free and paid ground
  named, and archive, spreadsheet, and printed logbook.
  1 new source record (2527 total), opened and verified
  live.
- Sauna and cold plunge session log row added to
  `catalog/patterns.md` — one-tap hot and cold phase timer
  with cycle count, pause, resume, and round restoration,
  a filled-in draft on finish, Finnish, infrared, and
  steam sessions kept distinct, saved rooms with heater
  kind and cold source, weekly goal, streak, trends, and
  mood shift from own scores, consent-first suggested
  protocols with sent fields named, practice guidance,
  optional reminders, free and paid ground named, and
  the stated safety boundary. 1 new source record
  (2526 total), opened and verified live.
- Greenhouse climate dashboard pattern extended in
  `catalog/patterns.md` — hand-kept and imported readings
  beside the live view: quick air and leaf deficit check with
  condensation margin and working shown, hour-by-hour zone
  targets, sensor placement and calibration record, decimal
  comma entry, logger import with column, unit, and time-zone
  mapping, preview with rejected rows, duplicate catching and
  an import receipt, observed-against-plan share inside
  tolerance, daily light integral with gaps left unfilled and
  partial days marked, intervention windows, guarded export,
  and the stated no-control, no-diagnosis boundary. 1 new
  source record (2525 total), opened and verified live.
- Aquarium care and water log pattern extended in
  `catalog/patterns.md` — colour-chart values as tap targets
  beside free typing, status and trend arrow per parameter,
  nitrogen cycle stage read from the keeper's own tests,
  water-change size to target counting the new water with
  repeated smaller changes counted and a re-test prompt
  afterwards, tank rhythm drawn from own readings,
  calculators showing their working and source with the
  estimate and product-label boundary stated, share as a
  picture, home-screen widget, and free and paid limits
  named. 1 new source record (2524 total), opened and
  verified live.
- Rainwater cistern level and refill row added to
  `catalog/patterns.md` — level in percent, litres, and height
  from a floor pressure sensor, tank list or hand-entered
  dimensions with coverage limits stated, history and a low
  warning before a pump runs dry, refill threshold in small
  steps topping up only as needed through an open air gap,
  filter clean, due, and clogged states, and subscription-free
  core features named.
- Streaming household viewer profiles, Pet adoption application,
  and Lost property reporting rows added to `catalog/patterns.md`,
  completing roadmap actions 884, 885, and 886 — a child profile
  never presented as protection while an unlocked adult profile
  sits one tap away, every unrestricted profile lockable, creating
  a profile checkable, an exit challenge named as different from a
  lock, where controls can actually be changed, the new-profile
  default rating, unrated live content, purchase locks and device
  time limits as separate layers, and a verification check on
  every device; animal suitability before applying, applying
  committing the person to nothing with a reply window, steps in
  order with a reserved state, deposit and refund position before
  payment, home-check changes blocking adoption until done, fees
  by species and age with what remains at the adopter's cost, and
  adoption-day terms, balance, vet history, and insurance; a lost
  report asking colour, size, brand, and distinguishing features,
  routed to the operator that actually holds the item, a reference
  number at once with found items taking days to enter the
  database, updates on a stated cadence, found-item holding and
  transfer terms with deadline reminders, and cannot-store items
  named with their handling. Three new roadmap actions added
  (896 repair café session, 897 toy library membership and
  borrowing, 898 community fridge sharing), each a genuine gap.
  Coverage matrix updated (three rows to Full; three new Gap
  items; Full 609; Gap 67). 3 new source records (2523 total),
  opened and verified live.

- Backyard flock egg and hatch log pattern extended in
  `catalog/patterns.md` — eggs followed after collection as a
  running inventory, each day's count carrying colour, size, and
  a note and eggs leaving recorded as sold, used, or given away
  so stock on hand is derived rather than typed afresh, with a
  bird's first egg marked as its own dated event; moult and
  brooding periods overlaid on the production chart so a dip is
  read against the birds' state, and a single flock health score
  stating its inputs — health events, medication status, and
  production trend — beside the records behind it; vital-sign
  readings in the per-bird history with health checks at a
  chosen interval; a profile and maintenance log per coop, a
  document store for receipts, papers, and test results, and a
  dated journal linked to a flock or bird and searchable by word
  or tag; the same record shape serving other kept birds with
  the species named; on-device records with every remaining
  network use named — purchase validation, a forecast from
  approximate location only when a weather view is on, and voice
  transcription without stored audio; a paid tier sold once
  with its trial length and nothing renewing stated, extended
  charts, weather overlays, cost per egg, and full export as
  the paid ground. 1 new source record (2520 total), opened and
  verified live.

- Reptile and amphibian care log pattern extended in
  `catalog/patterns.md` — an enclosure existing by name alone before
  hardware joins, its climate appearing in the same record later;
  live temperature and humidity per sensor beside the average and
  the current season, pairing by scanning a code, and a labelled
  example enclosure with simulated readings kept out of real
  history; targets at a glance with every controlled plug named
  with state and power drawn, weekday-limited schedules, and three
  distinct levels of target range, night drop, and absolute limits
  never to be crossed; a year plan of seasons for temperature,
  humidity, and day length changing gradually; day and month
  climate charts with feedings, cleanings, and eggs on the same
  timeline; alerts on leaving and returning to range, care due,
  low sensor battery, and a silent sensor shown as its own state;
  power use per plug now, today, and over thirty days; export of
  lists, settings, and sensor data; free limits as running counts
  with sensors and plugs working on the free ground and nothing
  deleted when payment ends. 1 new source record (2519 total),
  opened and verified live.

- Seed packet and sowing calendar pattern extended in
  `catalog/patterns.md` — packet provenance recorded as bought,
  saved, gifted, or swapped with a free note, quantity kept in seeds,
  grams, millilitres, or whole packets beside storage place and usual
  sprouting share; freshness judged in words as good, expiring soon
  within a stated window, or expired, with an expiring-soon filter
  making a sow-first list; sowing picks the packet and the planting
  remembers it and its variety while the plant page shows packets and
  seeds held, with whether sowing draws the count down stated; a
  logged seed harvest offering to keep the seed as a saved packet in
  place; saved against bought, gifted, and swapped compared crop by
  crop on harvest and sprouting only once a crop has at least two
  plantings from each source, thin evidence said aloud; free packet
  limit shown as a running counter with unlimited packets and the
  source comparison as the paid ground. 1 new source record (2518
  total), opened and verified live.

- Log message pattern grouping pattern added to `catalog/patterns.md` —
  repeated log lines collapsed into message shapes with typed
  placeholders for the variable parts, opened from the same search and
  range beside the table and terminal views with live tail stopping;
  largest first with share, count, and service, a stated cap with the
  rest in a labelled remainder, and a pattern opening to levels, course
  over time, and real examples; comparison against the previous period
  or the same time yesterday or last week, marking new, gone, changed
  by a percentage, or too few to say, shown only well beyond chance and
  never past retention; show-logs, exclude, and create-alert routes,
  with approximate patterns warned and fixed-text-free patterns not
  openable as a search; the sample stated at the top, exact under the
  cap and estimated counts marked above it, a rare message possibly
  missing with absence not proof, burst and time-limit limits named,
  patterns computed on request from masked stored messages. 1 new
  source record (2517 total), opened and verified live.

- Darkroom film developing timer and chemistry log pattern added to
  `catalog/patterns.md` — the process as a switchable seven-stage bath
  pipeline with standard, water-stop, and full archival presets;
  published film and developer recipes at a stated reference
  temperature checked against maker data sheets, own recipes beside
  them, and worked-out times for temperature and push or pull shown
  with the published time and the adjustment; a dilution calculator
  for any tank volume and ratio; an agitation dial separating rest
  from inversion cues with ten-second warnings and a pour-in
  pre-timer, distinct chimes with haptics, lock-screen countdown, and
  on-device spoken commands with oversized touch controls always
  available; mixed stocks in one tank warned where times differ, with
  compromise choices and their cost stated; a chemistry shelf by
  rolls processed, remaining capacity, and expiry, warning before a
  spent bottle is poured; a true-black red safelight display with the
  not-a-certified-safelight limit stated; roll logs reloading the
  same timer in one tap; free limits and the one-time unlock named,
  offline with no account, times labelled indicative. 1 new source
  record (2516 total), opened and verified live.

- Mushroom grow batch log pattern extended in
  `catalog/patterns.md` — culture lineage traced both ways, each
  source, dish, liquid culture, and grain spawn carrying a code from
  its parent so a block traces back to jar, plate, and source and a
  contaminated plate lists everything that came from it; printable
  block labels with expected colonisation date and write-in flush
  lines so the shelf matches the record, and delivery labels carrying
  the batch number so a question about a box leads back to its
  culture, with buyers and suppliers kept in an address book and sold
  and unsold harvest tellable apart; contamination cause asked at
  marking with the prior stage kept, losses ranked by blocks taken
  with their cost, unidentified losses counted but attributed
  nothing, and the ranking declared untrustworthy while they match
  the identified ones; loss comparisons by species, substrate, spawn
  source, and cause with no verdict under three bags a side; run
  costs giving cost per unit weight by method and strain with failed
  runs counted and margin beside a selling price; weekly harvest
  totals from dated flushes, undated ones counted separately; an
  overdue-colonisation flag against typical species ranges; the free
  no-account log kept whole, opt-in private-link backup with who can
  read the server copy stated beside it, and paid ground named
  without shrinking the free log. 1 new source record (2515 total),
  opened and verified live.

- Beehive inspection and mite log pattern added to
  `catalog/patterns.md` — each apiary and hive set up once with hive
  type and queen year and marking colour; a glove-friendly tap
  inspection covering queen, eggs, queen cells, brood pattern,
  frames, stores, and temper, with a note for next time resurfacing
  at the next opening and an unfinished inspection restored rather
  than lost; a frame-by-box side view showing a top box nearing
  full; a home list naming which colonies need attention and why;
  mite counts by method per hundred bees beside the seasonal
  threshold, with trend and a stated-assumption forecast; treatment
  schedules from the product label with dose and removal days, a
  medicines record, and before-and-after counts; queen history and
  a queen clock after a split; a swarm-risk indicator with its
  reasons shown; harvest totals and a per-hive timeline; records on
  the device with no account, daily backup, and last-good-copy
  recovery; spreadsheet and printable report export; the
  not-veterinary-advice limit and free ground stated plainly. 1 new
  source record (2514 total), opened and verified live.

- Bird sighting log pattern extended in `catalog/patterns.md` — date
  and place set once and held, so each further bird is a name and a
  save; home-district area list marking species common, uncommon, or
  rare, filling in when logged there, with district coverage stated
  where it covers only some countries; timed day, month, and year
  counts that every fitting sighting lands in, carrying a trip plan
  with dated stops, one budget, and a packing list that says why each
  item is there, companions sharing the plan while keeping their own
  birds; place precision as exact, rounded, or none, rounded by
  default for a home spot; the no-identification limit beside the
  capture field; free ground and paid extras stated together. 1 new
  source record (2513 total), opened and verified live.

- Coffee roasting log and repeat profile pattern added to
  `catalog/patterns.md` — plan from named points or a past roast with
  drying, browning, and development shares stated, live curve read as
  ahead, behind, or on plan; wireless or hand logging with probes
  named and stale readings never shown as live; one-tap event marks
  with undo and heat and air changes flagged on the chart; alarms
  before events and at temperature, time, or development share;
  saved or imported profiles as a faint target, scaled to a bigger
  batch; green bean lots deducted on roasting, blends across lots;
  roasted weight, colour, taste notes, rating, and days since roast
  with a rest target; comparison aligned on roast events; bag labels
  from the record with a saved printer adjustment; works with no
  account or signal, file backup and plain export, storage limits
  and the end-of-plan backup window stated. 1 new source record
  (2512 total), opened and verified live.

- Scuba dive logbook, site memory, and trip planner pattern added to
  `catalog/patterns.md` — hand entry in seconds or wireless download
  from a dive computer with duplicates skipped and the verified share
  of supported computers stated; every import previewed first, from
  other logbooks, open exchange files, spreadsheets with columns
  matched once, or a typed grid where no export exists, keeping
  cylinders and depth profiles; each site remembering entry point,
  usual conditions, lead that worked, and last visibility and
  temperature, on a map that works with no signal; certification,
  insurance, medical, and last dive on one offline screen; planning
  aids labelled as aids and never a substitute for the instrument
  worn; air use against the diver's own history; trips marked
  confirmed, planned, or idea with cost per dive and a
  likelihood-weighted forecast; offline logging syncing when signal
  returns; logbook free with no dive cap and the exit guaranteed in
  writing. 1 new source record (2511 total), opened and verified
  live.

- Guest order lookup pattern extended — three ways back to a guest order
  that need no account, named where the order is confirmed: a secure
  link on the confirmation page and in the confirmation email with its
  lifetime stated in days, a tracking page asking for the order number
  and the email together so the number alone shows nothing, and a
  find-my-order page for a lost number that asks only for the email,
  sends a link to each recent order, and answers in the same words
  whether or not orders exist for that email; both pages linked from the
  footer and the help area, shipments shown once the order ships with an
  invoice to print or save, payment-owed and return actions named on the
  order itself, an expired link landing on the tracking page with the
  reason stated, and account creation offered only as a separate step
  with the same email, stating that earlier guest orders placed with
  that email will appear in the account. Three new improvement actions
  added (893 guest order lookup extension, implemented in this run, 894
  sticker and GIF picker extension, and 895 school parent portal
  extension), the thinnest rows never yet extended. Coverage matrix
  unchanged (Full 606, Gap 67). 3 new source records (2510 total),
  opened and verified live.

- Wine cellar log and drinking window pattern extended —
  provenance recorded in both directions (purchase, gift, or
  inheritance in; opened, given away, sold, or swapped out)
  with ratings and notes kept after the bottle is gone; a
  described dish matched only to bottles already held, with
  the reason stated; a chosen list shared by link opening
  without an account and never showing where bottles are
  kept, or as a downloadable document; a printable gift card
  at a stated paper size with a personal message; front and
  back labels photographed together with a one-tap improvement
  for poor light before saving; a notice when a bottle reaches
  its best years; and an export carrying photographs, prices,
  notes, and bottles already given or sold, restored by
  importing the same file. 1 new source record (2507 total).
- Scale railway layout planner and running board pattern added —
  room and baseboards first with reach and daylight judged before
  track, scale and track library fixed with custom pieces defined
  route by route, flexible track showing its radius live with a
  warning near the layout minimum, transition curves and cut
  points in straight runs only; heights on the track with parallel
  lines levelled to climb as one and generator choices stated and
  editable; named layers for rails, boards and scenery; blocks
  built from selected track with detection sections isolated
  exactly or at rail joints and separate counts for open line and
  stations; turnout and signal addresses on the plan with paired
  crossover and distant-signal switches; a build plan counting
  parts, occupancy inputs and outputs with one section name across
  plan, wiring and running board; imports listing what did not
  come over; running-board buttons, plain-order rules with an
  otherwise branch, closed blocks, and measured speed training;
  shared layouts with per-layout editing roles and change notices,
  and a published viewer with owner-chosen starting view and size.
  1 new source record (2506 total).
- Rock tumbling batch and grit stage log pattern added —
  one record per barrel batch with material, hardness, start
  weight, and media; the four stages in order with grit grade,
  planned days, and the visible sign that ends each stage, the
  coarse stage repeatable as its own ledger rows and material
  schedules able to skip stages with the reason shown; grit
  worked out from rock load with the arithmetic shown and the
  barrel manual stated first where makers differ; the
  two-thirds fill and water rule on every stage card; a locked
  stage ledger with planned against actual days and weight
  lost; a between-stage cleaning checklist covering eye
  protection, slurry disposal, rinsing, separate polish media,
  and broken-stone removal; stage-change reminders with a
  calendar file, pausing without losing elapsed days, a result
  and next-time note carried to the next batch, a printable
  schedule and blank log, and records on the device with free
  limits named.
  1 new source record (2505 total).
- Hydroponic reservoir mix and top-up record pattern added —
  any label recipe entered in its own units and scaled to the
  tank and strength in hand, the mix guided one part at a
  time with a stir pause and logged with its measured
  conductivity so the record learns what a full dose reads;
  every conductivity and acidity reading judged in words
  against the published crop and stage range with its source
  named and targets editable; one log per reservoir with
  temperature, volume, and days since the fresh mix, and
  reminders worded from the keeper's own log; at a top-up,
  whether plants took more water or more feed stated with
  the strength that holds conductivity steady, learned from
  earlier top-ups; reservoir fixes for too strong and too
  weak and for refilling a part-empty tank onto target,
  starting water conductivity included; conversions naming
  the meter scale; week-by-week feeding schedules with days
  to harvest, a dated photograph diary, estimates labelled
  with measure-after-mixing stated, free limits named, and
  records on the device with backup and export.
  1 new source record (2504 total).
- Fruit tree year-ring and picking window record pattern added —
  each tree keeping its years as rings with every picking,
  pruning cut, thinning, treatment, bloom, frost, and pest
  on its day, pickings by weight or count in the keeper's
  units, and a picking window derived from the keeper's own
  seasons with the years behind it stated; a this-week view
  separating the keeper's tasks, sourced care windows, and
  trees entering their window, placed by zone or own frost
  dates and hemisphere; tasks for one tree or the whole
  orchard staying until ticked across the new year; an
  orchard journal with photographs, rainfall, multi-tree
  treatments, and weather events, searchable by variety,
  rootstock, product, or note; guide lines quoted with
  source and date and never suggesting a dose; on-device
  records with a full backup file and spreadsheet export on
  every tier; free tree limits named, paid tier adding
  year-by-year rings, a year card, and further places.
- Alpaca herd breeding, fibre, and sale record pattern added —
  a today dashboard putting overdue jobs, animals to treat,
  active withdrawal periods, births coming up, and weight loss
  before the herd list; one page per animal with pedigree,
  health, weights, matings, young, fleece, and papers; a
  medicine cabinet with doses, withdrawal periods, stock,
  batch numbers, and expiry dates, flagged in words until a
  period ends; recurring routines and follow-up doses set up
  once, with a private calendar link and same-day checks kept
  in the record; pregnancies followed from mating to due date
  with candidate males ranked on fibre, colour genetics, and
  inbreeding together and risky colour pairings flagged before
  commitment; the full fibre lab report kept for every
  shearing, charted year over year with offspring averages per
  male; for-sale listing from the animal page with records
  travelling on sale; income and expenses per animal with
  shared bills split and receipts attached; import with
  preview and one-step undo; roles keeping money from helpers
  while every entry shows its writer; free limits and
  early-access status named, records downloadable on every
  tier.
- Aquaponics system water, fish, and crop record pattern added —
  the system described as it stands, beds and tanks with plant
  counts, area used, space left, and stocking, several systems
  under one sign-in with the current one named; one screen with
  fish count, total weight, and density against the keeper's
  ceiling beside the water readings, each flagged in range or
  out in words and marked sensor-measured or hand-entered with
  its time; healthy ranges carried inside the capture form with
  history behind each number and raw import and export; the
  day's tests turned into a dosing plan, acidity corrected with
  a named acid, nutrients as one mix for the day, nitrogen
  shortfall flagged, targets per crop, amounts stated as worked
  out from the readings entered; stocking, feed, and growth per
  tank with feed conversion visible and a warning before density
  passes the ceiling; every planting a batch with age, days to
  harvest, and maturity share, moved or harvested from its card,
  harvests logged against their batch; a leaf photograph read
  against the system's own tests with confidence, checks,
  actions, treatments that must never reach fish water, and what
  was ruled out; dosing, spray, and jobs on one calendar with
  fish-unsafe treatments marked before scheduling; comparison
  charts with shaded healthy ranges and normalised scales;
  early-access and paid limits named with a complete export.
  1 new source record (2501 total).

- Hot tub water test, dose, and drain record pattern added —
  each tub described once by volume, sanitiser, and extras, the
  test guided by the kit in hand with one tap per drop and strip
  doses starting at half, one soak verdict on the home screen
  and widget with days to drain day, an ordered plan from
  alkalinity to sanitiser in the keeper's own products and units
  moved in small steps with a retest timer and side effects
  spelled out, the saturation index only once its four readings
  are in, a trouble checker marking causes likely, possible, or
  ruled out against the latest test, drain day counted from the
  fill date and brought forward by soaks and dissolved solids,
  doses and soaks logged beside tests with charts against target
  ranges, care reminders, doses stated as estimates, and free
  limits named with tests never deleted when a paid tier ends.
  1 new source record (2500 total).

- Candle pour, cure, and burn test record pattern added — each
  vessel described once by its water-fill weight with the wax
  density factor shown, fragrance load stated on a named basis
  with the other basis beside it, blends kept as named oils with
  percentages summing to one hundred and a per-oil weigh-out
  checked against usage limits, batch scaling from vessels to
  fill or from wax on hand with leftovers shown, a pour log
  prefilled from the recipe with optional stock deduction and an
  audit trail, a cure ready date with days-left countdown, wick
  choice proved by timed burn tests linked to their pour with
  melt-pool, throw, tunnelling, mushrooming, and soot recorded,
  cost per candle with margin and break-even, stock warnings
  before pouring day, and free limits named before reliance.
  1 new source record (2499 total).

- Miniature railway layout planner and stock roster pattern
  extended — track laid from a catalogue of real pieces docking
  to open ends with automatic connection keeping clearance, a
  joint-by-joint plan check for radii, reverse curves, usable
  lengths, gradients, turnouts on ramps, and curves starting on
  downgrades with numbered findings, measurements, previewed
  fixes, undo, and ignore, height anchors with worked-out ramps
  and gradient profile, flat and three-dimensional views kept
  in step, test driving and shunting with train fit shown, a
  priced build list checked against owned stock, full-size
  tiled print, share links that copy rather than change the
  original, and free limits stated beside what they limit.
  1 new source record (2498 total).

- Wild mushroom identification and lookalike check pattern
  added — several photo views asked for before naming with the
  missing separating view stated, ranked matches at species,
  genus, and family level with runner-up matches kept visible,
  edibility markers in words as well as colour, dangerous
  lookalikes with separating features on the match itself before
  any edibility claim, full profiles with season and place
  charts stating the recording behind them, identification keys
  and quizzes beside photo matching, private find history with
  spot reminders and sharing detail stated, free limits and
  offline use named before reliance, failed identifications
  keeping photographs taken, and the safety limit stated on
  every result. 1 new source record (2497 total).

- Soap batch, mould, and cure record pattern added — each mould
  described once by dimensions or water weight with bars, fresh
  and cured weights, and cut positions, a minimum bar weight
  ruling out lighter cuts, recipes written as percentages and
  resized to the mould chosen with direct weight entry kept, lye
  purity shown and changeable to the container in hand, fragrance
  checked against supplier usage limits as a share of finished
  soap including blends, every ingredient costed to a real cost
  per bar with stock warnings before making day, a batch journal
  with cut, photographs, notes, calendar cure date, and label
  details, bar weights during curing sharpening later predictions,
  no mandatory fields with missing inputs stated plainly, a
  printed bench sheet in making order, safety and cure limits
  stated, and free limits named before reliance.
  1 new source record (2496 total).

- Cheese make sheet and ageing room record pattern added — the
  recipe's steps become a checklist at the vat with time,
  temperature, and acidity logged per step, milk lots with test
  slip photographs, cultures and rennet with lots and amounts,
  wheels and yield on the same sheet, each batch placed on a named
  room and shelf with wheels left and readiness, an earliest
  release date worked out from the make date and minimum age with
  early release refused and room readings kept alongside, a flip
  and rub care schedule logged with who and when, milk lot
  traceback to every make and batch, yield totalled by recipe,
  roles separating owner, cheesemaker, ageing hand, and a read-only
  inspector login, date-filtered printing and spreadsheet download,
  and plan limits named before reliance.
  1 new source record (2495 total).

- Private well water test record pattern added — no supplier tests
  a private well, so the household record opens on the most recent
  test with the next due date, results typed or photographed from
  the laboratory report with every read value checked against the
  paper before saving, bacteria as present or absent and other
  readings as numbers in stated units, three plain verdicts
  separating a secondary taste and staining guideline from a
  health-based limit with the value and limit shown together, a
  guide page per substance, trend charts with the limit drawn in,
  a retest reminder twelve months from the latest test and
  adjustable to six or twenty-four, the record's own limits stated
  beside the verdicts, on-device keeping with no account, and free
  versus paid parts named before reliance.
  1 new source record (2494 total).

- Battery charging limit, mobile data usage and roaming controls, and
  account recovery codes patterns added — fixed limit named apart from
  routine-learning mode with the trade-off beside each, learning
  requirements and charge-now route, stop-below-limit and occasional
  full charge explained before they look like faults, and a one-day
  override named with when it ends; data usage with cycle reset date and
  per-app figures, warning apart from hard limit, roaming as its own
  per-line switch with the chosen data line named, and reset-on-arrival
  as a closing step; and recovery codes saved at setup through download,
  print, and copy routes to two places that survive losing the phone,
  remaining count shown, and a new set invalidating every earlier copy.
  Three new improvement actions added (890 orchard fruit tree and block
  record, 891 rainwater tank level and refill, 892 garden pond and koi
  care log), three gaps with no existing row. Coverage matrix updated
  (Full 606, Gap 67). 3 new source records (2493 total), opened and
  verified live.

- Racing pigeon loft, pedigree, and race record pattern added —
  record started by ring number with loft, breeding, youngster,
  and archive filters, pedigree built three to six generations
  from loft records with inbreeding coefficient and printable
  sheet, pairing compared on common ancestors, coefficient, and
  both parents' race results, pairs holding eggs, hatchings, and
  youngsters with parents filled in, races and training tosses
  with map-picked liberation site, worked-out loft distance,
  arrival times, positions, velocity, prizes, and season form,
  entry lists from records, photos, documents, or pasted text,
  import from registry, spreadsheet, pedigree document, or
  printout photo, tasks, per-bird journal, and flight widgets,
  full offline use with no account to start, saved versus
  backed-up state, one backup file, and spreadsheet export.
  1 new source record (2490 total).

- Rabbitry breeding, litter, and cage record pattern added —
  breeding entry working out palpation, nest-box, kindling,
  weaning, and breed-back dates from keeper-set day counts with
  a morning today list where tapping done saves the answering
  record, overdue kindling asking record, rebreed, or miss,
  hutch-row cage map with nursing litter kit counts and tap to
  move, printable cage cards, litter counts keeping born, born
  alive, losses, and fosters apart, whole-litter or single
  weighing, weaned kits added as grow-outs with parents filled
  in, three-generation pedigree sheet and box-by-box paper
  pedigree entry, sale, death, and dispatch records with a
  for-sale card, doe and buck performance with income and costs
  by currency, offline phone records with one backup file, and
  breeder-count tier limits with records staying readable and
  editable at every tier.
  1 new source record (2489 total).

- Goat herd breeding, milk, and health record pattern added —
  herd grouped by milking, bred, dry, or growing out with pens,
  nursery view, and collar-tag profile opening, breeding and heat
  records reading open, bred, or due with worked-out due dates and
  kid links to dam and sire, fast whole-herd milk entry with
  lactation curves projecting the full-season total beside a
  confidence indicator, health, test, and score logs with milk
  and meat withdrawal windows surfaced at recording and sale,
  inbreeding coefficient shown on every proposed pairing before
  confirmation, sales, stud, reservation, and transfer records
  from the same profile, income, expense, and lease records with
  export at any time, spreadsheet, document, or photograph import
  through review and confirm before saving, offline barn writing
  that syncs later, and free-feature herd-size limits with the
  effect of stopping payment stated plainly.
  1 new source record (2488 total).

- Horse care record and stable jobs pattern added — profile per
  horse with passport, microchip, feed, and tack, health timeline
  where corrections sit beside the original and every line keeps
  its writer, next due dates worked out from each logged item with
  reminders ahead of the date, medication courses showing who gave
  the last dose before the next is recorded, daily jobs board with
  today's medication first, staff logins with completion notices,
  one-horse expiring withdrawable history links for the
  veterinarian or farrier with unchangeable entries, costs per
  horse by category and month with split invoices, weight and
  condition over time, papers with vaccination expiry worked out
  and a printable emergency card, whole-history export with
  authorship, and offline writing that sends when signal returns.
  1 new source record (2487 total).

- Backyard flock egg and hatch log pattern added — separate flocks
  by coop or breeding group with the current flock named on entry,
  today dashboard with additional-collection entry checked against
  the new daily total, zero recorded apart from a day left open with
  no count, 7, 30, and 90 day views averaged per recorded day, bird
  profiles by leg band with parents, weights, and dated health
  records, label withdrawal periods shown beside the egg count and
  never invented, hatch batches from set to fertility and hatch
  rates only where counts exist, feed stock with weighted average
  cost at use, flock and shared income and expenses with a
  shareable report, and offline backup with a replace warning
  before restore. 1 new source record (2486 total).

- Home battery charge schedule and reserve pattern added — live
  flow between grid, battery, home, and solar beside charge level,
  state, and last-reading time with stale values never live, usage
  history ahead of the live view with a week of not filling flagged,
  charge windows taken from tariff documents and inset from cheap
  hours with discharge covering the expensive stretch on one day
  timeline, half-hourly prices followed or hand-set with clashes
  against smart-charging hours warned, the reserve explained as
  charge not used with its shifting, backup, and wear trade-off and
  power-cut capability stated plainly, seasonal winter and summer
  settings reviewed at clock, season, and tariff changes, savings
  treated as a guide against the bill with export kept distinct,
  flexibility sessions showing window, action, reward basis, and
  per-session choice after a throughput check, and health, capacity,
  cycle, and warranty counters with monthly and yearly review
  prompts. 1 new source record (2485 total).

- Heat pump performance dashboard pattern added — current state in
  plain words beside flow, return, outdoor, room, and tank
  temperatures with last-reading time and stale values never live,
  efficiency stated per named period with room and water heating
  separated and worked-out figures labelled with their inputs,
  electricity against heat delivered by day, month, and year with
  cost at the household tariff and steering savings against the
  unsteered hours, a whole-day mode timeline, compressor frequency
  charting with short-start counts and a persistence warning,
  defrost and backup-heater runtime beside the headline figure,
  hourly-price steering showing windows, actions, and the comfort
  floor before it acts with automatic return, solar-surplus
  pre-heating stating its data source and target, threshold alerts
  naming value, limit, and duration, detailed interval reports and
  exports stating missing stretches, and shared links that expose
  readings without control. 1 new source record (2484 total).

- Greenhouse climate dashboard pattern added — every zone in one live
  view with crop, sensor position, and last-reading time named, silent
  zones marked and stale values never shown as live, temperature,
  humidity, and vapour-pressure deficit each holding per-zone low and
  high limits shown in words as well as colour, calculated figures
  labelled with their inputs, control stages shown with the reading
  or schedule that switched them and hand overrides stating who set
  them and when they end, alerts on leaving a range and on approach
  where lead time matters with zone, value, limit, and duration named
  and critical alerts kept apart from notices, a day chart with band
  and shaded nights, zone comparison with gaps left as gaps, outdoor
  conditions kept in their own labelled panel, readings pinned on a
  house photograph or plan, reports and exports stating sampling and
  missing stretches, sign-in zone groups kept out of every surface,
  and the same limits and freshness marks on desk, phone, and
  browser. 1 new source record (2483 total).

- Home weather station dashboard pattern added — measured readings kept
  distinct from forecasts with station, sensor, and observation time
  named, switching stations stating which measurements are missing
  rather than showing zero, gauges with recent trends and the day's
  highs, lows, and totals, possible fog, frost, or dew labelled derived,
  offline and delayed stations marked on the dashboard with the last
  observation time and stale values never shown as live, weather-event,
  threshold, and station-status notifications kept apart with station,
  service, and paid-tier limits stated beside the control, history by
  day, week, month, or year with hourly or daily grids, visible gaps,
  filled stretches labelled, and resumable archive downloads with backup
  and restore, a climate view from the station's own records with span
  and completeness stated, a standby display with chosen cards and a
  scheduled night display, glanceable surfaces carrying freshness, and
  map layers kept separate from station figures. 1 new source record
  (2482 total).

- Aquarium care and water log pattern extended —
  several tanks ordered preventively with urgent first,
  then attention, then healthy tanks carrying a current
  advisory, then tanks without current data, an advisory
  lifting a card without making it an alert and only
  current readings lifting it, a suggested temperature
  range intersected from the residents' recommended
  keeping ranges with the resident setting each end
  named and the reference version shown, non-overlapping
  ranges stated rather than invented, broad-group
  residents refined to an exact kind before counting,
  partial coverage labelled indicative and kept from
  warnings, and the keeper's own limits never replaced
  silently. 1 new source record (2481 total).

- Seed packet and sowing calendar pattern added —
  each packet recorded once with packed year and timing,
  the whole calendar counted back from the gardener's own
  last-frost date with every window shifting together,
  stratification, indoor start, direct sowing, hardening
  off, and projected harvest as distinct labelled windows
  also offered as a dated to-do list, counts kept at each
  stage so germination and survival rates are worked out
  rather than typed, up to three packets compared with
  cost per seedling for the reorder decision, and the
  sowing stages carried onto the linked plant record with
  yearly measurements, bloom history, and photographs by
  season. 1 new source record (2480 total).

- Reptile and amphibian care log pattern added —
  feeding queue sorted overdue first with due dates from
  species and life stage, refusals logged as refusals and
  repeated refusals with weight loss flagged toward a vet,
  seven dated log types, species guide ranges labelled
  general guidance and never a safety promise, readings
  labelled in range, marginal, or out of range with drift
  flagged, lamp replacement before output fades, brumation
  pausing feeding reminders without instructions, prey-size
  suggestions showing their rule, feeder order list and
  weekly digest, shareable vet visit summary, optional
  guided helpers only after consent with what leaves the
  device stated, guest start with photos on the device,
  free-plan limits named, and an explicit not-veterinary-
  advice boundary. 1 new source record (2479 total).

- Orienteering course with virtual controls pattern added —
  the whole course carried in a printed code on the map with
  unusable courses listed with reasons, fixed-order and score
  courses with points, time limit, and penalty stated before
  the start, position accuracy shown with a punching verdict
  and training-only limits named, starts by clock, delay, or
  start point, a black pocket screen with spoken punches and
  an alarm if position updates stop, the finish as a line
  crossed mid-course, nearly-taken controls shown with
  closest approach and no points, approved to not-approved
  results with per-control track pictures, sharing chosen
  before the start with what leaves the device stated, and
  open track export. 1 new source record (2478 total).

- Climbing gear lifespan and inspection log pattern added —
  every piece of gear with its own record and stated lifespan,
  identical units grouped only while each can be inspected and
  retired alone, remaining life shown as an estimate with its
  basis and never by colour alone, append-only inspection,
  fall, and impact history with corrections as new entries,
  guided inspections by gear type apart from a pre-climb
  checklist, doubtful items moved to do-not-use and out of
  trip kits, staged expiry and inspection alerts, out-and-back
  trip checks resolving missing gear item by item, recall
  notices matched to the rack with the match basis shown,
  paid limits marked before they bite, and full offline use
  with later sync stated. 1 new source record (2477 total).

- Bonsai collection and care log pattern added — each tree
  with a keeper-set searchable identifier, drag ordering and
  moves between collections with paid limits marked first,
  multi-species and stage filters with match counts, care
  calendars timed to species and local climate with the
  assumed place stated, one today list naming each tree,
  a history tab leading with last care dates, seasonal photo
  timeline, question-based identification keeping the
  keeper's choice, plain sold, gifted, transferred, and dead
  labels kept out of today's tasks, investment and sale
  totals grouped by status, and transfer of photographs and
  history to a new keeper by invitation. 1 new source record
  (2476 total).

- Button primitive extended — keep the label working when the
  browser translates the page in place, so switching to a
  loading state, hiding or showing labels, or adding and
  swapping an icon in front of the text does not break,
  duplicate, or lose the translated label; label kept in its
  own stable element with conditional icons and spinners
  outside it, and those state changes tested with page
  translation turned on. Named content places in a component
  documented in a table on its page, with what may go there,
  whether it is required, and a live example. 1 new source
  record (2475 total).

- Bird sighting log pattern extended — captive birds marked
  on the record and kept out of wild totals unless explicitly
  included, with the exclusion stated beside affected totals;
  introduced or declared-pest standing shown in plain words
  with the region it applies to; photograph identification
  offering a second candidate with separating field marks,
  the person's choice kept as the record; logging ending on
  a saved-sighting page confirming what was kept and showing
  nearby sightings of the same species with sensitive places
  protected; profile sharing by code or link as a separate
  explicit, withdrawable choice. 1 new source record
  (2474 total).

- Sailing logbook and crew watch pattern added — one shared
  ship's log per voyage with legs, skipper, and crew named
  once and engine hours carried forward; background position
  track with the screen locked and no connection, stray fixes
  filtered, offline entries queued with their waiting state
  shown; routine entries written automatically by time,
  distance, or course change and passing seamarks logged,
  each marked and editable; one-tap sail, engine, reefing,
  weather, and incident entries with time and position filled
  in, plus on-device dictation checked before saving; crew
  writing from their own devices and editing only their own
  entries; live wind, depth, temperature, heading, and speed
  with source and freshness, and a plain warning on a jammed
  or spoofed position signal; shared anchor-drag alarm,
  barometer storm warning, night-watch timer, and an
  always-reachable person-overboard mark; harbour-to-harbour
  route planning against draught, mast height, bridges, and
  restricted areas, stated as an aid rather than a substitute
  for official charts; forecast, tides, and official notices
  with an alert when the planned route is shut; watch
  schedule, cash box with fair settlement, maintenance,
  inventory with stowage, safety checklists, and boat papers
  in one place, with shared-ownership bookings, costs,
  decisions, and work hours; public passage page and live
  position only by explicit choice; printed logbook, crew
  list, and sea-time record exports with backup counts shown
  first, and free limits stated ahead. 1 new source record
  (2473 total).

- Drone flight logbook and hangar pattern added — guided
  timer walking through custom pre-flight and post-flight
  checklists, capturing position, and saving straight to the
  log, startable hands-free; airspace, notices, weather, and
  authorisation checks kept in an auditable trail; each flight
  classified day, night, or twilight from the sun position;
  duplicate-last-flight for back-to-back sorties with the new
  time, place, and battery confirmed; hangar with recurring
  maintenance due and overdue alerts, wear-part lifespans,
  battery cycles against a stated retirement line, and
  registration and certificate expiry reminders; incidents
  linked to their flight and gathered in an appendix; one
  paginated audit packet with scope and counts shown before
  export, import of existing logs with encrypted files needing
  the pilot's own key and explicit consent, and backup restore
  as merge or replace; regulatory profile driving labels and
  export wording, with plain limits stated. 1 new source
  record (2472 total).

- Sourdough starter feeding log pattern extended — bake
  planned backwards from the ready time with overnight steps
  marked and bulk counting from the starter, not the
  flour-and-water rest; formula opening with the grams first
  and finer choices one layer deeper with the grams pinned,
  a proportion bar, and one colour per ingredient; reserve
  water shown up front with the hydration if all of it goes
  in, and a hydration past one hundred percent questioned as
  a typing slip; fold sets and rise target following the
  flour blend; bake-day fold timing from one tap with snooze,
  undo, and a bulk clock running past the last fold; each
  bake journalled with planned beside actual times and one
  change for next time, shown at the top when baking again.
  1 new source record (2471 total).

- Beekeeping hive inspection log pattern extended —
  frame-by-frame tap view where a picture of the box fills in
  as each frame is marked for brood, honey, and pollen, totals
  worked out from the marks, an untouched frame reading as not
  checked rather than empty, and one-tap clearing with undo;
  next-inspection date derived from the season with its reason
  shown, about ten days while bees are active, thirty in winter,
  and within a week after queen cells, hemisphere set once and
  a hand-picked date overriding without losing the reason;
  one plain next step from the last inspection with the finding
  behind it named and its limits stated; on-device records
  with no account saying what that means for backup first.
  1 new source record (2470 total).

- Darts scorecard and checkout practice pattern added — game,
  players, teams, and computer opponents chosen first with house
  rules resettable without losing players, nearest-the-centre start
  showing each dart's distance; remaining score readable from the
  throwing line with the checkout route beside it updating dart by
  dart and a setup suggestion when the finish cannot be taken;
  impossible totals refused at the keypad, busts caught before
  saving, scoring buttons still when hints appear; camera scoring
  with step-by-step calibration, one-tap bounce-out question,
  knocked-camera darts held greyed until counted or removed with
  self-recalibration at the next takeout, and only one device
  scoring at a time; any dart in the current or last visit corrected
  without undoing the rest; checkout percentage counted from darts
  thrown at a double with per-double hit rates, head-to-head
  following players across name changes and never lumping unnamed
  opponents, figures filtered by start score; a weaker double
  suggested for a daily drill once enough attempts exist; visit
  replay and a finish picture saved before leaving, recording off
  unless switched on; game clock stopped while away from the game
  screen, older setting copies never undoing newer changes, and no
  game counted twice across linked devices. 1 new source record
  (2469 total).

- Sleep therapy night review and comfort settings pattern
  added — last night first in plain words with hours used,
  mask fit, leak, and breathing events per hour, each figure
  explained where it appears and stated as a record of what
  the machine measured, not a diagnosis; a simple nightly
  score kept apart from the detailed figures; comfort
  settings such as ramp time, pressure relief, airflow, and
  tube temperature changed from the phone with the current
  value and when it takes effect, and a recommended starting
  set on the first night that can be accepted, changed, or
  dismissed; consecutive nights at or over a stated usage
  threshold as a streak with monthly freezes, and adherence
  over its full window counting missed nights; trends grouped
  by mask or setting with setting changes marked on the
  timeline and no change marked that nobody made; nights split
  by a clock correction or starting after midnight kept whole
  and on the right date; what is sent anywhere stated before
  it is sent, clinician share links showing exactly what they
  include with a way to revoke, open export of the full
  history, and deletion of one night or its oximetry without
  deleting the rest. 2 new source records (2468 total),
  opened and verified live.

- Clear aligner wear and tray tracker pattern added — daily
  wear goal and tray plan set up front with mixed intervals
  and an estimated finish date, stated as a time record and
  not medical advice; one tap out and one tap in with a live
  break timer, a put-back-in deadline as a clock time, and
  the remaining out-of-mouth budget for today in plain words;
  separate switchable reminders for breaks, tray switch,
  bedtime, appointments, and tray supply; forgotten breaks
  added afterwards and past days edited, with times correct
  across midnight, time zones, and restarts; a tray worn
  longer when wear fell short and a refinement phase without
  starting over, with average wear per tray; month calendar
  of goal met, close, or missed with pain or comfort notes
  and streak freezes; progress photos per tray with an
  alignment guide, two-tray slider compare, and sequence
  playback; a seating-chew timer after a tray change and
  break reasons; nights-only retainer mode after treatment
  with replacement reminders; and a wear report and data
  export for appointments, shared only by explicit action.
  1 new source record (2466 total), opened and verified live.

- Home broadband installation and router setup pattern added —
  engineer visit versus self-install stated at order with the
  expected time to activation and what could extend it; the
  appointment showing date, window, who must be present and
  their minimum age, rearranging, and any missed-appointment
  charge with its cut-off, beside equipment delivery tracking;
  pre-visit questions on termination box and router placement,
  nearby power socket, and entry access, with the warning that
  the choice fixes the router position; visit steps in order
  ending in a tested connection shown before sign-off; and
  activation named separately from installation, with its
  window, switch-over effect on an existing service, expected
  downtime, and what to do if the connection is not live by
  the end of the day. Conversation catch-up summary row
  extended — current state first, decided and still-open
  points in separate lists, suggestions without a reply never
  promoted to decisions, the named ask with owner and date or
  a plain no-action statement, rejected options kept where the
  reason still matters, commitments kept with their maker and
  date and checked against the messages, and disagreement
  reported neutrally. Guardian approval request row extended —
  three equal decision routes with a do-this-later option that
  leaves the request pending, code validity with refresh that
  keeps the request, resumable interrupted flows, limited use
  while pending stated feature by feature with status check and
  resend, permission changes explained to the child in neutral
  words, and unavailable guardian-managed features carrying the
  ask route instead of an error. Roadmap actions 877, 879, and
  880 completed, action 878 confirmed already implemented and
  removed, and three new actions added (887 allotment plot
  application and waiting list, 888 home exchange listing and
  swap agreement, 889 language exchange partner matching).
  3 new source records (2465 total), opened and verified live.

- Archery scorecard and arrow plotting pattern added — face,
  distance, and ends chosen before the first arrow, with full,
  half, open practice, and chosen-ends rounds kept distinct;
  scoring by tapping where each arrow landed, press-and-hold
  magnifier for exact placement, and plain score buttons as an
  equal alternative; bow type and arrow size applied so line
  touches score by the rules in use, inner ring counted
  separately, and warm-up ends kept out of every total; any
  arrow in any end fixable while shooting; group middle and
  size shown after each end, with a circle per spot on
  multi-spot faces and earlier ends faded on the face; saved
  bows and named setups started in one tap; sessions compared
  only with the usual for the same face and distance, trends
  split by face and distance, and finished sessions replayed
  end by end; lock-screen scoring without unlocking, with a
  stats-only choice; and offline working with no account and
  scores stated to stay on the device.
  1 new source record (2462 total), opened and verified live.

- Parcel locker pickup row extended — storage window stated as a
  counted span from placement, with any extension shown as its
  increment and cap together and placed on the tracking view, and
  the no-extension case stated in the notice with collection by a
  trusted person as the named alternative; pickup-locker change
  limits stated with the control, a full chosen locker redirecting
  to the nearest available one with the new location in the notice;
  compartment sizes shown before locker choice and indoor opening
  hours stated beside around-the-clock access; repeated wrong-code
  entries locking entry briefly with the trigger count, the wait,
  and a locker-identity check, plus clear and confirm keys in the
  entry sequence; identity document required in its slot for
  age-restricted contents; and door closure confirmed on screen
  after collection.
  2 new source records (2461 total), opened and verified live.

- Geocaching field log and offline lists pattern added — map
  regions downloaded one at a time with refresh date and size,
  trails, contours, and shading kept offline, and day, night,
  and red-light themes; caches, waypoints, tracks, routes, and
  drawings in nested folders shown or hidden per item, with
  saved filters and plain import and export; the whole listing
  readable offline, notes, tags, and solved coordinates kept
  with the cache apart from the posted ones; puzzle tools and
  map drawings beside the listing; guide line and distance
  handing over to a compass for the last few metres, nearby
  places searchable offline, and driving handed to a car
  navigation app; one-tap track recording with elevation and
  logs written offline from templates, queued as field notes;
  common coordinate formats read and typed; and data stated to
  stay on the device with no account or tracking.
  1 new source record (2459 total), opened and verified live.

- Family tree and genealogy record pattern added — focus-person
  views for ancestors, descendants, all relatives, fan chart, and
  a year-marker timeline; folded branches showing their counts;
  colour by generation from the focus person; family, timeline,
  and details tabs restoring their spot on return; a per-person
  photo gallery whose captions link to events and sources; a map
  under each place and a place directory fixing names once for
  everywhere; a relationship finder naming shared ancestors;
  import previews preserving addresses, notes, and times, with
  fill-missing re-import never overwriting existing values;
  living people shown names-only by default in views and
  exports, separate from sharing permissions; viewer and editor
  roles; and a reset preview naming affected people and sources.
  1 new source record (2458 total), opened and verified live.

- 3D print spool and job tracking pattern extended — slicer
  scenes renamed from the save menu or their own menu, an
  unsaved scene keeping the name for its first save and draft
  and a scene from files renaming the file without a new
  version; arrange spacing automatic, with room for supports,
  or a chosen distance re-arranging live with one undo for the
  whole change and a result notice offering the same choices;
  per-group queue rights for copies, repeating until stopped,
  and keeping items queued when done, with lowering or
  switching off never needing a right; slicing rights
  separating own printers from printer types, neither set
  meaning both, and spool picking hidden without filament
  stock access; slicer notices updating in place, at most
  three timed at once, pausing on hover, focus, or an open
  menu, closing with Escape, and announced to assistive
  reading tools; only the settings column scrolling, and
  move, turn, and scale tools opening on a lone object.
  1 new source record (2457 total), opened and verified live.

- Pottery piece and kiln firing log pattern extended — firing
  duration and running-cost estimates from entered kiln and
  schedule details, an optional completion notice, and live
  firing progress on home-screen and lock-screen surfaces;
  flagged firings for errors with stable flag colours, dated
  kiln maintenance records, and an inventory of pieces, raw
  materials, and glaze batches warning before stock runs low;
  folding-phone layouts with toolbars and tab bar in a side
  bar, content clear of the fold, and place kept on folding or
  unfolding; recipes, firings, kilns, and pieces opening with a
  way back on narrow screens and beside the sidebar on wider
  ones; edits showing at once, arranged order kept for
  photographs, ingredients, and project pieces; and onboarding,
  empty lists, and firing logs fitting at large text sizes.
  1 new source record (2456 total), opened and verified live.

- Knitting and crochet row counter pattern extended — counting
  from lock-screen, home-screen, and watch surfaces showing the
  project, row, and repeat with felt confirmation and a confirm
  step before decreasing, counts from every surface landing once
  in the same project; pattern and counter side by side with the
  current instruction highlighted, a marker when a repeat
  completes, and a note attached to a row surfacing on arrival;
  part-by-part tracking with each part's own count and state, a
  finished part locked against stray taps, and assembly steps
  ticked off after the parts; optional voice counting with
  confirmation, undo, and a plain statement of when the
  microphone listens; legible typefaces with adjustable size,
  line and letter spacing, high contrast, reduced motion, and a
  focus view; a session timer that follows the maker's choice
  when they step away; and a replaced pattern file starting
  clean, asking before old drawings are removed.
  1 new source record (2455 total), opened and verified live.

- Miniature railway layout planner and stock roster pattern
  added — layouts split into boards and scenes moving through
  baseboard, track, wiring, scenery, and detailing stages with
  one progress bar; a roster of owned, ordered, and wanted stock
  with scale, maker, livery, era, running number, control type,
  digital address, and home layout, with a warning on shared
  addresses; materials with storage place and low marks gathered
  onto one shopping list by shop; exhibitions and running days
  on a calendar with per-section stage targets and countdowns
  that move with the date; bench time recorded per section and
  photographs kept on the section they show; sharing chosen per
  layout and section with no ranking feed; offline use, plain
  export, and free and paid limits stated beside the feature,
  with nothing deleted when a paid plan ends.
  1 new source record (2454 total), opened and verified live.

- Library study room booking pattern added — rooms shown by
  branch and posted capacity with free times before any contact
  detail is asked, larger meeting rooms kept on their own route;
  the advance window, shortest increment, and daily booking and
  time caps stated beside the grid, with the cap applied to the
  people using the room so rebooking under another account cannot
  extend a sitting; same-day walk-in booking where a room is
  free, and cancellation online, in person, or by phone up to
  the start time freeing the slot at once; check-in place and
  confirmation stated with the grace period after which the room
  is released and the missed booking still counts towards the
  daily limit; rooms not soundproofed, capacity not to be
  exceeded, and belongings left unattended not held safe; end
  time kept visible, the room left as found, early finishing
  reported so the room can be offered again, and rooms vacated
  ahead of building closing; operator priority, refusal, or
  tighter limits at high demand stated at booking, with any
  cancellation notified with the reason and nearest alternative,
  never silently.
  1 new source record (2453 total), opened and verified live.

- Family tree research and branch views pattern added — an
  all-relatives view with one parent's side left and the other
  right and no crossing lines, branches folding with a count of
  the people held, and cards coloured by generation from the
  focus person; ancestor and descendant lists by branch with
  known-ancestor counts per generation, and a relationship
  finder naming common ancestors as a small tree with a direct
  return; children grouped by partnership, marriages edited
  from their dates, each census kept separately, and exact
  addresses held apart from the place with a small map below
  it so same-named places can be told apart; a year marker
  showing who was alive and their ages; a gallery per person
  whose captions link to the event or source; living people
  shown by name only in views and exports without changing
  who may open a shared tree; imports keeping address lines,
  notes, times, and bundled files, re-imports filling only
  what is missing, outside matches compared field by field,
  and a seven-day reset previewed before it applies.
  1 new source record (2452 total), opened and verified live.

- Comic book collection log and run pricing pattern added — adding
  by cover, barcode, or title and issue with editions shown by
  their covers likeliest first, ambiguous editions picked side by
  side with the choice carried to the rest of the series, and
  volumes sharing an issue number told apart by date; whole
  series added by ticking issues held, with missing issues shown
  in place; any set saved as a run across series while each book
  stays in the inventory, priced as the books plus a stated
  uplift or the collector's own price, with unbroken stretches
  offered as runs only on approval; value shown as a ring by
  publisher, era, and series, each book's value from the day it
  came in beside what was paid, every price labelled market,
  estimated, or set by hand; a history on every book with
  rollback for one book or a batch that keeps later fixes;
  overnight tidying waiting for approval with an undo window;
  a share picture with publishers and counts but no amounts
  ever; a want list watching for a target price and a pull list
  against weekly releases, kept on the phone without signal;
  grading sums shown before spending, with leaving the book as
  it is as an honest answer; a sale anywhere closing every
  other listing so nothing sells twice; plan limits stated
  before they bite, with what was filled in kept while deciding.
  1 new source record (2451 total), opened and verified live.

- Dating app profile and matching pattern extended — a long
  written profile piece with an anonymous-until-match switch:
  readers meet the writing first under a plain label with age
  and country, name and city hidden both ways until mutual
  interest opens both at once, the same hiding on shared links
  and wider channel posts while earlier posts stay removable,
  and what still shows stated plainly so anonymity is never
  promised as complete; sensitive words blurred for strangers
  with the surrounding text readable and the page opening in
  full on match, earlier pieces taking up blurring on next
  edit; the writer's own view showing hidden words out of
  focus, each tappable to clear with a reason line, plus one
  control for the whole page; the identity line tappable in
  place with a reader's-eye view behind it, one short share
  line opening a scannable card, and reading starting on a
  clear page. 1 new source record (2450 total), opened and
  verified live.

- Board game collection and play log pattern added — the shelf and
  the play history as two views of one record, with expansions
  under their base game; a quick entry for a past game beside a
  live session, and a rematch carrying players, expansions, and
  place forward; a score sheet per game with one row per scoring
  kind, hints, running totals, and expansion rows shown only when
  that expansion is in play, built by the person or taken from
  sheets other players shared; live scoring with standings beside
  each player's clock, switchable off; the scoring shape named
  before play; a table turn clock with total, per-player, and
  per-round time and teaching and setup timed apart; other
  players joining a live session by scanning a code with clocks
  in step and finished shared plays landing in both histories;
  statistics by game, player, place, date, and player count,
  including which scoring rows winners score more on, variant
  breakdowns, and with-and-without-expansion comparison, each
  figure stating how many plays it rests on; duplicate player
  spellings merged across every play in one counted action;
  import from an outside catalogue with sending back switched on
  by the person; and backup with restore and a plain export.
  1 new source record (2449 total), opened and verified live.

- Wine cellar log and drinking window pattern added — a label
  photograph read on the device into a card to check and correct
  before saving, working with no signal; a cellar layout matched
  to real racks, shelves, fridge, or case, with unplaced bottles
  in a visible tray and case entries split one bottle per slot
  without changing count or history; a drinking window estimated
  from appellation, grapes, and bottle size, labelled an estimate
  and changeable in two taps, ranked into a ready-tonight list
  with home and lock screen widgets; bottle history (drunk,
  given, sold, broken); tasting notes kept with the bottle across
  vintages; cellar shape by colour, region, grape, and vintage
  with cost against the person's own worth estimate and no
  looked-up market price; spreadsheet import that shows what it
  understood before saving, and export at any time; sync through
  the person's own account with no separate sign-up, fully
  offline; and free and paid limits stated with trial terms.
  1 new source record (2448 total), opened and verified live.

- Stamp collection log and album pattern added — a photo scan that
  finds, crops, and straightens each stamp and reads country, year,
  and face value on the device for confirmation; the full record
  beside the picture with catalogue number, condition, rarity,
  quantity, notes, and an estimated value feeding a collection
  total; search, filter, and sort by country, era, album, or
  rarity with favourites; a touch-and-hold loupe over perforations
  and print detail; albums by country, theme, or series laid out
  like a stockbook with missing stamps as empty slots; a wishlist
  with the most the person would pay and a high-priority flag; an
  album story view once an album holds ten stamps, plus world map,
  era, and value-over-time views; sync through the person's own
  account with no separate sign-up and a plain spreadsheet export;
  and paid-plan limits stated with the trial conversion deadline
  named.
  1 new source record (2447 total), opened and verified live.

- Coin collection log and batch valuation pattern added — one coin,
  a hands-free pile scan with flip and next-coin prompts, and
  front-and-back photo batches with pairing review before
  identification; a batch summary with one estimated total grouped
  by worth protecting, collectible, precious metal, or face value;
  identity with country, denomination, year, and mint mark beside
  four grade ranges, regional currency, and separate metal value;
  estimates labelled as never authentication, a formal grade, or a
  guaranteed price; a free-to-keep collection with manual entry,
  own value and grade, folders, search, and plain export surviving
  the end of a paid plan; spreadsheet import with column-mapping
  review, on-device parsing, and details sent only for valuation;
  and scan allowances stated up front, with unsuccessful results
  consuming no scan.
  1 new source record (2446 total), opened and verified live.

- Record collection log pattern added — starting by search beside
  scan and import with profile details asked after the first record;
  a pressing picker with sleeve pictures and edition differences,
  opened on the regional pressing and changeable later; each copy
  kept distinct from the release with condition grades, acquisition,
  editable date and time added, and notes and tags surviving sync;
  catalogue data source named and linked wherever it appears;
  separate off-by-default switches for sending grades, notes, and
  pressing changes outward, both versions shown on conflict, and
  removal asking one place or both; sync summaries naming items
  left out as non-records and a stop-and-ask guard on mass removal;
  accent-insensitive search by artist, title, label, and catalogue
  number; crates with counted dividers, statistics opening the
  records behind each figure, and value stating the ungraded count;
  sorting by last cleaned, play history, wantlist with undo,
  screen-reader crate browsing, free limits and remaining free
  cover scans stated, read-only lock, and plain export.
  1 new source record (2445 total), opened and verified live.

- Beekeeping hive inspection log pattern extended — a per-hive
  analysis view deriving warnings from inspection history with the
  inspections behind each warning named, a colony strength chart,
  seasons compared on the same measures, and winter stores
  estimated beside the sugar still to feed; attention hives on the
  home view and morning task list with push alerts reserved for
  urgent ones; queens ranked by honey, temperament, and swarming
  over a stated period with breeding candidates marked and thin
  history left unranked; a result per hive where pinned income and
  expenses count in full, shared income splits by honey harvest
  share, and shared costs split evenly with the allocation rule
  stated; and a supplies store with minimum levels, a to-buy list
  showing the shortfall, and stock changed by steps or stocktake.
  1 new source record (2444 total), opened and verified live.

- Home fermentation batch log pattern extended — done status
  derived from gravity held steady for a stated number of days
  with status and strength updating while a reading is typed and
  following corrections, a pre-bottling safety check adding gas
  from unfermented gravity to priming sugar against the bottle
  rating with no safe verdict when the rating is unknown,
  flavoured second-fermentation bottles tracked per flavour with
  ratings, the best marked, and daily pressure-release reminders,
  instrument corrections shown beside the raw reading with each
  formula's published source listed, and free limits stated
  beside a full backup and plain-text export. 1 new source
  record (2443 total), opened and verified live.

- Aquarium care and water log pattern extended — probe and hand-test
  readings of the same value drawn on one chart as separately marked
  lines, disagreement beyond a stated tolerance flagged in words with
  both readings and times shown rather than averaged away, the keeper
  choosing which source drives warnings and dosing advice with that
  choice named wherever a warning or dose appears and the other source
  kept visible, a persistent disagreement prompting a calibration or
  fresh-test check before any dose changes, and consumable equipment
  shown with a fill level beside the test kits, refills logged with
  amounts, and the next refill reminder following level and recent use
  as a labelled estimate. 1 new source record (2442 total), opened and
  verified live.

- Telescope optics bench and eyepiece set planner pattern added —
  the optical train drawn with real dimensions and an eyepiece
  turret updating every figure at once, each calculated figure
  carrying its formula and plain meaning with personal inputs
  named, true-scale drawn field views with double-star split
  verdicts and stated orientation, the eyepiece set charted
  against low, medium, and high exit-pupil bands naming gaps and
  near-duplicates with a balanced buyable set proposed, tonight's
  seeing ceiling naming the highest eyepiece worth using, camera
  frame and sampling verdict, gear kept on the device with no
  account or network, and estimate figures labelled as rules of
  thumb. 1 new source record (2441 total), opened and verified
  live.

- Deep-sky observing planner and log pattern added — tonight's
  objects above a stated altitude limit during full darkness ranked
  best first by a visibility score labelled an estimate with its
  ingredients named, best time and altitude curve on every row, the
  night as one sunset-to-sunrise strip with twilight shading and
  the dark window draggable to any moment, the moon's interference
  stated as its own reading, object cards with catalogue figures
  and a drawn eyepiece illustration labelled as drawn, finder
  charts with the finder's field at true size, step-by-step
  star-hops, and a stated flip for a mirrored view, session logs
  keeping not-seen entries with the same care as sightings, seeing
  and transparency on stated scales, sketches inside an eyepiece
  circle, and open-format export, catalogue progress as quiet
  stamps beside personal lists with tonight's scores, one-tap deep
  red across every screen for night vision, and on-device working
  with no account, a coarse rounded position stated before it is
  read, and catalogue data terms named in the reference material.
  1 new source record (2440 total), opened and verified live.

- Garden bed planner and season jobs pattern added — unique bed and
  pot names with repeats numbered, same-named plants told apart by
  place and planting day, bed picture, count, and saved plan agreeing
  with no crowding claim for an unsized bed, each sowing listed
  separately in rows, a first plan filling empty beds around the
  person's picks, swapping a crop changing only that crop with undo,
  a rested bed saying why and a moved crop keeping its count, copying
  a garden into next year choosing what comes with it, closer spacing
  allowed with its indicator changed rather than blocked, planting
  windows open, coming up, and passed, and harvest records informing
  next season, the day's jobs grouped by urgency, one frost
  instruction per plant across card, today list, and alert with a
  cover offered only where it can save the plant, one-tap problem
  logging with a recheck job, clashing jobs changed with the reason,
  and undo, photo-answer cost stated before sending, photo sorting
  with offline and undo rules, a finished plant recorded with undo,
  the yard map confirming the house before drawing, and today's jobs
  working offline with ticks saved on reconnect. 1 new source record
  (2439 total), opened and verified live.

- Bird sighting log pattern extended — life list, target list, and
  offline journal rules: first record of each species marked and
  moved when it is deleted or re-identified, first subspecies kept
  apart from first species, target lists with progress, favourites
  pinned above the sort, existing record counts on every target,
  and reference photograph and call cached before a trip with pack
  size stated; sex, age, and flock marks with photograph quality
  rated apart from identification certainty; name search by common
  name, scientific name, or short code ignoring accents, with the
  language variant stated; imports merging without deleting or
  duplicating, counts shown before committing, and an open export
  format; records on the device by default with no account needed
  and any backup to storage the person controls. 1 new source
  record (2438 total), opened and verified live.

- Screen mirroring and casting, university admissions application, and
  wedding registry and gift list patterns added — one-item sending named
  apart from whole-screen mirroring with notification quieting before
  mirroring, allow-once apart from always-allow on the receiving
  display, a persistent indicator naming the display, and stopping
  confirmed on both sides; admissions with entry term and per-choice
  closing dates and time zone stated, choice order and preference
  changes before each round, per-choice tracking naming what is missing,
  offer conditions and acceptance effects, and accepting apart from
  enrolling; and a gift list stating reserve, buy, or fund plainly,
  guest reservation without an account where allowed, reserved items
  visible without naming who reserved, surprise hiding for hosts, mixed
  prices and group giving, and bank details and delivery address kept
  off the shared list. Three new improvement actions added (884
  streaming household viewer profiles, 885 pet adoption application, 886
  lost property reporting), three gaps with no existing row. Coverage
  matrix updated (Full 602, Gap 65). 3 new source records (2437 total),
  opened and verified live.

- Aquarium care and water log pattern extended —
  feeding plan, top-off, and device rules: each food
  entered once with fed days and morning and evening
  amounts, fast days set once for every food, today's
  food shown with nothing to tick or log, and the plan
  carried into a sitter sheet; a top-off logged apart
  from a water change in litres, diluting nothing and
  leaving a planned change open, with a one-tap switch
  when an entry sounds like evaporation; implausible
  readings questioned before saving with the likely
  unit conversion offered, future dates refused, and
  the weekday written out; device-logged water changes
  counted like typed entries without duplicating a
  hand entry or product, probe readings kept outside
  the logbook so forecasts count hand tests only, and
  a token per device; water-change reminders only when
  due and not yet logged, combined with a due test;
  away days pausing reminders with an expiring sitter
  sheet link and a measure-first prompt on return; and
  the history chart reopening on the last value picked
  per tank and device unless a toxic value comes first.
- Beekeeping hive inspection log pattern extended —
  care-log and harvest rules: the queen recorded as
  seen, suspected, or not seen beside brood pattern,
  stores, and temperament, pest and disease signs
  ticked from a plain list, and a health level per
  colony always shown with its reason in words, with
  colonies needing attention listed apart from healthy
  ones; mite counts per hundred bees with the counting
  method named so methods are never plotted as one
  series, charted against the action line; each
  treatment recorded with dose and withdrawal period
  and a honey-safe date derived from them, warned
  about before supers go back on; feeding, requeening,
  splits, and swarms in the same care log with queen
  year and marking colour; harvests logged in the unit
  taken — weight, jars, or frames — with this-year,
  all-time, monthly, and best-colony summaries and no
  silent unit conversion; seasonal tasks grouped from
  early spring to winter beside a weather card saying
  whether today suits an inspection; a printable
  report per colony; guidance that reads inspections
  or a frame photo stating beforehand what leaves the
  device, its free-run cap, and its limit beside the
  result. 1 new source record (2433 total), opened
  and verified live.
- Disc golf round scorecard pattern added — group
  scoring and offline rules: a quick round with a
  standard hole count and par and no course setup,
  or a saved course and layout, starting on any hole
  for shotgun starts; every stroke saved on the
  device as entered so a call, a closed app, a flat
  battery, or no signal never costs the card, an open
  round brought back where it stopped, and a plain
  reason when a finished round has not uploaded;
  large sunlight-readable entry with a running total
  against par, corrections to a throw or this round's
  par without rewriting the course, and a warning
  before leaving a hole with a missing score;
  optional putts, penalties, fairway, circle,
  out-of-bounds, wind, ground, and notes never
  blocking the next hole; one group card, live shared
  rounds on every phone, a follow link for watching
  in a browser without an account, and a finished
  card for everyone colour-coded with shapes as well
  as colour; hole map beside the scorecard with
  distance along the fairway, hazards flagged before
  the throw, the whole course one tap away with
  scores and an estimated finish time; watch scoring
  started from the phone at no extra cost; bag list
  with flight numbers and measured throw distances;
  best score per course and layout, the hole costing
  the most strokes, fairway, putting, scramble, and
  penalty rates, personal and competitive ratings
  kept apart, leaderboards with scope stated; import
  from other scoring apps linking rounds to the
  layout whose holes and pars match, whole-course
  moves when a match was wrong, open-format export;
  everything needed to play free, the player's own
  rounds never locked, offline course coverage named
  by region with its published date.
- Metal detecting finds log pattern added — permission
  and reporting rules: a find logged in seconds from a
  photo and the detector's target number on a large
  glove-friendly keypad, with time, findspot, session,
  and detector filled in at once and depth, weight,
  material, period, denomination, and condition added
  later at home; each outing a timed session recording
  the walked route from a pocket, pausable, with the
  timer and a log-find action on the lock screen; every
  permission kept in one place with landowner details,
  boundary, dates, agreed share, and a photo of the
  written agreement, finds and sessions inside a
  boundary filed under that site, a reminder before a
  permission runs out, and a season report for the
  landowner; a possible-treasure find starting a dated
  reporting reminder, a recording pack of photos,
  measurements, and grid references at the precision
  chosen, and area guidance linked to the official
  source as general guidance, not legal advice;
  findspots private by default with shared photos
  carrying no location and sharing precision chosen per
  item; statistics by site, material, and period with
  detectors compared by finds per hour; open-format
  export, one-file backup, and import, with free limits
  stated before they are hit. 1 new source record (2431
  total), opened and verified live.

- Amateur radio contact log pattern added — per-callsign
  and per-service rules: each contact kept in the log of
  the callsign it was made with, operating profiles that
  bring the needed fields to the top and count towards a
  valid activation, name, grid, and zone filling only from
  lookup sources the operator ticked, each outside log
  service answering only for itself with sync cards showing
  what it really holds and send-again filling gaps,
  automatic sync a few minutes after logging with times
  labelled by their standard, phone-to-phone movement over
  the home wireless network with no account, large-target
  voice-dictated entry for mobile operating with speech
  handling stated, entry following the radio's frequency
  and mode, one spots list read from each programme's own
  service, a worked-station map with band information
  labelled prediction, lookup daily caps counted with part
  of the budget reserved for hand-typed callsigns and
  refusals shown as given without retrying a wrong
  password, an encoding choice shown from sample names
  before import, and each permission's purpose stated
  where asked. 1 new source record (2430 total), opened
  and verified live.

- Fishing catch log pattern added — conditions and
  private-spot rules: a catch logged in seconds from a
  photo with species, length, weight, bait, method,
  water, and spot, date, time, and place filled from the
  photo and correctable, weather and moon phase added
  afterwards even when logged in the evening with the
  source named and hand entry where history does not
  reach back, spots private by default with shared images
  carrying no location data, fishing days where blank
  days still count, a personal best per species, next
  session hour scores labelled a forecast not a promise,
  packing lists with a permit-expiry warning, and free
  limits that hide rather than delete with backup and
  export always including everything. 1 new source record
  (2429 total), opened and verified live.

- Bouldering session log pattern added — wall-photo and
  attempt rules: a photo of the problem with the starting
  hold tapped and the route highlighted on that photo,
  the hold where each attempt ended tapped in order, one
  plain state per problem (in progress, topped, flashed)
  grouped by circuit colour with a progress ring, a
  previously scanned problem reopened rather than
  duplicated, session volume, flashes, and hardest grade
  or colour with level kept separate per gym and colour,
  nearby gyms on a map, shared-problem discovery with
  photos and results where sharing is on, movement
  videos liked by double tap, and any leaderboard kept
  secondary with its scope stated. 1 new source record
  (2428 total), opened and verified live.

- Self-storage unit rental booking extended — digital-key
  and three-hours rules: unit access, staff on site, and
  any paid extended-access add-on shown separately for
  each day, including bank holidays and days with no
  staff, identity verification by photo in the app before
  move-in with a staffed route where it fails, one-tap
  phone unlocking of building and unit with the flat or
  lost phone route stated before booking, and a shareable
  digital key for family, team, or delivery entry that can
  be revoked at any time with an entry log of who entered
  and when. 1 new source record (2427 total), opened and
  verified live.

- Route planning extended — electric-vehicle charge-level
  and ferry-leg rules: bounded arrival-charge and
  charge-up-to sliders beside the start and destination
  charge, an on-screen deviation notice naming affected
  stops where the chosen floor cannot be kept, a per-stop
  charge override on the station card showing the span
  charged there and kept through stop edits, station
  cards stating distance since the last charge, operator,
  facilities, and how to start a charge, a ferry leg
  marked in the plan with its distance in the totals and
  no charge used while sailing, route-length and
  stop-count limits stated beside the planner including
  where a paid tier raises them, a warning before handing
  stops to another navigation app would drop any, and the
  saved route on the car display with each stop's charge
  span. 1 new source record (2426 total), opened and
  verified live.

- Campsite pitch booking pattern added — exact-pitch, pitch-group,
  and split-stay rules: pitch size, surface, hook-up, and fit shown
  with a free-date timeline or calendar that never names who booked,
  a paid exact-pitch guarantee offered before payment and addable
  later with no silent move, a pitch-group stay naming the group and
  the pitches left with the number given at check-in, a split stay
  kept as one booking with one number and one bill with each pitch
  in stay order, its move day, and the price basis stated, booking
  questions asked before the cart that can block with a plain reason,
  and self check-in settling any balance before showing the pitch,
  directions, extras, and gate code where shared. 1 new source
  record (2425 total), opened and verified live.

- Train ticket booking extended — seasonal processing-pause
  and locked-ticket rules: a stated pause span with its
  resume date shown on the booking itself, in-app change and
  refund actions disabled or replaced rather than left working
  while unprocessed, the ticket-locking consequence and the
  cancel-to-unlock route stated in place with the confirmation
  message as the fallback, the alternative rebook-then-refund
  steps with the per-ticket fee beside them, the
  near-departure split between a handled exchange and
  rebooking with a latest moment relative to the original
  departure, one-leg refunds locking the whole booking while
  message links and printed tickets still work, the
  booking-fee fate kept apart from the administration fee for
  full refund, part refund, and exchange, and form requests
  that cannot be cancelled in the app named before sending.
  1 new source record (2424 total), opened and verified live.

- Public library borrowing extended — lending-arrangement and limit
  rules: licensed-copy queues and pay-per-borrow caps named
  apart per title, monthly and shared daily counters shown
  with the pause stated plainly, the reader's own numbers
  against their own library's limits, tightening limits and
  narrowing eligibility announced ahead with the fate of
  existing holds and the account each sits under, suspended
  holds staying suspended when uncollected and cancelling
  after a stated long period with warning, skip-the-line
  copies marked with their no-reserve, no-renew, and
  queue-place terms, and bonus borrows shelved apart with
  dates and does-not-count statements.
  1 new source record (2423 total), opened and verified live.

- Blood donation appointment booking extended — shortage and
  illness rules: most-needed groups named plainly beside the
  booking route with priority access shown as earlier or
  reserved slots while ordinary booking stays open, the stock
  position stated as a plain fraction with its date, cancelling
  for illness as one clear action that releases the slot at
  once, states any wait before giving again, and offers the
  next eligible booking in the same flow, and remaining
  appointments near the chosen centre shown so a cancelled
  slot is visibly refillable.
  1 new source record (2422 total), opened and verified live.

- Parking fine payment and appeal extended — private-charge
  rules: a private charge named plainly and kept apart from a
  council penalty, consideration time on arrival and grace time
  for leaving shown separately with their exceptions and never
  added as free parking, cancel-versus-reduce outcome lists
  shown before the form opens, the maximum, early discount, and
  later addition as one dated ladder, appeal and reply windows
  with late appeals restarting in exceptional circumstances,
  narrow appeal routes after payment, a refusal naming the
  independent second-stage service and its deadline with chasing
  paused and the discount warning, and no charge where
  camera-read parking is paid in full before leaving.
  1 new source record (2421 total), opened and verified live.

- Comparison extended — design directions for a project: a
  persistent preference record tied to the project rather than a
  single conversation, reference material gathered in one
  searchable library stating what each item was saved for, rival
  directions side by side on one canvas with version history, an
  explicit choose-direction action marking the chosen version and
  passing it to connected tools while unchosen directions stay in
  history, removal of a route back to an older workspace stated
  plainly, and plan limits stated beside the work they limit.
  1 new source record (2420 total).

- Personal budgeting dashboard extended — tablet layout matching
  the wider-screen form: account editing as a side panel with
  cancel and save at its foot, reconciling as a centred card
  titled with the account name, and a help panel beside the page
  that slides over only in narrow windows; sidebar taps switching
  pages instead of stacking them, back naming its destination and
  closing an open panel first; notifications as a tab beside items
  awaiting review with waiting counts shown once; settings
  sections with names, descriptions, and option cards; currency
  and percent signs with marked examples so hints never read as
  saved figures; lowest-balance figures wrapping in full; and
  tables fitting either orientation and resizing on rotation.
  1 new source record (2419 total), opened and verified live.

- 3D print spool and job tracking added — one tile per printer
  with named step, progress, time left, temperatures, and camera;
  loader slots mapped to the spool the printer sees, unknown
  spools offered pre-filled and same-colour replacements
  recognised by chip; stock with remaining weight, named missing
  fields, comma-or-dot numbers, optional price, group editing and
  minimums; bed-clear check and slot choice before a start, an
  up-next list per printer; filament deducted from the right
  spools including colour-change purge, finished-while-away
  cards for jobs ending with the app closed, batches counted part
  by part, and no double counting across devices or duplicate
  routes to one printer. 1 new source record (2418 total),
  opened and verified live.

- Setup checklist extended — tasks checked and verified one by
  one as they finish, with a done mark meaning the outcome holds
  and a failed check leaving the item open with its reason and
  fix route; finished rows folding into a collapsible completed
  group that can be reopened to review or undo; and the card
  settling into a brief all-set summary naming what is ready,
  with one clear action onward to the main workspace.
  1 new source record (2417 total), opened and verified live.

- Real-time departure board extended — a personal widget built
  around one saved stop, small size showing the next countdown and
  status and wide size up to three departures with clock times,
  destination and platform where available, route number for a
  combined bus stop, and an alternative destination where a
  service ends short; background refresh with the app closed,
  countdown ticking between refreshes, stale labelling when
  refresh fails, and plain remove-and-re-add guidance reusing
  saved stops when a widget shape is retired; watch tap for the
  next departure's destination or route, countdown, clock time,
  status, and platform, with swipe for up to two later departures;
  nearby cards appearing at once while times refresh, each card
  updating as its own times arrive; and combined-routes cards
  letting the person choose which services to include when more
  than two are available, all selected at first, at least two
  kept, with a different choice allowed for the return direction.
  1 new source record (2416 total).

- Instrument tuner and metronome added — opens straight on the
  listening tuner with no account or tour, note, cents off, and
  frequency beside a needle, a short pitch-history dial, and the
  peg direction in words; instrument and tuning presets with
  automatic or manual string choice, a chromatic route, reference
  tones, a stated concert-pitch range, and a selectable in-tune
  window confirmed by chime and vibration; tune-by-feel vibration
  signalling peg direction and closeness without looking at the
  screen; a strum check reading all open strings at once, marking
  which are out and roughly how far as an approximate result routed
  to single-string tuning; quiet and rehearsal noise settings,
  false-note guarding, and microphone, headset, line, and interface
  inputs with on-device-only analysis stated plainly; a metronome
  with stated tempo range, tap tempo, per-beat accent, normal, or
  silent settings, subdivisions, count-in, beat lights alone, and
  trainer routes dropping bars into silence, muting random beats,
  or raising the tempo with settings stated first; background
  playing with a clear stop route, a small always-on-top desktop
  tuner, free core tools beside a one-time stage purchase whose
  store limit is warned of before buying, and offline working
  stated. 1 new source record (2415 total), opened and verified
  live.

- Camera peak labelling added — labels placed in clear sky above
  the ridgeline with leader lines to each summit, spacing against
  overlap, and drag-to-correct for small offsets; peaks hidden
  behind a nearer ridge left out, closer peaks first; maximum
  distance, label count, and minimum elevation set by tapping a
  control then swiping anywhere on the picture, with a side bar
  showing the value; direction following camera heading in
  portrait and landscape, with a bearing scale; raised-ground
  download required state stated before the camera opens, with
  the download offered there, interrupted downloads resuming,
  and what works without it stated; location permission refusal
  routed to settings; saved photos matching the preview. 1 new
  source record (2414 total), opened and verified live.

- Sewing pattern and fabric stash added — each pattern kept as one
  entry with cover, garment type, sizes, status, and notes, its
  print-size, instruction, and size files grouped together and paper
  patterns kept beside file-based ones; folder, shared-file, and
  spreadsheet import through a preview that fixes entries in bulk,
  merges, or splits before saving and overwrites nothing; shelves by
  garment type, status, and paper or file, with search and next-up
  or sewn marks; instructions reopened at the page last read with
  pages to print noted; each fabric kept with photo, fibre, width,
  length, colour, and prewash state, linked to the pattern or make
  it is planned for so length left falls as it is used; a check
  naming which fabrics are long enough, with width and fibre limits
  beside the length; a make log from planned to done with a count
  of makes per pattern; on-device storage, offline use, and full
  export and restore stated plainly. 1 new source record (2413
  total), opened and verified live.

- Pottery piece and kiln firing log added — each piece kept separate
  with form, clay body, dimensions, and photos, moved through named
  stages with a filter per stage and drying windows phrased as a
  window to check; glaze recipes with percentages, target cone, and
  finish, batch scaling with a weigh-out tick list, and a combined
  material order; test tiles tied to one recipe, clay body, cone, and
  thickness, with layering results and movement warnings; firing
  plans with ramp, hold, and cool segments, shelf-by-shelf load plan,
  and cone-range warnings; one-tap controller readings, live
  cool-down countdown, and witness cone records; unload results
  logged against piece, glaze, and firing together, with ranked
  defect causes; limits stated plainly, including that no log entry
  can declare a glaze food-safe. 1 new source record (2412 total),
  opened and verified live.

- Knitting and crochet row counter added — each project kept separate
  with craft, term set, hook or needle size, and finish-by date, one
  large tap target with confirmation per tap, undo for a double tap,
  and a reset that always asks first; linked pattern showing current
  row, repeat, and expected stitches, with extra named counters and
  stitch-count flags on lines that do not add up; session history
  including rows ripped back with reasons; finish pace beside real
  pace, gauge check naming the size or stitch-count change, and yarn
  forecast from balls joined; stash with fibre, weight, colour, dye
  lot, and amount left, ball-band scans checked before saving, and
  stash matching by weight and yardage; term set stated with glossary
  beside the pattern; consent before a photo or pasted pattern leaves
  the device, with converted steps checked before counting; limits
  stated plainly. 1 new source record (2411 total), opened and
  verified live.

- Device backup and restore, lost device location and lock, and device
  storage cleanup patterns added — backup choices in plain words with
  account, storage, and what is left out stated at the point of choice,
  details checked after the first backup and before replacing the
  device, restore timing and version limits stated, and the old device
  kept until restore finishes; missing-device steps in safe order from
  locate and sound through mark-as-lost lock to erase only as a last
  resort, last-seen time and accuracy stated, payment suspension and
  lock-screen message choice with its scam warning, offline pending
  states, and closing steps on recovery; and storage cleanup starting
  from what uses the space, recommendations reviewable one by one,
  offload keeping documents and data apart from delete removing both,
  cache apart from stored data, local copies removed only after backup
  is confirmed, and space actually freed reported after each action.
  Three new improvement actions added (881 battery charging limit, 882
  mobile data usage and roaming controls, 883 account recovery codes),
  three gaps with no existing row. Coverage matrix updated (Full 599,
  Gap 68). 3 new source records (2410 total), opened and verified live.

- Mushroom grow batch log
  added — each batch kept
  separate, stage in plain
  words from inoculation to
  harvest or contamination,
  date-stamped photo timeline
  with temperature and
  humidity beside notes,
  strain library linked to
  batches, supplies inventory
  with quick quantities,
  flushes recorded separately
  with biological efficiency
  only when dry substrate
  weight is given, full
  backup export and import,
  and limits stated plainly.
  1 new source recorded.

- Home fermentation batch log
  added — each batch kept
  separate, phase in plain
  words driving reminders,
  gravity readings charted
  with strength, strength kept
  correct after step feeding,
  finish range forecast from
  readings, staggered nutrient
  doses planned and ticked
  off, calculators beside
  batch data, bottled stock
  with ready and ageing
  counts, offline use and
  export, and limits stated
  plainly. 1 new source
  recorded.

- Sourdough starter feeding
  log added — each starter
  kept separate, status in
  plain words driving
  reminders from daily to
  none, feeding entry with
  ratio choices and amounts
  worked out from starter
  weight, creation day kept
  apart, short health check
  with warnings naming what
  to do next, monthly
  calendar and thirty-day
  frequency chart, pinned
  notes, pre-bake checklist,
  and limits stated plainly.
  1 new source recorded.

- Compost heap mix and heat log
  added — each heap kept
  separate, mix solved from
  materials on hand with the
  least extra added, both
  targets shown and any
  shortfall named, assumed
  values marked, core
  temperature and turn log
  with plain stage names,
  heat chart beside a typical
  curve, turn advice from
  readings as well as the
  calendar, ready-by date
  moving with readings and
  curing stated, worm bin
  feeding and dated harvest
  steps, and limits stated
  plainly. 1 new source
  recorded.

- Aquarium care and water log
  added — each tank kept
  separate with its own
  readings, residents,
  equipment, and reminders,
  parameter entry with step
  controls, units, and checked
  reuse of last values, per-
  tank target ranges with out-
  of-range readings marked in
  text, trend charts with
  their own scales, missing-
  data gaps, and event markers
  for water changes, doses,
  and new arrivals, recurring
  care with drift alerts
  distinct from calendar
  reminders and done-tasks
  writing their own log entry,
  resident compatibility
  checked against current
  readings before adding,
  equipment life and
  replacement reminders,
  offline entry beside the
  tank, and health guidance
  stating its limits. 1 new
  source recorded.

- Data table grid keyboard rules
  extended — an opt-in grid
  form for control-heavy rows
  with grid semantics, one tab
  stop for the whole table,
  and arrow keys moving
  between rows, cells, and
  controls, plain table
  semantics kept for read-only
  tables, the entry cell
  remembered across focus
  visits, edge behaviour and
  position announced, Enter
  opening a cell control and
  Escape returning to the
  cell, and disabled controls
  staying reachable by arrow
  keys with their reason
  stated. 1 new source
  recorded.

- Telescope observing log
  added — tonight laid out as
  one page with the dark window,
  moon, cloud outlook, and a
  short target list explained in
  plain words for the person's
  own gear, a session queue that
  carries unfinished targets
  forward, a red field mode on
  every screen with no white
  flash, hold-to-speak capture
  with session details filled in,
  seeing and transparency
  scales, a gear locker working
  out field of view and
  magnification for every
  pairing, catalogue lists that
  track themselves, and open
  export with backup. 1 new
  source recorded.

- Beekeeping hive inspection log
  added — apiary and hives set
  up in one step with boxes in
  stacked order, full, quick,
  and status checks carried
  hive to hive, guided voice
  questions showing last time's
  answer with a read-back before
  saving, free-talk entry checked
  before it fills the form, mite
  counts read against colony
  size, whole-apiary and
  per-hive tasks, printable
  field sheets, and a season
  review per apiary. 1 new
  source recorded.

- Password vault item editor
  added — adding and editing
  every vault item type in one
  side panel over the list, with
  a strength meter and a
  plain-word health badge before
  saving, created and updated
  times at a glance, and masked
  secrets revealed only on
  request. 1 new source
  recorded.

- Music streaming playlist and
  queue extended — unplayable
  queued tracks marked and skipped
  across next, previous, automatic
  advance, and play-next, with
  repeat-one stopping, a stated
  consecutive-failure limit, retry
  beside each marked track, skip
  notices in the mini player,
  offline skipping to saved tracks,
  and an add-to menu confirming
  bulk favourites. 1 new source
  recorded.

- Referral invitation extended —
  the recipient landing preserves
  the referral through installation
  and sign-in with a manual code
  route where matching fails,
  pending value stays outside any
  credited total, milestone and
  per-referral rewards state how
  they combine, and expired or
  ineligible referrals carry a date,
  a plain reason, and a route to
  query the outcome. 1 new source
  recorded.

- Museum audio guide extended —
  existing recordings placed as one
  step in a story, statement votes
  with agree and disagree kept apart
  from quiz questions and polls,
  quiz explanations written beside
  the question, and every story
  sentence traceable to its fact in
  the editing view. 1 new source
  recorded.

- Size guide and fit recommendation
  extended — footwear width and
  instep compared beside length,
  photo measurement against a sheet
  of known size with adjustable
  heel, toe, and width points, left
  and right feet kept separate, and
  suggested label size kept apart
  from insole length and toe room.
  1 new source recorded.

- Gift card balance check pattern
  added — confirmed balance with
  currency and check time kept
  separate from a failed refresh,
  unknown amounts never shown as
  zero, history coverage stated,
  and partial-payment splits shown
  before payment. 1 new source
  recorded.

- Logo cloud primitive added — marks
  sized by visible weight after
  measuring transparent margins,
  rows wrapping to the available
  width, optional dividers, and
  pausable motion that stills under
  reduced-motion preferences.
  1 new source recorded.

- Smart home dashboard extended —
  conversational automation creation
  inside the editor, refined through
  a back-and-forth into a visible
  draft of trigger, conditions, and
  actions; nothing saved or run
  until confirmed; unsupported parts
  named rather than dropped; plan,
  language, and region limits stated
  at entry. 1 new source recorded.

- Health insights and longevity summary
  extended — planned meals, workouts,
  fasting windows, medication, and
  supplements in one routine calendar
  with repeats and chosen sharing;
  imported run splits with the
  measures the recording supplies;
  a caffeine curve to bedtime labelled
  as an estimate; food tracking that
  can pause without deleting history;
  a live fasting timer; and reports
  built from chosen contents and a
  date range before export. 1 new
  source recorded.

- Floor plan design pattern added —
  start from room counts with up to
  three plans compared side by side,
  trace an existing plan calibrated
  by one known wall length with the
  picture kept on the device, or draw
  from blank; furnish empty rooms to
  suit their name clear of doors and
  stairs, pieces staying put when a
  wall moves; a space check naming
  tight spots by how much and moving
  a piece by the smallest amount that
  helps; saved homes keeping their
  layout until new defaults are turned
  on; phone gestures that never place
  by accident; free-plan change limits
  stated before they bite; and scaled
  wall sheets, a builder quote request
  with line-by-line comparison, and a
  printable design book for handing
  the design onward. 1 new source
  record (2388 total), opened and
  verified live.
- Correctable page-count estimate rules
  added to the e-reader row — a
  reflowable book's page count stated
  as an estimate worked out from its
  words and figures, with a share for
  each chapter opening and a page for
  each full-page picture and the cover
  and contents left out, so picture
  books and poetry still get a count;
  any book's count editable to a whole
  number from one up, an invalid value
  refused at save with the reason
  beside the field, and the corrected
  count kept in force for progress,
  time-left, and shelf display, marked
  corrected rather than estimated.
  1 new source record (2387 total),
  opened and verified live.
- Home energy savings estimate rules
  extended — a cumulative estimate from
  automatic heating and cooling shown
  consistently in the climate area,
  thermostat controller, and favourites,
  labelled an estimate rather than a
  bill reduction, with unmet eligibility
  conditions named in place; a separate
  power-loss offline alert, and an
  away-mode switch notice explained in
  the controller and able to be turned
  off without silencing power alerts.
  1 new source record (2386 total),
  opened and verified live.
- Meeting room display agenda pattern
  added — today's meetings as large
  agenda cards on the room home screen,
  readable across the room, each card
  stating title, time, and organiser with
  recording and streaming indicators and
  the conferencing service named before
  joining; a free room offers booking on
  the home screen, and joining from a
  card, starting an unscheduled meeting,
  and joining by code stay beside the
  agenda. 1 new source record (2385
  total), opened and verified live.
- Reading comfort primitive added — a
  compact panel or dialog holding theme,
  stepped text size, and page zoom with
  current values shown, changes applied
  at once to real text, a one-action
  reset, the choice remembered on the
  device and restored without a size
  jump, larger text reflowing instead of
  clipping, and keyboard opening with
  focus returned. 1 new source record
  (2384 total), opened and verified live.
- Photo viewer second-display projection
  pattern added — one action shows the
  current photo on another display in a
  clean window with no toolbar or gallery,
  following the main window as browsing
  moves on; the chosen display is stated
  with a plain move-or-close route, zoom
  and pan can stay in step, the pointer
  can be highlighted for the audience,
  several projections can tile on one
  display, transition effects stay off by
  default and are set separately for
  slideshows and browsing, and a print
  window previews each page as printed
  with named sizes, contact sheets,
  unsaved edits included, crop printing,
  save-as-document, and a system-dialog
  route. 1 new source record (2383 total),
  opened and verified live.
- System share sheet pattern extended
  with proximity sending rules — touching
  two phones back to back starts sending
  the previewed photos, videos, contact
  cards, or links with no pairing step or
  target menu, from inside the photo or
  file view; the tap starts the handoff
  but never replaces consent, with the
  receiving device named on both screens,
  accept or refuse for the receiver, and
  cancellation of an accidental tap with
  nothing sent; progress and completion
  shown on both devices, supported-device
  and staged-rollout limits stated where
  the gesture is offered, and the ordinary
  sheet kept one action away.
  1 new source record (2382 total),
  opened and verified live.
- Long-document navigation row extended
  with outline forms — a nested outline,
  an expanded list, or a compact rail of
  marks that reveals each title on hover,
  focus, or tap while still naming the
  current section in words; the same
  headings in the same order in every
  form. 1 new source record (2381 total),
  opened and verified live.
- Out-of-office automatic reply, voice memo
  recording, and flashcard study session
  patterns added, completing roadmap
  actions 868, 869, and 870 — the reply as
  a scheduled state with internal and
  external versions, an explicit audience,
  and once-per-sender rules; voice memos
  with a non-hidable indicator, pause
  keeping one file, interruptions
  preserving the partial recording, and
  save-as-new editing; flashcard sessions
  recalling before reveal, ratings stating
  when a card returns, and progress showing
  position rather than performance.
  Coverage matrix updated with the three
  new rows. Three new improvement actions
  added (875 university admissions
  application, 876 wedding registry and
  gift list, 877 home broadband
  installation and router setup). 3 new
  source records (2380 total), opened and
  verified live.
- Translucent control material primitive
  extended with floating dock rules — a
  moving highlight patch under the current
  item may stretch and swell the icon, but
  labels stay whole above it and current
  state is stated in words; the patch can
  be dragged or thrown, every item stays
  a real link with arrow-key, Home, and
  End movement, and reduced motion moves
  it straight; a round search button
  opens into a field while the dock folds
  to a circle, Escape returning focus;
  the surface thickens evenly until the
  hardest label meets its contrast target
  over the picture behind it, with a
  solid surface for reduced transparency,
  more contrast, and forced colours.
  1 new source record (2377 total).
- Note-taking app pattern extended with
  feature-set and appearance rules — ask
  once how the person writes and turn on
  only what suits that choice, with every
  feature switchable in one list, a custom
  mix labelled as such, switching off
  hiding rather than deleting, and each
  device keeping its own set; prompt
  ribbons and streak rewards opt-in and
  quiet, with anything earned meanwhile
  still counted; release news as a letter
  in a mailbox opened when liked, with a
  switch to stop it; appearance on one
  screen with the page in view, locked
  looks triable before paying, and the
  features list marking full and partial
  paid coverage; the paid tier stated
  plainly with both prices, why it exists,
  and free features staying free; empty
  lists saying what belongs there and how
  to start. 1 new source record (2376
  total), opened and verified live.
- Loading-state rules extended with skeleton
  timing and table rules — a short wait
  before a skeleton shows so fast responses
  never flash one, paired with a matching
  minimum time once shown; placeholder lines
  taking the line height of the text they
  stand in for and round placeholders for
  avatars and round icons; skeletons on one
  page moving in step, motion off where many
  rows would distract, and placeholders kept
  visible in high-contrast settings; table
  and record lists keeping column headings
  and pagination while only the rows become
  placeholders, with a per-column placeholder
  shape where content differs from plain
  text. 1 new source record (2375 total),
  opened and verified live.
- Electric vehicle charging session pattern
  extended with in-motion ranking rules — a
  hands-free driving view on the vehicle
  display needing no typing, zooming, or
  searching, with recommendations following
  the direction of travel along the route
  ahead; nearby chargers ranked openly by
  price, live availability, preferred
  networks, and a reliability score, with
  the factors named; the full session price
  including any idle fee shown before
  committing; start on arrival as an
  explicit choice for the selected charger,
  its armed state shown before arrival and
  cancellable in one action. 1 new source
  record (2374 total), opened and verified
  live.
- Cooking mode pattern extended with
  multi-recipe rules — several recipes in
  progress at once, each parked in a shared
  cooking list with its photo, step reached,
  and running timers and returning to the
  exact page left after the app closes; a
  header switcher between recipes; every
  timer listed together soonest first and
  labelled by recipe and step, with quick
  and custom named timers, in-step pause,
  add-a-minute and stop, and undo after
  deletion; two equal times in one step kept
  as separate timers; a finished-timer card
  that leaves the screen underneath usable;
  finishing a recipe while timers run asking
  whether to stop or keep them. 1 new source
  record (2373 total), opened and verified
  live.
- Personal budgeting dashboard pattern extended
  with spending calendar rules — the
  calendar opened from the spent-this-period
  figure, each day's total in its cell and a
  tap on a day listing that day's entries,
  blank days rather than zeroes, and the
  calendar total matching the figure it was
  opened from; week and month home-screen
  widgets mirroring the same daily totals;
  free-tier limits stated on the calendar
  and report screens themselves, with goals
  created before a limit arrived kept
  usable; custom categories carrying a
  chosen symbol and a stated income-or-
  expense kind. 1 new source record (2372
  total), opened and verified live.
- Hearing device lock-screen control pattern
  added — volume and battery level for paired,
  connected hearing devices adjustable from the
  lock screen without unlocking, full settings
  behind the unlock by one labelled route,
  values stated in words with each change
  confirmed on the card, the same adjustments
  by voice with the result read back, the card
  removed or marked unavailable on disconnect,
  and staged rollout or support limits stated
  plainly so missing controls never read as a
  fault. 1 new source record (2371 total),
  opened and verified live.
- Electric vehicle charging session pattern extended
  with workplace fairness rules — session caps
  per driver group, daily, weekly, or both,
  with the cap and sessions remaining shown
  before the limit; counts cumulative across
  groups rather than resetting per group; a
  reached cap explained in the app with the
  reset time; one consolidated admin queue
  view with prioritise and remove actions for
  unresponsive drivers; snooze limits,
  remote-joining scope, and station-group
  queue policies stated where drivers join;
  and a timestamped audit log of driver and
  system actions for settling disputes.
  1 new source record (2370 total), opened and
  verified live.
- Smart lock guest access pattern extended with
  named code states — shared but not yet active,
  activating at check-in, active, pending until
  the lock confirms it, backup active, or no
  code, with pending inside the sync window
  pointing to an offline lock; a backup code
  staying active until removed or the lock
  returns, stated as open-ended; a bounded
  post-departure grace span shown truly to the
  owner while the guest view keeps the stated
  departure time; manual edits or deletions in
  the lock app reverting on sync, with a warning
  and the one route that truly ends a code; and
  offline cancellation removing the code only
  when the lock returns, stated as delayed.
  1 new source record (2369 total), opened and
  verified live.
- Inline copy primitive extended with dual-format
  copying — where a value has formatting worth
  keeping, a formatted version and a plain-text
  version are copied together in one action so the
  destination chooses which to paste; the plain-text
  version is written to stand on its own, with link
  destinations spelled out and list order and table
  rows kept readable; both versions carry the same
  content; and where only one format can be copied,
  the plain text is copied and that is stated. 1 new
  source record (2368 total), opened and verified
  live.
- Text input primitive extended with the read-only
  value form — a value that cannot be changed on
  this screen shown at full reading contrast,
  selectable and copyable, with no caret,
  placeholder, or error state; the reason and the
  change route stated beside it; kept distinct
  from disabled; announced as label and value
  together; an empty value shown in words rather
  than as a blank box; long values wrapping or
  offering their full text; and submission of the
  value decided deliberately, with a submitted
  copy never treated as authoritative. 1 new
  source record (2367 total), opened and verified
  live.
- Pantry staples check pattern added — each staple
  answered with have it or need it, have it in one tap
  putting the item away for a stated period with the
  next-ask day shown and movable, a plain-words
  buying-frequency choice from every week, just add
  it, to rarely, do not ask, need it joining the
  shopping list once, and an empty pantry explaining
  both actions first. 1 new source record (2366
  total), opened and verified live.
- Renovation project pattern added — starting from a
  guide that sets up phases with a checklist for each
  or adds just its checklist to the tasks, carried
  into setup; planning by phase and by room as two
  views of the same work; inviting a tradesperson by
  link or scannable code with no email address, work
  assigned before joining waiting on arrival, and a
  password option on the family share link; a short
  create menu whose shortcuts follow the current
  stage, with the stage change also reordering the
  overview and documents filter; one-tap home-screen
  capture naming its destination project; offline
  photo forms keeping their photos and asking before
  dropping them; and a weekly recap by kind. 1 new
  source record (2365 total), opened and verified
  live.
- Medication reminder pattern extended — the today view
  ordered by urgency, with a compact week summary, the
  dose due now as the first actionable card grouping
  medicines taken together while each keeps its own
  check, a taken dose shrunk to one line, and later
  doses in time order with aligned times and no pending
  label the heading already states; the week shown day
  by day with one caption count rather than a percentage
  alone; each medicine drawn by shape and colour beside
  its name and strength, never as the only label; and
  low supply as one quiet row below the due dose stating
  tablets left, about how many days they cover, and the
  refill control. 1 new source record (2364 total),
  opened and verified live.
- Smart garden and plant care pattern extended — frost
  nights, with one instruction for each plant, the same on
  the frost card, the today list, and the phone alert, so a
  card saying pick and a job saying cover never stand
  together; a job that says something else waits for the
  night, named on the card with the reason, and the
  keeper's own wording is left unchanged; the night judged
  against each crop's own cold threshold rather than one
  figure for all; and a cover offered only where it can
  save the plant, with picking what is left today advised
  where the night is colder than a cover's margin. 1 new
  source record (2363 total), opened and verified live.
- Wedding gift and thank-you tracking pattern added — one
  row joining giver, gift, address, and note so nothing is
  matched up later, covering presents, cash, gift cards, and
  practical help, with a personal mention captured while
  fresh, a private memory note that never prints, cash
  amounts kept in the log but out of draft wording, notes
  split one per person or added with no gift behind them,
  tone-chosen drafts that ask rather than invent a detail,
  a small batch for one sitting, a missing-address list with
  a copyable request, printable cards and labels, sending
  left with the writer, and gift visibility limited to the
  couple and anyone explicitly added. 1 new source record
  (2362 total), opened and verified live.
- Laundry pickup and delivery pattern extended — garment-by-
  garment dry cleaning care, with an account garment list
  showing a photo where attached, cleaning history, and
  whether each item is at home, in cleaning, or ready, so a
  ready notice names the clothes waiting; a one-off handling
  note per garment per order for a stain, missing button, or
  fragile trim, tagged through every stage and checked at
  final inspection, kept distinct from saved preferences; an
  on-my-way collection signal with the collection point named;
  and branch drop-off with delivery home or to work where
  offered. 1 new source record (2361 total), opened and
  verified live.
- Electric vehicle charging session pattern extended — a
  waitlist at a full or nearly full site, with the sites where
  it runs named beside live availability, joining from the app,
  the vehicle screen, or a browser and automatic joining while
  navigating stated plainly, priority set by joining time rather
  than arrival or location, queue position and estimated wait
  shown together, a specific bay assigned and notified when the
  turn comes, a short plug-in countdown with a brief extension
  on request, and a blocked-bay report that reallocates another
  bay without losing the place in the queue, kept distinct from
  advance reservation. 1 new source record (2360 total), opened
  and verified live.
- Travel disruption rebooking pattern extended — a
  disruption-risk forecast shown before any delay is announced,
  as a plain level with each reason listed and examinable
  separately, incoming-aircraft tracking with the caveat that a
  late arrival need not settle a late departure, a
  departure-window view of conditions around the scheduled
  time with congestion outlasting easing weather, labelled
  leave-time estimates, and the original check-in and baggage
  deadlines kept in force beside any predicted delay. 1 new
  source record (2359 total), opened and verified live.
- Reflective journal pattern added — writing that saves as
  written whether or not a question follows, a plain reason note
  under every follow-up question naming what was read to ask it,
  separate switches for questions starting by themselves and for
  earlier entries being read at all, a noticed goal waiting for
  an explicit yes, no, or later and never adopted silently,
  answers changeable after saving with a half-typed answer
  surviving a reload, undo for a question put away, printing and
  plain-text download including questions and answers, and counts
  reaching a share card only when ticked. 1 new source record
  (2358 total), opened and verified live.
- Bird sighting log pattern added — an outing started only by
  choice with one-tap incidental entries kept apart, count and
  name captured together by voice or typing with regional names
  recognised and ambiguity asked about rather than guessed,
  heard-only birds staying heard-only, unsure identifications
  pencilled in for later confirmation, heard-then-seen entries
  merging into one sighting, a pocket state ignoring stray
  touches with tone and buzz confirmation, and offline entries
  saved with their recording to finish later. Sharing sends one
  day or several as a single report link beside a plainly
  labelled export-to-file action, with an editable write-up,
  a note per checklist, a stated link lifetime, sensitive
  species never named on the public page, and recipients who
  were present keeping their own checklists. 1 new source
  record (2357 total), opened and verified live.
- Task list pattern added — plain-words date, time, and repeat
  typed in the title filling those fields in with the recognised
  words highlighted, subtasks added during creation with a stated
  limit, pasting several lines creating one task per line with a
  preview, labelled priority that never reorders the list, up to
  two reminders moving with a rescheduled task, search covering
  past and completed tasks, and immediate undo for delete or move.
  1 new source record (2356 total), opened and verified live.
- Note-taking app pattern extended — a drawn-canvas navigator
  that closes itself once a page, layer, area, waypoint, or
  reusable component is chosen but stays open while browsing,
  resizing that separates keeping proportions from scaling stroke
  widths, a cloud move that waits for a successful upload before
  deleting the local copy, note lists that reserve space so rows
  never shift while loading, zoomed-out photo previews with export
  always using the originals, and failure reports reviewed for
  private details before anything is sent. 1 new source record
  (2355 total), opened and verified live.

- Photo tone and mask editing pattern extended — text in a photo
  lifted into an editable layer in place with unsure letters marked
  for checking, a fit-canvas-to-subject control after background
  removal with preview and restore, and subject, sky, and
  object-removal masks reachable inside the adjustment view without
  switching tools. 1 new source record (2354 total), opened and
  verified live.

- Print queue and clipboard history patterns added and multi-device
  handoff extended — every waiting job shown in printing order with
  named states, pause taking effect at the end of the current page,
  cancel-all confirmed by printer and job count with cancelled jobs
  unretrievable, print-next promotion, other people's document names
  masked, and a short job history with reprint choosing copies and
  destination afresh; clipboard history stating how many entries and
  which kinds are kept and what never is, sensitive values masked until
  chosen, pinning named as a durable record surviving restart and
  clear-all, clear stating what it removes and leaves, sync as its own
  choice, and clearing removing the staging copy only; and handoff
  offered where the current device falls short with the reason named and
  a continue-here route kept, one-step moves carrying state rather than
  only the account, confirmation on both sides, a later handoff beside
  the immediate one, and session codes short-lived, single-use, and
  confirmed on the new device. Three new improvement actions added (872
  lost device location and lock, 873 device storage cleanup, 874 screen
  mirroring and casting), three gaps with no existing row. Coverage
  matrix updated (Full 593, Gap 71). 3 new source records (2353 total),
  opened and verified live.

- Feature deprecation notice pattern extended —
  a deprecated label in words beside the name in
  the overview list and on the item's own page in
  component documentation, not only in release
  notes, a related row on every component page
  naming the replacement and near alternatives so
  a deprecated page points onward, and known
  documentation limits stated beside the affected
  control, such as a live playground that cannot
  yet show components with more than twelve
  variant groups. 1 new source record (2350
  total), opened and verified live.

- Note-taking app pattern extended —
  shared spaces kept separate in storage with their
  own encryption key and single-use expiring invites
  with a word check, standalone tasks beside note
  checklists with table checkboxes updating the exact
  cell, saved filtered searches as sidebar or widget
  views, replace across notes with match preview,
  exclusions, and batch undo until locking, typed
  search filters with highlighted matches, and a
  command palette with in-place preview, space tabs,
  item actions, and a calculator. 1 new source record
  (2349 total), opened and verified live.

- Music streaming playlist and queue pattern extended —
  sing-along sliders for vocals, drums, bass, and
  instruments inside the lyrics with device capability
  and one-time download stated, a jump-to-best-part
  button with chorus fallback, videos playing as sound
  with artwork and show-video at the same moment, home
  rows that can be hidden, moved, and restyled with undo,
  a grouped song menu with download progress in its row
  and the sleep timer opening in place, queue removal
  with undo and multi-select, a quality badge describing
  the file actually playing with hold-to-compare at the
  same loudness, and song sources listed in the order
  they are tried. 1 new source record (2348 total),
  opened and verified live.

- Smart home security camera pattern extended —
  detection exclusion zones kept distinct from privacy
  masking, with an optional blackout that blanks an
  area in live view and recordings, a recorded-event
  timeline scrubber showing video frames and an audio
  waveform for sound detections, and alarm profiles
  with triggers grouped by kind, current state in the
  list, individual arming beside a test action, breach
  details on the profile that raised them, and several
  individually named entry codes. 1 new source record
  (2347 total), opened and verified live.

- Passkey sign-in pattern extended — saved credentials
  syncing through a credential store rather than staying
  tied to one device, saving that can start on a computer
  as well as a phone, coverage stated by system with
  testing and not-yet-covered systems named, synced copies
  encrypted end to end, and a store code set up in advance
  (six digits by default, longer option beside it) or an
  existing phone screen lock unlocking them on a new
  device. 1 new source record (2346 total), opened and
  verified live.

- File manager pattern extended — a folder's colour,
  emblems, icon, sort, columns, view, bookmarks,
  stars, and tabs following it through rename, move,
  and merge, merging keeping the existing folder's
  permissions and date, originals deleted only once
  an unchanged copy has arrived on another disk or
  drive, replacing that sends the old file to the
  trash only after the new one arrives and re-asks
  when a file changes while the question is open,
  and undo and redo acting on the exact operation
  rather than a same-name newcomer. 1 new source
  record (2345 total), opened and verified live.

- Email client pattern added — the selected message
  standing out in an open thread, combinable list
  filters kept across folders, send and archive with
  undo, replies that can carry the original
  attachments, recipient pills dragged between the
  main, copy, and hidden-copy fields, pasted text
  adopting the compose typeface, selective saving of
  ticked attachments, printing that can drop quoted
  history in part or in full, persistent reading
  zoom, and labels covering the whole conversation
  including sent replies. 1 new source record
  (2344 total), opened and verified live.

- Currency summary primitive added — one headline amount
  with its label and period, figure rows whose labels wrap
  rather than truncate, a progress bar that states its
  share in words as well as length, and a metric tile grid
  that spans wider where content needs it and reflows to
  one column on narrow screens, with a loading skeleton in
  the same shapes. 1 new source record (2343 total),
  opened and verified live.

- Scroll field primitive added — a centred selected value
  with neighbouring inactive values for choosing one
  measurement unit or stepped quantity by swiping,
  tapping a neighbour, arrow keys, or typing, with
  scroll and input modes, finite lists that stop at
  their ends, looping lists only where values
  genuinely cycle, three sizes chosen by density,
  the unit always named with the value, typed entry
  validated against the same range and step, and the
  settled value announced once. 1 new source record
  (2342 total), opened and verified live.

- Hotel self check-in rules extended — where entry is by
  a key box, its location, access instructions, and opening
  code are registered at the level they belong to (whole
  property, room type, or individual room) and released
  only once every guest has completed the roster and the
  chosen disclosure date has arrived, with both unmet
  conditions stated plainly; arrival messages match the
  roster state (completion link, scheduled disclosure date,
  or the box details), a key return reminder goes out
  before check-out, the party can mark everyone entered
  with host approval as its own state and corrections
  allowed after approval, a saved document photo stays a
  separate choice reusable from the shared link and the
  in-room code page, and room network details can be
  re-displayed from that page after confirming the contact
  detail entered. 1 new source record (2341 total), opened
  and verified live.

- Public transport season ticket rules extended — counted
  ride passes state the ride count, the window counted from
  the activation day, operating hours, and rides remaining,
  with a named-holder-only statement where the pass cannot be
  lent; excluded lines are named beside covered ones, an
  excluded service that still counts towards a separate
  monthly discount states both halves together, and savings
  pass rides do not earn are stated before purchase; a day
  pass clock starting at first station entry and any wait
  before re-entering the same station are stated beside the
  duration, with any yearly refund cap beside the refund
  route. 1 new source record (2340 total), opened and
  verified live.

- Disabled-state rules extended — a focusable unavailable
  action answers an attempt instead of staying silent:
  pressing it by pointer, touch, or keyboard never runs the
  action, gives immediate refusal feedback, and brings the
  reason into view beside the control or in a short anchored
  explanation; a brief shake may signal refusal but words
  carry it, announced on the attempt and reachable without
  hover, with a static highlight under reduced motion;
  repeated attempts repeat the same answer, and dimming,
  refusal feedback, and reason clear together once the
  action becomes available. 1 new source record (2339
  total), opened and verified live.

- Checkbox primitive extended — boolean picker form for a
  stored value that can be yes, no, or not set yet, with
  all three offered as named choices in words rather than
  an empty box meaning both no and not set; not set kept
  distinct in wording, shape, and submitted value, its
  fallback stated beside the control where one exists,
  return to not set allowed where clearing is permitted,
  current choice announced in words, every choice keyboard
  reachable, and the three-choice form avoided where only
  yes and no are ever stored. 1 new source record (2338
  total), opened and verified live.

- Primary navigation pattern extended — a bottom-bar
  destination with a short menu keeps plain tap for the
  destination itself, while a sustained hold opens a peek
  panel above the bar without navigating; sliding up with
  the finger still down highlights each item and releasing
  on one chooses it, sliding back or releasing outside
  cancels; most used items nearest the thumb, every item
  labelled in words, no destructive action on release, and
  the same items reachable by ordinary taps, keyboard, and
  assistive technology so the hold is never the only route.
  1 new source record (2337 total), opened and verified
  live.

- Image comparison primitive added — two aligned images
  in one frame with a labelled divider, in horizontal,
  vertical, and hover-to-compare forms; same scene, size,
  crop, and alignment on both sides; labels in words at
  every position; divider moved by pointer, touch, and
  keyboard alone with its position announced as a share
  of the frame; hover never the only route and never
  fighting page scrolling; reset to the middle and a
  full view of each side; text alternative for both
  images; reduced-motion honoured. 1 new source record
  (2336 total), opened and verified live.

- Date picker primitive extended — combined date-and-time
  form for one moment on a fixed slot grid, with calendar
  and stepped time list in one popup behind a field named
  for the moment; wrong control for a date alone, a time
  alone, a range, or a free-form time; listed hours bounded
  as a pair so unbookable slots are never offered; explicit
  confirmation with focus moving day to time to confirm,
  cancel and escape restoring the last confirmed moment;
  field text tentative until confirmation and validated at
  submission; popup kept unclipped by its container. 1 new
  source record (2335 total), opened and verified live.

- Home energy usage dashboard pattern extended — business
  accounts showing prices and costs without value-added tax,
  with tax exclusion stated beside totals, home-only features
  hidden, and business tariffs compared by band; home and
  business accounts never connected together, with the
  connection to disconnect and remove first named in order;
  booked free-energy hours and their free price kept visible
  after the supplier locks the booking in and restored on
  refresh if they vanish; saved price history kept and marked
  as saved when current supplier prices cannot be loaded;
  campaign and free-energy bookings persisting across a
  refresh; a charge-target control reverting to the previous
  value when a change cannot be saved, saving the final choice
  after quick taps, and never resetting to a default with no
  connection. 1 new source record (2334 total), opened and
  verified live.

- Pickup point selection pattern extended — carrier-network
  points switched on per dispatch location, eligibility by the
  country shipped from, each carrier added explicitly with
  gradual rollout stated; rate priced per location; offered
  regions derived from shipping regions with a stated sync
  exception; full points hidden; point kind named with the
  hours that kind keeps; a vanished offer explained in plain
  words with home delivery kept and a seller preview for
  single- and mixed-location carts; uneditable point warned
  before confirmation with its remedy; returns kept distinct
  from collection. 1 new source record (2333 total), opened
  and verified live.

- Note-taking app pattern extended — table cells merged and split
  with a dragged corner knob on touch screens, first tap selecting
  and second tap editing; copied cells keeping rows, columns,
  merges, and colours, pasting as tab-separated text into a
  spreadsheet, and a table pasted into a table overwriting from
  the cursor; focus mode hiding sidebar and note list on wide
  screens with the same top-bar actions at every width; unlocking
  returning to the note and place left, kept in memory only; sync
  status on narrow screens with a plain not-yet-arrived state;
  sync pausing with a stated reason when another cloud client
  syncs the same folder; word counts per character for
  character-based scripts and per word elsewhere. 1 new source
  record (2332 total), opened and verified live.

- Cooking mode pattern extended — a ready time stated under the
  recipe name and kept current as cooking proceeds, shown on the
  lock screen as well; each ingredient named in a step marked and
  tappable in place for the amount needed at the chosen servings
  and units, without scrolling back to the list; ingredient swaps
  offered from the same place with replacement amounts worked out
  for the recipe, applied in place with undo, and a plain
  no-swap state with a route to ask for ideas. 1 new source
  record (2331 total), opened and verified live.

- E-reader and reading app pattern extended — place and bookmark
  sync covering every book format opened, not only the main
  reflowable one, kept in step between app and web reader; a
  position-conflict prompt offering to go to the synced place or
  stay, naming both, instead of a silent jump; sync holding
  positions and bookmarks but not book text, removable per book or
  as a whole account in the app; bookmark confirmation with undo
  and no duplicates; screen-reader running keeping the reader menu
  present with page turns, reading aloud, and word lookup as named
  actions and controls announcing their real value; numbered
  titles sorted as people count, 2 before 10. 1 new source record
  (2330 total), opened and verified live.

- Phone-side fitness workout logging pattern extended — a random
  session offered beside the ordinary start action, built from the
  equipment setting already chosen and stated on the preview, the
  whole session shown before starting as a picture strip and a full
  exercise list, each redraw genuinely different with a single
  exercise swappable without losing the rest, exclusions and
  recently trained areas respected, the preview unsaved until
  started, and sets and repetitions taken from saved defaults with
  session-only changes leaving saved workouts on their own numbers.
  1 new source record (2329 total), opened and verified live.

- Electric vehicle charging session pattern extended — stopping as a
  tracked sequence: each stage shown in words as it completes
  (request received, command sent to the station, station
  confirmed), the session reading as active with energy and cost
  still updating until confirmation, a failed or stalled stage kept
  visible with a retry that resumes from that stage, the latest
  completed session at the head of the full list, update reminders
  never interrupting an active session, and change notes re-readable
  from a stable place. 1 new source record (2328 total), opened and
  verified live.

- Screen recording and reading list patterns added, smartwatch
  sensitive-notification reveal extended — capture chosen by area or
  window, microphone, system sound, and camera overlay before a
  cancellable countdown, a non-hidable indicator with elapsed time and
  the stop route, pause excluding paused time, annotation marks stated
  as burned in with solid-cover redaction, and a review state before any
  save or share; a reading queue confirmed at once without overstating
  extraction, download, or sync, unread first with next-item
  continuation, the offline copy as a per-item state with size and
  storage limits, read, archive, and delete kept as three acts, and
  resume anchored to a section of the saved copy; and sensitive
  notifications classified by category as well as by app, codes,
  balances, reset links, and security warnings never mirroring to the
  wrist by default, preview levels shown as a bystander sample before
  saving, quiet delivery per category with context modes, phone and
  watch settings stating the same rule in the same words, and a periodic
  review of categories still mirroring content. Three new improvement
  actions added (869 voice memo recording, 870 flashcard study session,
  871 device backup and restore), three gaps with no existing row.
  Coverage matrix updated (Full 591, Gap 70). 3 new source records (2327
  total), opened and verified live.

- Public library borrowing pattern extended — hold
  scope and suspension: a shelf copy can be held
  to be set aside beside borrowing it now, with
  the branch named; title-level holds accepting
  any copy are told apart from copy-level holds
  for one specific copy, confirmed as queued with
  the place in line or ready with the collection
  date; duplicate holds and holds on titles
  already on loan are blocked; holds list ready
  first with waiting, ready, and suspended
  filters, each showing type, position, and date
  placed; suspending until a date keeps the queue
  place while allowing the reader to be skipped,
  activating rejoins the queue, and cancelling
  loses the place; date-range reservations stay
  distinct from holds. 1 new source record
  (2324 total), opened and verified live.

- Settings layout extended — segmented grouped
  list: related settings rows share one rounded
  container with flatter rows between them, applied
  on the root list and inside every section; the
  container states relatedness only, never a shared
  save action, scope, or on/off state; grouping
  stays legible in light and dark appearance, and
  staged-rollout help states which layout it shows.
  1 new source record (2323 total), opened and
  verified live.

- Weather app interface pattern extended — forecast
  scenario columns: where the outlook could go more
  than one way, three labelled columns for the same
  place and interval show the main forecast, a
  wetter or snowier version, and a sunnier version,
  with the main column marked most likely and the
  alternatives never presented as equally likely or
  as settling what will happen; the time scale stays
  on every row, hourly for the near days and daily
  for the longer span with each span stated, paid-
  tier limits sit beside the control, and the view
  stays distinct from official warnings. 1 new
  source record (2322 total), opened and verified
  live.

- Travel check-in pattern extended — checked-bag
  stage tracking: each checked bag shows its stage
  in plain words — accepted at check-in, loaded,
  transferred between flights, and delivered to the
  collection belt — with the time each stage was
  recorded; the airports and legs covered are stated
  before the journey, a connection on another
  operator that is not tracked is said plainly
  rather than left as a silent gap, and a missing
  stage update is never presented as proof the bag
  is missing, with the bag tag number and missing-
  bag report route kept beside the tracker. 1 new
  source record (2321 total), opened and verified
  live.

- Card freeze pattern extended — spend controls
  beside the freeze: single-purchase and daily,
  weekly, or monthly limits and blocks by purchase
  kind, set per card including temporary virtual
  cards, with the on state shown; turning a limit
  off restores the standard limit or available
  credit, and a set limit never raises the credit
  or contactless limit; a purchase that breaks a
  rule is declined with a notice naming the
  control, and letting it through means changing
  the control and trying again, with the change
  staying until changed back; an international
  block follows where the seller is registered,
  not the currency. 1 new source record (2320
  total), opened and verified live.

- Photo tone and mask editing pattern extended —
  watermark and masonry layout: a watermark can be
  the person's own logo or signature, with colour,
  opacity, size, and position adjustable and
  previewed on the photo before export and
  remembered for the next export; a masonry collage
  layout staggers photos and clips in rows or
  columns, with the featured photo resized by
  dragging handles on the canvas and the rest
  reflowing around it; and in landscape on a wider
  screen the editor toolbar moves to the side,
  keeping controls in the same order as portrait.
  1 new source record (2319 total), opened and
  verified live.

- Smart thermostat heating schedule pattern extended —
  home-screen thermostat card: current room and target
  temperatures side by side and labelled, with active
  heating or cooling alerts, demand-response event
  status, and system mode and fan status readable
  without opening a detail view; adjusting the
  temperature, changing the mode, and setting a
  schedule from the card itself, reflected at once;
  and a separate persistent temperatures card gathering
  every temperature-sensing device — thermostats, room
  sensors, and water sensors — into one home-screen
  view named by place, with a device that has stopped
  reporting marked rather than dropped. 1 new source
  record (2318 total), opened and verified live.

- Account recovery pattern extended — passkey
  recovery: try the new device first, since a synced
  credential may already be there, then self-service
  recovery from a labelled control on the sign-in
  screen itself; adding a new passkey or authenticator
  entry through recovery carries its own identity
  check, distinct from the code proving control of a
  phone number or inbox, and choosing a code instead
  of a saved passkey brings that check back, stated
  beside the choice; saving a new passkey through
  recovery removes the other passkeys and signs the
  account out everywhere else, stated before saving,
  with an email notice every time and an urgent support
  route for a recovery the person did not make; a
  staged move to passkey sign-in shows its one-time
  setup at the next sign-in once an account is
  included, the account and history carry over, any
  minimum app version is stated update-first, and
  actions still asking for a code during the phase-out
  are labelled as expected. 1 new source record (2317
  total), opened and verified live.

- Subscription cancellation pattern extended — flow
  discipline from a December 2026 study of 52 cancel
  flows: about four screens with any offer on the
  decision screen rather than its own screen; a reason
  asked before cancelling is labelled optional in words
  with a skip control that also cancels, and asking
  after the cancellation is done is equally valid; a
  need-a-break reason wherever a pause exists, in a
  list of about seven; both decision buttons name their
  object, never a bare cancel meaning stay; how long
  files and saved content stay is stated on the
  decision and final screens beside the end date; where
  a store bills the plan that is said where the cancel
  control is first sought, with no product screens
  before a platform cancel window; start-to-finish
  completion is measured as a flow health signal.
  1 new source record (2316 total), opened and
  verified live.

- Mobile cheque deposit pattern extended — automatic
  capture: where the camera can judge alignment and
  focus, the frame shows whether the cheque is lined up
  and the picture is taken by itself only once every
  corner is inside the frame and the image is sharp,
  with the captured front and back shown for checking
  and a retake beside each before anything is sent, so
  an automatic picture is never a submitted deposit; a
  manual capture control stays in the same view for
  poor light, a damaged cheque, or a camera that cannot
  judge focus; where automatic capture reaches one
  platform or app version before another, that staging
  is stated where the deposit starts — which platform
  and version has it, that it appears after updating,
  and that the manual route stays until then. 1 new
  source record (2315 total), opened and verified live.

- Electric vehicle charging session pattern extended —
  home plan detail: a price cap is recommended with the
  hours below it over the coming week stated, with an
  optional guaranteed minimum of energy before a chosen
  time even above the cap, labelled as the exception and
  costed apart; vehicles that cannot pause and resume get
  one uninterrupted block, with the reason stated; a
  learned needed-by time is shown for correction with the
  default used while learning, never overriding a set
  time; while the next day's prices are unpublished,
  expensive hours are held, the usual publication time is
  stated, and completion of the plan is notified; home
  generation is forecast from weather and past generation
  and counted only where supply is measured, otherwise
  treated as an uncounted bonus; the plan shows a day
  chart of hourly prices with charging hours marked beyond
  colour, an hour-by-hour energy and price list, and
  recalculation on a stated rhythm and on new prices with
  changes marked; savings are kept by month and session
  against the same energy at the same power under the same
  tariff had charging started on plugging in, with hours,
  full timeline, and method stated; the charger card
  summarises state and the month's saving, and blocking
  tariffs or timers alert with a route to the setting. 1
  new source record (2314 total), opened and verified
  live.

- Passkey sign-in pattern extended — passive offer: on
  ordinary signed-out pages with no sign-in form, a
  browser-owned non-blocking account prompt may appear
  on page load naming the account and credential
  provider, with a switcher for several credentials and
  a close control, while the page stays usable and
  cannot style, position, or read the visibility of the
  prompt; with no discoverable credential nothing is
  shown and no signal returns, so a missing credential,
  an ignored prompt, and leaving the page look identical
  and silence is never treated as refusal, error, or
  evidence about an account; the explicit sign-in control
  and fallback stay unchanged, support is feature-detected
  as a progressive enhancement while it is experimental
  and uneven, and the offer is never started when signed
  in, during a focused payment or form flow, or where a
  shared device would expose an account name; only one
  credential request runs at a time, ending before an
  explicit flow, with one request also supplying autofill
  on form pages; acceptance updates the page in place,
  challenge lifetime matches time on page or restarts on
  expiry, and dismissal is handled whether the request
  stays pending or is rejected; measurement counts
  requests started by page type and passive completions
  separately, with later explicit sign-ins and guest
  completions, since only successes are observable.
  1 new source record (2313 total), opened and verified
  live.

- Data table pattern extended — pinned columns: on a
  table wide enough to scroll sideways, the column a row
  is known by is pinned at the start and the row actions
  at the end while the table overflows, with end pinning
  kept for actions alone; pinning belongs to a column
  rather than a count of leading columns; pin and unpin
  are offered from both the columns menu and the header
  menu, by keyboard as well as pointer, with the state
  stated, changes announced, and reset returning pins to
  the defaults; pinned columns sit first in their order,
  with the selection checkbox column ahead of them, and
  pinning or unpinning moves a column to the end of the
  pinned set or the start of the rest; an edge shadow
  appears only once the table has scrolled sideways; the
  pinned set is capped at about half the visible width,
  judged by width rather than count, with excess pins
  scrolling until there is room; pins persist with the
  hidden, order, and width choices and inside saved
  views, with older saved choices falling back to the
  defaults; keyboard focus scrolls clear of the pinned
  width; group headers stay pinned while totals scroll;
  and printed output keeps the order with nothing held
  in place. 1 new source record (2312 total), opened
  and verified live.

- Radio group primitive extended — clearable optional
  groups: activating the selected option again does not
  clear a native group, so the way back to no answer is
  designed deliberately rather than left to a reload or a
  whole-form reset; an explicit neutral option is added
  first where one is factually true, with a blank answer,
  an explicit none, and restoring a stated default kept
  as three different outcomes; a separate clear-selection
  control beside the group label is used only for an
  optional group with no sensible none label, clearing
  that group alone and announcing the change; clearing is
  never offered on a required group and no default is
  pre-selected where a wrong default carries
  consequences; a single yes-or-no setting that may stay
  unticked uses a checkbox instead; and an empty group
  submits no value, so a missing value is treated as the
  designed no-answer state. 1 new source record (2311
  total), opened and verified live.

- Radio group primitive extended — selectable-card form
  for options carrying a title with a price, limit, or
  short description: the whole card selects, with no
  interactive element inside; native radio behaviour
  stays underneath (one tab stop, arrow keys move and
  select, group label, card named by title and described
  by description); selection shows by thicker border,
  tint, and filled indicator rather than colour alone,
  and the indicator is hidden only where ring and border
  change still read clearly; elevated cards keep their
  resting shadow with the ring layered over it; checkbox
  cards toggle independently and never mix with radio
  cards in one group. 1 new source record (2310 total),
  opened and verified live.

- Flight search and booking pattern extended — extra
  services can be bought after booking at a lower price
  inside a stated window, so offers during booking stay
  few and skipping one never loses the later price; the
  confirmation states when the window starts and the exact
  time it ends, which extras it covers, and the price or
  route after it closes; capacity limits are stated beside
  the offer so a lower price never reads as promised
  availability; each extra bought afterwards is confirmed
  against the booking reference as its own line with its
  own change and refund terms; and a reminder before the
  window closes goes only to travellers who agreed to
  booking messages. 1 new source record (2309 total),
  opened and verified live.

- Shared shopping list pattern extended — a list built inside
  a conversation through a linked outside service links each
  service as a separate opt-in asked at first use, with linked
  services managed or disconnected in one place and one link
  covering more than one surface stated plainly; the chosen
  service stays named beside the cart so follow-ups need no
  re-naming, while switching service starts a separate cart;
  a typed request, a photograph of a handwritten list, or a
  shared recipe link can start the cart, with what was read
  shown as plain items to correct; prices are live local
  prices labelled with place and currency and rechecked at
  handoff; checkout is a stated handoff naming the service it
  opens, with final pricing, delivery, substitutions, and
  payment finished there so a ready cart is never read as a
  placed order; and region, language, platform, or surface
  limits are stated where the service is offered. 1 new
  source record (2308 total), opened and verified live.

- Public library borrowing pattern extended — the reader can
  switch the active location, with the active location stated
  beside search and availability and a local-branches-only
  scope named plainly where the library chooses it; every
  reading list is managed in one place and can be copied to
  share or to start a new one, with whether later changes
  follow into the copy stated; and a hold can be placed on a
  specific edition — printing, translation, or narrator —
  shown beside the hold and its place in line, distinct from
  a hold accepting any edition, with a longer wait for one
  edition stated plainly. 1 new source record (2307 total),
  opened and verified live.

- Fare-capped transit payment pattern extended — where the cap
  needs registration, eligibility, identity check, eligible and
  ineligible card types, and one entitlement on one card are
  stated before the first journey, with a choice between cap
  types compared by lines covered and switching rule; where the
  saving arrives as a later refund, the full fare charged first,
  the return deadline and destination, and per-journey refund
  states with a dispute route are stated plainly; a multi-operator
  cap states its transfer window, journey time limit, and
  system-failure exemption; and gates that cannot yet read the
  eligible card are named with the working reader's place. 1 new
  source record (2306 total), opened and verified live.

- Museum timed-entry ticket booking pattern extended — the chosen
  date stays visible above the slots with the time zone labelled,
  price differences by date and ticket type show before checkout,
  and the window is explained as an arrival time or a fixed-end
  session; availability is marked in words as well as colour with
  honest remaining counts; ticket types state who each is for,
  group tickets state how many they admit, and purchaser details
  stay apart from attendee details; checkout repeats the full
  choice with taxes and charges apart; confirmation covers ticket
  access, venue address, arrival and accessibility information,
  and group sharing; entrance planning covers used, refunded, and
  wrong-window tickets, connectivity limits at each entrance, late
  moves consuming later capacity, and arrival capacity kept apart
  from live occupancy. 1 new source record (2305 total), opened
  and verified live.

- Pet sitting and dog walking booking pattern extended — where care
  happens at a boarding place, what arrives with the pet is recorded
  at check-in as a belongings list beside notes, behaviour, and
  feeding, built by tapping items with quantities, notes, and free
  text, with a same-as-last-stay fill for returning pets; medication
  is flagged in words and a warning colour on the stay, the printed
  bag tag, the current-boarders list, and at check-out; a named
  caretaker is assigned at check-in to every pet on the booking and
  notified at once; the bag tag lists its contents; mid-stay
  drop-offs are added with who received them in one stay log; and
  check-out ticks back the real recorded list grouped by pet, with
  a recorded reason where something is not going home rather than a
  block. 1 new source record (2304 total), opened and verified live.

- Language learning lesson pattern extended — a small stated set of
  words can be tried before signing up, with that progress merged
  into the account on sign-in; the active deck and audio already
  played are cached for offline study, with ratings, notes, and
  streaks syncing on reconnecting and no card reviewed elsewhere
  shown again; spoken-form practice runs in both directions as a
  separate drill that leaves the review schedule untouched, with a
  listen control on examples and spoken forms; a scheduling-method
  change preserves progress and states its expected effect on
  review count and recall; and a shareable progress card is made
  in one action from the profile or end-of-session view. 1 new
  source record (2303 total), opened and verified live.

- Smart lock guest access pattern extended — booking-linked codes
  created ahead of arrival and ready only once the lock confirms,
  with a retrying state in words on the booking; the code revealed
  only under a stated rule, such as completed check-in details and
  a chosen arrival-day time, with a plain sentence saying when it
  will appear until then and early release as an explicit
  exception; early-arrival margin stated, deletion at departure,
  instant removal on cancellation, and the end moving with a later
  departure; cleaning, tradesperson, and owner codes kept as
  separate kinds; automation never touching codes created in the
  lock's own app and only one system writing codes per lock;
  keypad, online connection, per-lock subscription, and one-way
  remote control stated before connecting, sign-in kept with the
  lock provider, locks assigned to properties explicitly, and
  keypad location beside the code; codes on the lock working
  offline, outage and low-battery notices, periodic reconciliation
  of lock codes against expected codes, a backup entry route on
  record, and the guest's name kept off the lock with the code
  labelled by booking reference alone. 1 new source record (2302
  total), opened and verified live.

- Content moderation appeal, feature deprecation notice, and offline map
  download patterns added — every removal or limit arriving with a plain
  reason, policy version, and automated-or-human statement, an appeal
  route beside the decision with named case states, and an overturn
  taking effect everywhere the original did, with any independent second
  restriction named rather than full restoration claimed; deprecation
  named in product words with one honest reason, an exact date, notice
  only to people who use the feature scaled to switching cost,
  side-by-side running with an automated move, reminders only to people
  still on the old version, data at cutoff stated, and old links landing
  on the replacement with an explanation; and offline areas chosen with
  a fixed frame, layer and capability toggles, a live size breakdown
  before download, a retention choice, saved areas drawn with size and
  freshness, resumable downloads, and honest statements of what still
  needs a connection. Three new improvement actions added (866 print
  queue, 867 clipboard history, 868 out-of-office automatic reply),
  three gaps with no existing row. Coverage matrix updated (Full 589,
  Gap 69). 3 new source records (2301 total), opened and verified live.

- Medication refill request pattern extended — on the
  prescribing side, several medicines for one person are
  gathered into one queue, reviewed together, and sent with
  one approval step. Unfinished prescriptions save as drafts
  kept across sessions with a clear continue action, and one
  pending queue covers everyone awaiting approval. Patient
  directions and the total amount to dispense are built from
  structured dose fields entered once and shown for checking
  before sending; common combinations can be saved as named
  sets for reuse. Price and coverage options compare by
  pharmacy or medicine type side by side before any explicit
  replacement, and an interface refresh gives notice ahead
  while preserving history, permissions, and settings.
  1 new source record (2298 total).

- Train ticket booking pattern extended — the seat map shows
  what each seat offers (window or aisle, table, family area,
  silence area, facing direction, whether the seat can be
  turned), repeated on the summary and ticket, with missing
  operator detail marked as not provided rather than blank.
  Exchangeable fares can be exchanged for another departure
  from the booking, for all or only some passengers, with the
  price difference and conditions shown first; flexibility is
  named in the operator's own terms, no stronger. A price
  change after choosing shows old and new totals for the same
  trains at checkout, and a second change asks for a fresh
  choice. 1 new source record (2297 total).

- Home energy usage dashboard pattern extended — where prices
  vary by time, a forecast up to seven days ahead sits beside
  published prices, solid for published and dashed with a shaded
  uncertainty band for forecast, each period labelled so an
  estimate is never read as settled. Intervals switch between
  15 and 60 minutes, any point can be tapped for its price, and
  an all-charges view adds variable grid charges and taxes only
  where that data is held, with the contract stated as deciding
  billing. A charging plan shows interval by interval beside
  measured power, saving figures explained as estimates that can
  change on recalculation; a demand-charge warning covers peaks
  from several high-power devices at once. Delayed readings are
  marked delayed, missing readings a dash, measured zero as 0.
  1 new source record (2296 total).

- Music streaming playlist and queue pattern extended —
  favourite albums, artists, playlists, and podcasts can be
  pinned from each item's overflow menu to stay at the top of
  the library, marked as pinned beyond position alone, with
  library pins kept separate from home quick-picks pins so
  changing one list never changes the other. Cover artwork
  can fill the now-playing screen edge to edge behind the
  status bar and controls, a tap returning it to the framed
  square and the choice remembered across sessions; a
  paid-tier limit on that view is stated beside the control
  rather than the option silently missing. Library search
  sits beside the grid-or-list switch, and staged arrival
  after an update is stated so a missing option reads as
  pending rather than broken.
  1 new source record (2295 total).

- Phone-side fitness workout logging pattern extended — where
  workouts follow a training plan, the app opens on today: the
  goal with its countdown, then today's session on one line
  expanding to intensity blocks, steps, purpose, and export,
  start, and mark-done actions together. The plan shows a week
  at a time with the week numbered against the whole plan,
  missed sessions greyed out and stated in words rather than
  alarm colour, off-plan activity labelled beside planned
  sessions, and edit-this-week and export-to-watch within thumb
  reach. Everything that shapes the plan — days, terrain,
  preferences, special periods, and cycle where recorded —
  sits on one training-profile screen, changing one setting
  recalculating the plan.
  1 new source record (2294 total).

- Watch layout extended — text size can be set tile by tile
  rather than once for the whole watch, a tile that no longer
  fits at the chosen size dropping its secondary line instead
  of shrinking or clipping its main datum, with the size kept
  across a face change and previewed at wrist size. Face choice
  and customisation sit in the paired phone app, where the
  gallery shows each face at a readable size with its
  complications named, recommendations state why a face is
  suggested and can be switched off, and applying a face keeps
  existing complications and tile order or states what will move
  or drop before applying.
  1 new source record (2293 total).

- E-reader and reading app pattern extended — a reading ruler
  from the view settings marks the current lines with a
  highlight band, dimming of the rest of the page, or an
  underline, at one, three, or five lines high, remembered
  and moving with the reading position. Hiding the reader
  bars hides the system bars with them and the text does not
  move; a book without a cover gets a plain title-and-author
  cover with long title words set smaller rather than broken;
  a footnote window sits between the reader bars at large
  text sizes in the book's own typeface and size.
  1 new source record (2292 total).

- List primitive added — one row per item with reading order
  matching visual order. A sortable list reorders by dragging
  or by keyboard alone, other rows moving out of the way and
  each step announced with the new position; dropping,
  cancelling, and undoing leave a stated order. A virtual
  list renders only rows in view, allows rows of differing
  height, keeps find-in-page reaching rows outside the view,
  and states when more rows load at the end. Focus stays on
  the same row across reordering and loading, and reduced
  motion moves rows without animation.
  1 new source record (2291 total).

- Primary navigation pattern extended — a bottom bar that floats
  over scrolling content in a translucent material may shrink
  while scrolling down to the home destination and the primary
  create action alone, provided scrolling up, tapping the
  shrunken bar, or moving focus into it restores every
  destination at once and the current destination stays named.
  Bottom padding or a fade keeps the floating bar from covering
  the last item's text or controls, labels stay legible over
  photographs, and reduced-transparency and reduced-motion
  settings give a solid bar with no shrink animation. Where a
  new bar reaches accounts in stages, help text and screenshots
  state which layout they describe.
  1 new source record (2290 total).

- Shared cart pattern extended — where the shared cart is a
  group food order, the creator sets the terms before inviting
  anyone: one restaurant and one delivery address per cart, a
  name, a deadline for adding items, and who pays. Creator-pays
  allows a per-person order limit and guest joining;
  each-pays-their-own needs sign-in for payment and caps how
  many ways the bill can split, with the cap stated at joining.
  The invite link can be forwarded to anyone unless joining is
  restricted, and the creator can remove a person or their
  items before checkout. A participant is done only on an
  explicit completion screen, marked beside their name.
  Checkout locks the cart for everyone, early, at the deadline
  by hand, or automatically. Flat fees split evenly,
  percentage fees and taxes follow each person's items, and
  each person sets their own tip. Every participant can track
  the single delivery, and refund routes follow who paid.
  1 new source record (2289 total).

- Draft autosave and recovery pattern extended — each saving state is
  defined by what is confirmed: changed locally, saving a named
  revision, saved only when that revision is acknowledged, failed, or in
  conflict, so an acknowledgement for an earlier revision never marks
  later edits saved. The status names its scope, with a pending
  attachment shown separately rather than one all-saved message. Routine
  success stays quiet in a compact status with room reserved for its
  longest label, announced without moving focus; a persistent failure
  stays visible beside the retained text with a retry that preserves the
  unsaved revision. The state is called offline only on evidence, the
  leave warning matches what remains unconfirmed, and the local recovery
  guarantee is stated plainly. Publishing names a specific saved
  revision and never silently publishes an older one while a save is
  pending. 3 new source records (2288 total).

- Appointment management pattern extended — where several
  services can be booked together, one basket holds any
  number of appointments, classes, or sessions across
  services, times, and locations, with one form, payment,
  and confirmation. Tapping a time adds or removes it,
  chosen times are held during checkout, and a persistent
  basket control shows the session count and running total
  across the service list, calendar view, and returning-
  customer portal; direct single-service links that bypass
  the basket state that limit. Each basket line lists its
  service, date, time, price, location, add-ons,
  participants, and questions, with discounts, passes, and
  gift cards applied only to covered lines, membership
  pricing worked out when the email address is entered,
  and booking passwords and email-domain restrictions
  checked before anything is booked. Card-paid and pay-on-
  the-day lines can mix with only the card part charged,
  deposits are summed into one payment, each booking,
  add-on, and deposit is its own payment line, and an
  all-or-nothing outcome if a time is lost during payment
  is stated before payment begins. Afterwards each line
  can be changed, cancelled, or refunded without touching
  the rest, and the operator switch lists services excluded
  from the basket with their reasons before it is enabled.
  1 new source record (2285 total).

- Waitlist pattern extended — where joining the list is also a
  standing purchase authorisation, that is a separate explicit
  step: exactly what is wanted, quantity and acceptable
  variants, a maximum price, and a payment method authorised
  in advance. Where the holder of an opening chooses among
  eligible entries rather than queue position deciding, what
  the holder can see and weigh and any paid-membership timing
  advantage are disclosed before authorisation. A price
  ceiling states whether it binds the total charged or only
  the item price, with the highest possible total including
  fees shown beside it. Completion on the earlier
  authorisation brings immediate notice of what was bought,
  the amount charged with fees separated, and how the item is
  transferred, with revision, pause, and cancellation
  available at any time before selection and an expiry or
  re-confirmation point stated. 1 new source record (2284
  total).

- Electric vehicle charging session pattern extended — where
  charging happens at home on a time-varying tariff, the plan is
  shown before it runs: the hours the charger intends to use,
  the expected finish, the energy expected, and the expected
  cost under the tariff set in the app. The plan is set by the
  time the vehicle is needed, up to a stated number of days
  ahead, or by a maximum price per unit, with which is in force
  stated; hours whose prices are not yet published are marked
  as a forecast and are not sent to the charger until prices
  are confirmed. Where the charger cannot read the actual
  battery level, a percentage setting is stated as limiting how
  much energy is added rather than setting the final charge
  level, a separate active timer that could stop the plan is
  named, and a flat all-day price is stated as offering no
  saving from charging at a different time. 1 new source
  record (2283 total).

- Size guide and fit recommendation and shoppable video patterns
  extended, and subscription price increase notice pattern added — the
  guide beside the selector opening in place with this product's chart
  preselected, size buttons with sold-out sizes visible,
  body-versus-garment measurements in both units, a fit block and
  aggregated review fit signal near the selector, and charts as real
  accessible tables; shoppable video split into content and commerce
  layers with three platform patterns, scenes mapped to product
  decisions, a central safe zone clear of platform controls, a complete
  handover package, and measurement only along the exposed path; and a
  price increase notice stating old and new prices as numbers with who
  is affected, when existing subscribers meet the new price, the exact
  last date to switch or cancel, a fair choice set beside the price, and
  reminders near each person's own renewal. Three new improvement
  actions added (860 offline map download, 861 screen recording, 862
  reading list), three gaps with no existing row. Coverage matrix
  updated (575 pattern rows, Full 586, Gap 69). 5 new source records
  (2282 total), opened and verified live.

- Language learning lesson pattern extended — speaking scores
  are shown part by part for grammar, vocabulary, pacing, and
  pronunciation across the full stated scale rather than
  clustering around the middle; a practice page shows a sample
  answer and the same answer said again with the fix applied;
  pronunciation feedback names the sound that was said and the
  sound to make, with the letters concerned marked in the word;
  and an issues view opens with what to practise next before
  the history. 1 new source record (2277 total).

- Audiobook library app pattern extended — where a book has
  more than one recording, the narrator choice sits in the
  player and is remembered for that book on every device;
  where the written text of the same book is held, a
  read-along control opens it at the passage the narration
  has reached, keeps playing, and keeps the screen on while
  following. The player and track list stay together on wide
  screens, the position is saved on every track and synced
  across devices, starting a new book pauses whatever was
  playing, and whether the next track plays on its own is a
  choice in the player's own settings. 1 new source record
  (2276 total).

- Ski pass purchase pattern extended — where the pass lives on
  a phone instead of a card, the whole activation chain is stated
  before payment: buy online, load the ticket into the resort app
  with the code from the purchase confirmation, complete
  activation, and grant the short-range wireless permission the
  gates use to detect it, so the code is needed once and never
  shown at a gate. Device and system-version compatibility is
  stated before purchase with a check in the app, the phone must
  stay switched on with enough charge for the day and be carried
  where detection is reliable, and gates and areas that do not
  yet accept the phone pass are marked, with a replacement day
  pass issued at the ticket office where a multi-day or season
  phone pass covers such an area. 1 new source record (2275
  total).

- Language learning lesson pattern extended — where a streak
  runs to a deadline, each finished session moves it a stated
  number of days further and it sits at most a stated number of
  days ahead, so saved-up buffer cannot make a streak
  unbreakable without practice; introducing the cap brings
  longer deadlines down to it on a stated date without breaking
  a streak or shortening its length, and a ranking list shows
  each learner once with their best streak. Review keeps one
  decision per card — again soon, or good — with the next
  interval on the good control itself and the same two controls
  on every review surface. 1 new source record (2274 total).

- Voicemail greeting, collaborative editing presence, and lightweight
  app entry patterns extended — greetings organised by triggering
  condition with a temporary override, a separate name greeting, record,
  upload, or typed options with playback, a per-greeting leave-a-message
  choice, an escape key, and in-place answers when a greeting does not
  play; presence answering who, where, what, and looking at, as a stream
  of now with document-coordinate cursors, one avatar per person, active
  to gone states, smooth motion, and follow-and-jump; and light entry
  reserved for short place-or-moment tasks inside hard size and
  permission limits, with a stable printed code, platform payment,
  shared identity with the full app, and success measured by task
  completion rather than installs. Three new improvement actions added
  (857 subscription price increase notice, 858 content moderation
  appeal, 859 feature deprecation notice), three gaps with no existing
  row. Coverage matrix updated (Gap 67). 3 new source records (2273
  total), opened and verified live.

- Smart garden and plant care pattern extended — plants due at
  the same time group into one care round to tick off, a reminder
  can be answered done, still moist, or snoozed for an hour with
  still moist logging no watering and asking again after a stated
  short interval, quiet hours hold night reminders until they
  end, a timed care task rings at the end and marks itself done,
  a longer dormant-season interval asks before switching, and a
  retired plant keeps its photos and history in a restorable
  archive with reminders stopped. 1 new source record (2270
  total).

- Shared expense splitting pattern extended — in a shared monthly
  budget, changing who pays a bill, its amount, due date, or
  frequency from a later month's page starts in that month and
  leaves the current month unchanged across budget, calendar, and
  reminders, a category added on a later month's page starts then
  so this month's pay-ins do not change, and moving a category
  between shared and personal budgets carries its amount,
  schedule, and notes, from next month where money was already
  spent on it so nothing counts twice. A left-to-spend figure
  opens to show each shared category and own money separately
  with a weekly equivalent, and states when part is left out or
  may be too high because an account is empty this month or over
  a week behind. Shared-money activity since last checked shows
  once and can be marked read on every device, never showing the
  other person's own account. When a member leaves, money owed
  with them never passes to whoever joins next and stays visible
  only to the remaining person, their messages and private labels
  stay private, a pending budget-clear request is cancelled, old
  entries keep their maker's name, and a new member starts
  square. 1 new source record (2269 total).

- Invitation response pattern extended — where the invitation is to a
  paid event, the invited person accepts and buys their own ticket in
  the same flow rather than the inviter asking a front desk or paying
  for everyone, with the ticket price and what acceptance commits the
  invitee to stated before they accept, the inviter's own place kept
  separate from each guest's payment, and the inviter shown who has
  accepted, who has paid, and who is still only invited, so a reply is
  never read as a paid place. An incomplete guest payment states plainly
  whether the place is held, for how long, and when it is released, and
  a guest left off a booking is reported as left off rather than as
  added. 1 new source record (2268 total).

- Parcel sending and courier booking pattern extended — where
  the person who ordered is not the person who receives the
  delivery, the seller or courier can attach up to a few
  photographs of the goods where they were delivered, under a
  standing reminder to photograph the goods only, with no
  identity documents or children and asking first where a
  person would appear, plus who received it and an optional
  note, and send the proof as a link to whoever ordered. The
  proof page shows the delivery time in the viewer's own time
  zone, who received it, enlargeable photographs, and what
  was in the order, but no prices, address, or phone number;
  it stays out of search listings, opens only for link
  holders, never uses a delivery photograph as the link
  preview, and closes by itself after a stated period, with
  the seller able to close or reopen it while keeping the
  photographs. The order card shows the proof photograph, its
  time, and whether the buyer opened it, corrections stay
  possible afterwards, and photo proof is offered only for
  orders delivered to an address.
  1 new source record (2267 total).

- Shared bike and scooter rental pattern extended — where
  several people ride together under one account, one leader
  confirms the safety and responsibility terms, then adds each
  vehicle by scanning or typing its code, before or during the
  ride, up to a stated limit for that kind of vehicle, with a
  vehicle reserved beforehand becoming the first vehicle; each
  waiting vehicle is numbered, shows its standard rate, can be
  removed before it starts, and asks the same personal-or-
  business and insurance choices at its own start as a single
  rental; running vehicles stay in one list with number, riding
  or parked state, and their own park and end controls; each
  vehicle remains a separate rental with its own end steps,
  summary, and payment choice, so one that fails to start never
  blocks the others, and a group ride pass is stated as applying
  to every vehicle; a voucher code can be added before a ride
  starts from the vehicle sheet and the group sheet.
  1 new source record (2266 total).

- Smart home security camera pattern extended — a show-only
  doorbell monitor for a shared screen shows the door camera by
  itself when the doorbell is pressed or a person is seen, for a
  stated time, then returns to what it was showing or goes back
  to sleep, and never answers, talks, or records and keeps none
  of the pictures; each monitor is set up with a one-time token,
  choosing which doorbells may appear and what it does on a ring
  (turn the screen on, switch inputs, how long it stays, quiet
  hours, sound), with whether the screen answers the turn-on and
  input-switch signals stated before relying on them and the
  monitor revocable at any time; set-up warns plainly that the
  monitor shows the visitor to whoever is in the room.
  1 new source record (2265 total).

- E-reader and reading app pattern extended — the bookshelf
  changes density with its size, showing front covers for a
  handful of books and rows of spines once it holds six or more,
  with covers and spines adapting to dark mode and the switch
  stated plainly; a monthly reading log at the top of the
  bookshelf shows days read, reading time, total finished books,
  a row of dots for days read, and a monthly finished list, with
  earlier finishes grouped as date not recorded and finished
  dates following the reader between phone and tablet; an unread
  filter, touch-and-hold favourite and mark-as-read actions, and
  bookshelf search reachable without scrolling back to the top.
  1 new source record (2264 total).

- Note-taking app pattern extended — on a phone the platform's own
  buttons, menus, alerts, sheets, notices, and search fields are
  used by default, with one interface setting that turns the native
  presentation off without moving notes or settings and the oldest
  system version it needs stated beside it; a formatting keyboard
  above the typing keys puts headings, inline formatting, links,
  footnotes, and lists one tap away, and a directional pad moves the
  cursor, selects text, moves and indents lines, and inserts
  callouts, code blocks, formulae, embeds, and tables, switching to
  row and column controls inside a table and back on leaving it;
  capture starts without opening the app from a home-screen widget,
  quick-settings tile, lock-screen or control-centre entry, or
  shortcut, into a new note or a voice capture that transcribes as
  it is spoken with its languages stated at set-up, and scanning,
  drawing, and photos sit in the attachment menu. 1 new source
  record (2263 total).

- Real-time departure board pattern extended — disruptions detected
  from live vehicle positions and timetable data before any official
  notice exists are labelled as automatically detected and kept
  separate from official operator alerts, with a filter for all,
  official only, or detected only, an experimental mark while
  detection is refined, and a plain prompt to check official
  information too; alerts group by category and route with
  directions and active days, long affected-trip lists collapse,
  ended trips dim, and a warning mark appears on the stop board and
  nearby-stops list where an alert applies; a printed timetable is a
  clean sheet without live-data clutter carrying a code that opens
  the same view live. 1 new source record (2262 total).

- Weather app interface pattern extended — on a foldable device the
  small outer screen gets its own compact density for the multi-day
  forecast, between a dense matrix and the detailed daily view and
  switchable on the forecast card itself, following the one measure
  chosen as the focus with values also in text; in a wide view saved
  places sit in a sidebar beside the forecast, permanent in landscape
  and an edge-swipe overlay in portrait, each with its local time,
  temperature, precipitation, and condition; and switching the saved
  place on a home-screen widget switches every following widget with
  it, with the place shown named on each. 1 new source record (2261
  total).

- Medication refill request pattern extended — a no-account route
  for reordering a single prescription sits beside the signed-in
  list, showing only what is needed to confirm that one request and
  giving a confirmation reference that can be quoted without
  signing in; failed sign-in is recovered one step at a time from
  the sign-in screen, with a code sent by email as an alternative to
  a text message and its destination shown masked; and a notice
  that a newer version is available never blocks or discards a
  refill request already being entered. 1 new source record (2260
  total).

- Public transport season ticket purchase pattern extended — where a
  period pass is bundled with visitor benefits beyond transport, what
  is included and what is only discounted is listed beside the
  duration choices with participating places reachable before
  purchase; a bundled card bought in the journey-planner app is
  presented like any other pass, with the animated validity mark on
  scan, the inspector code behind its own labelled control, and a
  separate discount code shown where a benefit is claimed, each code
  labelled for where it is used; and a gradual rollout or a required
  app update is stated where tickets and passes are sold, with any
  introductory discount and its end condition beside the price. 1 new
  source record (2259 total).

- Public library borrowing pattern extended — when the software for
  downloading protected ebooks to a computer or transferring them to a
  supported reader is replaced, the notice says who is affected and
  which reading routes carry on unchanged; the date after which the
  old software stops supporting new protected loans is stated as a
  timetable that may move, with the replacement usable straight away;
  format labels in download choices are renamed and download actions
  and help pages point at the replacement before the deadline; and
  readers are warned that some readers and third-party reading apps
  may need an update from their maker. 1 new source record (2258
  total).

- Weather app interface pattern extended — alerts clear as soon as
  they end, are cancelled, or expire, from banner, list, and
  notification alike; where one message covers several areas, the
  severity and end time shown are those for the person's own area, and
  two saved places in one region neither show each other's alerts nor
  miss one covering both; adding a place or returning from offline
  looks back for earlier alerts still in effect; an updated alert
  replaces the existing notice quietly and alerts again only if
  severity increases, recorded once in any alert history; and one
  unavailable alert source never stops checks of the others. 1 new
  source record (2257 total).

- File manager pattern added — a home view of pinned folders, drives,
  and tags with one bar for address, search, and commands; any file
  property can become a details column through a categorised,
  searchable chooser, with sorting and grouping by any column and
  items without a value grouped rather than hidden; column and sort
  options follow the folder kind; typed folder aliases jump from the
  address bar; a plain-words search shows the filters it produced,
  with its hardware limit stated and a switch to turn it off; and
  hold-to-preview with separate file and folder counts. 1 new source
  record (2256 total).

- Cinema ticket booking pattern extended — showtimes can be moved
  between inside the open seat map, by strip, header swipe, or arrow
  keys, with the auditorium anchored while seats change and sold-out and
  not-yet-on-sale times kept in the strip and labelled; a swipe across
  seats paints a run with a live callout naming the row and seats,
  beside zoom buttons and double-tap zoom; availability refreshes
  automatically on reopening with its last-checked time shown; a paused
  live seat map says so in place and links straight to the venue box
  office rather than reading as sold out; and clearing saved seats or
  unsubscribing offers a brief undo. 1 new source record (2255 total).

- Emoji picker, telehealth video consultation, and digital loyalty card
  wallet pass patterns extended — the picker treated as a retrieval
  problem where search-first and browse-first both work, recents as the
  highest-value space, skin tone as one preference, and choosing never
  closing the panel; telehealth designed around one journey with
  emergency guidance up front, cost before confirmation, permission at
  the device check, an honest waiting room, and confirmation before
  ending a visit; and the wallet pass front carrying only what is
  checked in two seconds, a live balance, tier art, and a barcode
  encoding only the member identifier with a clear quiet zone. Three new
  improvement actions added (854 lightweight app entry, 855 size guide
  and fit recommendation, 856 shoppable video), the three thinnest rows
  without an existing action. 3 new source records (2254 total), opened
  and verified live.

- Ferry booking pattern extended —
  when booking or booking management
  is switched off in the application
  for a security reason, the notice
  sits where those actions were and
  stays visible, naming what is
  paused, what still works such as
  schedules and current conditions,
  and the other route that can still
  make and manage bookings. A missing
  booking screen is stated not to be a
  cancellation: existing bookings
  stand, the booking reference is the
  key on the other route, and no
  second ticket should be bought for
  the same sailing. What payment
  details the application holds is
  stated, no unset return date is
  promised, and the update channel is
  named. 1 new source record (2251
  total).

- Remote-control input interface
  section extended — a television home
  screen may put content ahead of
  applications, with titles,
  applications, and categories in one
  continuous home surface so checking
  what is available never means
  opening each application in turn;
  selecting a recommended title opens
  its details in place, including
  which providers carry it, with any
  sign-in, subscription, or
  application launch stated before the
  title is chosen. Dedicated
  destinations for games and sport sit
  beside the main home surface, and
  seasonal or locally relevant rows
  are marked as such. A personal page
  holds the features, widgets, and
  information the viewer chose,
  stating plainly where a widget
  depends on the country, the set,
  sign-in, or a separate service, and
  the signed-out home still reaches
  live and in-progress viewing in the
  same places. 1 new source record
  (2250 total).

- Automotive HMI interface section
  extended — on a phone-projected
  car display the navigation map may
  run edge to edge with media
  controls and the task bar floating
  over it instead of split cards,
  provided the floating layer never
  covers the next-turn instruction
  and moves aside as a manoeuvre
  approaches; light and dark
  appearance follow the car's light
  sensor automatically with a stated
  manual choice that never resets
  the task; quick settings open in
  one tap from the status bar and
  return to the same screen, holding
  only glanceable toggles while
  moving; a redesign rolls out by
  input type, touchscreen cars
  before rotary-only cars, with
  supported inputs, the fallback for
  unsupported cars, and required
  application versions stated in
  advance, and applications not yet
  in the new look keep essential
  controls in the same places; video
  playback is offered only while
  parked, with that limit stated
  before playback starts. 1 new
  source record (2249 total).

- Row extension: Bypass link — completing roadmap action 851, added
  and implemented in this run. Two further improvement actions added —
  852 Voicemail greeting extension and 853 Collaborative editing
  presence extension; the three are the thinnest pattern rows without
  an open action. 3 new source records (2248 total); the three guides
  behind the new actions were opened and verified live. Coverage
  matrix updated to reality (photo library timeline and albums row to
  Full; 573 pattern rows, Full 585, Gap 64). Research: no new
  substantive finding from the platform scan; December platform items
  already recorded or held.

- Medication refill request pattern
  extended — how many repeats remain
  is stated beside each prescription,
  electronic prescriptions are kept in
  one place so they can be found when
  it is time to order, and an order
  can be sent at any hour, including
  after the pharmacy has closed, with
  a plain statement that it will be
  picked up when the pharmacy next
  opens and a notice when it is ready
  to collect; payment in the app or
  home delivery is shown only where
  that pharmacy actually offers it.
  One nominated pharmacy is named as
  the usual pharmacy and can be
  changed by searching by suburb or
  postcode and setting the chosen one
  as the favourite, with any filter
  narrowing the list to one chain
  shown as a switch that can be turned
  off. A carer mode, set up with the
  other person's permission, keeps
  their prescriptions and reminders
  alongside the carer's own in the
  same account, each labelled with
  whose it is, and the nominated
  pharmacy can be messaged about an
  order from the same place. Where an
  existing app changes its name or
  look during a rollout, that is
  stated in advance with the usual
  sign-in confirmed as still working.
  1 new source record (2245 total),
  opened and verified live.

- Blood donation appointment booking
  rules extended — where urgent
  requests for a named patient are
  carried, each request has one page
  with one shareable link anyone can
  open, contact details appear only
  once a donor says they can go, and
  asking takes a few short steps
  with sign-in at the end rather
  than the start. A donor is told
  before acting where a request
  needs a group they cannot give or
  their rest period is still
  running, and can still share it
  with someone who can give. A
  second area such as a work area
  sits beside the home area, a test
  alert proves alerts can reach the
  donor, and registration is allowed
  before the donor knows their own
  group. Pause and resume for
  availability sit in a status
  control at the top of the home
  view, one activity timeline holds
  requests answered and raised, and
  when a rest period ends the donor
  is told requests will start
  arriving again while the centre
  still checks eligibility on the
  day.

- Photo library timeline and
  albums pattern added — the
  timeline carries its own scope
  control: pick the folders it
  shows, or keep all files, and
  name folders to leave out such
  as screenshots, with memories,
  places, the map, videos, and
  search following the same scope
  while favourites, albums,
  people, and the folder list
  still show everything, so a
  hidden photo is never mistaken
  for a deleted one. The scope is
  a per-person view choice that
  changes no file, reachable from
  the folder itself, asked once on
  the first visit with closing
  keeping all files. Day-or-month
  grouping sits on the filter bar,
  stays on the same photos, and is
  remembered. Albums show who they
  are shared with — owner first,
  then each person, a group
  marker, a counted overflow, and
  a public-link marker — on the
  card and under the title, and
  sort by newest or oldest photos,
  title, or item count, grouped by
  year or not at all. Deleting
  shows counted progress, and
  duplicates update in place
  without a reload. 1 new source
  record (2243 total), opened and
  verified live.

- Parcel locker pickup pattern
  extended — where the same locker
  also accepts outbound parcels,
  drop-off is its own welcome-
  screen choice beside pickup,
  completable without a prior
  shipment request or a parcel
  account: scan personal
  identification, scan the
  tracking number, then place the
  parcel in the assigned
  compartment, with a reachable-
  height compartment requestable
  before assignment, the deposit
  confirmed at once, the
  collecting team notified, and
  deposit, compartment,
  notification, and staff
  collection kept in one auditable
  record through a separate staff
  workflow; each locker can carry
  its own welcome-screen pickup
  instruction matching the sign-in
  methods that location actually
  uses, with a character limit and
  remaining count while editing
  and clearing the text restoring
  the default rather than leaving
  the screen blank, and support
  and contact details can be set
  once for a whole locker bank
  with any required kiosk update
  stated before a saved setting is
  mistaken for a live one. 1 new
  source record (2242 total),
  opened and verified live.

- Live call controls pattern
  extended — where a participant
  joins from their own laptop in
  the same room as shared room
  hardware, room controls can
  appear in that person's own
  call bar: mute or unmute the
  room microphone, turn the room
  camera on or off, adjust
  camera framing, raise the
  room's hand, and manage room
  audio and video settings, so
  nobody has to reach a tabletop
  controller across a large
  room; room control is gated on
  physical presence through a
  room check-in by proximity
  detection or a short pairing
  code, room controls are
  labelled as the room's beside
  the person's own toggles, and
  administrators get advance
  per-room control, visible and
  filterable across the fleet
  with a bulk update route and a
  stated date to turn it off
  before people see it, with a
  warning beside the setting
  where both check-in methods it
  depends on are off and
  unsupported hardware named in
  the same place. 1 new source
  record (2241 total), opened
  and verified live.

- Focus mode schedule pattern extended
  — a sleep mode can start from
  detected sleep rather than the
  clock: when the worn device
  judges the person has fallen
  asleep, the display turns off,
  raise-to-wake is disabled, and
  calls and notifications are
  silenced while alarms stay
  active; the mode ends on its
  own on waking or when the
  morning alarm is dismissed;
  detection is stated as an
  estimate that can start late
  or end early, with a manual
  start and end kept, and the
  companion settings sit with
  the rest of the sleep settings,
  naming the devices detection
  runs on.
  1 new source record (2240 total), opened and verified live.

- Home energy usage dashboard pattern extended
  — grid flexibility events that
  pay for using less at a stated
  time show the next event at the
  top of the dashboard with a
  countdown; notices are chosen
  by moment — announced, before
  the start, at the start, and at
  the end — and by device; past
  events list month by month;
  earnings for the period viewed
  sit beside its use, marked as
  estimates from meter readings
  and the payment rate until the
  amount actually paid is
  entered; events from before
  connecting can be added by
  hand; and changes made without
  a connection are kept and sent
  when it returns.
  1 new source record (2239 total), opened and verified live.

- Smart TV programme guide pattern extended
  — recordings held away from a
  set with no storage of its own,
  with total hours of room stated
  before the first recording; one
  options control offering
  bookmark, reminder, one episode,
  or the whole series, with the
  choice stated before confirming;
  recordings beside the watchlist
  in the library, told apart by
  label, with saved items and
  scheduled recordings managed in
  one dedicated area; unrecordable
  programmes saying so up front
  with a reminder or watchlist
  offered instead; a mini guide
  during playback for subtitles
  and programme information
  without pausing; and search by
  partial memory with follow-up
  questions narrowing results.
  1 new source record (2238 total), opened and verified live.

- Habit streak pattern extended
  — time-of-day achievements are
  judged by the local time where
  the activity happened, not the
  home time zone or the viewing
  device; the display time zone
  for lists, exports, and date
  filters stays separate from
  the judging rule; and a
  retroactive correction that
  adds or removes an achievement
  is stated plainly and never
  breaks a current streak.
  1 new source record (2237 total), opened and verified live.

- Kanban board, launch screen, and agent run controls patterns extended
  — backlog separated from a ready queue with waiting given its own
  visible place, work-in-progress limits treated as a help-to-finish
  signal, cards written to stand alone, and a weekly right-to-left
  review; launch screens designed around who draws them, animated marks
  cut short comfortably, lingering treated as a load-less problem,
  appearance matched, and text kept off; and agent runs showing goal,
  evidence, authority, state, and intervention routes, with real states,
  progress at meaningful boundaries, controls matched to authority, and
  a useful failure report. Three new improvement actions added (848
  emoji picker, 849 telehealth video consultation, 850 digital loyalty
  card wallet pass), the three thinnest rows without an existing action.
  3 new source records (2236 total), opened and verified live.

- Photo tone and mask editing
  pattern extended — one switch
  hides every synthetic fill and
  removal tool, present and
  future, leaving existing edits
  untouched and findable by a
  metadata filter; dragging a
  photo from the grid into
  another application exports a
  small ready-to-use copy on the
  drop; device photos can be
  searched by description with
  permission asked first and
  indexing on the device; a
  collage builder combines up to
  a stated number of photos from
  a template with save and share
  side by side; and noise
  reduction beyond raw files
  names its formats and warns it
  runs slower with differing
  results.
  1 new source record (2233 total), opened and verified live.

- Podcast app playback interface
  pattern extended — the skip
  distance can belong to the show,
  with its own forward and back
  distances within a stated range,
  the general default applying
  where a show has none, and the
  same distance used by the
  player, lock screen, car
  display, headphones, widgets,
  voice control, and keyboard
  shortcuts; episode text can be
  translated on the device — title,
  show notes, and chapter names
  together — with the translation
  stated, the audio left as
  recorded, and a one-action
  return to the original wording;
  and the whole episode can be
  exported as one plain-text note
  holding the listener's own notes,
  chapters, show notes, and
  transcript, with every timestamp
  linking back to that moment and
  quoted lines marked in the
  transcript.
  1 new source record (2232 total), opened and verified live.

- Music streaming playlist and
  queue pattern extended — where a
  track is divided into named
  sections such as chorus, bridge,
  or solo, each confirmed section
  has its own repeat toggle so
  that part can loop without
  leaving the player, with the
  looping section named in words
  and a plain way to stop and play
  through; sharing can start at a
  chosen section, stating the
  starting section and time before
  the link is copied; and an
  expired or renewed share link
  still lands on the same track at
  the same section instead of an
  error page. 1 new source record
  (2231 total), opened and
  verified live.

- Weather app interface pattern
  extended — the person can set
  their own heat and cold points
  for what counts as extreme, in
  their chosen units, with the
  defaults left in place until
  changed and a plain way back to
  them; those points are shown
  where extreme conditions are
  marked, with the point a reading
  has crossed stated; and a freeze
  gets its own heads-up saying
  when it starts, which saved
  place it covers, and how low it
  is expected to go, sent once
  per freeze, with a further
  notice only if the timing,
  place, or expected low changes
  materially, stating what
  changed.
  1 new source record (2230 total), opened and verified live.

- Email list unsubscribe pattern
  extended — lists that ask for a
  message to be sent in order to
  leave get the same one-click
  control as lists with a link;
  confirming states that the
  leaving message will be sent
  from the subscribed address and
  sends it for the person, so
  leaving never means composing a
  message to an unfamiliar
  address; a failed sending is
  stated in place with the manual
  route offered rather than the
  person being reported as
  removed; and the confirmation
  and suppression record are the
  same whichever route was taken.
  1 new source record (2229 total), opened and verified live.

- Smartwatch workout tracking pattern
  extended — media controls sit one
  horizontal swipe away during the
  workout, with the session still
  recording; one press of the
  physical button pauses and a
  double press finishes the current
  interval and starts the next;
  intervals can be tracked and
  added mid-session rather than
  fixed before starting; the
  pre-workout countdown can be
  switched off or skipped with a
  tap; brief alerts cover heart-rate
  zone changes, pace and heart-rate
  targets, and completed splits,
  returning to the live figures on
  their own; and pool swimming
  shows the lap count in the key
  metrics and the summary, takes
  the pool length from the workout
  settings, locks touch in the
  water automatically, and keeps
  open-water swimming as its own
  mode.
  1 new source record (2228 total), opened and verified live.

- Calendar and scheduling pattern extended —
  a free gap between events is
  shown as a labelled interval
  with its length stated, and can
  be opened to plan a task into it
  by choosing from the task list,
  so spare time is usable without
  first creating a blank event;
  the join control for the next
  call stays in view while the
  agenda scrolls; and a task
  dragged into the week can be
  dropped onto another task to
  stack them, so the pair moves
  together as one block, with the
  stacking stated before the drop
  is committed and a stack
  splittable again without moving
  either task.
  1 new source record (2227 total), opened and verified live.

- E-reader and reading app pattern extended —
  a footnote opens as a popup over
  the current page rather than
  jumping to where the notes are
  gathered, the note itself can be
  highlighted from that popup, and
  closing returns to the same line;
  the reader chooses what the
  progress display shows — percent
  of the book, page number, time
  left in the chapter, time left in
  the book, or pages left in the
  chapter — by tapping the display;
  beside the core shelves, optional
  interested and paused shelves can
  be turned on, for a book not yet
  committed to and a book set aside
  without being abandoned; and
  custom lists stay separate from
  shelves and not mutually
  exclusive, so one book can sit on
  several lists at once.
  1 new source record (2226 total), opened and verified live.

- Data import pattern extended —
  where a whole library moves from
  another product, the mapping is
  stated before it starts — which
  containers become which, which
  marks such as ratings, picks, and
  keywords travel — and what does
  not come over, such as edits made
  elsewhere, is stated just as
  plainly; the source library is
  read without being changed;
  originals can be copied to a new
  place or left where they are,
  with the consequence of each
  stated; an interrupted move run
  again picks up where it stopped
  without duplicating what arrived;
  and items pointing at a drive no
  longer connected offer a route to
  locate one original or search a
  folder for everything that moved,
  with found and still-missing
  counts, never a bare message.
  1 new source record (2225 total), opened and verified live.

- Weather app interface pattern extended —
  widgets are offered by horizon —
  current day, coming hours, next few
  days, week, and alert status alone —
  sized down to a watch corner, with
  day and night artwork and a
  temperature range bar; a widget
  refreshes on app sync, on alert
  arrival, and on tap where allowed,
  and a stale station falls back to
  the forecast marked as stale rather
  than leaving old figures looking
  current; closed-app alerts filter
  by severity, delivered alerts keep
  a short history, an alert in force
  shows a live countdown, a muted
  place is badged as muted, and a
  plain refresh control sits beside
  the figures with their update time.
  1 new source record (2224 total), opened and verified live.

- Order tracking pattern extended —
  where a scheduled delivery can be
  moved, the reschedule control sits
  on the tracking view beside the
  current date and window; it appears
  only for eligible orders — already
  scheduled, standard delivery, outside
  the stated minimum-notice period,
  not in transit or delivered — with
  the reason stated in plain words
  where it does not apply; identity
  is confirmed with a one-time code
  sent to a contact on the order, so
  a tracking link alone never moves a
  delivery; the new date comes from
  the same available-dates list used
  at booking, with the current date
  marked; on confirmation the order
  moves at once, the tracking view
  shows the new date, and a message
  names both old and new dates, with
  the original date kept in force
  until confirmation appears.
  1 new source record (2223 total), opened and verified live.

- Smart home dashboard pattern extended —
  where devices follow a weekly schedule
  of time blocks, each block states the
  state held for that part of the week,
  with repeat days and sunrise or sunset
  offsets; gaps fall back to a configured
  default state shown beside the schedule,
  since a block ending does not restore
  the earlier state; a conditional block
  can begin partway through its window;
  a manual change holds only until a
  block starts or ends or a condition
  changes and never cancels the week;
  scheduled blocks and reactive
  automations sit in one area, labelled
  as different kinds, with a warning
  where another automation controls the
  same device; supported hubs, versions,
  and surfaces are stated up front.
  1 new source record (2222 total), opened and verified live.

- Inline copy primitive extended —
  where the copied value is a secret,
  such as a password or a one-time
  code, it is cleared from the
  clipboard after a stated short
  period, for example sixty seconds,
  and the copy confirmation says so,
  so the person pastes promptly;
  clearing happens only while the
  clipboard still holds that exact
  value, so a later copy of something
  else is never wiped, and copying
  again restarts the period; where the
  platform will not let the clearing
  happen reliably, that is said
  plainly instead of claiming the
  clipboard was cleared, and ordinary,
  non-sensitive values are never
  cleared silently. 1 new source
  record (2221 total), opened and
  verified live.

- Mobile banking app pattern extended —
  where the card or account stored with
  recurring-payment merchants can be
  switched inside the banking app, the
  switcher sits under payments, merchants
  are picked from a list or search, the
  account or card for each is chosen, and
  each merchant is confirmed separately;
  coverage is stated before starting, with
  unlisted merchants updated directly and
  the list size or contents plain enough
  to judge likely coverage; merchant
  sign-in fields are labelled with the
  merchant name, with a warning that the
  bank sign-in may autofill there and must
  not be entered; the switcher changes
  only the card or account on file and
  cannot pause, cancel, or manage a
  subscription; enrolment prerequisites
  are stated before the switcher opens.
  1 new source record (2220 total), opened and verified live.

- Train ticket booking pattern extended —
  where a service that usually carries
  unreserved seats switches to reserved
  seating only for a busy period, the exact
  dates, the trains covered, and that the
  rule applies to part journeys are stated
  before tickets for those dates are sold;
  what an unreserved ticket still allows in
  that period is said plainly, with a warning
  that crowding can prevent boarding at all;
  services on the same route keeping usual
  unreserved seating are named; a route to
  switch an already bought unreserved ticket
  to a reserved one is given, with ticket
  types that cannot be changed and earlier,
  later, or other-service alternatives where
  the wanted train is fully booked; a seat
  availability chart refreshed only once a
  day is labelled with its refresh rhythm
  and never presented as showing whether a
  seat is still free now.
  1 new source record (2219 total), opened and verified live.

- Shared bike and scooter rental pattern extended —
  where a ride can be paused for a short stop,
  who may pause and on which vehicles is stated
  before unlocking; pausing locks the wheels,
  removes the vehicle from the available set,
  and keeps the same ride open, with a warning
  about any lock action that would end the
  ride instead; the longest pause is stated
  before it starts with a countdown while
  paused, and the per-minute charge and total
  ride time keep running with the cost visible;
  resuming needs no second scan or unlock fee;
  a pause that runs out ends the ride at once
  with any parking fee stated, and pause and
  end stay clearly separate actions throughout.
  1 new source record (2218 total), opened and verified live.

- Medication reminder pattern extended —
  where one reminder covers several medicines,
  each is confirmed on its own and those still
  due keep showing; confirming the same dose
  twice keeps the first time and takes it from
  the supply only once; part tablets count in
  the supply as halves and quarters, and a
  low-supply warning is judged against the days
  left in the course; a dose confirmed from a
  notice refreshes an open refill preview while
  keeping amounts entered; doses confirmed
  without a connection are shared with chosen
  companions once back online; where not every
  reminder could be scheduled the day view says
  so with a schedule-again action, and update
  notices stay off forms and the alarm screen.
  1 new source record (2217 total), opened and verified live.

- Laundry pickup and delivery pattern extended —
  the price list is shown exactly as the laundry
  keeps it and refreshed whenever the service
  opens, with only the items marked for online
  booking shown and the full list shown where
  none are marked; the customer is notified when
  an order is received, ready, delivered, and
  paid, and an order changed after the first
  receipt sends an order-updated notice carrying
  the new total; reward points spent on an
  invoice notify the customer at once with the
  remaining balance; customer history switches
  between invoices alone and invoices with their
  items, each showing number, date, status, and
  paid or not paid, with period totals and the
  amount not paid beneath, and the chosen view
  remembered.
  1 new source record (2216 total), opened and verified live.

- Car rental and car sharing booking pattern extended —
  where staff book on behalf of a customer, a live
  summary beside the form shows the booking, any
  assigned driver, and the full price breakdown as
  fields change; a confirm-now or send-quote choice
  relabels the one finishing button to match, with
  draft and discard in a secondary menu, and the
  driver picker shows only who is free for the dates;
  a pickup-and-drop-off trip is judged overdue from
  its estimated drop-off, never its start, and any
  automatic closure after a stated wait is marked as
  such while a self-drive rental is never closed that
  way; messages are worded for the kind of hire, so a
  customer travelling with a driver is never asked to
  return the vehicle; a later price change shows the
  new total and balance or refund due as its own line,
  records who changed it and why, and can be undone.
  1 new source record (2215 total), opened and verified live.

- Flight disruption compensation claim pattern extended —
  the claim file can start while the disruption is
  still happening, with each announcement, new
  departure time, gate change, and voucher added
  with its time beside photographs of the departure
  board and receipts, a running delay total, and a
  plain panel stating what is due right now as each
  threshold is crossed; the eligibility check
  explains each step in plain words and names any
  missing fact rather than guessing it; every
  deadline — filing, baggage notice, reply,
  arbitration, and the final time limit — shows as
  one track with a reminder before each, marking a
  letter as sent records the reply deadline and
  moves the claim on, and the whole file exports as
  one document.
  1 new source record (2214 total), opened and verified live.

- Museum timed-entry ticket booking pattern extended —
  where online sales are paused while the booking
  service is being repaired, slots that cannot be
  booked are labelled booking unavailable in words
  rather than reusing the sold-out mark, with a notice
  above the date and time list saying unsold tickets
  may still remain; the fallback is stated in the same
  notice — counter sales only on the day, no advance
  reservation by other means, and a possible wait to
  enter; where no restoration date is known that is
  said plainly, with whether anyone will be contacted
  on resumption or the official announcements must be
  checked again, and the notice is dated.
  1 new source record (2213 total), opened and verified live.

- Public library borrowing pattern extended — every
  format of one title grouped into a single search
  result with availability and hold action per format,
  the reader's branch ranked first with items held
  only elsewhere labelled, similar titles available
  now offered beside the hold action, a replacement
  catalogue run as a preview beside the old one with
  loans, holds, card, lists, and reading history
  carried across unchanged, and opt-in reading
  history covering digital loans with any running
  saving labelled an estimate from list prices.
  1 new source record (2212 total), opened and verified live.

- Insurance claim submission pattern extended — where
  the first report can be made by voice or chat
  conversation, it is offered outside contact-centre
  hours beside the form and phone, in the person's
  chosen language, saying at the start that it
  registers the claim rather than deciding
  compensation; the person and policy are identified
  and verified inside the conversation, an existing
  claim for the same loss is checked for first, only
  the details that claim type needs are asked, a
  repair provider can be chosen in the same
  conversation, a route to a person stays open at any
  point carrying everything already given, and the
  transcript and recorded outcome stay with the claim
  for the claimant to check and correct.
  1 new source record (2211 total), opened and verified live.

- Veterinary appointment booking pattern extended — a form sent for a
  booked procedure separates answers by who owns them: the practice
  fills in the planned procedure, estimated cost, and preparation
  instructions before sending, marked as practice-filled and locked for
  the owner, with required practice fields completed before the form
  can go; answers filled in for the owner stay editable; review labels
  who supplied each answer, crediting an edited pre-filled answer to
  the owner; and shared-link or waiting-room forms carry owner fields
  alone. 1 new source record (2210 total), opened and verified live.

- In-app survey, shared presentation control, and file upload patterns
  extended — survey triggers defined in full before enabling, with
  format matched to the moment, painless dismissal, and responses
  recorded with their context and routed to an owner; presentation
  control split into slide and screen grants with eligibility stated,
  request-and-release, a scoped remote, and a leaving plan; and uploads
  treated as separate selection, validation, transfer, processing, and
  acceptance stages, with the contract beside the control, measured
  progress, stable queue rows, failure that preserves work, and done
  defined plainly. Three new improvement actions added (845 kanban
  board, 846 launch screen, 847 agent run controls), the three thinnest
  rows without an existing action. 3 new source records (2209 total),
  opened and verified live. Research: December platform items already
  recorded, with no new substantive finding.

- Shared shopping list pattern extended — a likely
  typo is asked about with accept and keep choices
  and nothing changes unchosen, the screen stays
  awake while the list is open, sending to another
  device shows its code in a pop-up with three close
  routes back to the same place, mixed-unit amounts
  merge into the unit sold, unmeasured amounts sit
  with their item, home-kept staples stay off the
  list, and less common items file in their proper
  department. 1 new source record (2206 total),
  opened and verified live.
- Follow pattern extended — each followed source can
  carry its own topic filters instead of an
  all-or-nothing follow, with a preview of which items
  get through before saving, filtered-out items staying
  recoverable in a named dismissed list for a stated
  window, and the full back-catalogue, playlists, and
  series import still reachable from the source page.
  1 new source record (2205 total), opened and verified live.
- Notification preferences pattern extended — up to two
  early nudges at stated distances before a self-set
  reminder is due, asking again after it rings with
  snooze choices on the notification itself and no shift
  to a repeating schedule, reminders missed while the
  device was off arriving as one summary, an optional
  morning note of how many are left today, a check that
  names what is blocking delivery, and reminders that
  can stay on screen until dismissed.
  1 new source record (2204 total), opened and verified live.
- Meeting and event creation pattern extended — a person
  or room whose availability cannot be answered for is
  marked unknown in plain words, never as free, and only
  times where every required person and room is known
  free are called suitable; drawing a time opens a small
  form beside it with a labelled route to the full
  editor, keeping what was typed; selecting an event
  shows a short summary with edit and delete, which on a
  repeating event ask whether this occurrence or the
  whole series is meant.
  1 new source record (2203 total), opened and verified live.

- Real-time departure board pattern extended — where
  several routes are shown together and only some have
  live vehicles reporting, each route with none is named
  and its times called scheduled, rather than warning
  only when no route is live; the live and scheduled
  labels are explained where first met and carried into
  text-message and alert versions; an optional traffic
  layer under the routes stays off until asked for,
  remembers the choice, names each level in a key, and
  draws the worst level dashed as well as coloured.
  1 new source record (2202 total), opened and verified live.

- Weather app interface pattern extended — where a second
  forecast source checks the first, their agreement is a
  plain score with a key for each band, in words and shape
  as well as colour; scoring covers every detail both
  sources share, weighted to what matters most, with near
  misses counted as near; the comparison opens with a
  sentence saying how the second source differs before
  hour-by-hour rows; the score sits on the day and hour
  views, updates as the person moves between them, and
  does not change with chosen units.
  1 new source record (2201 total), opened and verified live.

- Music streaming playlist and queue pattern extended — saving
  a track to playlists is a multi-select confirmed together in
  one sheet rather than a one-at-a-time repeat; the sheet marks
  which playlists already hold the track and tapping that mark
  removes it from that playlist alone, so membership is reviewed
  and corrected where it is set; the grid press-and-hold route
  and the list per-track menu open the same sheet with the same
  selections.
  1 new source record (2200 total), opened and verified live.

- Job application portal pattern extended — where answers
  are filled in on the person's behalf, sending without
  confirmation is a switch the person controls, and with
  it off every filled application waits for review before
  sending; each answer can be changed in place, including
  while filling is still under way, and the edited answer
  is the one used; a stopped or failed application can be
  corrected and sent again with corrections carried over;
  filled answers are kept for a stated window with the
  expiry shown; several applications can wait for review
  together up to a stated number, each sendable on its
  own; and where a charge applies, whether it is taken
  when the application is filled in or only when sent is
  stated before filling starts.
  1 new source record (2199 total), opened and verified live.

- Shared shopping list pattern extended — a household
  list built over days moves selected items, or the whole
  list, into the cart when ready without emptying the
  list; price and availability are rechecked at the move
  with changes stated beside the item, unavailable items
  stay listed and marked, moved items show as in the cart
  so nobody buys them twice, and removing from the cart
  restores the listed state; repeat-purchase shortcuts
  and search tuned to the kind of shopping speed up list
  building, and a dedicated department-organised section
  beside a general shop still feeds one shared cart.
  1 new source record (2198 total), opened and verified live.

- Hotel self check-in pattern extended — pre-check-in on
  the guest's own phone shows the stay details beside the
  form and names exactly what is still missing; arrival
  facts that change preparation (expected time, arriving
  by car, bringing a pet) are plain choices changeable
  before arrival without restarting; the registration form
  can be signed on the phone with the signed state shown
  and a correction route kept; saving personal details
  for a future stay is a separate per-person choice,
  including accompanying guests, with review, edit, and
  delete kept in one place and saved details confirmed
  afresh for each later stay before submission.
  1 new source record (2197 total), opened and verified live.

- Offline download pattern extended — where remote files
  normally stream on open, keeping a file or folder offline
  is an explicit choice from the file itself and from the
  system file browser, kept items carry a visible offline
  mark in both places, and keeping a folder covers files
  added later with copies updating when the remote file
  changes; one offline list shows everything kept and the
  space it uses, removal there frees only the local copy,
  a missing menu entry prompts with a button to the system
  switch it depends on, and a service that does not report
  its storage says so instead of showing zero and stays
  out of storage totals.
  1 new source record (2196 total), opened and verified live.

- E-reader and reading app pattern extended — one trash holds
  everything removable, from books to notes, highlights,
  bookmarks, saved cards, boards, and writing, each restorable
  for a stated window with the days left shown, permanent
  removal always asking first, and the same trash on the web
  version as in the app; adding a book or saved page already
  in the trash offers to restore it instead of making a
  duplicate, so its notes and place return with it; the
  continue-reading card shows a time-left estimate from the
  reader's own pace.
  1 new source record (2195 total), opened and verified live.

- Travel check-in pattern extended — on the day of travel the
  pass, gate, boarding time, seat, and ticket type sit in a
  single view rather than separate tabs, gate and seat changes
  update it without a refresh, and notices mark the gate being
  confirmed and boarding beginning; the view shows when bag
  drop closes for the flight and, once a bag is checked, the
  number on its tag; several extras sit in one cart paid in a
  single checkout, every added extra and assistance request is
  listed in the flight view, included meals can be chosen in
  advance including special diets, and the pass stays reachable
  after the flight with past trips visible.
  1 new source record (2194 total), opened and verified live.

- Electric vehicle charging session pattern extended — where the
  price varies by time of day, the start of the session offers a
  plain choice: charge now at the posted rate, or plug in now and
  pause through the expensive window, with the exact pause window
  and resume time shown before committing and full-power charging
  until the window begins; during the pause a banner states that
  charging is paused for price, how long remains, and that no
  energy is billed, charging resumes on its own when the lower
  rate begins with no return trip, and a one-tap override begins
  charging at once at the stated rate with no penalty; paused
  hours never count against a session time limit or an idle fee,
  and the summary separates charging time from paused time.
  1 new source record (2193 total), opened and verified live.

- Health record sharing pattern extended — following along and
  adding entries are separate levels: a view-only recipient reads
  and changes nothing, while a log-only helper adds entries for
  their shift without seeing the history before it; temporary
  shares run for a day, a week, a month, or until a chosen date
  and remove the recipient automatically when the time is up;
  sensitive sections stay hidden from view-only recipients unless
  included by name and are never shown to log-only helpers; where
  a record covers more than one person, only the people chosen
  are shared, at the chosen level; and when a recipient leaves,
  the owner chooses whether their device keeps a copy and sees
  confirmation when that copy is deleted. 1 new source record
  (2192 total), opened and verified live.

- Home energy usage dashboard pattern extended — where room sensors
  are present, the dashboard learns how each room gains and loses heat
  and forecasts each room's temperature a short span ahead, two hours
  being enough to act, instead of one thermostat reading for the whole
  home; measured and forecast temperatures show separately for every
  room so the effect of a change reads against what was expected, and
  rooms compare side by side — which warm quickly, which hold heat
  longer, which cool first; the forecast becomes timed plain
  suggestions tied to the room, such as opening blinds when sunlight
  reliably warms a chilly room or pulling shades while a room is still
  comfortable but forecast to keep warming; the feature works
  alongside the heating and cooling already installed, offering
  control only where supported, and states which rooms have a sensor
  and which are inferred or missing so a forecast is never read as a
  measurement. 1 new source record (2191 total), opened and verified
  live.

- Route planning pattern extended — for a long self-powered route, a
  schedule built from start time, planned pace, breaks, and sleep
  stops gives an arrival time for every waypoint and stage end in the
  planner and a printable sheet, with a plain ahead-of-or-behind-plan
  indicator and eating and drinking guidance to the next stop while
  travelling; weather is shown for where the person will be at each
  planned hour along the route, with wind, rain chance, and
  temperature on the map, playable forward at the planned pace; climbs
  are listed in the planner and route details with a climb view while
  travelling, counting only ground that really gains or loses height
  so rolling ground and small height-data bumps do not inflate totals;
  points along the route — water, food, rest stops, cautions,
  viewpoints — show on the map and the height profile, and drawn
  routes carry an editable, printable turn-by-turn cue list in the
  exported file. 2 new source records (2190 total), opened and
  verified live.

- Order substitution choice pattern extended — for fresh produce, a
  ripeness preference is stated per item when choosing (ready to eat
  on arrival, to ripen over the following days, or a split of the
  quantity across both), expressed as time until eating rather than
  colour alone, with no preference as the plain default; the choice
  shows in the cart and on the order, carries into reorders, and
  falls back through the same per-item substitution preference where
  the chosen stage cannot be supplied, never silently sending the
  opposite stage. 1 new source record (2188 total), opened and
  verified live.

- Seat selection pattern extended — a preview of the view from a seat
  opens from the seat itself inside the selection step so an
  unfamiliar room or a choice between two seats can be judged without
  leaving the map or losing the selection, labelled as a photograph
  from that seat or an illustration that never promises the exact
  sightline; a selection that would leave a single empty seat stranded
  between taken seats is flagged at the moment of choosing with the
  nearest selection that avoids it, never blocking a wheelchair space,
  a companion seat, or a seat already isolated; one shared room layout
  keeps rows, seat numbers, and entrances under separate price
  arrangements for different kinds of event, so a seat keeps its name
  and place while only its price category changes. 2 new source
  records (2187 total), opened and verified live.

- Museum timed-entry ticket booking pattern extended — where a busy
  period makes reservation compulsory for a stated span of dates, the
  start and end dates are stated wherever entry is described and the
  rule overrides the usual walk-in route; free admission does not
  remove the booking step in such a period, so people who normally
  enter free still reserve a slot through a plainly labelled free-
  admission option in the same flow and still show proof at the door,
  with reservation and proof stated as two separate requirements;
  exempt groups are listed with the proof each must present and
  whether a guest is covered, with a warning that the list can change;
  outside the period, recommended booking is worded honestly with only
  an advance ticket guaranteeing entry. 1 new source record (2185
  total), opened and verified live.

- Hot-desk and co-working booking pattern extended — upcoming
  desk and room reservations are browsed week by week from one
  list with the furthest reachable week stated, presence-based
  automatic release of an empty space can be switched off on its
  own without losing the other sensing features, long bookings
  and bookings spanning the midday break are exempt from that
  release so a temporary absence never cancels a booking still
  in use, and the confirmation states whether automatic release
  applies or an exemption covers the booking. 1 new source record
  (2184 total), opened and verified live.

- Billing overview pattern extended — a document sent before
  payment is headed as a preliminary invoice with a number from a
  separate preliminary series and takes the next sequential final
  number only when converted after payment, once any part is paid
  the invoice shows already-paid and outstanding lines under its
  total summed across a combined invoice, its own payment code
  asks only for the outstanding amount so a part-paid invoice
  cannot be paid twice, and one group deposit is entered once and
  split in proportion to each part's price. 1 new source record
  (2183 total), opened and verified live.

- Gift option pattern extended — the buyer can share delivery
  updates with the recipient after dispatch from the shipment message
  or tracking page, the recipient follows the parcel in a view of
  their own with the product list replaced by a plain gift
  placeholder and product details and prices hidden throughout,
  stage updates go to the recipient directly rather than forwarding
  the buyer's messages, what the recipient will see is stated before
  sharing starts, and the buyer can stop the sharing at any point.
  1 new source record (2182 total), opened and verified live.

- Concert and festival ticket booking pattern extended — followed
  performers' dates grouped by tour with on-sale times, a following
  view showing who is on tour, the next show, and dates announced in
  the last thirty days, sales starting this week with presales
  labelled and up to two reminders per sale, alerts for new dates,
  new sales, and cancelled or moved shows off until switched on,
  switchable off per performer and batched when three or more have
  news at once, chosen countries or continents down to state level,
  and the single-seller coverage limit stated where dates are shown.
  1 new source record (2181 total), opened and verified live.

- Government citizen services portal, loyalty rewards, and transcript
  editing patterns extended — services organised around tasks and life
  events in plain language, with forgiving forms, visible trust, case
  tracking, and one shared design system and identity; rewards visible
  where people decide, earned and confirmed around purchase, redeemed at
  checkout in one action, with tier progress, expiry reminders, and
  advance notice of programme changes; and transcripts stating verbatim
  or cleaned-up style up front, with consistent speaker labels,
  style-led filler and overlap handling, timestamp density matched to
  use, visible uncertainty, and a fixed pre-publish check. Three new
  improvement actions added (842 human verification challenge, 843 home
  control map, 844 school admissions application portal), the three
  thinnest rows without an open action. 3 new source records (2180
  total), opened and verified live. Research: December platform items
  already recorded, with no new substantive finding.

- Phone-side fitness workout logging pattern extended
  — a camera check started from the exercise card
  counts repetitions and measures tempo, range of
  motion, and lifting speed against the best
  repetition, keeps the video on the phone unless
  shared with only the numbers entering history,
  measures without judging or scoring, states what one
  camera cannot see, shows no numbers when unsure, and
  puts a report action under the result; each set is
  pre-filled from last time including warm-ups,
  changing a planned workout asks whether to keep the
  changes for next time, finishing asks about filled-
  in but unticked sets rather than dropping them, and
  rest ends with a sound and vibration even when
  locked. 1 new source record (2177 total), opened and
  verified live. Research: December photo-editing and
  messaging items were already covered, niche, or
  below the bar; this release note set was not yet
  recorded.

- Sleep and rest data pattern extended — the
  chosen rest goal orders the progress view, with
  the measures that matter most to that goal
  first and the goal named so the ordering
  explains itself; a switch between the last 7
  and 28 days compares periods like for like,
  with sleep, felt restedness, and supporting
  habits together and missing nights stated. The
  morning check-in asks one question first, how
  rested the person feels, earlier ratings can be
  corrected from the history, a missed morning
  does not wipe a check-in run, the next habit
  and its start time show on the day view and an
  optional widget, and changing the goal reviews
  recommended habits and updates the routine in
  one flow. 1 new source record (2176 total),
  opened and verified live. Research: December
  grocery and airline items were already covered
  or recorded; this release note set was not yet
  recorded.

- Cooking mode pattern extended — a recipe can be
  laid out as a table with ingredients down one
  side and each step beside them as a box spanning
  exactly the ingredients it combines, so the
  whole dish, including a side part that waits
  until the end, reads across at once; the
  list-or-table switch sits above the ingredients
  and the chosen layout is remembered. While
  cooking, one action shows every step at once
  opened at the step in progress, finished steps
  ticked and the current step marked with timers
  alongside, amounts can be checked or changed
  from an ingredients switch without losing the
  place, and choosing any step jumps straight back
  in. 1 new source record (2175 total), opened and
  verified live. Research: December transit and
  weather items were niche, single-service, or
  already covered; this release note set was not
  yet recorded.

- Device pairing pattern extended — a powered
  cycle or similar vehicle sits in one garage list
  beside unpowered machines, connecting registers
  it automatically without asking again for details
  already read from the device, and which versions
  can connect plus what the connection adds, such
  as charge level and drive settings, is stated
  before pairing starts; the home and in-use
  screens rearrange around what the person rides
  and watches with chosen data fields kept per
  machine, and an accessory such as a rear radar
  pairs from the same garage entry with any market
  limit stated first. 1 new source record (2174
  total), opened and verified live. Research:
  December telehealth and smart-glasses items were
  niche, single-service, or already covered; this
  release note set was not yet recorded.

- Language learning lesson pattern extended — the
  placement check is asked for in a short prompt only
  when the learner first opens something that needs a
  level, with its length stated and its answers
  carried into the course path and verb tables from
  the start; a flashcard session is capped at a stated
  number of cards, changeable in profile settings, and
  a daily goal starts exactly the count it names; each
  saved word moves through two stages, recognising it
  first and then typing it from its meaning, the daily
  new-card pace is chosen with a plain note on whether
  it is wise, saved extras wait their turn, and new
  cards pause while reviews pile up. 1 new source
  record (2173 total), opened and verified live.
  Research: December parking, recipe, and language
  items were already recorded and covered; this
  release note set was not yet recorded.

- Smart home security camera pattern extended —
  setup can start by tapping the phone against the
  unpowered device, with power, hub, and
  subscription needs stated before pairing ends;
  an indoor camera gains a visible privacy
  position with the lens tilted down and recording
  and streaming stopped, set by hand or by who is
  home; maker-only controls such as lens tilt,
  speaker volume, image rotation, and distortion
  correction sit in a labelled maker section inside
  the host home app with no second app needed;
  recording on storage inside the camera while the
  home connection is down is stated on the offline
  tile, and live-view quality plus what a hub and a
  paid plan each add are named beside the feed.
  1 new source record (2172 total), opened and
  verified live. Research: December plant care and
  music streaming items were already covered,
  niche, or below the bar.

- Automation routine builder pattern extended — a
  plain-language description can draft a rule and
  follow-up messages refine it one change at a
  time, with every change shown in the trigger,
  condition, and action lists and the plain
  sentence before it is kept; unsupported devices
  or capabilities are named rather than silently
  dropped, the manual editor stays one step away
  with the draft carried across, and a drafted
  rule lands disabled for the same test run,
  review, and explicit enable step as a hand-built
  rule, with a paid-tier gate stated up front where
  one applies. 1 new source record (2171 total),
  opened and verified live. Research: December
  calendar one-handed layout, temporary time-zone
  view, smart-home cover controls, and note-taking
  share and voice-memo items were already covered.

- Personal budgeting dashboard pattern extended — a
  single financial health score is built from named
  parts with their weights stated beside it
  (spending, buffer, debt, and planning, each an
  equal share), shows how the score and each part
  moved over the last twelve months, and offers one
  good next step that can be acted on from the score
  itself; copying a budget states what carries
  across (categories, payees, tags, accounts, and
  templates) and what does not, such as reminders,
  and moving in from another budgeting service
  brings accounts, categories, transactions, and
  planned months across in one go into a new budget;
  rapid entry offers a keep-adding switch so each
  save starts the next entry, and a repeating
  payment can start part way through its run with
  earlier payments counted rather than recreated.
  1 new source record (2170 total), opened and
  verified live. Research: December veterinary pet
  care and tax filing items were niche,
  single-service, or already covered.

- Document signing pattern extended — where several
  documents await one signer, they can be selected
  and worked through in sequence, signing, declining,
  or skipping without returning to the inbox between
  documents, ending with a plain review of which
  were signed, declined, or skipped; a direct signing
  link shared through a messaging channel is offered
  only where recipient verification is set, so holding
  the link alone never opens the document; the sender
  can stop a document still awaiting signatures,
  ending signing for everyone while keeping the
  document, its signatures, and its activity under a
  stopped state, showing who will be told before
  confirming and notifying every recipient, with
  editing and resending likewise telling the original
  recipients the earlier copy was stopped; the signing
  page carries a plain decline action with an optional
  reason recorded in the notification and the
  document's activity. 2 new source records (2169
  total), opened and verified live. Research:
  December home security camera and car rental items
  were niche, single-service, or already covered.

- Train ticket booking pattern extended — where one
  checkout sells legs run by different operators, the
  sale states before payment whether it is one
  contract for the whole journey or a separate
  contract per leg, and a single payment never reads
  as through protection where it is not; with
  separate contracts, delay and compensation are
  judged leg by leg rather than by final arrival, a
  missed connection can mean a new onward ticket —
  above all where it is tied to one named departure —
  claims go to the operator of the affected leg, and
  the change time is shown plainly; buying through
  another seller never widens validity, so passes,
  discount cards, and local tickets count only where
  the carrying operator accepts them, stated per leg,
  with each leg's seat rule named before payment. 1
  new source record (2167 total), opened and
  verified live. Research: December secondhand
  resale and virtual try-on items were niche,
  single-service, or already covered.

- Dating app profile and matching pattern extended —
  photos from a linked account are picked one by one
  during setup rather than imported whole, showing
  the linked photo grid stays a separate switch in
  profile editing, and the linked account name is
  never exposed unless the person chooses to show
  it; suggested interests from linked-account
  activity arrive as editable, removable suggestions
  in their own step, never settled facts, and
  declining the link leaves a complete profile route;
  a matching helper that remembers earlier
  preferences shows what it keeps on its own settings
  page for review, change, or clearing, with short
  preference quizzes optional and skippable. 1 new
  source record (2166 total), opened and verified
  live. Research: December food-delivery and
  classroom-education items were niche,
  single-service, or below the bar.

- Language learning lesson pattern extended — where
  the goal is a dated exam, the home view is that exam
  in one place: days left, where the learner stands
  in each skill, and a short daily practice built from
  the learner's own mistakes; the level test stays
  calm with one question at a time, shorter reading
  texts, retakes whenever the learner likes, and every
  past result kept visible; writing and speaking
  results correct the learner's own text sentence by
  sentence with the reason for each change; and where
  the page runs right to left, exam questions, answers,
  and the learner's own writing keep the exam
  language's direction. 1 new source record (2165
  total), opened and verified live. Research: December
  music-streaming and video-calling items were
  single-service, already covered, or below the bar.

- Job search discovery pattern extended — several
  occupations and several places can be selected at
  once without earlier selections being lost, map pins
  sit at the actual workplace with suburb and regional
  locations placed as accurately as city ones, a
  listing with no deadline still carries an expiry
  limit while artificial rolling deadlines are hidden
  and stale listings removed, distinct roles stay
  separate even where their opening text is identical,
  contact method and hiring process — an automated
  interview, no covering letter required, or rolling
  selection — work as filters with the same facts as
  badges on the listing card, commute estimates state
  whether they rest on an exact street address or an
  approximate location and never let a central head
  office stand in for the workplace, and an occupation
  lookup shows median pay and current openings
  together. 1 new source record (2164 total), opened
  and verified live. Research: December plant-care and
  home-appliance items were niche, single-service, or
  below the bar.

- Podcast playback pattern extended — detected
  advertising breaks are drawn on the progress bar
  before and during playback, automatic skipping stays
  off until the listener turns it on and can be turned
  off again for a single show, a break is skipped only
  where its end is known with confidence, each skip
  carries an undo control and an optional marking sound
  set beside the toggle, and the transcript stays
  dimmed through a break, highlighting the last
  programme line before it when the listener jumps in,
  with the same behaviour on the phone and in the car.
  1 new source record (2163 total), opened and
  verified live. Research: December meditation and
  cloud-storage items were niche, single-service, or
  below the bar.

- Meal planning pattern extended — when the week is
  planned for the person, ask first which days are
  actually cooking days, fill only those days, and
  remember the choice for the next week; keep the
  questions few and plain — mood, which meals and how
  many days, and any craving — draw suggestions from
  the person's own recipe collection first, put one
  line on each saying why it was picked, and let the
  person keep the ones they like, ask again only for
  the rest, and add the whole week in one action with
  the meal count stated. 1 new source record (2162
  total), opened and verified live. Research: December
  weather and transit items were already recorded and
  covered.

- Public library borrowing pattern extended — inside
  the building, a signed-in reader can borrow physical
  items with the phone itself, holding it against each
  item's tag with a hint where the tag usually sits, a
  success mark per item, and a finish step stating how
  many items were borrowed, with staff help and self-
  check kiosks still offered; partner libraries lend
  to each other's readers on the existing card, with
  the lending library named beside the loan and
  partner-only titles reached through a wider search
  or the partner collection rather than missed by a
  normal search; and content controls for machine-made
  contributions are set separately for text,
  narration, images, and translation — allow
  everything, allow only titles where a person is
  credited alongside, or hide them — with the scope
  stated beside the switch, including per-device
  setting and the declared-only limit. 2 new source
  records (2161 total), opened and verified live.
  Research: December parcel-tracking items were
  comparison roundups and to-do items niche, single-
  service, or below the bar.

- Language learning lesson pattern extended —
  a stuck learner can ask for a nudge showing
  only the first few words of a suggested reply,
  leaving the rest to build, with the full
  suggestion as a further step; the full verb
  table sits inside the flashcard or translation
  window where a verb is checked; conversation
  practice ends with a clear choice of feedback
  report, review cards, or keeping going; live
  transcription can be switched on so spoken
  words appear as they are said; progress
  estimates the learner's level from performance
  over time, labelled as an estimate, with what
  to work on next; and level-tagged video with an
  interactive transcript can be discussed while
  watching. 1 new source record (2159 total),
  opened and verified live. Research: December
  photo-editing and property items niche,
  single-service, or below the bar.

- Parking session payment pattern extended —
  where parking is attached to a place such as a
  station, the flow starts from that place, then
  the parking kind and duration, rather than a
  product menu or a position guess that could pay
  for parking somewhere else; no stall number or
  separate travel card is required where the
  vehicle registration identifies the stay, with
  payment methods stated plainly; a one-step
  book-again shows place, kind, duration, and
  price for confirmation; payment history can be
  viewed and downloaded; and a retired scheme
  names its replacement beside the old name. 1 new
  source record (2158 total), opened and verified
  live. Research: December ticketing and news
  items niche, single-service, or below the bar.

- Flight search and booking pattern extended —
  expected onboard connectivity is shown on each
  flight result before a fare is chosen, so similar
  departures can be weighed for working in the air
  without a separate tracker after booking; it is
  labelled expected, never promised, since aircraft
  can be swapped before departure, with that caveat
  where the indicator appears and a prompt to check
  again nearer departure; the terms sit beside it —
  included, included for members, or sold as a
  pass — and the same indicator stays in the booked
  trip so a later change is visible against what was
  shown at booking. 1 new source record (2157
  total), opened and verified live. Research:
  December banking and fitness items already
  covered, niche, or below the bar.

- Electric vehicle charging session pattern
  extended — any idle or overstay fee is stated
  before the session starts with the event that
  starts it, and where the fee begins when charging
  stops rather than when a reservation window ends,
  that earlier moment is said beside the price; a
  notice arrives when the vehicle is full and
  another when the fee period has begun, with the
  amount accrued in the live session view, so the
  receipt is never the first sign of the fee; a site
  access code is asked for when the charger is
  selected, in the flow that starts the session,
  and remembered for the next visit with a way to
  remove it; and the site itself is described —
  nearby facilities, parking arrangements, vehicle
  types the bays suit, card payment at the charger,
  and renewable energy — showing only what the
  operator supplied. 2 new source records (2156
  total), opened and verified live. Research:
  December browser workspace and appointment
  booking items already covered or below the bar.

- Product variant selection pattern extended — where
  fresh food is picked by someone else, readiness is
  an option group of its own beside the quantity:
  ready now, ready in a few days, or a mix of both.
  The chosen readiness stays on the cart line and the
  placed order and reaches whoever picks the order as
  an instruction on that line; it is remembered per
  item and shown preselected next time, changeable in
  place; where it cannot be met, the nearest readiness
  that can be sent is stated for acceptance or removal
  of the line, never sent silently; and readiness
  stays apart from substitution, so an unmet readiness
  is not permission to swap in a different item. 1 new
  source record (2154 total), opened and verified
  live. Research: December smart-home and wearable
  items already covered or below the bar.

- Ride booking pattern extended — a ride booked for
  someone else sends that person a shared link to follow
  and manage it while the booker keeps payment and
  receipt, several rides for others can run at once, and
  a further ride can be booked mid-trip; busy venues
  offer named meeting points instead of a free pin;
  far-ahead bookings state their reach and can be edited
  in place; stops and destination change during the trip
  with the revised fare shown first; the payment method
  can switch up to the payment step; a fare splits
  equally or in custom amounts by link or one-time code;
  and a household group states its member limit, payment
  order with fallback, and optional monthly per-member
  limits. 1 new source record (2153 total), opened and
  verified live. Research: December hotel and messaging
  items niche, single-service, or already covered.

- Incoming call pattern extended — where hearing the ring
  cannot be assumed, visible alerts run together while a
  call rings, each switchable on its own, with a test
  control to check them before a call arrives; every
  signed-in device rings at once, including a browser
  session, and stops everywhere once one answers; a call
  arriving while signed out still leaves word behind; and
  video mail can be recorded, watched back, sent, or
  retaken, sitting on the missed-call entry with play and
  call-back beside it. 1 new source record (2152 total),
  opened and verified live. Research: December notes-app
  and recipe-app items niche, single-service, or already
  covered.

- Fare-capped transit payment pattern extended — where the
  fare is taken in an app, the person swipes at the start
  and end of the journey with no ticket bought in advance
  and no reader to find, one phone can carry a whole group
  with the companion count and each reduced fare stated and
  shown for inspection, discount cards added once apply on
  their own with the reduction named beside the fare, and a
  detected journey end prompts a reminder to close the
  journey before any penalty fare, with a one-step
  correction. 1 new source record (2151 total), opened and
  verified live. Research: December photo-library and
  language-learning items niche, single-service, or already
  covered.

- Split shipment display, simplified view, and insurance claim
  submission patterns extended — a split order keeps order, fulfilment,
  and parcel visibly separate, with remaining items beside shipped ones,
  honest per-parcel stages, messages, and dates; a simplified view rests
  on real structure, relative type, generous spacing, and survival of
  the person's own spacing, size, and zoom overrides; and a claim runs
  one named step at a time with forgiving validation, resilient document
  upload, explicit states, and a status page notified on every change.
  Three new improvement actions added (839 delivery photo proof, 840
  call recording notice, 841 subscription gifting), the three thinnest
  rows without an open action. 3 new source records (2150 total), opened
  and verified live. Research: December platform items already recorded,
  with no new substantive finding.

- E-reader and reading app pattern extended — a page
  slider above the bottom controls moves anywhere in
  the book, with the page number and chapter shown at
  the top where the thumb cannot cover them, holding
  still narrowing the drag to the chapter and then
  page by page, chapter ticks and bookmark ribbons on
  the slider, a return to the page the jump started
  from, and a go-to-page field; page-turn buttons turn
  one page on a tap and a chapter on press and hold;
  the screen stays on while a book is open until a
  stated idle span after the last touch or page turn;
  and the saved place survives the app being swiped
  away, links from a book's own contents page, and
  rotation, with progress showing the current place
  rather than the furthest point ever reached. 1 new
  source record (2147 total), opened and verified
  live. Research: December password-vault and smart-TV
  items already covered or below the bar.

- Scheduled message send pattern extended —
  where the scheduled item is an automatic
  reply for an absence, a banner above the
  message list in a stated run-up window
  before the start says when replies will
  begin and end and whether the switch is
  on, with a direct route to check dates,
  reply text, and scope while correction is
  still possible; dismissing the banner never
  cancels the replies, the active state and
  early-stop route stay in the same place,
  and the notice carries no message content.
  1 new source record (2146 total), opened
  and verified live. Research: calendar
  meeting-buffer and maps routing items
  already covered or below the bar.

- Flight search and booking pattern extended —
  a card on the search form can restore the
  most recent unfinished search (route, dates,
  and cabin class) in one action, always
  re-running the search live so fares and any
  travel policy are today's; the eligibility
  window is stated, and the restore is not
  offered when booking for someone else or for
  multi-city searches it cannot reproduce. A
  search matching a route flown before can
  offer a shortcut from that earlier booking,
  filtered to the dates just entered, with
  fares and policy checked live and nothing
  booked until the traveller chooses. 1 new
  source record (2145 total), opened and
  verified live. Research: banking home-screen
  personalisation, health insights and
  longevity, and trip planner canvas items
  already covered.

- Music streaming playlist and queue pattern
  extended — where the person can import their
  own audio, uploading once places it in the
  library for streaming across their devices,
  stated plainly against device-only local
  files; imported audio is for personal
  listening, stays out of search,
  recommendations, and charts, and is labelled
  as imported beside catalogue tracks; sharing
  is capped and named, and adding a shared file
  to a public or collaborative playlist never
  widens its audience, with the playlist stating
  that others will not see the track; upload
  limits by tier and allowance used sit beside
  the upload control, earlier local files keep
  playing without counting against the limit,
  and age or market eligibility is stated before
  upload begins. 1 new source record (2144
  total), opened and verified live. Research:
  banking home-screen personalisation and
  personal weather history items already
  covered.

- Order editing after placement pattern extended —
  where a placed delivery can still take more
  items, an add-to-delivery control sits under each
  eligible product while browsing, not only on the
  order, naming the delivery and window it joins;
  the route stays open until the delivery is on
  its way with that cutoff stated, so a forgotten
  item joins the same trip without a second order
  or delivery charge; ineligible items state why
  and offer the ordinary cart route; the addition
  is confirmed with its extra amount and carried
  into order and tracking views, and an item chosen
  as the cutoff passes is kept for a new order.
  1 new source record (2143 total), opened and
  verified live. Research: video editor and home
  security camera items niche, single-organisation,
  or below the bar.

- Row extension: Order cancellation — completing roadmap action 836,
  added and implemented in this run. Two further improvement actions
  added — 837 Shared presentation control extension and 838 File
  upload extension; the three are the thinnest pattern rows without an
  open action. 3 new source records (2142 total); the three guides
  behind the new actions were opened and verified live. Research: no
  new substantive finding from the platform scan; held items (browser
  release in early stable since 9 December, full stable 5 January
  2027; next browser release scheduled 12 January 2027).

- Phone-side fitness workout logging pattern extended —
  one break mode for travel, illness, or time off
  pauses activity alerts, holds streaks without
  counting misses, and relaxes nutrition targets
  together for a span the person sets, stating what
  is paused, what still records, and when normal
  targets resume, endable early or extendable in one
  step, with a coach told only that the break is on
  and its span; one activity type keeps its tracking,
  scheduling, and history in one flow; pain logged on
  the exercise it belongs to shows against session
  load over time, never as a diagnosis. 1 new source
  record (2139 total), opened and verified live.
  Research: banking home-screen personalisation and
  music year-in-review items already covered or below
  the bar.

- Saved payment method selection pattern extended —
  where one card carries two payment networks, the
  network choice sits inside the card number field
  itself, as a dropdown or one button per network at
  the start or end of the field, named in words and
  changeable until payment is confirmed; any fee
  that follows from the chosen network shows beside
  the choice and in the pay amount, and a saved
  co-badged card keeps the same picker as a newly
  entered one. 1 new source record (2138 total),
  opened and verified live. Research: wearable and
  spatial interface items already covered, conceptual,
  or below the bar.

- Mobile navigation layout extended — a floating
  bottom bar may sit inset from the edges over a
  continuous stream and shrink on sustained downward
  scrolling to the home destination and the primary
  create action alone, with the full labelled bar
  restored on the first upward movement, a tap on the
  shrunk bar, or reaching the top; no destination is
  removed or left without a spoken label, touch
  targets stay full size, and the bar never shrinks
  while a sheet, keyboard, or form is open or a badge
  needs action. 1 new source record (2137 total),
  opened and verified live. Research: December trend
  roundups and component-library updates already
  covered or below the bar.

- Route planning pattern extended — public transport
  opens with from and to in one card, with filters,
  recent searches, and nearby departures below; a person
  already at the stop starts with the departure, with no
  walk leg and no miss warning, and the exact position
  behind that judgement is not stored and never appears
  in shared links or logs; a transfer warning appears
  only when the connection is genuinely at risk, beside
  step-free access for the change and onward departures
  at the destination; same-name stops list nearest first;
  passenger reports read the same on map, route, stop,
  and service, with one tap to say whether one still
  applies and interruptions only for something new,
  serious, and still ahead; usual punctuality shows only
  past a stated measurement threshold; and journey alerts
  filter to the line, section, and time being ridden. 1
  new source record (2136 total), opened and verified
  live. Research: December habit-tracker and credential-
  vault items already covered, niche, or below the bar.

- Weather app interface pattern extended — an outfit
  photo is scored against the weather the person will be
  out in, with one line on what to change, updated as any
  piece changes and read more strictly on cold and wet
  days; tomorrow's outfit appears from the evening; rain
  advice knows the outfit and names its day; live lock-
  screen cards state when rain starts or stops and warn
  of snow, thunderstorms, strong wind, and sharp drops
  while the app is closed; nearby earthquake notices
  state their magnitude and distance thresholds and arrive
  quietly overnight; a stored wardrobe is searchable from
  the device's own search; and the wrist view carries
  today's weather and outfit with the same units. 1 new
  source record (2135 total), opened and verified live.
  Research: December photo-editor and file-transfer items
  already covered, niche, or below the bar.

- Document scanner pattern extended — a two-sided card
  mode captures front and then back onto one page at real
  size, ready to print, naming any missing side; glare
  prompts a tilt and cleanup rather than keeping an
  unreadable side; a copy stamp states the purpose and
  unneeded details can be blacked out before sharing,
  with the unmarked capture kept separate; a collage mode
  places up to four pictures on one page in a ready-made
  or free layout with captions and a chosen paper size;
  and exported scans keep their paper size with searchable,
  copyable text. 1 new source record (2134 total), opened
  and verified live. Research: December live-translation
  and meditation items already covered, niche, or below
  the bar.

- Podcast app playback pattern extended — topic channels
  built from the listener's own downloads play the strongest
  segment of each downloaded episode show after show without
  building a queue, thin topics pooled into broader channels,
  with a skip to the next segment, a countdown in the mini
  player, and one tap to carry on with the rest of an episode;
  any show can be sampled without following it, sampled shows
  staying out of the library and cleaned up afterwards, with
  the full back catalogue playable without filling storage;
  an automatic skip notice offers go-back to replay the
  skipped stretch once and report a wrong jump; resuming
  winds back by a chosen amount, and connecting in the car
  presents the last episode ready and paused. 1 new source
  record (2133 total), opened and verified live. Research:
  December calendar time-zone preview already covered;
  e-reader items niche or below the bar.

- Meal planning pattern extended — each planned meal is sized
  for the people eating it, whether the usual household, a day
  with guests, or one meal made larger, with extras left as
  written and a note slot for eating out; leftovers from one
  cooking can be placed on any of the next few days in as many
  meals as needed, with the first cooking sized for all of
  them, a chilled keeping time stated when they move further
  out, and an ahead-of-time list for what starts the evening
  before; and the whole week joins the shopping list at each
  meal's planned size, prints on one page, and opens each
  recipe already scaled. 1 new source record (2132 total),
  opened and verified live.

- Row extensions: Price-drop alert, Museum audio guide, and Notification
  preferences — completing roadmap actions 826, 827, and 828. Three new
  improvement actions added — 833 Loyalty rewards extension, 834
  Transcript editing extension, and 835 In-app survey extension — the
  three thinnest pattern rows without an open action. Coverage matrix
  checked against reality and unchanged (572 pattern rows, Full 584, Gap
  64); row extensions add depth, not rows. 3 new source records (2131
  total); the three guides behind the new actions were opened and
  verified live. Research: December platform items already recorded,
  with no new substantive finding from the platform scan.

- Note-taking app pattern extended — sharing a photo, video,
  file, link, or text from elsewhere offers adding it to an
  existing note or reminder or starting a new one, with the
  destination searchable and the item shown before filing; a
  voice memo records where the writing is, plays back in place
  with its transcript following, and choosing a transcript line
  jumps the recording there; notes and reminders form one
  library, with a tag opening both together, files attached to
  the reminder they belong with, and the same controls under a
  checklist item as on the reminder; and search results stay
  visible between letters, including when choosing a folder,
  list, or tag. 1 new source record (2128 total), opened and
  verified live.

- Language learning lesson pattern extended — where a lesson
  turns on one small set of categories, each category keeps its
  own colour everywhere it appears, with the category still
  written in text; a short round fills the screen with a
  segmented progress bar, a slot the correct part drops into,
  and the rule shown on a slip, with no timer pressing and
  stopping asking first where the round is not saved; results
  add a mistakes card with a round built from exactly the
  missed words and a history bar of misses against hits; and a
  perfect round earns the next level once per level, with
  cumulative levels weighted to the current level and no
  re-promotion after stepping back down.
  1 new source record (2127 total), opened and verified live.

- Route planning pattern extended — journey options sort by
  suggested order, fastest, fewest changes, or lowest carbon
  with the active sort and what a suggested order favours
  stated, beside mode switches, longest walk or ride limits,
  and one-tap step-free, luggage, guide dog, and bicycle
  parking needs; a full-screen map floats search, results,
  and panels as cards with named map views and switchable
  place markers; and each option carries its own live-updates
  control with its channel and reminder times stated.
  1 new source record (2126 total), opened and verified live.

- Podcast app playback pattern extended — every heard stretch
  is drawn on the progress bar with skipped and not-yet-heard
  stretches visibly different and bookmarks at exact positions,
  kept in step where progress syncs; dragging snaps to a chapter
  start or bookmark with the snapped time stated before release;
  episode information, bookmarks, chapters, transcript and what
  plays next share one scroll below the player; and a show page
  states which episode extras it offers before playback starts.
  1 new source record (2125 total), opened and verified live.

- Calendar and scheduling pattern extended — on a narrow screen
  the search and add-event actions sit in a bottom bar within
  one-handed reach, in the same place across every view; the
  current month and year stay prominent at the top centre of
  every view before the year leaves the back control; and the
  return-to-present control carries the current date beside its
  name, kept current across midnight. 1 new source record
  (2124 total), opened and verified live.

- Photo tone and mask editing pattern extended — a split
  comparison drags a labelled divider across the photo so the
  original and edited versions stay visible together while a
  control moves, with a keyboard route for the divider and a
  full side-by-side form at matched zoom on wider screens; a
  one-action save shortcut can replace the export control on a
  narrow screen or sit beside it on a wider one, with its chosen
  action named on the control and changeable in settings; and a
  preset can be sent privately to one chosen person without
  publishing it to a shared library, stating whether it carries
  only adjustment values or also photo content. 1 new source
  record (2123 total), opened and verified live.

- Passkey sign-in pattern extended — an account with only a
  password can register a passkey as the first added sign-in check
  directly, without first setting up a weaker texted or spoken code,
  prompted by default when the added check is required yet unforced,
  with account policy on allowed methods stated beside the prompt;
  phased-arrival eligibility by credential kind and device stated in
  place with a meanwhile route; the registration step itself
  protected by a fresh check, trusted place or known device with a
  personal-device route kept open and emergency-access accounts left
  out of the prompt; device prerequisites stated before setup; and a
  portable second method prompted beside a device-bound first
  credential. 1 new source record (2122 total), opened and verified
  live.

- Shared whiteboard pattern extended — a corner mini-map on large
  boards showing where the current view sits among surrounding
  content, with drag or point choice moving the main view, a hide
  control, and a keyboard route to the same jump; automatic zoom
  when a newly added text box would be too small to read, honouring
  reduced-motion settings, with a one-action return to the previous
  zoom and position and no view movement while following or
  presenting; and a suggested connector to a nearby shape shown as
  a dismissible suggestion naming its target, created only on
  acceptance. 1 new source record (2121 total), opened and
  verified live.

- Theme selection pattern extended — a home-screen background built by
  the person, including an animated one made from their own images in
  a companion editor on another device and carried over on removable
  media, states the whole route before starting and is chosen under
  its own named category beside the supplied backgrounds; preview-
  group eligibility on both devices is stated beside the entry point
  with supplied backgrounds staying usable, the preview runs behind
  the real home-screen text and tiles, a still or supplied fallback
  stays one action away, reduced-motion settings hold a still frame,
  and an unreadable background is refused or dimmed with the reason
  stated. 1 new source record (2120 total), opened and verified live.

- Smart home dashboard pattern extended — cover drawings matched to
  the actual type (blind, shutter, gate, awning, window) with the open
  state marked beyond colour alone, saved positions such as half-open
  beside the drawing and marked current only on a matching reported
  position, physical buttons, remotes and wall switches offering
  single, double, triple and held presses as distinct automation
  triggers in one mapping view with a recognition test and
  stop-on-release for gradual change, and an energy view showing
  measured stored-power flow between grid, solar, home use and export
  with estimates labelled and connected-but-unadded meters flagged
  with an add action. 1 new source record (2119 total), opened and
  verified live.

- Online course lesson player and progress pattern extended — guided
  study assigned for a piece of work with its title, instructions,
  and supporting files preloaded, stepwise help and practice drawn
  from that material instead of a finished answer, the covered and
  uncovered surfaces and any administrator-set lock stated in plain
  words with staff views unchanged, and a study guide built from the
  learner's own handouts, slides, and notes keeping original
  diagrams beside key topics, a glossary, and common misconceptions,
  with source files named and a check quiz that explains each
  answer. 1 new source record (2118 total), opened and verified
  live.

- Agent checkpoint pattern extended — a connected tool returning an
  interactive view with its result: shown in the conversation for a
  one-off check or kept in a side panel across later turns instead of
  flattening a chart, diagram, dashboard, or form into text, with
  plain text kept for tools without such a view; the view as an
  editable prefilled confirmation of exact parameters before a
  consequential step, reserved for irreversible or high-impact steps;
  origin labelling distinct from host confirmation surfaces, no
  secrets entered into a returned view, a structured text fallback,
  and a first screen judgeable at a glance. 1 new source record
  (2117 total), opened and verified live.

- Row extensions: In-app browser, Smart garden and plant care, and
  Delivery slot picker — completing roadmap actions 823, 824, and 825.
  Three new improvement actions added — 830 Simplified view extension,
  831 Insurance claim submission extension, and 832 Government citizen
  services portal extension — the three thinnest pattern rows without
  an open action. Coverage matrix updated to match reality (572
  pattern rows, Full 584, Gap 64), listing the health insights and
  longevity summary row in Full. 3 new source records (2116 total);
  the three guides behind the new actions were opened and verified
  live.

- Accessibility preferences pattern extended — a pointer
  indicator as its own opt-in setting for people who lose the
  pointer on a large or high-resolution screen: switched on in
  accessibility settings, then called up or dismissed with one
  stated keyboard shortcut so it appears only when needed,
  distinct from the pointer and from hover highlight, visible
  without relying on colour alone, with a plain statement when
  the setting is still rolling out and may not yet appear.
  Source already recorded (2113 total), opened and verified
  live; the pointer-indicator aspect was not yet covered.
  Research: December browser workspace and live-caption source
  items already recorded; component-library items below the bar.

- Chat and messaging pattern extended — a two-state message
  composer: at rest the attachment, sticker, camera, and voice
  shortcuts sit with the text field in one bar, and once typing
  starts they move to a row below while the text field takes the
  full width, so long messages are written and reviewed across
  the widest line instead of a narrow column. The field grows to
  a stated cap of visible lines before scrolling inside itself,
  the send control stays in one place in both states, shortcuts
  move only on the first typed character, and clearing the text
  restores the resting bar with draft and attachments intact.
  1 new source record (2113 total), opened and verified live.
  Research: December smart-home cover controls and shared chat
  themes already covered; travel-booking items below the bar.

- Weather app interface pattern extended — a personal weather
  history presented as weather actually experienced across every
  place visited, not one saved place's archive: records, totals,
  streaks, and trends for temperature extremes, precipitation,
  wind, ultraviolet index, and air quality, each figure carrying
  its place and date, with the covered span and gaps stated. The
  same summary as a home- or lock-screen widget, a year-in-review
  previewed and chosen before sharing, opt-in keeping with pause,
  export, and delete controls that leave saved places and alert
  choices intact, and paid older-history backfill labelled beside
  its control with how far back it reaches. 1 new source record
  (2112 total), opened and verified live. Research: December
  password-manager and e-book reader items already covered or
  below the bar.

- Note-taking app pattern extended — a live preview editor for
  notes kept as plain marked-up text: the note reads formatted
  while written, markup symbols show only at the cursor, one
  control reveals the note exactly as written, and a side-by-side
  choice on wide screens scrolls both forms together. Tables edit
  as a grid (Tab and arrow keys between cells, rows and columns
  added, moved, aligned, or deleted from a menu or dragged grips),
  callouts, formulae, footnotes, and diagrams draw in place with
  their source beside them while edited, blocks drag by a handle
  with a heading carrying its whole section, note properties are
  a typed form, a table of contents sits beside the note or in a
  sheet, and a merge conflict shows each version with its own
  keep control. 1 new source record (2111 total), opened and
  verified live. Research: December file-manager and streaming-
  player items already covered or below the bar.

- Standards outlook: experimental swipe-opened panels noted — a
  marked container and panel let a drawer, side menu, bottom sheet,
  or pull-down shade open by swipe in markup and styles alone,
  snapping fully open or closed; the panel stays inactive without a
  paired trigger button, so a swipe is never the only route in, the
  closed panel is inert to keyboard focus, opening it makes the
  page behind inert, and a backdrop takes the dismissing click.
  Flag-and-trial only in one engine family so far, so the scripted
  or plain-button drawer stays the working route and edge swipes
  are reserved for installed web apps, away from the system back
  and forward gestures. 1 new source record (2110 total), opened
  and verified live. Research: December web-platform, component,
  and accessibility items otherwise already recorded, single-
  organisation, or below the bar.

- Mobile banking app pattern extended — a home screen that can be
  personalised like a phone home screen (background colour, icon
  style, widgets, a dock of the features used most) never hides the
  essentials: balance, fraud or security notices, card freeze, and
  the support route stay reachable whatever is rearranged, and a
  feature library adds services to the home screen, removes rarely
  used ones, and restores them at any time, with removing a shortcut
  never removing the service itself; one payment contact can hold
  several payment methods for the same person, with the method
  chosen at transaction time and named on the confirmation screen;
  statements and certificates download as documents without a
  branch visit, any charge stated before download; and savings
  discovery starts from a few plain questions, then compares the
  suitable products side by side in everyday language.
  1 new source record (2109 total), opened and verified live.
  Research: December video-meeting and photo-editing items already
  covered or below the bar.

- Spatial interfaces trend extended — display glasses mirror phone
  alerts into one lens only by explicit opt-in, off by default and
  labelled as a trial, with enabling split between the companion app
  and the phone system's own notification-sharing switch, each alert
  brief and clearing on its own while the phone stays the place to
  read and reply in full; walking directions use two depths, a single
  directional arrow in view while walking and the full route map only
  on a deliberate look down, with availability named by place rather
  than failing silently at a border; web apps can be added by address
  without a developer mode, with the trust boundary stated beside the
  entry field — not reviewed, no camera or microphone access, widgets
  labelled with their source address; and a listed update is not a
  delivered one, so features switching on account by account carry
  their early-access, country, language, and age limits in place with
  a plain not-yet-on-this-account state instead of a missing menu.
  1 new source record (2108 total), opened and verified live.
  Research: December vehicle-charging and robot-vacuum items already
  covered or below the bar.

- Weather app interface pattern extended — where more than one
  forecast source is offered, the source behind the figures on
  screen is named and can be chosen per place, with a comparison
  view stepped through source by source showing on a map where
  each source is strongest, how far ahead it forecasts, and which
  details it supplies; any usage limit is stated beside the choice
  (one source unlimited while alternatives share a monthly
  allowance) with what happens at the limit, rather than a silent
  fallback, and a paid tier lifting the limit is stated beside the
  control. Minute-by-minute rain for the next hour states that it
  depends on the chosen source, stays on the timeline anchored at
  now, and marks where the minute view ends; radar step size and
  span follow source and tier and are stated beside the radar.
  1 new source record (2107 total), opened and verified live.
  Research: December food-delivery and transit items already
  covered or below the bar.

- Media chapters pattern extended — chapters to skip can be chosen
  before playback from the chapter list on the episode page as well
  as during playback, with each skipped chapter marked in words in
  the list and on the seek bar rather than removed, so the full map
  stays visible and a skip can be undone in one action; whether a
  skip applies to one episode or carries to later episodes of the
  same show under the same chapter title is stated, with carry-over
  switchable off per show; stepping over a skipped chapter carries
  a brief optional sound that can be turned off, elapsed and
  remaining times state whether skipped chapters count toward them,
  scrubbing snaps to chapter starts and glides past skipped chapters
  with a distinct tick at each boundary, the same list and choices
  stay reachable on wrist and car surfaces and offline in downloads,
  and a paid gate is stated beside the control. 1 new source record
  (2106 total), opened and verified live. Research: December
  document-editor and checkout items already covered or below the
  bar.

- Health insights and longevity summary pattern added — a daily
  summary updates across heart, sleep, readiness, fitness, vitals, and
  cycle data with trends stated against the person's own usual range,
  ordering follows time of day and recent change with the reason shown,
  and recommendations sit beside the data that prompted them; the long
  term gets its own view across heart, sleep, mental wellbeing,
  movement, metabolic health, hearing, and nutrition, with a glanceable
  composite figure whose raising and lowering inputs are each one tap
  away, optional laboratory data, named sources with last-sync times,
  and a plain statement that the figure is not a diagnosis; at-home
  camera assessments state on-device processing with no video kept
  before starting. 1 new source record (2105 total), opened and
  verified live. Research: December travel itinerary items already
  recorded; component releases already covered or below the bar.

- Calendar and scheduling pattern extended — a temporary display zone
  previews the whole grid in another zone without changing the primary
  zone, notifications, or how availability appears to others; switching
  happens from the zone column header by searching any zone or selecting
  a configured secondary or tertiary label, a newly chosen zone fills an
  open secondary or tertiary slot for reuse and can be removed from the
  same header, the active display zone stays highlighted beside the grid
  with a reset control, views without zone columns carry a banner naming
  it with a return control labelled by the primary zone, and the
  temporary zone persists across navigation within the calendar but
  resets when the tab closes or reloads. 1 new source record (2104
  total), opened and verified live. Research: December television
  streaming and accessibility items already covered or below the bar.

- Smart home security camera pattern extended — where a camera joins a
  second home platform only in part, the split is stated before pairing
  and kept visible: live view, two-way talk, motion alerts, and
  motion-triggered automations in the host app, recordings, clip
  timeline, and advanced detection in the maker's app; eligibility is
  named by power source where only permanently powered cameras qualify;
  what a home hub adds is stated against local live view alone; and
  each camera is paired individually from the maker's app, choosing the
  camera rather than an already linked bridge. 1 new source record
  (2103 total), opened and verified live. Research: December appliance
  display and 3D map items already covered or below the bar.

- Kiosk layout extended — records made while offline are queued and
  retried rather than deleted on a failed sync, with attachments
  uploading alongside the record and the queued-versus-synced state
  visible to the operator; a failed layout update keeps the last
  working layout on screen instead of going blank and only swaps
  once the new layout has loaded in full; every visible string,
  including option subtitles and helper text, follows the selected
  language; connected peripherals report connected, connecting, or
  not connected distinctly in settings. 1 new source record (2102
  total), opened and verified live. Research: December vehicle
  dashboard and e-reader items already recorded; payment terminal
  items below the bar.

- Television layout extended — a game overlay bar opens over the running
  game with live input lag, resolution, frame rate, high dynamic range,
  and variable refresh rate values, unsupported controls dimmed, an
  unsupported automatic option not listed, and governed controls dimmed
  with their governed value shown; a central optimiser identifies the
  game type, applies picture and motion settings, and shows or hides a
  centre aiming reticle with colour adjusted to on-screen conditions
  while manual colour, automatic-hide, and position controls remain;
  minimap zoom detects the minimap fixed location automatically and can
  still be moved with the directional pad and resized with select, with
  placement and support limits following the screen ratio and connected
  source. 1 new source record (2101 total), opened and verified live.
  Research: December mobile and email, calendar, and messaging items
  already recorded or below the bar.

- Desktop layout extended — a named tab workspace can be locked
  so its tabs stay hidden until the person authenticates, with no
  titles or previews while locked, a lock-now command, re-lock on
  sleep or after a short stated idle period, and the scope of one
  unlock stated; hovering or focusing a pinned or favourite tab
  previews what is new on that page with create actions and no tab
  switch, each preview switchable off on its own and run on the
  tab's existing signed-in session; each split pane carries its
  own toolbar with address, site information, and a layout menu
  for moving, adding, detaching, and toggling stacked or
  side-by-side arrangements, page colour on the toolbar can be
  turned off, and a saved split appears as one tile bearing each
  pane's icon. 1 new source record (2100 total), opened and
  verified live. Research: December wearable, spatial, and
  accessibility items already recorded or below the bar.

- Row extensions: Energy tariff comparison and switching, Gift option,
  and Booking deposit — completing roadmap actions 819, 820, and 822.
  Three new improvement actions added — 827 Museum audio guide
  extension, 828 Notification preferences extension, and 829 Split
  shipment display extension — the three thinnest pattern rows without
  an open action. Coverage matrix updated to match reality (571
  pattern rows, Full 583, Gap 64), listing the doorway entry reader
  and photo tone and mask editing rows in Full. 3 new source records
  (2099 total); the three guides behind the new actions were opened
  and verified live. Research: December platform items already
  recorded or held; held items (browser release in early stable since
  9 December, full stable 5 January 2027; next browser release
  scheduled 12 January 2027).

- Smart thermostat heating schedule row extended —
  a cumulative savings figure is labelled an estimate
  in place with its period and eligibility beside it
  (for example one thermostat running at least a
  year, in the regions served), the same figure in
  the climate view, the device controller, and
  favourites, and a plain reason where a household
  does not qualify; state changes the person did not
  make are notified with their cause — going offline
  when heating or cooling power is lost, and an
  automatic switch to the eco range when nobody is
  sensed at home, the reason also stated in the
  controller — and the notices can be switched off
  in settings. 1 new source record (2096 total),
  opened and verified live. Research: productivity
  and messaging results already recorded, niche, or
  below the bar.

- New pattern row: Photo tone and mask editing — drag
  each histogram region directly with the control
  named and its value in text, keeping named keyboard
  sliders for precise steps; build masks from a
  simulated light direction and the photo's contours
  with a toggleable overlay; copy edits as exact
  values or adapted to each destination photo's
  lighting and colour with a preview before applying;
  convert scanned film negatives to editable positives
  with trimming, straightening, and illumination
  correction as separate reversible steps; automatic
  corrections expose strength and a with-and-without
  preview. 1 new source record (2095 total), opened
  and verified live; early-access limits stated in
  place. Research: banking, camera, and maps results
  already recorded, niche, or below the bar.

- New pattern row: Doorway entry reader — pair local
  phone proximity with one broad pressure pad that
  answers a palm, a gloved hand, or an elbow, so
  entry never depends on a wearable or a precise tap
  on glass; ignore light brushes, show a charge arc
  filling with steady pressure, let pulling back
  cancel, and confirm with pulse, shape, and words
  together. Keep friction asymmetric: entry is one
  steady push or an opted-in hands-free pass, while
  cancelling an active pass needs a sustained hold.
  Keep the credential check local, state what is
  sensed and kept, and keep a permanent high-
  contrast manual code fallback on the same reader.
  Brush and charge thresholds are settings to
  validate with glove wearers and people with
  tremors. 1 new source record (2094 total), opened
  and verified live; the source is an unbuilt
  concept with hardware and live testing still to
  come, stated plainly. Research: December Baseline
  items and component-library releases already
  recorded or below the bar.

- Row extension: Live captions — where spoken
  content arrives as a nearby broadcast audio
  stream, joining needs no pairing first: scan a
  code, tap the device to a marker, or choose the
  stream from a quick-settings tile, with a
  notification when a local stream becomes
  available, the joined stream and how to leave it
  stated, and live captions and on-screen
  translation carried with the stream on the same
  surface. A phone may act as a personal
  transmitter, sending a voice spoken into it or
  a wired headset microphone to nearby hearing
  devices, earbuds, or phones for a one-to-one
  conversation in a noisy place, with a plain
  live indicator and one obvious stop control.
  Hearing-device controls such as volume stay
  reachable from the lock screen without
  unlocking, and compatible-hardware, rollout,
  and venue-adoption limits are stated plainly.
  1 new source record (2093 total), opened and
  verified live. Research: December tactile
  caption items already recorded; desktop window
  and voice-assistant results already covered,
  niche, or below the bar.

- Row extension: Search — where search spans the
  whole device, a query naming a setting may return
  the live control itself in the results, a switch,
  slider, or mute control that acts in place with its
  current value shown, rather than only a link into
  settings; actions on a connected second device
  appear only while the connection is live, with the
  target device named. One compact results list is
  preferred over a dashboard with a large preview
  pane where nearly every choice comes from the list,
  with file rows previewing without opening and
  stating last change, saved location, and creator,
  and quick factual answers labelled as answers.
  The surface anchors to the edge the person uses,
  and a gradual, one-language-first arrival or a
  second entry point still on the older search is
  stated in place. 1 new source record (2092 total),
  opened and verified live. Research: December
  web-platform items already recorded; component
  results single-organisation or niche sets covering
  already-catalogued components.

- Row extension: Saved-item collection — when a
  grouping concept is renamed across a library, as
  collections becoming tags, every existing group
  converts automatically under its same name and
  contents, the new name shows with its marker in a
  bar at the top of the library with an all-groups
  route, and the rename is explained on first sight
  rather than leaving people to think their
  groupings vanished. Where other devices still use
  the old name for the same groups, that is said in
  place and changes keep syncing both ways under
  either name; deleting a group never deletes the
  items inside it, and a favourited group stays
  first in the bar and first under recency sorting.
  1 new source record (2091 total), opened and
  verified live. Research: e-reader sync-on-sleep
  and wearable automatic bedtime already recorded;
  browser tab-group results niche or below the bar.

- Section extension: Automotive HMI — a passenger
  question about a place outside the vehicle may use
  gaze or head direction with the spoken words to
  resolve which building, sign, or landmark is meant
  while the vehicle moves; the result is named as a
  candidate with the next candidate offered when
  confidence is low, correction needs no repeated
  question, the exchange stays off the driver surface
  and out of driver audio, direction is captured only
  for the moment of the question with no look history
  kept, and an unreadable direction falls back to
  street, side of road, or a nearby named place. 1 new
  source record (2090 total), opened and verified
  live. Research: December web-platform items already
  recorded; component results niche or covering
  already-catalogued components.

- Row extension: Playback queue — on a television,
  press-and-hold on the remote select button over a
  title adds it to the queue and opening another title
  starts playback with the queued titles following;
  from the suggestions below the player the same
  press-and-hold offers play next or play last, and
  scrolling down during playback shows or clears the
  queue without stopping it. A session-only queue
  that ends when the app closes and does not carry to
  another device is stated at the point of adding,
  with saving to a named list as the separate route,
  and a free-versus-paid difference between device
  classes is stated beside the action. 1 new source
  record (2089 total), opened and verified live.
  Research: console custom backgrounds already
  recorded; keyboard dictation and television
  home-screen results niche or below the bar.

- Row extension: Calendar and scheduling — a repeating
  task beside the calendar may carry a checklist whose
  ticked subtasks reopen at each new occurrence only as
  an explicit opt-in under the recurrence rule, with one
  undo reversing completion and reopening together; a
  start time keeps a task out of the today view until
  its hour, a reminder may repeat at a chosen interval
  until the task is done, past occurrence completion
  days stay listed and correctable, and a workspace
  calendar is visible to all members while only the
  subscriber sees its address. 1 new source record
  (2088 total), opened and verified live. Research:
  in-vehicle redesign already recorded; file-manager
  results niche or below the bar.

- Row extension: Button — a button that takes the
  person to another place carries a real link
  destination, with target and relationship where they
  apply, while keeping the button look, so opening in a
  new tab, copying the link, and the list of links on
  the page work as for any link; a control that only
  acts in place must not wear a link destination it
  does not have. 1 new source record (2087 total),
  opened and verified live. Research: education,
  weather, and video-meeting results niche, already
  covered, or below the bar.

- Row extension: Sheet — a non-modal sheet or drawer
  closes on Escape only while focus is inside the panel;
  an Escape pressed elsewhere on the page leaves it open,
  and focus returns to the opener only when it was inside
  on closing, never pulling focus from work elsewhere.
  One Escape press closes only the innermost stacked
  layer (tooltip, picker, popover, or menu) and a further
  press closes the sheet; closing an inner layer must not
  bubble up as a close of the sheet around it. 1 new
  source record (2086 total), opened and verified live.
  Research: December web-platform items already recorded;
  other component and trend results single-organisation,
  niche, or already covered.

- Row extension: Checkbox — a rebuilt form control
  (checkbox, switch, radio group, one-time-code field,
  select, autocomplete, or date, time, or range picker)
  must behave in a form like a native control: its value
  is submitted under its name, a form reset restores its
  starting value, and a disabled fieldset disables it,
  with no hidden copy of the value beside it, since a
  copied value is submitted twice; the value returns
  after going back or reloading, a range submits its two
  ends under clear names, and the set is tested together
  across submit, reset, disabled fieldset, back, and
  reload. 1 new source record (2085 total), opened and
  verified live. Research: December web-platform items
  already recorded; other component and trend results
  single-organisation, niche, or already covered.

- Row extension: Travel itinerary view — still-considered
  stays, flights, and activities sit in a saved section
  beside the booked timeline without mixing the two states,
  where prices can be compared, booking can start when
  ready, or an item can be placed on a specific day, with
  personal plans, places, and notes in the same day view;
  travel time and distance between consecutive stops show
  on the timeline; a whole-trip map marks booked and saved
  stops as distinct pins with a filter between them, and a
  card row beneath it follows the timeline order, so moving
  through cards highlights each stop and details open
  without leaving the trip. 1 new source record (2084
  total), opened and verified live. Research: podcast
  chapter-skip and in-advertisement checkout results
  otherwise niche or below the bar.

- Row extension: Mobile banking app — connecting an external
  assistant is authorised inside the banking app, with
  reading account information and preparing payments chosen
  separately and the visible details stated; permissions and
  limits stay manageable in the app, every assistant
  activity is listed for review, and access can be withdrawn
  at any time; a prepared payment is only a request, so the
  person reviews the merchant and amount and approves each
  payment inside the app, and the assistant can never
  complete a payment on its own. 1 new source record (2083
  total), opened and verified live. Research: health-app
  redesign and notes-collaboration results otherwise already
  covered or below the bar.

- Row extension: Theme selection — a conversation theme (wallpaper and message-bubble colour together) asks its
  scope at apply time in plain words, everyone in the
  conversation or only the person choosing, with the
  preselected scope stated before confirming because a
  custom photo shared as wallpaper reaches every
  participant; a shared change posts a system note naming
  who changed it with a shortcut to change it again; any
  participant can keep or restore their own look alone
  without changing what others see; and the shared theme,
  custom image included, travels under the same end-to-end
  protection as the messages. 1 new source record (2082
  total), opened and verified live. Research: camera and
  maps results otherwise already covered or below the bar.

- Row extension: E-reader and reading app — sync on sleep as an
  opt-in only, off by default because it delays sleep and uses
  extra charge, running only with a saved wireless network in
  range and charge above a stated floor, with a skipped sync
  explained on next wake and sleep or wake never blocked on the
  network; interface typeface kept separate from the book
  typeface, with the scope of a font choice stated before it is
  applied; and side page-turn buttons that can flip with
  orientation in landscape so forward stays under the same hand,
  with the current mapping shown beside the setting. 1 new
  source record (2081 total), opened and verified live.
  Research: smart-home and browser results otherwise already
  covered or below the bar.

- Layout extension: watch — a sleep-detected quiet state entered
  on the signal that the wearer has fallen asleep rather than on a
  clock schedule alone (display dimmed or off, raise- or
  tilt-to-wake disabled, calls and notifications muted while
  alarms stay active, automatic exit on waking or dismissing an
  alarm, manual exit for a false detection, held items summarised
  on waking), distinct from a scheduled focus mode; plus the
  ambient always-on variant switching off entirely when the
  device is removed from the wrist. 1 new source record (2080
  total), opened and verified live. Research: spatial-headset
  and productivity results otherwise already covered or below
  the bar.

- Layout extension: automotive — the December 2026 in-vehicle
  redesign beta floats the media player and other controls over
  the edge-to-edge map instead of a separate permanent pane
  (dismissible in one gesture, never covering the next
  manoeuvre, speed, or warnings), keeps the voice assistant's
  listening waveform inside the navigation bar rather than
  overlaying the route, and holds back previewed glanceable
  widgets while their behaviour while driving is still being
  worked out — recorded as a driving-safety decision, with the
  hold-back stated plainly. 1 new source record (2079 total),
  opened and verified live. Research: December web-platform
  items already recorded; console and accessibility results
  otherwise already covered.

- Row extension: Live captions — captions offered as tactile
  text on a refreshable Braille display as a first-class output,
  with movement through captions at the person's own pace (next,
  previous, review earlier lines, jump back to the latest) without
  new captions forcing the display forward, one quick command to
  switch a shared display between screen reading and captions
  with the active stream stated and each stream's place kept, and
  speaker labels, non-speech sounds, and the audio-source choice
  carried into the tactile stream. 1 new source record (2078
  total), opened and verified live. Research: December
  web-platform and component-library items otherwise already
  recorded or below the bar.

- Row extension: Live captions — an explicit choice of what the
  captions listen to (system audio, microphone audio, or both),
  with the current source stated in words beside the caption area,
  source changes taking effect at once without stopping captions or
  clearing the transcript, the choice remembered for the next
  session, a plain listening indicator while the microphone is
  live, muted or blocked microphone states stated plainly instead
  of an empty caption area, and the source never widened without
  the person's explicit choice. 1 new source record (2077 total),
  opened and verified live. Research: December automotive,
  web-platform, and accessibility items otherwise already recorded
  or below the bar.

- Row extension: Smart home dashboard — cover controls that move
  through space (shutters, blinds, curtains, garage doors) use the
  device drawing itself as a tap-or-drag control with labelled open,
  stop, and close controls, separate position and slat-angle modes,
  a swipe past halfway to commit a two-state device, the reported
  position shown during motion with the requested target marked
  separately, slider semantics with the reported value spoken, and an
  unknown state in words on disconnect, jam, or missing position
  reports. 1 new source record (2076 total), opened and verified
  live. Research: December wearable, spatial, web-platform, and
  component-library items otherwise already recorded or below the
  bar.

- Row extensions: Link preview, Order receipt, and Accessibility
  preferences — completing roadmap actions 816, 817, and 818. Three
  new improvement actions added — 824 Smart garden and plant care
  extension, 825 Delivery slot picker extension, and 826 Price-drop
  alert extension — the three thinnest pattern rows without an open
  action. 3 new source records (2075 total); the three guides behind
  the new actions were opened and verified live. Research: December
  platform items already recorded or held; held items (browser release
  in early stable since 9 December, full stable 5 January 2027; next
  browser release scheduled 12 January 2027).

- Volunteer shift signup: new layout page in
  `layouts/volunteer-shift-signup.md` — open shifts browsed by time or
  by role with the role, meeting point, start and end time, and places
  left on every card, clearance requirements stated before signup, a
  request that stays a request until confirmed, signup without an
  account through one link, a waitlist when the last place goes,
  reminders and an urgent call-out, cancellation that reopens the
  place at once, swaps that keep capacity enforced, day-of check-in,
  and an approved hours log; coverage matrix updated (volunteer shift
  signup moves from Gap to Full; 569 pattern rows; Full 581; Gap 64).

- Row extension: Keyless shared-car pickup — completing roadmap action
  821, added and implemented in this run. Two further improvement
  actions added — 822 Booking deposit extension and 823 In-app browser
  extension; the three are the thinnest pattern rows without an open
  action. 3 new source records (2072 total); the three guides behind
  the new actions were opened and verified live. Research: no new
  substantive finding from the platform scan; held items (browser
  release in early stable since 9 December, full stable 5 January
  2027; next browser release scheduled 12 January 2027).

- Row extensions: Gym and fitness class booking, Cookie consent
  banner, and Order editing after placement — completing roadmap
  actions 813, 814, and 815. Three new improvement actions added — 818
  Accessibility preferences extension, 819 Energy tariff comparison
  and switching extension, and 820 Gift option extension — the three
  thinnest pattern rows without an open action. 3 new source records
  (2069 total); the three guides behind the new actions were opened
  and verified live. Research: December platform items already
  recorded or held; held items (browser release in early stable since
  9 December, full stable 5 January 2027; next browser release
  scheduled 12 January 2027).

- Row extensions: Broadcast emergency alert, Threaded message reply,
  and Expense claim submission — completing roadmap actions 810, 811,
  and 812. Three new improvement actions added — 815 Order editing
  after placement extension, 816 Link preview extension, and 817 Order
  receipt extension — the three thinnest pattern rows without an open
  action. 3 new source records (2066 total); the three guides behind
  the new actions were opened and verified live. Research: December
  platform items already recorded or held; held items (browser release
  in early stable since 9 December, full stable 5 January 2027; next
  browser release scheduled 12 January 2027).

- Standards outlook: December 2026 code-diff addition noted — a
  read-only diff view with unified and split layouts, review
  annotations, optional line-number buttons, folds, and
  collapsible file headers, with the narrow-screen unified
  fallback and the not-colour-alone stance. 1 new source record
  (2063 total), opened and verified live.

- Row extensions: Proctored exam, Verification-code entry, and
  In-conversation message search — completing roadmap actions 807,
  808, and 809. Three new improvement actions added — 812 Expense
  claim submission extension, 813 Gym and fitness class booking
  extension, and 814 Cookie consent banner extension — the three
  thinnest pattern rows without an open action. 3 new source records
  (2062 total); the three guides behind the new actions were opened
  and verified live. Research: December platform items already
  recorded or held; held items (browser release in early stable since
  9 December, full stable 5 January 2027; next browser release
  scheduled 12 January 2027).

- Standards outlook: December 2026 preview primitives noted — a
  filterable select with in-popup filter, clear control, and empty
  message; an always-visible listbox that does not submit with a
  form, so a select remains the form choice; and a password field
  whose show-and-hide toggle re-hides on submit and resets with
  the form. 1 new source record (2059 total), opened and verified
  live.

- Row extensions: Travel check-in, Tax filing and self-assessment, and
  Waitlist — completing roadmap actions 803, 804, and 805. Three new
  improvement actions added — 809 In-conversation message search
  extension, 810 Broadcast emergency alert extension, and 811 Threaded
  message reply extension — the three thinnest pattern rows without an
  open action. 3 new source records (2058 total); the three guides
  behind the new actions were opened and verified live. Research:
  December platform items already recorded or held; held items
  (browser release in early stable since 9 December, full stable 5
  January 2027; next browser release scheduled 12 January 2027).

- Standards outlook: 2026 single-engine addition for
  out-of-order streaming noted — a named placeholder sent
  first and its content later in the same response, with
  the inert-template risk, the parent-scope limit, and the
  script-or-in-order fallback stance. No new source record;
  the roundup behind the note was already recorded and was
  opened and verified live again.

- Row extension: Age verification gate — completing roadmap action
  806, added and implemented in this run. Two further improvement
  actions added — 807 Proctored exam extension and 808 Verification-
  code entry extension; the three are the thinnest pattern rows
  without an open action. 3 new source records (2055 total); the three
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the platform scan; held
  items (browser release in early stable since 9 December, full stable
  5 January 2027; next browser release scheduled 12 January 2027).

- Row extensions: Recurring donation, Donation at checkout, and Home-
  screen widget — completing roadmap actions 800, 801, and 802. Three
  new improvement actions added — 803 Travel check-in extension, 804
  Tax filing and self-assessment extension, and 805 Waitlist extension
  — the three thinnest pattern rows without an open action. 3 new
  source records (2052 total); the three guides behind the new actions
  were opened and verified live. Research: December platform items
  already recorded or held; held items (browser release in early
  stable since 9 December, full stable 5 January 2027; next browser
  release scheduled 12 January 2027).

- Standards outlook: 2026 single-engine additions for text
  scaling, edge spacing, and dialog scrolling noted — a
  text-scale page declaration following the reader's system
  text-size preference, container margin trimming at the
  edges, and overscroll containment on dialogs that do not
  themselves overflow, each with its fallback stance.
  1 new source record (2049 total), opened and verified
  live.

- Row extensions: Subscription plan change, Group scheduling poll, and
  Read receipt — completing roadmap actions 797, 798, and 799. Three
  new improvement actions added — 800 Recurring donation extension,
  801 Donation at checkout extension, and 802 Home-screen widget
  extension — the three thinnest pattern rows without an open action.
  3 new source records (2048 total); the three guides behind the new
  actions were opened and verified live. Research: December platform
  items already recorded or held; held items (browser release in early
  stable since 9 December, full stable 5 January 2027; next browser
  release scheduled 12 January 2027).

- Standards outlook: December 2026 style-reading
  corrections noted — computed list values return only
  the values actually written, and an import rule whose
  condition fails reports a null sheet, so theme and
  contrast code must handle both as normal outcomes.
  1 new source record (2045 total), opened and verified
  live.

- Row extensions: Follow, Expiring payment method replacement, and
  Limited-time offer countdown — completing roadmap actions 794, 795,
  and 796. Three new improvement actions added — 797 Subscription plan
  change extension, 798 Group scheduling poll extension, and 799 Read
  receipt extension — the three thinnest pattern rows without an open
  action. 3 new source records (2044 total); the three guides behind
  the new actions were opened and verified live. Research: December
  platform items already recorded or held; held items (browser release
  in early stable since 9 December, full stable 5 January 2027; next
  browser release scheduled 12 January 2027).

- Standards outlook: the 2026 cross-browser additions
  for scheme-aware images and animation events noted —
  `light-dark()` accepts images as well as colours, so
  a background swaps with the element's own colour
  scheme in one declaration, and `event.animation`
  identifies the exact animation that finished, so
  cleanup needs no search by name. No new source
  record (2041 total); the roundup behind the note was
  already recorded and was opened and verified live
  again.

- Row extensions: Paywall and upgrade prompt, Supervised usage limits,
  and Deep-link landing — completing roadmap actions 788, 789, and
  790. Three new improvement actions added — 794 Follow extension, 795
  Expiring payment method replacement extension, and 796 Limited-time
  offer countdown extension — the three thinnest pattern rows without
  an open action. 3 new source records (2041 total); the three guides
  behind the new actions were opened and verified live. Research:
  December platform items already recorded or held; held items
  (browser release in early stable since 9 December, full stable 5
  January 2027; next browser release scheduled 12 January 2027).

- Standards outlook: the December 2026 cross-browser
  completions for text fitting noted — font metric
  overrides keep a fallback font close to the line box
  of the font that replaces it, and
  `hyphenate-limit-chars` bounds where words may break,
  so text swaps and narrow columns move content less.
  No new source record (2038 total); the listing behind
  the note was already recorded and was opened and
  verified live again.

- Row extension: Sleep and rest data — completing roadmap action 791,
  added and implemented in this run. Two further improvement actions
  added — 792 Temporary home access code extension and 793 Mobile
  cheque deposit extension; the three are the thinnest pattern rows
  without an open action. 3 new source records (2038 total); the three
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the platform scan; held
  items (browser release in early stable since 9 December, full stable
  5 January 2027; next browser release scheduled 12 January 2027).

- Row extensions: Stored payment method label, Media chapters, and
  Progressive disclosure — completing roadmap actions 785, 786, and
  787. Three new improvement actions added — 788 Paywall and upgrade
  prompt extension, 789 Supervised usage limits extension, and 790
  Deep-link landing extension — the three thinnest pattern rows
  without an open action. No new source records (2035 total); the
  three guides behind the new actions were already recorded and were
  opened and verified live again. Research: the search service was
  unavailable this cycle; December platform items remain as already
  recorded or held; held items (browser release in early stable since
  9 December, full stable 5 January 2027; next browser release
  scheduled 12 January 2027).

- Standards outlook: the December 2026 cross-browser
  completion for close requests noted — `CloseWatcher`
  lets a modal, popover, or sidebar respond to the
  platform's own close request, with a visible close
  control, focus return, and one-layer-at-a-time
  unwinding kept in every case. 1 new source record
  (2035 total); the listing behind the note was opened
  and verified live.

- Row extensions: Background-task progress, Security incident notice,
  and Transaction dispute — completing roadmap actions 782, 783, and
  784. Three new improvement actions added — 785 Stored payment method
  label extension, 786 Media chapters extension, and 787 Progressive
  disclosure extension — the three thinnest pattern rows without an
  open action. 3 new source records (2034 total); the three guides
  behind the new actions were opened and verified live. Research:
  December platform items already recorded or held; held items
  (browser release in early stable since 9 December, full stable 5
  January 2027; next browser release scheduled 12 January 2027).

- Standards outlook: the 2026 additions for cascade fallback
  and wrapped rows noted — `revert-rule` lets a variant rule
  fall back to the base rule instead of repeating its value,
  and `flex-wrap: balance` evens wrapped flex rows so a tag
  or filter list leaves no orphan row, with the plain wrap
  declaration kept first as the fallback. No new source
  record (2031 total); the roundup behind the note was
  already recorded and was opened and verified live again.

- Row extensions: Call history, Conversation export, and Reading view
  — completing roadmap actions 779, 780, and 781. Three new
  improvement actions added — 782 Background-task progress extension,
  783 Security incident notice extension, and 784 Transaction dispute
  extension — the three thinnest pattern rows without an open action.
  3 new source records (2031 total); the three guides behind the new
  actions were opened and verified live. Research: December platform
  items already recorded or held; held items (browser release in early
  stable since 9 December, full stable 5 January 2027; next browser
  release scheduled 12 January 2027).

- Row extensions: Hotel room controls, Live broadcast chat overlay,
  and In-product help — completing roadmap actions 758, 759, and 760.
  Three new improvement actions added — 779 Call history extension,
  780 Conversation export extension, and 781 Reading view extension —
  the three thinnest pattern rows without an open action. 3 new source
  records (2028 total); the three guides behind the new actions were
  opened and verified live. Research: December platform items already
  recorded or held; held items (browser release in early stable since
  9 December, full stable 5 January 2027; next browser release
  scheduled 12 January 2027).

- Standards outlook: the 2026 single-engine addition for
  single-axis scroll containers noted — a wide table wrapper
  can scroll sideways only, so its header row sticks to the
  page while the first column sticks inside the wrapper, with
  the bounded both-axes version kept as the base and the
  upgrade guarded by a behaviour check. 1 new source record
  (2025 total); the report was opened and verified live.

- Standards outlook: the December 2026 single-engine change
  for animation smoothness noted — accelerated animations
  move onto a dedicated thread, covering motion paths,
  changed playback rates, additive composition, and
  out-of-range easing that previously could stutter, with
  no code change needed. 1 new source record (2024 total);
  the report was opened and verified live.

- Row extension: Preorder purchase — completing roadmap action 776,
  added and implemented in this run. Two further improvement actions
  added — 777 In-product feedback and problem report extension and 778
  Visa application extension; the three are the thinnest pattern rows
  without an open action. 3 new source records (2023 total); the three
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the platform scan; held
  items (browser release in early stable since 9 December, full stable
  5 January 2027; next browser release scheduled 12 January 2027).

- Standards outlook: the 2026 cross-browser completion for
  baseline alignment noted — an inline element now declares
  which of its baselines aligns with its parent's in every
  major engine, so mixed scripts, symbols, and drawn-text
  labels sit level without manual offsets. 1 new source
  record (2020 total); the announcement and its linked
  feature record were opened and verified live.

- Row extensions: Quote reply, Restore purchases, and Real-time
  departure board — completing roadmap actions 755, 756, and 757.
  Three new improvement actions added — 773 Deposit refund status
  extension, 774 Converted price display extension, and 775 Tree view
  extension — the three thinnest pattern rows without an open action.
  3 new source records (2019 total); the three guides behind the new
  actions were opened and verified live. Research: December platform
  items already recorded or held; held items (browser release in early
  stable since 9 December, full stable 5 January 2027; next browser
  release scheduled 12 January 2027).

- Component libraries: a styled component set reaching its 1.0 line
  (18 December 2026) noted — 798 components in 61 families, each
  drawn in eight styles from Default and Compact to Glass and
  Skeuomorphic, a loading state for every component, animated
  icons, interface sounds by use case, and free components beside
  a paid fuller set. 1 new source record (2016 total); the
  changelog was opened and verified live.

- Standards outlook: December 2026 single-engine addition noted —
  live controls inside drawn scenes (HTML-in-Canvas stable in
  Chrome 157): a real button or panel inside a canvas-drawn surface
  stays a live element, with drawable markup, geometry reporting so
  clicks and the focus ring track the drawn position in WebGL and
  WebGPU scenes, feature detection, and an ordinary HTML overlay as
  the fallback. 1 new source record (2015 total); the report was
  opened and verified live.

- Row extensions: Pinned message, Backup payment method, and Warranty
  claim — completing roadmap actions 752, 753, and 754. Three new
  improvement actions added — 770 Pass or ticket transfer extension,
  771 Payment failure recovery extension, and 772 Parking session
  payment extension — the three thinnest pattern rows without an open
  action. 3 new source records (2014 total); the three guides behind
  the new actions were opened and verified live. Research: December
  platform items already recorded or held; held items (browser release
  in early stable since 9 December, full stable 5 January 2027; next
  browser release scheduled 12 January 2027).

- Automotive layout: December 2026 in-vehicle redesign beta noted —
  light, dark, and automatic themes replacing a dark-only screen
  (automatic not yet following sunrise and sunset), a quick-settings
  panel opening from the status bar, an edge-to-edge map with a
  swipe-away dashboard card, phone state in the status bar, and a
  staged rollout by input type (touchscreen cars first, rotary-only
  and touchpad cars later, stable release in 2027), with the stance
  that theme is a readability control, quick settings finish in one
  glance, fixed warning zones stay above the full-screen map, and a
  layout proven on touch is not proven on a rotary dial. 1 new source
  record (2011 total), opened and verified live.

- Row extensions: Archive conversation, Timed cart-hold, and
  Recommendation feedback — completing roadmap actions 749, 750, and
  751. Three new improvement actions added — 767 Smartwatch fall
  detection and emergency SOS extension, 768 Product configurator
  extension, and 769 Indoor wayfinding extension — the three thinnest
  pattern rows without an open action. 3 new source records (2010
  total); the three guides behind the new actions were opened and
  verified live. Research: December platform items already recorded or
  held; held items (browser release in early stable since 9 December,
  full stable 5 January 2027; next browser release scheduled 12
  January 2027).

- Standards outlook: Declarative Web Push corrected to a two-engine
  feature — first shipped in Safari 18.4/18.5, with Firefox 162
  (8 December 2026) as the second engine and Chromium-based
  browsers not yet shipping it; the message itself carries the
  title, text, icon, and destination so the browser displays it
  without site script, while the service-worker route stays for
  Chromium-based browsers and richer notifications. 1 new source
  record (2007 total), opened and verified live.

- Row extensions: Back-in-stock alert request, Seat selection, and
  Guided route navigation — completing roadmap actions 745, 747, and
  748. Three new improvement actions added — 764 Typing indicator
  extension, 765 Promo-code entry extension, and 766 Recurring
  appointment series extension — the three thinnest pattern rows
  without an open action. 3 new source records (2006 total); the three
  guides behind the new actions were opened and verified live.
  Research: December platform items already recorded or held; held
  items (browser release in early stable since 9 December, full stable
  5 January 2027; next browser release scheduled 12 January 2027).

- Row extension: Message edit and delete — completing roadmap action
  761, added and implemented in this run. Two further improvement
  actions added — 762 Back to top extension and 763 Receipt capture
  extension; the three are the thinnest pattern rows without an open
  action. 3 new source records (2003 total); the three guides behind
  the new actions were opened and verified live. Research: no new
  substantive finding from the platform scan; held items (browser
  release in early stable since 9 December, full stable 5 January
  2027; next browser release scheduled 12 January 2027).

- Standards outlook: text-detail additions shipped in one engine
  family in December 2026 — `wrap-inside: avoid` keeps a short
  phrase together without the overflow risk of a no-wrap rule,
  `white-space-trim` drops formatting whitespace beside inline
  elements, `::marker` accepts `content` so checklist ticks keep
  real list semantics, and `justify-self: center` centres an
  ordinary block without consuming its inline margins; treat all
  four as enhancements older engines may ignore. Source record
  updated in resources/sources.json (2000 total), opened and
  verified live.

- Standards outlook: element-scoped view transitions, shipped in
  one engine family in 2026 — a transition can cover one element's
  subtree instead of the whole document, so a card, panel, or
  gallery frame animates its own change while the rest of the page
  stays usable, and separate subtrees can transition at the same
  time; keep the state change complete without the motion.
  1 new source record (2000 total), opened and verified live.

- Row extensions: Signed-in device management, Missed call, and QR
  sign-in — completing roadmap actions 742, 743, and 744. Three new
  improvement actions added — 758 Hotel room controls extension, 759
  Live broadcast chat overlay extension, and 760 In-product help
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1999 total); the three guides behind the new
  actions were opened and verified live. Research: December platform
  items already recorded; held items (browser release in early stable
  since 9 December, full stable 5 January 2027; next browser release
  scheduled 12 January 2027).

- Standards outlook: gap decorations, shipped in one engine family
  in 2026 — dividers can be painted into grid, flex, and multi-column
  gaps with `column-rule`, `row-rule`, and the `rule` shorthand,
  varying by gap and showing only between adjacent items where an
  incomplete row should gain no stray line; treat the line as purely
  visual, since engines without support render the same layout with
  no divider. 1 new source record (1996 total), opened and verified
  live.

- Standards outlook: cross-browser date and time handling,
  completed in December 2026 — a calendar day, an exact moment, and
  a wall-clock time in a place are now separate immutable types in
  every major engine, so a picked day no longer shifts with the
  reader's time zone and rescheduling across a clock change can
  state same wall-clock time versus exactly 24 hours later. 1 new
  source record (1995 total), opened and verified live.

- Standards outlook: a browser-sent privacy signal, shipped in
  one engine family in December 2026 — the `Sec-GPC` header states
  that the person does not consent to their personal information
  being sold or shared; honour it before any consent banner, do not
  re-ask the same question, show the honoured state where privacy
  choices are reviewed, and never treat the signal's absence as
  consent. Source record updated in resources/sources.json
  (1994 total), opened and verified live.

- Row extensions: Search results, Usage allowance, and Household
  member management — completing roadmap actions 739, 740, and 741.
  Three new improvement actions added — 755 Quote reply extension, 756
  Restore purchases extension, and 757 Real-time departure board
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1994 total); the three guides behind the new
  actions were opened and verified live. Research: December platform
  items already recorded; held items (browser release in early stable
  since 9 December, full stable 5 January 2027; next browser release
  scheduled 12 January 2027).

- Standards outlook: stylesheet logic and corner shapes, shipped
  in one engine in December 2026 — custom functions name a repeated
  value formula once, a conditional value tests the element's own
  variant property inside the declaration, typed attribute values
  carry per-item colours and lengths in markup with a stated
  fallback, a list pick can be shared by name, and corners gain
  shapes beyond round; declare a plain fallback first and guard
  the enhancement with a feature query. 1 new source record (1991
  total), opened and verified live.

- Row extensions: Picture-in-picture, Delivery reschedule, and Recipe
  serving scaling — completing roadmap actions 736, 737, and 738.
  Three new improvement actions added — 752 Pinned message extension,
  753 Backup payment method extension, and 754 Warranty claim
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1990 total); the three guides behind the new
  actions were opened and verified live. Research: December platform
  items already recorded; a global privacy control header newly
  shipped in one engine family noted for a focused standards entry;
  held items (browser release in early stable since 9 December, full
  stable 5 January 2027; next browser release scheduled 12 January
  2027).

- Standards outlook: the `:navigation-source` pseudo-class, shipped
  in one engine family in December 2026 — the element that started a
  cross-document navigation, such as the clicked card in a catalogue
  grid, can carry the shared transition name pairing it with its
  counterpart on the destination page without a script recording the
  choice; treat it as an enhancement only, since unsupported engines
  fall back to a standard crossfade and the return trip needs its own
  logic to pick the right card. 1 new source record (1987 total),
  opened and verified live.

- Standards outlook: scroll-state container queries, complete in one
  engine family since January 2026 — descendants restyle from stuck,
  snapped, scrollable, and last-scrolled state the browser already
  tracks, so a sticky header gains its edge once pinned and a snapped
  card reads at full strength without a scroll listener; keep the base
  version readable without the query, guard it with a feature query,
  and never hide a header that contains keyboard focus. 1 new source
  record (1986 total), opened and verified live.

- Standards outlook: sanitising insertion methods, shipped in one
  engine in November 2026 — markup inserted from elsewhere is parsed
  and stripped of unsafe elements and attributes by default, so
  comments, imported fragments, and pasted rich text no longer need
  unsanitised insertion; feature-detect, keep the existing sanitiser
  as the fallback, and test that allowed formatting survives while
  scripts and event handlers are removed. 1 new source record (1985
  total), opened and verified live.

- Row extensions: Subscribe-and-save purchase option, Shared expense
  splitting, and Scheduled action — completing roadmap actions 733,
  734, and 735. Three new improvement actions added — 749 Archive
  conversation extension, 750 Timed cart-hold extension, and 751
  Recommendation feedback extension — the three thinnest pattern rows
  without an open action. 3 new source records (1984 total); the three
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the platform scan; held
  items (browser release in early stable since 9 December, full stable
  5 January 2027; next browser release scheduled 12 January 2027).

- Standards outlook: scoped custom element registries, complete
  across the major engines since October 2026 — a separate registry
  per embedded component set lets two sets that use the same tag name
  coexist, so independently versioned sets and migrations no longer
  force a rename or a single shared version; keep one registry per
  set, document which set owns each subtree, and keep readable
  fallback content for older engines. 1 new source record (1981
  total), opened and verified live.

- Row extension: Parking fine payment and appeal — completing roadmap
  action 746, added and implemented in this run. Two further
  improvement actions added — 747 Seat selection extension and 748
  Guided route navigation extension; the three are the thinnest
  pattern rows without an open action. 3 new source records (1980
  total); the three guides behind the new actions were opened and
  verified live. Research: no new substantive finding from the
  platform scan; held items (browser release in early stable since 9
  December, full stable 5 January 2027; next browser release scheduled
  12 January 2027).

- Standards outlook: the `autocorrect` attribute, complete across
  the major engines since September 2026 — leave correction on for
  prose fields, set it off where the exact characters are the value
  (reference codes, usernames, email addresses, identifiers), pair
  it with the matching keyboard hints, and show the entered value
  exactly before anything consequential is submitted. 1 new source
  record (1977 total), opened and verified live.

- Standards outlook: heading offset and heading pseudo-classes —
  `headingoffset` and `headingreset` let a reused component fit the
  document outline without a heading-level property at every call
  site, and `:heading` / `:heading()` match headings by level;
  single-engine so far, so correct levels stay authored per placement
  and the offset is an enhancement only. December 2026 source record
  extended; no new source records.

- Row extensions: Password strength meter, Return label and drop-off,
  and Subscription billing-date change — completing roadmap actions
  729, 730, and 732. Three new improvement actions added — 743 Missed
  call extension, 744 QR sign-in extension, and 745 Back-in-stock
  alert request extension — the three thinnest pattern rows without an
  open action. 3 new source records (1976 total); the three guides
  behind the new actions were opened and verified live. Research: no
  new substantive finding from the platform scan; held items (browser
  release in early stable since 9 December, full stable 5 January
  2027; next browser release scheduled 12 January 2027).

- Row extensions: Trigger-character suggestion menu, Live location
  sharing, and Transit card top-up — completing roadmap actions 726,
  727, and 728. Three new improvement actions added — 740 Usage
  allowance extension, 741 Household member management extension, and
  742 Signed-in device management extension — the three thinnest
  pattern rows without an open action. 3 new source records (1973
  total); the three guides behind the new actions were opened and
  verified live. Research: no new substantive finding from the
  platform scan; held items (browser release in early stable since 9
  December, full stable 5 January 2027; next browser release scheduled
  12 January 2027).

- Standards outlook: tooltip hints and keyboard viewport behaviour
  (`popover="hint"` and the `interactive-widget` viewport key,
  Safari 27.3, 14 December 2026) — a hint closes other hints only,
  so a tooltip no longer dismisses the menu it explains, and
  `resizes-content` keeps a bottom-pinned composer above the
  on-screen keyboard. 1 new source record (1970 total), opened and
  verified live.

- Standards outlook: first-paint control with `blocking="render"`
  and `<link rel="expect">` now complete across the major engines
  (Firefox 162, 8 December 2026), with guidance on reserving
  render-blocking for critical theme and layout resources and
  testing the slow-network blank-page trade-off. 1 new source
  record (1969 total), opened and verified live.

- Dark mode design: browser-adapted dark rendering for light-only
  pages (Safari 27.3, 14 December 2026) — declare `color-scheme` up
  front, ship a real dark token set to keep control, reserve
  `light only` for exact-colour surfaces, and test the adapted
  rendering by eye since automated checks still read the authored
  light colours. 1 new source record (1968 total), opened and
  verified live.

- Row extensions: Activity feed, Return and exchange request, and
  Shared resource booking — completing roadmap actions 723, 724, and
  725. Three new improvement actions added — 737 Delivery reschedule
  extension, 738 Recipe serving scaling extension, and 739 Search
  results extension — the three thinnest pattern rows without an open
  action. 3 new source records (1967 total); the three guides behind
  the new actions were opened and verified live. Research: no new
  substantive finding from the platform scan; held items (browser
  release in early stable since 9 December, full stable 5 January
  2027; next browser release scheduled 12 January 2027).

- Patterns catalogue: accordion disclosure now covers keeping
  collapsed panel text findable — native disclosure or
  `hidden="until-found"` so in-page search and fragment links
  reveal the section, expanded-state synchronisation on reveal,
  and an expand fallback where support is absent. 2 new source
  records (1964 total), opened and verified live.

- Standards outlook: dialog dismissal with `closedby` now complete
  across the major engines (Safari 27.3, 14 December 2026, after
  Chrome 134 and Firefox 141), with guidance on choosing `any`,
  `closerequest`, or `none`. 1 new source record (1962 total),
  opened and verified live.

- Row extensions: Described media, Saved reply, and Contactless
  payment confirmation — completing roadmap actions 720, 721, and 722.
  Three new improvement actions added — 734 Shared expense splitting
  extension, 735 Scheduled action extension, and 736 Picture-in-
  picture extension — the three thinnest pattern rows without an open
  action. 3 new source records (1961 total); the three guides behind
  the new actions were opened and verified live. Research: no new
  substantive finding from the platform scan; held items (browser
  release in early stable since 9 December, full stable 5 January
  2027; next browser release scheduled 12 January 2027).

- Row extension: E-reader and reading app — completing roadmap action
  731, added and implemented in this run. Two further improvement
  actions added — 732 Subscription billing-date change extension and
  733 Subscribe-and-save purchase option extension; the three are the
  thinnest pattern rows without an open action. 3 new source records
  (1958 total); the three guides behind the new actions were opened
  and verified live. Research: no new substantive finding from the
  platform scan; held items (browser release in early stable since 9
  December, full stable 5 January 2027; next browser release scheduled
  12 January 2027).

- Row extensions: Swipe-to-reveal actions, Offline-first sync, and
  Travel document checklist — completing roadmap actions 717, 718, and
  719. Three new improvement actions added — 728 Transit card top-up
  extension, 729 Password strength meter extension, and 730 Return
  label and drop-off extension — the three thinnest pattern rows
  without an open action. 3 new source records (1955 total); the three
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (browser release in early stable since 9 December, full
  stable 5 January 2027; next browser release scheduled 12 January
  2027).

- Row extensions: In-store availability check, Workspace switcher, and
  Cross-border transfer cost disclosure — completing roadmap actions 713,
  714, and 715. Three new improvement actions added — 725 Shared resource
  booking extension, 726 Trigger-character suggestion menu extension, and
  727 Live location sharing extension — the three thinnest pattern rows
  without an open action. 3 new source records (1952 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan; held
  items (Chrome 160 early stable 9 December, full stable 5 January 2027;
  Firefox 163 scheduled 12 January 2027).

- Row extensions: Content reporting and blocking, World clock, and
  Language and locale selection — completing roadmap actions 710, 711,
  and 712. Three new improvement actions added — 722 Contactless
  payment confirmation extension, 723 Activity feed extension, and 724
  Return and exchange request extension — the three thinnest pattern
  rows without an open action. 3 new source records (1949 total); the
  three pattern guides behind the new actions were opened and verified
  live. Research: no new substantive finding from the design-system,
  platform, or trend scans; held items (Chrome 160 early stable 9
  December, full stable 5 January 2027; Firefox 163 scheduled 12
  January 2027).

- Row extensions: Shared cart, Stored payment method expiry warning,
  and Verified account badge — completing roadmap actions 707, 708,
  and 709. Three new improvement actions added — 719 Travel document
  checklist extension, 720 Described media extension, and 721 Saved
  reply extension — the three thinnest pattern rows without an open
  action. 3 new source records (1946 total); the three pattern guides
  behind the new actions were opened and verified live. Research: no
  new substantive finding from the design-system scan; held items
  (Chrome 160 early stable 9 December, full stable 5 January 2027;
  Firefox 163 scheduled 12 January 2027).

- Row extension: App lock — completing roadmap action 716, added and
  implemented in this run. Two further improvement actions added — 717
  Swipe-to-reveal actions extension and 718 Offline-first sync
  extension; the three are the thinnest pattern rows without an open
  action. 3 new source records (1943 total); the three pattern guides
  behind the new actions were checked through search extracts, as
  direct page fetches timed out. Research: no new substantive finding
  from the trend scan; held items (Chrome 160 in early stable since 9
  December, full stable 5 January 2027; Firefox 163 scheduled 12
  January 2027).

- Row extensions: Command palette, Screenshot markup, and Message
  reaction — completing roadmap actions 704, 705, and 706. Three new
  improvement actions added — 713 In-store availability check
  extension, 714 Workspace switcher extension, and 715 Cross-border
  transfer cost disclosure extension — the three thinnest pattern rows
  without an open action. 3 new source records (1940 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Undo send, Sleep timer, and Group chat
  administration — completing roadmap actions 700, 702, and 703. Three
  new improvement actions added — 710 Content reporting and blocking
  extension, 711 World clock extension, and 712 Language and locale
  selection extension — the three thinnest pattern rows without an
  open action. 3 new source records (1937 total); the three pattern
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Location selection, Loyalty tier progress, and
  Playback queue — completing roadmap actions 697, 698, and 699. Three
  new improvement actions added — 707 Shared cart extension, 708
  Stored payment method expiry warning extension, and 709 Verified
  account badge extension — the three thinnest pattern rows without an
  open action. 3 new source records (1934 total); the three pattern
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Route planning, Recording consent, and Share link —
  completing roadmap actions 694, 695, and 696. Three new improvement
  actions added — 704 Command palette extension, 705 Screenshot markup
  extension, and 706 Message reaction extension — the three thinnest
  pattern rows without an open action. 3 new source records (1931
  total); the three pattern guides behind the new actions were opened
  and verified live. Research: no new substantive finding from the
  design-system scan; held items (Chrome 160 early stable 9 December,
  full stable 5 January 2027; Firefox 163 scheduled 12 January 2027).

- Row extension: Turn-by-turn guidance — completing roadmap action
  701, added and implemented in this run. Two further improvement
  actions added — 702 Sleep timer extension and 703 Group chat
  administration extension; the three are the thinnest pattern rows
  without an open action. 3 new source records (1928 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the trend scan; held items
  (Chrome 160 in early stable since 9 December, full stable 5 January
  2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Virtual background in video calls, Neuro-inclusive
  design, and Poll — completing roadmap actions 691, 692, and 693.
  Three new improvement actions added — 698 Loyalty tier progress
  extension, 699 Playback queue extension, and 700 Undo send extension
  — the three thinnest pattern rows without an open action. 3 new
  source records (1925 total); the three pattern guides behind the new
  actions were opened and verified. Research: no new substantive
  finding from the design-system scan; held items (Chrome 160 early
  stable 9 December, full stable 5 January 2027; Firefox 163 scheduled
  12 January 2027).

- Row extensions: Profile and account menu, Master-detail, and Shared
  bike and scooter rental — completing roadmap actions 688, 689, and
  690. Three new improvement actions added — 695 Recording consent
  extension, 696 Share link extension, and 697 Location selection
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1922 total); the three pattern guides behind
  the new actions were opened and verified. Research: no new
  substantive finding from the design-system scan; held items (Chrome
  160 early stable 9 December, full stable 5 January 2027; Firefox 163
  scheduled 12 January 2027).

- Trends: recorded the December 2026 cross-browser completions
  for anchor positioning and `background-clip: border-area`
  (completed by the 8 December 2026 browser release), so anchored
  overlays and gradient borders no longer need a positioning
  script or an extra element. 1 new source record (1919 total).

- Resources: added a native cross-platform toolkit entry for the
  3.4.0 stable line (12 December 2026) — first stable dark mode on
  Windows, improved Wayland support, pinned and multi-row docking
  tabs, ribbon keyboard navigation, code-editor minimap, and improved
  accessibility support. 1 new source record (1918 total).

- Row extensions: Saved address selection, Pickup point selection, and
  Commercial content disclosure — completing roadmap actions 684, 685,
  and 687. Three new improvement actions added — 692 Neuro-inclusive
  design extension, 693 Poll extension, and 694 Route planning
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1917 total); the three pattern guides behind
  the new actions were opened and verified live. Research: no new
  substantive finding from the design-system scan; held items (Chrome
  160 early stable 9 December, full stable 5 January 2027; Firefox 163
  scheduled 12 January 2027).

- Row extensions: Version history and restore, Reorder past order, and
  Translated content — completing roadmap actions 681, 682, and 683.
  Three new improvement actions added — 689 Master-detail extension,
  690 Shared bike and scooter rental extension, and 691 Virtual
  background in video calls extension — the three thinnest pattern
  rows without an open action. 3 new source records (1914 total); the
  three pattern guides behind the new actions were opened and verified
  live. Research: no new substantive finding from the design-system
  scan; held items (Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extension: Habit streak — completing roadmap action 686, added
  and implemented in this run. Two further improvement actions added —
  687 Commercial content disclosure extension and 688 Profile and
  account menu extension; the three are the thinnest pattern rows
  without an open action. 3 new source records (1911 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Scrolling tab bar, Shared item access, and Text-
  selection action menu — completing roadmap actions 678, 679, and
  680. Three new improvement actions added — 683 Translated content
  extension, 684 Saved address selection extension, and 685 Pickup
  point selection extension — the three thinnest pattern rows without
  an open action. 3 new source records (1908 total); the three pattern
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Page not found, Public library borrowing, and
  External-link departure — completing roadmap actions 675, 676, and
  677. Actions 675 and 676 complete the extensions left unwritten by
  the previous cycle; their guides were recorded as source records
  when the actions were written. Three new improvement actions added —
  680 Text-selection action menu extension, 681 Version history and
  restore extension, and 682 Reorder past order extension — the three
  thinnest pattern rows without an open action. 3 new source records
  (1905 total); the three pattern guides behind the new actions were
  opened and verified live. Research: no new substantive finding from
  the design-system scan; held items (Drupal 12.0.0 confirmed
  released, recorded by the light cycle and published by this cycle's
  push; Drupal 11.5.0 released 10 December and recorded; Drupal 10 end
  of life 9 December 2026; Chrome 160 early stable 9 December, full
  stable 5 January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Trial-end reminder, View switcher, and Aggregate
  rating display — completing roadmap actions 672, 673, and 674. Three
  new improvement actions added — 677 External-link departure
  extension, 678 Scrolling tab bar extension, and 679 Shared item
  access extension — the three thinnest pattern rows without an open
  action. 3 new source records (1902 total); the three pattern guides
  behind the new actions were opened and verified live. Research: no
  new substantive finding from the design-system scan; held items
  (Drupal 12.0.0 confirmed released, recorded by the light cycle and
  published by this cycle's push; Drupal 11.5.0 released 10 December
  and recorded; Drupal 10 end of life 9 December 2026; Chrome 160
  early stable 9 December, full stable 5 January 2027; Firefox 163
  scheduled 12 January 2027).

- New source record: Drupal 12.0.0 (released 11 December 2026,
  confirmed by the package source, which lists 12.0.0 published at
  08:33 UTC) — a major release requiring PHP 8.5 or later, removing
  eleven core modules and three core themes, and dropping all upgrade
  paths below 11.3.0; security support runs until early December
  2030, and security support for 11.3.x and 10.6.x ends with this
  release. 1 new source record (1899 total). Research: the December
  trend roundups repeat recorded material (calm interfaces, adaptive
  density, transparent reasoning, agentic trails, Liquid Glass,
  Material 3 Expressive); the December library batches (Livingston
  DDS v4.4, uibrik 10 December, Design for Humans 1.4.0, Element UI
  v3.7, EBRAINS 3.5.x) are single-vendor items below the bar; no
  other substantive finding.

- Row extensions: Setup checklist, Video-call waiting room, and
  Reading progress indicator — completing roadmap actions 668, 669,
  and 670. Three new improvement actions added — 674 Aggregate rating
  display extension, 675 Page not found extension, and 676 Public
  library borrowing extension — the three thinnest pattern rows
  without an open action. 3 new source records (1898 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Drupal 12 — not yet confirmed released, Packagist still
  lists 12.0.0-rc1 as of 08:15 UTC today and no 12.0.0 package, two
  days after the claimed 9 Dec launch; Drupal 11.5.0 released 10
  December and recorded; Drupal 10 end of life 9 December 2026; Chrome
  160 early stable 9 December, full stable 5 January 2027; Firefox 163
  scheduled 12 January 2027).

- Row extension: Price history display — completing roadmap action
  671, added and implemented in this run. Two further improvement
  actions added — 672 Trial-end reminder extension and 673 View
  switcher extension; the three are the thinnest pattern rows without
  an open action. 3 new source records (1895 total); the three pattern
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Drupal 12 — not yet confirmed released, package source
  still lists 12.0.0-rc1 as of 05:54 UTC today, despite secondary
  pieces claiming a 9 December launch; Drupal 11.5.0 released 10
  December and recorded; Drupal 10 end of life 9 December 2026 —
  passed, already recorded; Chrome 160 early stable 9 December, full
  stable 5 January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Delivery instructions, Sync-conflict resolution, and
  Profile photo upload and crop — completing roadmap actions 665, 666,
  and 667. Three new improvement actions added — 668 Setup checklist
  extension, 669 Video-call waiting room extension, and 670 Reading
  progress indicator extension — the three thinnest pattern rows
  without an open action. 3 new source records (1892 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Drupal 12 — not yet confirmed released, Packagist still
  lists 12.0.0-rc1 as of 02:16 UTC today and no 12.0.0 package, two
  days after the claimed 9 Dec launch; Drupal 11.5.0 released 10
  December and recorded; Drupal 10 end of life 9 December 2026; Chrome
  160 early stable 9 December, full stable 5 January 2027; Firefox 163
  scheduled 12 January 2027).

- New source record: Drupal 11.5.0 (released 10 December 2026) — a
  feature minor release with the Default Admin theme replacing the
  deprecated Claro theme as the core administration theme, the
  Toolbar module deprecated in favour of the Navigation module, and
  a contrast fix for the navigation sidebar toggle in light mode;
  security support runs until August 2027. 1 new source record
  (1889 total). Research: the December trend roundups repeat
  recorded material (calm interfaces, adaptive density, transparent
  reasoning, agentic trails, Liquid Glass, Material 3 Expressive);
  CodeAtlas UI 5.0.0, Element UI v3.65, the uibrik December 10
  batch, Maplat December 2026 release and Little Design System are
  already recorded or single-vendor items below the bar; held items
  (Drupal 12.0.0 — still not confirmed released, Packagist still
  lists 12.0.0-rc1 as of 00:13 UTC today despite secondary pieces
  claiming a 7 December launch; Drupal 10 end of life 9 December
  2026 — passed; Chrome 160 early stable, full stable 5 January
  2027).

- New source record: NitroUI launch (1 December 2026, v0.3.0) — a
  framework that runs components directly on the main UI
  thread of iOS and Android through a custom renderer, so a tap, a
  render and a native view update finish synchronously in one frame;
  experimental at launch, with benchmarks not yet published and web
  support undated.
  1 new source record (1888 total). Research: Element UI v3.65 and
  CodeAtlas UI 5.0.0 already recorded; the uibrik December 10
  components, Rift DS 1.44.0–1.48.0, Maplat December 2026 release,
  CaptivateIQ interface refresh and Prevu3D redesign are
  single-vendor or niche items below the bar; the December trend and
  platform roundups repeat recorded material (calm interfaces,
  adaptive density, transparent reasoning, agentic trails, Liquid
  Glass, Material 3 Expressive, Android 18 Beta 1 system-font swap).

- Row extensions: Guest checkout, Saved-cart recovery, and Cooking
  mode — completing roadmap actions 662, 663, and 664. Three new
  improvement actions added — 665 Delivery instructions extension, 666
  Sync-conflict resolution extension, and 667 Profile photo upload and
  crop extension — the three thinnest pattern rows without an open
  action. 3 new source records (1887 total); the three pattern guides
  behind the new actions were opened and verified live. Research: no
  new substantive finding from the design-system scan; held items
  (Drupal 12 — not yet confirmed released, Packagist still lists
  12.0.0-rc1 as of 14:19 UTC today and the 12.0.0 release page returns
  not found; Drupal 10 end of life 9 December 2026; Chrome 160 early
  stable 9 December, full stable 5 January 2027; Firefox 163 scheduled
  12 January 2027).

- Row extensions: Smart TV programme guide, Meeting and event
  creation, and Travel itinerary view — completing roadmap actions
  656, 657, and 658. Three new improvement actions added — 662 Guest
  checkout extension, 663 Saved-cart recovery extension, and 664
  Cooking mode extension — the three thinnest pattern rows without an
  open action. 3 new source records (1884 total); the three pattern
  guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Drupal 12 — not yet confirmed released, package source
  still lists 12.0.0-rc1 as of 08:45 UTC today; Drupal 10 end of life
  9 December 2026; Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extension: Carousel — completing roadmap action 659, added and
  implemented in this run. Two further improvement actions added — 660
  List reorder extension and 661 Voice message extension; the three
  are the thinnest pattern rows without an open action. 3 new source
  records (1881 total); the three pattern guides behind the new
  actions were opened and verified live. Research: no new substantive
  finding from the design-system scan; held items (Drupal 12 — not yet
  confirmed released, package source still lists 12.0.0-rc1 as of
  05:54 UTC today; Drupal 10 end of life 9 December 2026 — passed,
  already recorded; Chrome 160 early stable 9 December, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027). This publish
  also carries the staged deep-cycle batch (actions 653–655
  implemented, actions 656–658 added).

- Row extensions: Gated feature entry, Voice message transcript, and
  Appointment late-cancellation and no-show policy — completing
  roadmap actions 653, 654, and 655. Three new improvement actions
  added — 656 Smart TV programme guide extension, 657 Meeting and
  event creation extension, and 658 Travel itinerary view extension —
  the three thinnest pattern rows without an open action. 3 new source
  records (1878 total); the three pattern guides behind the new
  actions were opened and verified live. Research: no new substantive
  finding from the design-system scan; held items (Drupal 12 — not yet
  confirmed released, package source still lists 12.0.0-rc1 as of
  03:13 UTC today; Drupal 10 end of life 9 December 2026; Chrome 160
  in beta, full stable 5 January 2027; Firefox 163 scheduled 12
  January 2027).

- Row extensions: Checkout price-change confirmation, Live poll, and
  Review prompt — completing roadmap actions 650, 651, and 652. Three
  new improvement actions added — 653 Gated feature entry extension,
  654 Voice message transcript extension, and 655 Appointment late-
  cancellation and no-show policy extension — the three thinnest
  pattern rows without an open action. 3 new source records (1875
  total); the three pattern guides behind the new actions were opened
  and verified live. Research: no new substantive finding from the
  design-system scan; held items (Drupal 12 — not yet confirmed
  released, package source still lists 12.0.0-rc1 as of 20:18 UTC
  today; Drupal 10 end of life 9 December 2026; Chrome 160 in beta,
  full stable 5 January 2027; Firefox 163 scheduled 12 January 2027).

- New library listing: Lumen 6 (December 2026) added to
  resources/libraries.md — an open-source styled component set under
  the MIT licence with one shared design language across web and
  native platforms. 1 new source record (1872 total). Research:
  held items (Drupal 12 — not yet confirmed released, package source
  still lists 12.0.0-rc1; Drupal 10 end of life 9 December 2026;
  Chrome 160 early stable today, full stable 5 January 2027; Firefox
  163 scheduled 12 January 2027); Maplat December 2026 release, Astro
  Components Kit 0.10.2, Element UI v3.65, and CSS Wrapped 2026
  already recorded or below the bar.

- New library listing: CodeAtlas UI 5.0.0 (December 2026) added to
  resources/libraries.md — a styled component set with a registry of 119
  interface rules checked on the rendered page, and 272 components across
  79 entry points. 1 new source record (1871 total). Research: Maplat
  December 2026 release and Element UI v3.65 already recorded or below
  the bar; beUI December 2026 line and the agent-office pattern already
  recorded; AiMY UI 2.2.2 is a patch release of a niche set, below the
  bar; held items (Drupal 12 — not yet confirmed released, package
  source still lists 12.0.0-rc1; Drupal 10 end of life 9 December 2026;
  Chrome 160 early stable today, full stable 5 January 2027; Firefox
  163 scheduled 12 January 2027).

- Row extensions: Identity verification onboarding, Accordion
  disclosure, and Group checkout — completing roadmap actions 647,
  648, and 649. Three new improvement actions added — 650 Checkout
  price-change confirmation extension, 651 Live poll extension, and
  652 Review prompt extension — the three thinnest pattern rows
  without an open action. 3 new source records (1870 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new substantive finding from the design-system scan;
  held items (Drupal 12 — not yet confirmed released, package source
  still lists 12.0.0-rc1 as of 14:13 UTC today; Drupal 10 end of life
  9 December 2026; Chrome 160 early stable today, full stable 5
  January 2027; Firefox 163 scheduled 12 January 2027).

- Row extensions: Time-zone picker, Modal dialog, and In-app update
  prompt — completing roadmap actions 641, 642, and 643. Three new
  improvement actions added — 647 Identity verification onboarding
  extension, 648 Accordion disclosure extension, and 649 Group
  checkout extension — the three thinnest pattern rows without an open
  action. 3 new source records (1867 total); the three pattern guides
  behind the new actions were opened and verified live. Also fixed the
  doubled bullets in three earlier review notes. Research: no new
  substantive finding from the design-system scan; held items (Drupal
  12 — not yet confirmed released, package source still lists
  12.0.0-rc1 as of 09:53 UTC today; Drupal 10 end of life 9 December
  2026; Chrome 160 early stable today, full stable 5 January 2027).

- Row extension: Delivery address validation — completing roadmap
  action 644, added and implemented in this run. Two further
  improvement actions added — 645 Product recall notice extension and
  646 Pull-to-refresh extension; the three are the thinnest pattern
  rows without an open action. 3 new source records (1864 total); the
  three pattern guides behind the new actions were opened and verified
  live. Research: no new substantive finding from the design-system
  scan; held items (Drupal 12 due week of 7 December 2026 — not yet
  confirmed released, package source still lists 12.0.0-rc1 as of
  05:52 UTC today; Drupal 10 end of life 9 December 2026; Chrome 160
  early stable today, full stable 5 January 2027). This publish also
  carries the staged deep-cycle batch (actions 638–640 implemented,
  actions 641–643 added).

- Row extensions: Offline download, Home energy usage dashboard, and
  Job application portal — completing roadmap actions 638, 639, and
  640. Three new improvement actions added — 641 Time-zone picker
  extension, 642 Modal dialog extension, and 643 In-app update prompt
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1861 total); the three pattern guides behind
  the new actions were opened and verified live. Research: no new
  substantive finding from the design-system scan; held items
  (Drupal 12 due week of 7 December 2026 — not yet confirmed released,
  package source still lists 12.0.0-rc1; Drupal 10 end of life
  9 December 2026; Chrome 160 stable 5 January 2027).

- Row extensions: Search history, Onboarding, and Sensitive-action re-
  confirmation — completing roadmap actions 635, 636, and 637. Three
  new improvement actions added — 638 Offline download extension, 639
  Home energy usage dashboard extension, and 640 Job application
  portal extension — the three thinnest pattern rows without an open
  action. 3 new source records (1858 total); the three pattern guides
  behind the new actions were opened and verified live. Research: no
  new substantive finding from the design-system scan; held items
  (Drupal 12 due 9 December 2026, Drupal 10 end of life 9 December
  2026; Chrome 160 stable 5 January 2027).

- Row extensions: Phone voice menu, Long-document navigation, and
  Recently viewed — completing roadmap actions 632, 633, and 634.
  Three new improvement actions added — 635 Search history extension,
  636 Onboarding extension, and 637 Sensitive-action re-confirmation
  extension — the three thinnest pattern rows without an open action.
  4 new source records (1855 total); the three pattern guides behind
  the new actions were opened and verified live. Research: WordPress
  7.2 released 8 December 2026 — new default theme, emoji reactions on
  editor Notes, refreshed admin icons, a random-post endpoint, and PHP
  8.6 support; the design-system scan surfaced no other substantive
  finding. Held items (Drupal 12 due this week, Drupal 10 end of life
  9 December).

- Row extensions: Store pickup, Annotation and comment thread, and
  Account merge — completing roadmap actions 626, 627, and 628. Three
  new improvement actions added — 632 Phone voice menu extension, 633
  Long-document navigation extension, and 634 Recently viewed
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1851 total); the three pattern guides behind
  the new actions were opened and verified live. Research: no new
  substantive finding from the design-system scan; held items
  (WordPress 7.2 final due 15:00 UTC today; Drupal 12 due 9 December).
  This publish also carries the staged one-character CHANGELOG fix
  from the light cycle (doubled bullet on the standards-outlook line).

- Row extension: Bulk action — completing roadmap action 629, added
  and implemented in this run. Two further improvement actions added —
  630 Bill explanation extension and 631 Colour picker extension; the
  three are the thinnest pattern rows without an open action.
  Standards outlook: Chrome 159 (8 December 2026) makes AccentColor
  and AccentColorText follow the page's accent-color declaration, a
  single-engine addition until other engines confirm matching
  behaviour. 4 new source records (1848 total); the three pattern
  guides behind the new actions and the Chrome 159 AccentColor article
  were opened and verified live. Research: Firefox 162 released 8
  December 2026, confirming the staged standards outlook entry; Chrome
  159 full stable confirmed 8 December 2026 (159.0.8154.59); held
  items (WordPress 7.2 final due 15:00 UTC today; Drupal 12 due 9
  December).

- Standards outlook: cross-document view transitions now complete
  across the major engines — Firefox 162, released 8 December 2026,
  enables them by default with the `@view-transition` at-rule, after
  Chrome 126 and Safari 18.2; the same release adds Declarative Web
  Push, subscribing with a link element instead of a service worker.
  One new source record (1844 total). Chrome 159 full stable is now
  confirmed for 8 December 2026 (159.0.8154.59); its AccentColor
  alignment is noted in the standards outlook. Held items: WordPress
  7.2 final due 15:00 UTC today; Drupal 12 due 9 December.

- Row extensions: Rating and review submission, Date-range picker, and
  File preview — completing roadmap actions 623, 624, and 625. Three
  new improvement actions added — 626 Store pickup extension, 627
  Annotation and comment thread extension, and 628 Account merge
  extension — the three thinnest pattern rows without an open action.
  3 new source records (1843 total); the three pattern guides behind
  the new actions were opened and verified live. Research: booking-
  flow gaps already carry open actions (MOT test booking, campsite
  pitch booking, swimming lesson booking); held items (Firefox 162 /
  Chrome 159 stable 8 December; WordPress 7.2 final 8 December; Drupal
  12 due 9 December). This publish also carries the staged Nigerian
  Design System addition from the light cycle (source record, library
  row, and changelog bullet).

- Nigerian Design System added to `resources/libraries.md` and
  `resources/sources.json` (1840 total): a national design system for
  government websites and online services, launched 7 December 2026 —
  seven design principles, 30+ reusable components, WordPress and
  component-framework starter kits, a documentation portal, and a
  Government Web Quality Index; accessibility baseline WCAG 2.2 AA, a
  700 KB page-weight budget, and a 3-second target for essential content
  on 3G. Research: Firefox 162 and WordPress 7.2 both due later today,
  Drupal 12 due this week — all held until confirmed released.

- Row extensions: Map comparison, Guided tour, and Comparison —
  completing roadmap actions 620, 621, and 622. New pattern row: Sign-
  to-text input (569 pattern rows; Full 580; Gap 65). Three new
  improvement actions added — 623 Rating and review submission
  extension, 624 Date-range picker extension, and 625 File preview
  extension — each a genuine gap with its source position stated. 4
  new source records (1839 total); the three pattern guides behind the
  new actions and the platform announcement behind the new row were
  opened and verified live, and the three guides behind the extensions
  were re-opened and verified live this cycle. Research: no new
  component library clears the bar this cycle; held items (national
  design system unveiled 7 December with no verified portal address
  yet; Firefox 162 / Chrome 159 stable 8 December; WordPress 7.2 final
  8 December; Drupal 12 due 9 December). This publish also carries the
  staged work from the earlier cycles of the day and the previous day
  (actions 580-582 implemented and 605-607 added; actions 596-598
  implemented and 602-604 added; daily-planning action 599 implemented
  and actions 600-601 added; actions 608-619 implemented; Grounded UI
  and OpenBridge library rows).

- OpenBridge added to `resources/libraries.md` and `resources/sources.json`
  (1839 total): an open-source design system for maritime and industrial
  workplaces — standardised bridge and workplace components, a design
  toolkit, front-end code libraries and a dedicated icon set, aligned
  with maritime standards for bridge equipment and class notations.
  Research: the national design system unveiled 7 December still has no
  verified portal address; single-framework motion and prompt libraries
  from this cycle stay below the bar.

- Row extensions: Inline editing, Tip selection, and Expandable table
  row — completing roadmap actions 617, 618, and 619. Coverage matrix
  verified unchanged (568 pattern rows; Full 579; Gap 65). Three new
  improvement actions added — 620 Map comparison extension, 621 Guided
  tour extension, and 622 Comparison extension — each a genuine gap
  with its source position stated. 3 new source records (1834 total);
  the three pattern guides behind the new actions were opened and
  verified live, and the three guides behind the extensions were re-
  opened and verified live this cycle. Research: no new component
  library clears the bar this cycle; held items (national design
  system unveiled 7 December with no verified portal address yet;
  single-vendor kit launching 7 December with no purchase option
  visible; Firefox 162 / Chrome 159 stable 8 December; WordPress 7.2
  final 8 December; Drupal 12 due week of 7 December). This publish
  also carries the staged work from the earlier cycles of the day and
  the previous day (actions 580-582 implemented and 605-607 added;
  actions 596-598 implemented and 602-604 added; daily-planning action
  599 implemented and actions 600-601 added; actions 608-611
  implemented and 612-619 added).

- Row extensions: Image gallery viewer, Notification digest, and
  Saved-item collection — completing roadmap actions 612, 613, and
  614. Coverage matrix verified unchanged (568 pattern rows; Full 579;
  Gap 65). Three new improvement actions added — 617 Inline editing
  extension, 618 Tip selection extension, and 619 Expandable table row
  extension — each a genuine gap with its source position stated. 3
  new source records (1831 total); the three pattern guides behind the
  new actions were opened and verified live, and the three guides
  behind the extensions were re-opened and verified live this cycle.
  Research: one new component library clears the bar this cycle (see
  the Grounded UI row below); held items (national design system
  unveiled 7 December with no verified portal address yet; Firefox 162 /
  Chrome 159 stable 8 December; WordPress 7.2 final 8 December; Drupal
  12 due week of 7 December).
  This publish also carries the staged work from the earlier cycles of
  the day and the previous day (actions 580-582 implemented and
  605-607 added; actions 596-598 implemented and 602-604 added; daily-
  planning action 599 implemented and actions 600-601 added; actions
  608-611 implemented and 612-616 added).

- New library row: Grounded UI — a design system launched 7 December
  2026, built so a coding agent builds every screen from the same fixed
  system: tokens in six collections, 23 base components in a free Core
  under the MIT licence, a short rules file and one written guide per
  component, and an app shell every screen is built inside. 1 new source
  record.

- Row extension: Conversation branching — completing roadmap action
  611. Every earlier response stays reachable behind a pager showing
  which attempt is showing, branches are visible as a tree or tab
  strip, a new branch defaults to its parent's settings, a one-step
  undo follows a worse regeneration, and editing an earlier message
  warns plainly that everything after it will be replaced; branching
  stays a power-user gesture behind regenerate, with merging back or
  discarding without ceremony. Repair: roadmap actions 608-610
  (Loyalty points expiry warning, Breadcrumb navigation, and Call
  forwarding extensions), implemented by the earlier deep cycle but
  dropped from the actions list by its apply step, restored verbatim
  from that cycle's apply script and marked implemented; the
  extensions themselves were already in place and their outcomes
  already recorded. Three new improvement actions added — 614 Saved-
  item collection extension, 615 Find-in-page extension, and 616
  Saved-filter view extension — each a genuine gap with its source
  position stated. 3 new source records (1827 total); the three
  pattern guides behind the new actions were opened and verified live.
  Research: no new component library clears the bar this cycle; the
  single-vendor kit launching 7 December still shows a subscribe
  prompt with no purchase option visible, and the national design
  system unveiling is scheduled today with no confirmation yet. Held
  items unchanged (Firefox 162 / Chrome 159 stable 8 December;
  Grounded UI and the Nigerian Design System launch 7 December;
  WordPress 7.2 final 8 December; Drupal 12 due week of 7 December).
  This publish also carries the staged work from the earlier cycles of
  the day and the previous day (actions 580-582 implemented and
  605-607 added; actions 596-598 implemented and 602-604 added; daily-
  planning action 599 implemented and actions 600-601 added; actions
  608-610 implemented and 611-613 added).

- Row extensions: Loyalty points expiry warning, Breadcrumb
  navigation, and Call forwarding — completing roadmap actions 608,
  609, and 610. Coverage matrix verified unchanged (568 pattern rows;
  Full 579; Gap 65). Three new improvement actions added — 611
  Conversation branching extension, 612 Image gallery viewer
  extension, and 613 Notification digest extension — each a genuine
  gap with its source position stated. 3 new source records (1824
  total); the three pattern guides behind the new actions were opened
  and verified live, and the three guides behind the extensions were
  re-opened and verified live this cycle. Research: no new component
  library clears the bar this cycle; held items unchanged except the
  national design system and the single-vendor kit launching 7
  December, Firefox 162 / Chrome 159 stable 8 December, WordPress
  7.2 final 8 December, and Drupal 12 due week of 7 December. This
  publish also carries the staged work from the earlier cycles of the
  day (actions 580-582 implemented and 605-607 added; actions 596-598
  implemented and 602-604 added; daily-planning action 599
  implemented and actions 600-601 added).

- Row extensions: Notification escalation, Guest-to-account
  conversion, and Low-bandwidth mode — completing roadmap actions 602,
  603, and 604. Coverage matrix verified unchanged (568 pattern rows;
  Full 579; Gap 65). Three new improvement actions added — 608 Loyalty
  points expiry warning extension, 609 Breadcrumb navigation
  extension, and 610 Call forwarding extension — each a genuine gap
  with its source position stated. 3 new source records (1821 total);
  the three pattern guides behind the new actions were opened and
  verified live, and the three guides behind the extensions were re-
  opened and verified live this cycle. Research: no new component
  library clears the bar this cycle; held items unchanged (Firefox 162
  / Chrome 159 stable 8 December; Grounded UI and the Nigerian Design
  System launch 7 December; WordPress 7.2 final 8 December; Drupal 12
  due week of 7 December). This publish also carries the staged work
  from the earlier cycles of the day (actions 580-582 implemented and
  605-607 added; actions 596-598 implemented and 602-604 added; daily-
  planning action 599 implemented and actions 600-601 added).

- Row extensions: Simplified view, Bypass link, and Data export —
  completing roadmap actions 580, 581, and 582. Coverage matrix
  verified unchanged (568 pattern rows; Full 579; Gap 65). Three new
  improvement actions added — 605 Personalized-content disclosure
  extension, 606 Machine-composed content disclosure extension, and
  607 Theme selection extension — each a genuine gap with its source
  position stated. 3 new source records (1818 total); the three
  pattern guides behind the new actions were opened and verified live,
  and the three guides behind the extensions were already recorded.
  Research: no new component library clears the bar this cycle; held
  items unchanged (Firefox 162 / Chrome 159 stable 8 December;
  Grounded UI and the Nigerian Design System launch 7 December;
  WordPress 7.2 final 8 December; Drupal 12 due week of 7 December).
  This publish also carries the staged work from the earlier cycles of
  the day (actions 596-598 implemented and 602-604 added; daily-
  planning action 599 implemented and actions 600-601 added).

- Row extensions: Sticky section headers, List navigation, and Toast
  feedback — completing roadmap actions 596, 597, and 598. Coverage
  matrix verified unchanged (568 pattern rows; Full 579; Gap 65).
  Three new improvement actions added — 602 Notification escalation
  extension, 603 Guest-to-account conversion extension, and 604 Low-
  bandwidth mode extension — each a genuine gap with its source
  position stated. 3 new source records (1815 total); the three
  pattern guides behind the new actions were opened and verified live,
  and the four guides behind the extensions were re-opened and
  verified live. Research: no new component library clears the bar
  this cycle; the December releases found are single-vendor or single-
  framework kits already judged or below the bar, and Grounded UI
  still launches 7 December. Held items unchanged (Firefox 162 /
  Chrome 159 stable 8 December; Grounded UI and the Nigerian Design
  System launch 7 December; WordPress 7.2 final 8 December; Drupal 12
  due week of 7 December). This publish also carries the staged daily-
  planning work (Sensitive-content preview extension completing action
  599; actions 600-601 added).

- Row extension: Sensitive-content preview — completing roadmap action
  599. The reveal control is now a persistent, named control stating
  the action and the kind of content, with its state announced to
  assistive technology and reversible at once; flashing content never
  plays on its own, animated content stays still until revealed, and a
  group of images from one item is revealed together. Two further
  improvement actions added — 600 Permission request extension and 601
  Gift receipt extension — each a genuine gap with its source position
  stated. 3 new source records (1812 total); the accessible content
  warnings guide behind the extension was opened and verified live.
  Research: no new component library clears the bar this cycle; the
  December releases found are single-vendor or single-framework kits
  already judged or below the bar, and trend roundups repeat covered
  material. Held items unchanged (Firefox 162 / Chrome 159 stable 8
  December; Grounded UI and the Nigerian Design System launch 7
  December; WordPress 7.2 and Drupal 12 due 7-9 December).

- Row extensions: Granular consent, Character count, and High-demand
  queue — completing roadmap actions 593, 594, and 595. Coverage
  matrix verified unchanged (568 pattern rows; Full 579; Gap 65).
  Three new improvement actions added — 596 Sticky section headers
  extension, 597 List navigation extension, and 598 Toast feedback
  extension — each a genuine gap with its source position stated. 4
  new source records (1809 total); the three pattern guides behind the
  new actions were opened and verified live, and the three guides
  behind the extensions were re-opened and verified live. Research: no
  new component library clears the bar this cycle; the December
  releases found are single-vendor or single-framework kits already
  judged or below the bar, and Grounded UI still launches 7 December.
  Held items unchanged (Firefox 162 / Chrome 159 stable 8 December;
  Grounded UI and the Nigerian Design System launch 7 December;
  WordPress 7.2 final 8 December; Drupal 12 due week of 7 December).

- Scroll-driven animations reach Baseline: Firefox 159 (27 October 2026)
  enables them by default, so the feature is now supported in the current
  version of every major browser; the native-platform-capabilities note now
  records the Baseline status and keeps the support check for older
  versions. 1 new source record (1805 total). Research: no new component
  library clears the bar this cycle; the December releases found are
  single-vendor or single-framework kits already judged or below the bar,
  and Grounded UI still launches 7 December. Held items unchanged
  (Firefox 162 / Chrome 159 stable 8 December; Grounded UI and the
  Nigerian Design System launch 7 December; WordPress 7.2 final
  8 December; Drupal 12 due week of 7 December).

- Row extensions: Account switcher, System share sheet, and Account
  deletion — completing roadmap actions 590, 591, and 592. Coverage
  matrix verified unchanged (568 pattern rows; Full 579; Gap 65).
  Three new improvement actions added — 593 Granular consent
  extension, 594 Character count extension, and 595 High-demand queue
  extension — each a genuine gap with its source position stated. 3
  new source records (1804 total); the three pattern guides behind the
  new actions were opened and verified live, and the three guides
  behind the extensions were re-opened and verified live. Research: no
  new component library clears the bar this cycle; the December
  releases found are single-vendor or single-framework kits already
  judged or below the bar, and Grounded UI still launches 7 December.
  Held items unchanged (Firefox 162 / Chrome 159 stable 8 December;
  Grounded UI and the Nigerian Design System launch 7 December;
  WordPress 7.2 final 8 December; Drupal 12 due week of 7 December).

- Row extensions: Consent choice, Voicemail greeting, and Session-
  expiry warning — completing roadmap actions 587, 588, and 589.
  Coverage matrix verified unchanged (568 pattern rows; Full 579; Gap
  65). Three new improvement actions added — 590 Account switcher
  extension, 591 System share sheet extension, and 592 Account
  deletion extension — each a genuine gap with its source position
  stated. 3 new source records (1801 total); the three pattern guides
  behind the new actions were opened and verified live, and the four
  guides behind the extensions were re-opened and verified live. A
  style repair removed the doubled action numbers from the 18 live
  improvement actions. Research: no new component library clears the
  bar this cycle; the December releases found are single-vendor or
  single-framework kits already judged or below the bar, and Grounded
  UI still launches 7 December. Held items unchanged (Firefox 162 /
  Chrome 159 stable 8 December; Grounded UI and the Nigerian Design
  System launch 7 December; WordPress 7.2 final 8 December; Drupal 12
  due week of 7 December).

- Row extensions: Media viewer, Bulk selection, and Data table density
  — completing roadmap actions 577, 578, and 579. Coverage matrix
  verified unchanged (568 pattern rows; Full 579; Gap 65). Three new
  improvement actions added — 587 Consent choice extension, 588
  Voicemail greeting extension, and 589 Session-expiry warning
  extension — each a genuine gap with its source position stated. 4
  new source records (1798 total); the three pattern guides behind the
  extensions were re-opened and verified live, and the four guides
  behind the new actions were opened and verified live. Research: no
  new component library clears the bar this cycle; the December
  releases found are single-vendor or single-framework kits already
  judged or below the bar, and trend roundups repeat covered material.
  Held items unchanged (Firefox 162 / Chrome 159 stable 8 December;
  Grounded UI and the Nigerian Design System launch 7 December;
  WordPress 7.2 final 8 December; Drupal 12 due week of 7 December).

- Row extension: Inline assistant actions — completing roadmap action
  584. Commands now live where the selection is, with the scope named
  exactly before acting, the effect shown in place before a costly
  change is approved, a stated reason where a command needs a
  selection that is missing, and keyboard and screen-reader parity
  throughout. Two further improvement actions added — 585 Rating
  distribution summary extension and 586 Confirmation extension — each
  a genuine gap with its source position stated. The book-on-behalf
  action (425) now has its platform sources: a coordinator-booking
  guide, a business-travel booking-paths guide, and a delegate-booking
  guide, all opened and verified live. 3 new source records (1794
  total); the surface-patterns guide behind the extension was re-
  opened and verified live. Research: no new component library clears
  the bar this cycle; the December releases found are single-vendor or
  single-framework kits already judged or below the bar, and trend
  roundups repeat covered material. Held items unchanged (Firefox 162
  / Chrome 159 stable 8 December; Grounded UI and the Nigerian Design
  System launch 7 December; WordPress 7.2 and Drupal 12 due 7-9
  December).

- Pattern row: smart garden and plant care — completing roadmap action
  574. Row extensions: Detail view and Primary navigation — completing
  roadmap actions 575 and 576. Coverage matrix updated (one row to
  Full; 568 pattern rows; Full 579; Gap 65). Three new improvement
  actions added — 581 Bypass link extension, 582 Data export
  extension, and 583 Print-friendly view extension — each a genuine
  gap with its source position stated. 3 new source records (1791
  total); the four plant care pages behind the new row and the two
  pattern guides behind the extensions were re-opened and verified
  live. Trend note: agent failure recorded as the base case in the
  supervision patterns of the agentic interfaces trend file, from a
  November 2026 survey of 298 infrastructure and operations leaders
  (95% had faced at least one agent-related incident in the past 12
  months; only 15% had automatic circuit breakers). Research: no new
  component library clears the bar this cycle; the December releases
  found are single-framework, single-vendor, or already-judged items,
  and trend roundups repeat covered material. Held items unchanged
  (Firefox 162 / Chrome 159 stable 8 December; Grounded UI and Nigeria
  Web Design Standards launch 7 December; WordPress 7.2 and Drupal 12
  due 7-9 December).

- Pattern rows: theory test booking, bowling lane booking, and hearing
  test appointment booking — completing roadmap actions 569, 570, and
  571. Coverage matrix updated (three rows to Full; 567 pattern rows;
  Full 578; Gap 66). Marking fix: actions 560-565 now carry the
  reconciliation marker — their rows stood in `catalog/patterns.md`
  and were published and CHANGELOG-recorded, but the action numbers
  were never marked. Dedup: five duplicate open actions merged into
  their row carriers — 402 into 510, 417 into 489, 418 into 478, 419
  into 369, 420 into 471 — and the review-note open list recomputed
  from the action markers (120 open after this review, correcting the
  stale 107-item list). Three new improvement actions added — 578 Bulk
  selection extension, 579 Data table density extension, and 580
  Simplified view extension — each a genuine gap with its source
  position stated. 2 new source records (1788 total); the six operator
  and authority pages behind the new rows were re-opened and verified
  live. Research: no new component library clears the bar this cycle;
  the December releases found are single-framework, single-vendor, or
  already-judged items, and trend roundups repeat covered material.
  Held items unchanged (Firefox 162 / Chrome 159 stable 8 December;
  Grounded UI and Nigeria Web Design Standards launch 7 December;
  WordPress 7.2 and Drupal 12 due 7-9 December).

- Standards outlook: the CSS Typed OM added to the November 2026
  cross-browser list — it completed the set in Firefox 161
  (24 November 2026), after Chrome 66 and Safari 16.4, so scripts in
  every engine can read and write style values as typed objects
  through `Element.computedStyleMap()` and
  `HTMLElement.attributeStyleMap` instead of parsing strings; colour
  value interfaces are not supported in any engine yet. 1 new source
  record (1786 total).

- Pattern rows: golf tee time booking, driving lesson booking, and
  theatre ticket booking — completing roadmap actions 498, 503, and
  522 (actions 566, 567, and 568 merged into them as duplicates).
  Coverage matrix updated (three rows to Full; 564 pattern rows; Full
  575; Gap 69). Dedup: five duplicate open actions reconciled — 566
  into 498, 567 into 522, 568 into 503, 572 into 288, 573 into 308;
  carriers 288 and 308 updated with verified sources. Three new
  improvement actions added — 575 Detail view extension, 576 Primary
  navigation extension, and 577 Media viewer extension — each a
  genuine gap with its source position stated. 5 new source records
  (1785 total). Research: no new component library clears the bar this
  cycle; the December releases found are single-organisation, single-
  platform, or already-judged items, and trend roundups repeat covered
  material. Held items unchanged (Firefox 162 / Chrome 159 stable 8
  December; Grounded UI and Nigeria Web Design Standards launch 7
  December; WordPress 7.2 and Drupal 12 due 7–9 December).

- Pattern rows: solar panel cleaning booking, driveway cleaning
  booking, and fence repair and installation booking — completing
  roadmap actions 560, 561, and 562. Coverage matrix updated
  (three rows to Full; 562 pattern rows; Full 572; Gap 72). Three
  new improvement actions added — 572 home broadband installation
  and router setup, 573 vehicle registration renewal and car tax
  payment, and 574 smart garden and plant care — each a genuine gap
  with its source position stated. 4 new source records (1780
  total). Research: no new component library clears the bar this
  cycle; the December releases found are single-organisation,
  single-platform, or already-judged items, and trend roundups
  repeat covered material. Held items unchanged (Firefox 162 /
  Chrome 159 stable 8 December; Grounded UI and Nigeria Web Design
  Standards launch 7 December; WordPress 7.2 and Drupal 12 due
  7–9 December).

- Roadmap: three new improvement actions added — 569 theory
  test booking, 570 bowling lane booking, and 571 hearing test
  appointment booking — each a genuine gap with its source
  position stated. 6 new source records (1776 total). Coverage
  matrix updated (three new Gap items; 558 pattern rows; Full
  569; Gap 75). No row implemented: the top improvement is a
  full pattern row, left to the deep cycle.
  Verification: the star-count claim in the Ambient agent office
  section was checked against its recorded source and
  confirmed — the two largest implementations held 10,503 and
  7,601 stars, about 18,000 between them, measured 2 December
  2026; no change needed.
  Research: no new component library clears the bar this cycle
  — the December releases found are a single-framework
  component kit's menu release, a single-organisation internal
  design system's icon release, a paid template pack's December
  flows, an already-published agent-ready library's launch
  coverage, and learning-platform and industrial release notes
  already judged.

- Ambient agent office section in trends/2026/agentic-ux.md: a
  supervision surface that shows each running agent as a figure in a
  shared scene, with the state — working, waiting for an answer, or
  finished — readable at a glance from posture and activity, kept as a
  visualisation layer over the pause control, step trace, and approval
  checkpoint, with every state also carried by a label, colour, or
  badge, and figures kept plain rather than lifelike. 1 new source
  record (1770 total).

- - Pattern rows: bathroom fitting booking, kitchen fitting booking,
  and flat-pack furniture assembly booking — completing roadmap
  actions 563, 564, and 565. The bathroom fitting row covers the
  scope first with the fitting work itemised, a fixed quotation with
  no hidden charges, supply and fitting priced apart so the person can
  supply their own suite, a deposit securing the fitting dates with
  the balance paid only once the work is complete, and a phone route
  beside the online flow. The kitchen fitting row covers the scope
  first with a fast, free quote, a clear price before booking, payment
  to secure the slot, the fit covering units, worktops, appliances,
  sink and tap, handles and panels, and a phone route beside the
  online flow. The flat-pack furniture assembly row covers the items
  first with product links or photos sent so the quote rests on the
  exact pieces, a price per item size or a simple hourly rate with a
  one-hour callout charge, extra time in half-hour steps agreed before
  going over, the packaging broken down and cleared away, and a phone
  route beside the online flow.
  Roadmap: three new improvement actions added — 566 golf tee time
  booking, 567 theatre ticket booking, and 568 driving lesson booking
  — each a genuine gap with its source position stated. 9 new source
  records (1769 total): six for actions 563-565, researched and
  recorded this run — the previous cycle's note had claimed two new
  records for those actions, while the two records actually appended
  were further pages for actions 558-559 — plus two for action 568 and
  one more for action 567.
  Coverage matrix updated (three rows to Full; no new Gap items; 558
  pattern rows; Full 569; Gap 72).
  Research: no new component library clears the bar this cycle — the
  December releases found are a single-organisation internal design
  system's icon release, a single-framework component kit's menu
  release, a paid template pack's December flows, an already-published
  agent-ready library's launch coverage, media-tooling release notes,
  a single-vendor glass carousel package, and trend roundups repeating
  already-covered material or forecasting 2027.

- - Pattern rows: roof cleaning booking, tree surgery booking, and
  septic tank emptying booking — completing roadmap actions 557, 558,
  and 559. The roof cleaning row covers the roof size and storeys
  first with the fixed price beside each, a preferred day, the price
  confirmed with the assigned contractor, the method matched to the
  roof material, moss, lichen, mould, and black streaks lifted with
  debris cleared from the gutters, and a phone route beside the online
  flow. The tree surgery row covers the job first with photos of the
  tree and the access route, the postcode matched to local
  specialists, the price known before booking, a protection check for
  preserved trees, waste taken away, a weather rule, and a booking
  change route. The septic tank emptying row covers the system first
  with the postcode and tank size, the instant price shown before
  booking, the fastest arrival for emergencies, the tanker size and
  hose length stated at booking, a licensed carrier with a waste
  transfer note issued on site, and a phone route beside the online
  flow.
  Roadmap: three new improvement actions added — 563 bathroom fitting
  booking, 564 kitchen fitting booking, and 565 flat-pack furniture
  assembly booking — each a genuine gap with its source position
  stated. 2 new source records (1760 total; the other four source
  pages for these rows were already recorded).
  Coverage matrix updated (three rows to Full; three new Gap items;
  555 pattern rows; Full 566; Gap 75).
  Dedup pass: 14 open actions reconciled as implemented (287, 297,
  327, 333, 413, 456, 457, 485, 548, 549, 550, 554, 555, 556); 18
  duplicate actions merged into their carriers; 26 actions already
  closed by supersession notes and 6 by the merged form; the carried
  open list corrected (15 listed actions already marked implemented,
  20 still-open actions missing). Open actions after this review: 109.
  Research: no new component library clears the bar this cycle — the
  December releases found are a single-vendor industrial component
  library, a single-organisation internal design system, a screen
  catalog for an already-recorded library, and an agent-native library
  already published, all judged below the bar or already recorded; the
  trend roundups repeat already-covered material or are 2027
  forecasts, not observed outcomes. Held items unchanged: Firefox 162
  stable 8 December (4 December per one secondary source, conflict
  unresolved), Chrome 159 full stable 8 December, Grounded UI and the
  Nigeria Web Design Standards launch 7 December, iOS 27.3 later in
  December, WebMCP Brave 1.102.2 expected 5 January 2027, Chrome 160
  stable 5 January 2027, Chrome 161 stable 19 January 2027.


- - Pattern rows: boiler service booking, drain unblocking booking, and
  oven cleaning booking — completing roadmap actions 554, 555, and
  556. The boiler service row covers the postcode first, then the
  boiler type with the fixed price beside it, a day from live
  availability with a short arrival window texted on the day, a set
  sequence of safety and efficiency checks with a flue gas test and a
  dated written report, a fault quoted in writing before any extra
  work, and a phone route beside the online flow. The drain
  unblocking row covers what is blocked first with the fixed price
  confirmed before the visit, the fastest arrival for emergencies,
  the three stages of inspect, clear, and test, a camera survey
  where a blockage keeps returning, and a phone route beside the
  online flow. The oven cleaning row covers the oven first with the
  fixed price beside it, a day from a live calendar with a set time,
  the oven taken apart with the door glass cleaned on both sides,
  fume-free products so the oven can be used the same evening, and
  a phone route beside the online flow.
  Roadmap: three new improvement actions added — 560 solar panel
  cleaning booking, 561 driveway cleaning booking, and 562 fence
  repair and installation booking — each a genuine gap with its
  source position stated. 6 new source records (1758 total).
  Coverage matrix updated (three rows to Full; three new Gap
  items; 552 pattern rows; Full 563; Gap 75).

- - Pattern rows: chimney sweep booking, gutter cleaning booking, and
  carpet cleaning booking — completing roadmap actions 551, 552, and
  553. The chimney sweep row covers the postcode first, then the
  service with the fixed price beside it, a morning or afternoon slot
  from live availability, no deposit with payment only after the
  sweep, the included inspection with a smoke draw test, a no-mess
  guarantee with a walk-through before leaving, a digital certificate
  where issued, an annual reminder with one-click rebooking where
  offered, the sweep frequency with a prompt where the last sweep is
  overdue, and a phone route beside the online flow. The gutter
  cleaning row covers the postcode first, then the home and its
  gutters described, the price route stated plainly with an instant
  fixed quote where the service prices online and a manual quote
  where it quotes by hand, a date from live availability with a
  faster start where offered, every gutter run cleared with
  downspouts flushed and tested and debris taken away, before-and-
  after photos with a certificate where provided, the cleaning method
  where it matters, card payment where taken online, and a
  redo-or-refund guarantee where offered. The carpet cleaning row
  covers the postcode first, then what needs cleaning with a room
  count, a day and arrival time from real openings confirmed by text,
  an estimator or starting prices where offered with the exact price
  agreed in writing at the door, nothing charged online with payment
  at the end after the final walk-through, a room walk-through with
  plain words on which spots will disappear and which will only fade,
  light furniture moved with heavy pieces cleaned around, rugs
  cleaned on the floor, the drying time stated, a free re-clean
  where offered, and move or cancel by call, text, or reply.
  Roadmap: three new improvement actions added — 557 roof cleaning
  booking, 558 tree surgery booking, and 559 septic tank emptying
  booking — each a genuine gap with its source position stated. 6
  new source records (1752 total). Coverage matrix updated (three
  rows to Full; three new Gap items; 549 pattern rows; Full 560;
  Gap 75).

- - Libraries: Rift DS added to the component library index — an
  open-source component set under the MIT licence, current line
  1.38.0 (December 2026), with a three-tier token architecture, complete
  theme presets, and machine-readable surfaces (a public endpoint
  serving each component's props, per-component contracts as plain text
  and JSON schema, tokens in the standard token format, and installable
  agent skills). 1 new source record (1746 total).
- - Roadmap: three new improvement actions added — 554 boiler service
  booking, 555 drain unblocking booking, and 556 oven cleaning
  booking — each a genuine gap not previously named in the atlas, with
  its source position stated. Action 554 rests on a boiler service's
  own annual service page and a second service's own gas boiler service
  page, converging on the postcode first, a fixed price with no
  call-out fee, a day from live availability with a short arrival
  window, a full inspection with a flue gas test and a written report,
  and a fault quoted in writing before any extra work. Action 555
  rests on a drainage service's own drain unblocking page and a second
  drainage service's own drain unblocking page, converging on what is
  blocked first, a fixed price confirmed before work begins with no
  call-out fee, same-day and emergency call-outs, and the cause checked
  so the fix holds; the second page states different fixed prices in
  different sections, so the action states the price as confirmed
  before work begins rather than fixing one amount. Action 556 rests
  on an oven cleaning service's own booking page and a second oven
  cleaning service's own booking page, converging on the oven first
  with a fixed price beside it, a day chosen at booking, nothing
  charged at booking, the door glass cleaned on both sides, and the
  price agreed before arrival. 6 new source records (1745 total);
  coverage matrix updated (three new Gap items; Full 557; Gap 75). No
  row was implemented in this run: the top improvement is a full
  pattern row, so implementation is left to the deep cycle.

- - Component libraries: Knowns UI recorded — a copy-in component kit
  for products built around automated agents, with live agent views,
  chat, full app screens, marketing sections and animated backgrounds;
  pieces install as source through the registry command and are owned in
  the project, with the free tier under the MIT licence and a paid Pro
  tier for heavier views and adapters. Current line 0.11.0 (December
  2026), with 167 components, 257 blocks and 31 templates. One new
  source record (1739 total).

- - Pattern rows: locksmith booking, pest control booking, and window
  cleaning booking — completing roadmap actions 548, 549, and 550. The
  locksmith row covers the job first, then the address and the door,
  the fastest arrival with its window stated, identification and proof
  of residence checked before the door is opened, the gentlest opening
  method first with drilling as a last resort agreed beforehand, the
  price agreed before the locksmith sets off with the call-out
  included, parts and locks quoted before fitting, payment timing
  stated, a cancellation fee where one applies after dispatch, a
  rekey where the keys are lost, the lock tested after the work, the
  guarantee stated where offered, and a phone route beside the online
  flow. The pest control row covers the pest first with an
  identification step where the person is unsure, the price per pest
  with the visits covered, free treatment where it applies, morning or
  afternoon windows with someone in on the day, preparation steps at
  booking, follow-up visits where advised within a month, and change
  or cancel from the confirmation or the account with the refund
  deadline stated before payment. The window cleaning row covers the
  postcode first, then the address, property type, and window count
  with each opening counted once, the instant fixed price with the
  frequency beside it, the first date chosen by the person with the
  regular clean on the same weekday, card details to secure the
  booking with the charge timing stated plainly, the cleaning method
  and the equipment brought, and the change-or-cancel route with its
  notice rule. Roadmap: three new improvement actions added — 551
  chimney sweep booking, 552 gutter cleaning booking, and 553 carpet
  cleaning booking — each a genuine gap with its source position
  stated. 6 new source records (1738 total).

- - Component libraries: human-kit recorded — a headless, accessible
  component set with no styles of its own, supplying semantics, keyboard
  operation, focus control and floating-panel placement, and covering
  form controls, pickers, menus, dialogs, tables, trees, lists and
  selection controls, with opt-in virtualisation for long lists and
  tables and a preview chart set with keyboard navigation and
  accessible names; current line 1.9.4 (December 2026), under the MIT
  licence, free to use. One new source record (1732 total).

- - Component libraries: gluestack-ui and Patterns recorded — a universal
  component library for native and web apps under the MIT licence, with
  40+ copy-paste components, and a catalog of 100 complete mobile app
  screens live since November 2026, each delivered as a copy-paste prompt
  so a coding agent builds the finished screen with real layout, motion
  and both colour modes; each screen lists the library components that can
  stand in for its parts, free screens are free to use and the rest need a
  paid plan. One new source record (1731 total).

- - Pattern rows: eye test appointment booking, car service and repair
  booking, and airport parking booking — completing roadmap actions
  545, 546, and 547. The eye test row covers branch first, then date
  and time, then the person's details, the test type stated plainly
  with its duration and contents, the price shown before booking with
  funded tests free for those who qualify, the test interval of every
  two years for most adults and every year for children and older
  adults with a prompt where the last test is overdue, health and
  history questions at the start of the visit, glasses to bring and
  contact-lens removal times, a warning where dilating drops may blur
  vision, the prescription given at the end with the result explained
  in plain words and a referral route where needed, and change or
  cancel at least a day in advance from the confirmation with a phone
  route beside the online flow. The car service row covers the
  registration number first, the work chosen next with each service
  level's cover stated, the garage chosen by place or postcode with
  fixed price, distance, rating, and bookable dates side by side, the
  fixed price and payment timing shown before booking with a written
  quote agreed before any work where the price is an estimate, drop-
  off, collection and delivery, a courtesy car, or waiting on site,
  the service level suggested from the manufacturer's interval and the
  last work where the service holds that record, approval before any
  extra work found on inspection, a twelve-month warranty on parts and
  labour, confirmation with a booking reference, and free change or
  cancellation before the work is due to start. The airport parking
  row covers entry and exit dates and times first, then terminal, then
  parking type with the transfer time and whether the driver keeps the
  keys shown beside each, the registration taken at booking for
  number-plate entry with no ticket, arrival and collection
  instructions in the confirmation with the barrier rule where stated,
  the whole-stay price for each option before payment with advance
  booking cheaper than the drive-up price and stays bookable up to a
  year ahead, the amendment and cancellation deadline before payment,
  the overstay charge per day, and a plain statement of whether
  electric-vehicle charging is provided.

- - Roadmap: three new improvement actions added — 548 locksmith
  booking, 549 pest control booking, and 550 window cleaning booking —
  each a genuine gap not previously named in the atlas, with its
  source position stated. Action 548 rests on a home-services
  platform's own locksmith page and a locksmith's own lockout page,
  converging on the job first, the address and door, identification
  and proof of residence before opening, the gentlest opening method
  first with drilling as a last resort, the price agreed before
  dispatch, and the guarantee stated where offered. Action 549 rests
  on two council pest control services' own booking pages, converging
  on the pest first, the price per pest with the visits covered,
  payment at booking, morning or afternoon windows with someone in on
  the day, preparation steps with the confirmation, and a stated
  change-or-cancel route with a refund deadline. Action 550 rests on a
  window cleaning service's own booking guide and a home-services
  platform's own window cleaning page, converging on postcode and
  window count first, an instant fixed price before booking, a
  frequency of four-weekly, eight-weekly, or one-off, the first date
  chosen by the person, and the charge timing stated at booking since
  services differ. 6 new source records (1730 total).

- - Pattern rows: kayak and paddleboard rental booking, fishing
  licence purchase, and tool library borrowing — completing roadmap
  actions 542, 543, and 544. The kayak row covers choosing the craft
  first, a single kayak or a paddleboard, then the duration of one
  hour, half day, or a multi-day pass, the price per craft and
  duration shown before payment with the final price confirmed before
  paying, safety gear included with a statement of what is not
  provided, a waiver signed before access with the primary renter at
  least 18, gear collected by access code from a locker or signed in
  at the base, the return deadline and late-return charge with unused
  time not refunded, confirmation on screen and by email with the
  access code, locker number, and start time, a cancellation rule
  beside the price with refund or credit at least 24 hours before the
  start, and operator cancellation for adverse weather with a full
  refund or alternative dates. The fishing licence row covers who
  needs a licence and where it applies with the fine for fishing
  without one, licence type first with the rod limit for each,
  duration of 1 day, 8 days, or 12 months with the price shown before
  payment, date of birth asked first so the junior or concession price
  is worked out, buying for someone else up to 30 days before the
  start date, delivery by email or text usually within an hour or by
  post within 10 working days with the licence number kept visible, a
  warning against unofficial sites that add a fee, replacement,
  update, and extension routes, and a phone route beside the online
  flow. The tool library row covers joining with an account created
  online and completed in person with photo identification and proof
  of address, and references where the library asks for them, a
  membership with the price and any concession stated before joining,
  borrowing from the whole collection with a catalogue showing
  availability and reservations, a loan period of commonly one week
  with renewal only where nobody is waiting, no per-tool fee for most
  of the collection, identification confirmed at pickup with hands-on
  instruction where the member is unsure, a waiver signed before
  borrowing, return in the condition received minus normal wear and
  tear with repair or replacement charged for damage or loss, and a
  borrowing history with the due date and renewal route.

- - Roadmap: three new improvement actions added — 545 eye test
  appointment booking, 546 car service and repair booking, and 547
  airport parking booking — each a genuine gap not previously named in
  the atlas, with its source position stated. Action 545 rests on six
  pages across four operators — opticians' own booking, eye-test, and
  eye-examination pages — converging on booking by branch, date, and
  time, price stated before booking, history and symptoms first, the
  prescription given at the end, and the two-year adult and yearly
  child test interval. Action 546 rests on a garage network's own
  booking page, a motoring organisation's own booking page, an
  independent garage's own servicing page, and a garage-comparison
  platform's own services page, converging on registration first,
  service type first, fixed price shown before booking, approval
  before extra work, and free cancellation before the work starts.
  Action 547 rests on two airport operators' own parking pages,
  converging on entry and exit dates first, terminal and parking-type
  choice, advance booking cheaper than drive-up, bookable up to a year
  ahead, and stated amendment and cancellation deadlines. 12 new
  source records (1724 total).

- - Pattern rows: funeral arrangement booking and prescription
  glasses ordering — completing roadmap actions 539 and 540 — plus
  an extension to the medication refill request row completing
  action 541. The funeral row covers choosing the service type
  first, burial, cremation, or direct cremation with no ceremony,
  an itemised package price before committing with third-party fees
  stated separately where they are charged separately, date, venue,
  coffin or urn, flowers, music, readings, order of service, and
  service leader chosen with the director, the same information
  shared with family elsewhere, a webcast or recording where the
  crematorium provides one, a plain statement of what can be done
  online and what needs a visit or a call, a named contact and a
  phone route beside the online flow, the death registration step
  kept visible, and after-care support and help with paperwork
  stated before confirmation. The glasses row covers saving the
  prescription once by typing the numbers or uploading a photo or
  PDF, frame first then lens type, lens material, coatings, and
  light-adaptive options chosen separately with the full price of
  the build shown before ordering, ordering now and sending the
  prescription later with the lenses made only once it is on the
  order and checked, frame measurements on the product page with the
  fitting width from try-on, a virtual try-on from a photo with
  pupillary distance, a validity window of commonly one to two years
  with an eye-exam route where none is current, a ready time per
  lens type with single-vision orders commonly ready within 5–7
  business days, a stated returns window, and a full order review
  before placing. The refill extension covers photographing a paper
  prescription and uploading it with the request, clear-shot
  guidance, a pharmacist reading the prescription and confirming
  the medicines before anything is packed, charging only for what
  the pharmacist approves, questions in the conversation kept with
  the order, and cold items travelling in a cold box held at 2 to
  8 °C.

- - Roadmap: three new improvement actions added — 542 kayak and
  paddleboard rental booking, 543 fishing licence purchase, and 544
  tool library borrowing — each a genuine gap not previously named
  in the atlas, with its source position stated. Action 542 rests on
  two watersports operators' own hire and self-service rental pages,
  converging on craft and duration first, price per hour or per pass
  shown before payment, safety gear included, waiver before access,
  and a stated late-return and cancellation rule. Action 543 rests
  on the licensing authority's own rod fishing licence page and an
  independent step-by-step buying guide, converging on licence type
  and rod count first, duration and start date, price per duration,
  buying for someone else, delivery by email, text or post, and a
  warning against unofficial sites that add a fee. Action 544 rests
  on two tool libraries' own membership and FAQ pages, converging on
  membership first with identification and references, a one-week
  loan period, renewal only where nobody is waiting, a late fee per
  day, and return in the condition borrowed with repair or
  replacement charged for damage or loss. 9 new source records
  (1712 total).

- - Library entry: beUI, an animated copy-in component set distributed
  through a component registry, with a free core under a permissive
  licence and a paid tier for extra components. Its December 2026 line
  adds 48 interface sounds with a sound control on buttons, menus,
  selects, sliders and micro-interactions — off by default, with volume
  and mute controls — plus 22 micro-interaction controls, agent-interface
  components such as prompt input, tool approval and voice orb, and a
  companion set for native mobile. Keyboard focus and reduced-motion
  support are included. 1 new source record (1703 total).

- - Roadmap: three new improvement actions added — 539 funeral
  arrangement booking, 540 prescription glasses ordering, and 541
  prescription photo upload and pharmacist check for the medication
  refill request row — each a genuine gap not previously named in
  the atlas, with its source position stated. Action 539 rests on a
  funeral director's own guide to arranging online, a funeral
  home's own pricing page, and a funeral directors' own pricing
  page, converging on service type first, itemised package prices
  with third-party fees separate, date, venue, and coffin choices,
  family sharing, webcasts for absent guests, and a phone route
  beside the online flow. Action 540 rests on an eyewear retailer's
  own prescription page, a second retailer's own step-by-step
  ordering guide, a third retailer's own ordering guide, and a
  fourth retailer's own prescription-glasses page, converging on
  frame first, lens type next, prescription by upload or typed
  numbers, production held until the prescription is checked,
  measurements shown, virtual try-on offered, and a returns window.
  Action 541 extends the medication refill request row with a
  prescription photo upload and a pharmacist check before packing,
  resting on a guide to how online medicine delivery apps work and
  a pharmacy app vendor's ordering page; its platform-source
  requirement is not yet cleared. 9 new source records (1702
  total); coverage matrix updated (two new Gap items; Full 546;
  Gap 71). No row was implemented in this run: the top improvement
  is a full pattern row, so implementation is left to the deep
  cycle.

- - Pattern rows: vacation rental booking, airport transfer booking,
  and dog training class booking — completing roadmap actions
  533, 534, and 535. The vacation rental row covers a whole home
  chosen by destination, dates, and guest count, the full price with
  cleaning and service fees shown before payment, cleaning fees
  commonly adding 15 to 20 percent, request-to-book versus instant
  booking, a cancellation policy that varies by property, a payment
  plan or escrow, and check-in confirmed a day or two before arrival
  with a lockbox code, a digital lock, or a host meeting the guest.
  The airport transfer row covers the five booking details, vehicles
  compared by size and fixed per-ride price, flight tracking with
  free waiting of commonly up to 60 minutes after landing,
  meet-and-greet, add-ons in the same booking, payment at
  confirmation, and a voucher naming the driver, vehicle, meet point,
  and support number. The dog training row covers class choice by
  the dog's age and level, a course of commonly 6 weeks of 1-hour
  sessions, small groups of commonly 4 to 7 dogs, vaccination records
  before the start date, an evaluation where the dog is reactive or
  the fit is unsure, payment in full, non-refundable registrations
  with no make-up session in the group, and room rules stated before
  booking.

- - Roadmap: three new improvement actions added — 536 fuel payment
  at the pump, 537 driverless ride booking, and 538 digital legacy
  and memorialised account — each a genuine gap not previously named
  in the atlas, with its source position stated. Action 536 rests on
  a fuel-payment app's own in-car payment page, a fleet fuel app's
  own guide, and a fuel retailer's own pay-in-app page, converging
  on station detection, pump-number selection, pre-authorisation,
  and an emailed receipt. Action 537 rests on an operator's own help
  pages for a first trip and for unlocking the doors, the operator's
  own city rides page, and an independent rider guide, converging on
  designated pickup and drop-off points, fare shown before booking,
  unlock from the app, and pull-over and support from the screen.
  Action 538 rests on a social platform's own announcement of legacy
  contacts, a guide to what happens to accounts when the owner dies,
  a guide to setting up legacy contacts across three services, and a
  guide to an inactivity-based legacy plan, converging on choosing in
  advance, a caretaker contact who cannot log in, memorialisation or
  deletion after death, and an inactivity timer with trusted contacts
  and per-service data choice. 18 new source records (1693 total),
  including three for action 344 (drone and robot delivery tracking)
  and four for action 358 (smart garden and plant care app), whose
  platform-source bars are now cleared by the operators' and apps'
  own pages.

- - Pattern rows: salon and spa appointment booking, cruise booking,
  and meal kit delivery subscription — completing roadmap actions
  471, 500, 506, 330, and 489. The salon and spa row completes the
  duplicate pair 471 and 500 with one row, and the meal kit row
  completes the duplicate pair 330 and 489 with one row; action 417
  stays superseded by 330. The salon row covers location then service
  with duration and price, practitioner choice or no preference, only
  genuinely free times, couples treatments and spa day packages,
  deposits of commonly forty to fifty percent with the refund window
  stated, card on file charged only when the cancellation terms are
  broken, a twenty-four hour change notice and a ten to fifteen minute
  late-arrival grace period, and bookings that confirm at once versus
  requests the salon reviews first. The cruise row covers itinerary
  then cabin by category with deck and position stated, fare types
  named by what they include with the total price beside the headline
  fare, a deposit with the final-payment date stated and warned
  before, passenger details as on the travel documents, dining and
  extras priced and optional, a stepped cancellation schedule tied to
  the final-payment date, and pre-cruise check-in with documents,
  onboard account payment, arrival time, and boarding pass. The meal
  kit row covers plans, recipes, and prices browsable before any
  account, plan choice by meals per week, servings, and price per
  serving, a weekly menu with a stated cutoff and a save
  confirmation, skipping a week with the cutoff stated, pausing
  without losing credits or settings, cancelling online through the
  same channel with the last delivery date shown, and the opt-out
  weekly renewal stated plainly at signup.

- - Roadmap: three new improvement actions added — 533 vacation
  rental booking, 534 airport transfer booking, and 535 dog training
  class booking — each a genuine gap not previously named in the
  atlas, with its source position stated. Action 533 rests on a
  home-rental platform's own guest guide (a holiday-home platform's
  own help page), a rental-by-owner guide, and a finance guide to
  booking a home rental, converging on whole-home choice, fees and
  deposit shown before payment, staged payment, and self check-in.
  Action 534 rests on a transfer platform's own five-step booking
  guide and three transfer services' own pages, converging on route
  then vehicle then flight details, fixed per-ride prices, flight
  tracking, meet-and-greet, and free waiting on delays. Action 535
  rests on three training schools' own class pages and a school's own
  first-class guide, converging on level then schedule, small groups,
  vaccination records, payment in full, and no-refund and no-make-up
  rules. 22 new source records (1675 total).

- - Component libraries: Effect UI recorded — a frontend library in public
  preview since November 2026, built on the Elm Architecture with
  self-contained components, explicit state transitions, and side effects
  handled as values; the same components target web and terminal hosts, and
  the headless kit covers 41 components. Not yet published to the package
  registry, under the MIT licence; the entry states the preview status and
  the need to check the current version and preview terms before adopting.

- - Pattern rows: cooking class booking, dance class booking, and ski
  lesson booking — completing roadmap actions 519, 520, and 521. The
  cooking row covers class then date, the full price per person or per
  group, dietary needs declared at booking, payment in full or on host
  acceptance, stated cancellation cutoffs, gift vouchers, and multi-week
  courses sold as one booking. The dance row covers style then level then
  format, term versus drop-in with class cards between them, live
  timetables with capacity and waitlists, trial or first classes, age
  bands with guardian booking for under-18s, what to wear and bring, a
  stated cancellation cutoff, and make-up within a stated window rather
  than a refund. The ski row covers resort and dates then level then
  lesson type, group versus private lessons, the lift pass stated as
  separate, equipment as an add-on, the meeting point on the
  confirmation, children's age limits, booking ahead, and stepped
  cancellation.

- - Roadmap: three new improvement actions added — 530 zoo ticket booking,
  531 tattoo appointment booking, and 532 horse riding lesson booking —
  each a genuine gap not previously named in the atlas, with its source
  position stated. Action 530 rests on a zoo's own tickets page (opened
  and verified), a zoo's own price list, three ticketing platforms' own
  entry-ticket pages (one opened and verified), and three visitor guides
  covering timed slots, date-based pricing, concession bands, change and
  refund terms, re-entry rules, and encounters and feeding times,
  clearing its platform-source requirement. Action 531 rests on a studio's
  own booking, deposit and aftercare page (opened and verified), a
  studio's own booking page (opened and verified), a booking platform's
  own tattoo page (opened and verified), a studio's own booking and
  deposit policy page (opened and verified), a studio's own appointment
  page on a scheduling platform, two studios' own booking policies, a
  studio's own terms page, and an aftercare guide, clearing its
  platform-source requirement. Action 532 rests on a riding school's own
  booking page (opened and verified), a lesson platform's own riding page
  (opened and verified), a second riding school's own booking page, a
  third riding school's own pricing and cancellation page, a riding
  school's own terms page, a riding school's own policy document, a
  riding centre's own rules document, a riding school's own barn rules
  page, and a guide comparing operators' own weight, age, and cost rules,
  clearing its platform-source requirement. 26 new source records (1652
  total).

- - Standards outlook: two further 2026 cross-browser features recorded
  — `progress()` and `alpha()` — bringing the year’s completed set to
  eleven. `progress()` returns a ratio for one value’s position between
  two others, clamped between 0 and 1, so a fill, a colour, or a size can
  follow a slider, a scroll position, or a meter value without a script.
  `alpha()` adjusts the opacity of an origin colour, so a translucent
  variant of a token colour needs no hand-computed copy. 1 new source
  record (1626 total).

- - Pattern rows: yacht and boat charter booking, wedding venue booking,
  music lesson booking, and dental appointment booking — completing
  roadmap actions 516, 517, 518, and 377. The charter row covers vessel
  then dates, the full price with deposit and extras, a time-limited
  hold, bareboat, skippered or crewed choice, staged deposit, stepped
  cancellation, and the security deposit at check-in. The venue row
  covers budget, guest count and dates, tours before booking, capacity
  per setup, a written quote with the full total, a courtesy hold, a
  deposit of commonly 25 to 50 percent, staged balance, and tiered
  cancellation. The music row covers instrument then tutor then time,
  trial or first-lesson offers, recurring series and packages, payment
  reserved until the tutor confirms, 24 hours' notice to cancel or
  reschedule, and recordings and materials afterwards. The dental row
  covers patient type then treatment then dentist then time, live slots
  only with the first available first, details after the slot, the
  practice's own change rules, and reminders carrying a reschedule route;
  it clears the platform-source requirement that has held action 377 open
  since the 2026-11-16 review. 31 new source records (1625 total).

- - Roadmap: three new improvement actions added — 527 MOT test booking,
  528 aquarium ticket booking, and 529 physiotherapy appointment booking
  — each a genuine gap not previously named in the atlas, with its source
  position stated. Action 527 rests on a garage chain's own booking page
  (opened and verified), a comparison platform's own booking page (opened
  and verified), a second chain's booking terms and questions page, a cost
  guide stating the maximum fees and retest rules, a failed-test guide,
  and a due-date and reminder guide, clearing its platform-source
  requirement. Action 528 rests on an aquarium's own questions page
  (opened and verified), a ticketing platform's own entry-ticket page
  (opened and verified), and six visitor guides covering timed slots,
  date- and time-based pricing, concession bands, change and refund terms,
  and re-entry rules, clearing its platform-source requirement. Action 529
  rests on a booking platform's own patient guides (opened and verified),
  a clinic's own appointments page, a clinic group's own questions page,
  a clinic's own online booking page, a public health service's own
  physiotherapy appointment page, and three clinics' own terms and
  cancellation policies, clearing its platform-source requirement.

- - Functional motion: GPU-drawn live HTML effects recorded — a November
  2026 major animation-library release draws live HTML in a WebGPU canvas
  with motion blur, lens blur, and fog, effects CSS cannot produce; the
  drawn content keeps text selection, focus, events, and the
  accessibility tree. Rules added: the plain-DOM presentation stays the
  base with the effect only where supported (Chrome 157 and later), the
  effect stays decorative and never carries meaning, and it switches off
  under reduced motion. One new source record (1582 total).

- - Roadmap: two new improvement actions added — 525 vehicle registration
  renewal and car tax payment and 526 conversational companion safeguards
  for minors — each a genuine gap not previously named in the atlas, with
  its source position stated. Action 525 rests on the vehicle licensing
  authority's own vehicle tax service page (opened and verified), a
  motoring association's guide to taxing a car, a guide to renewing a
  vehicle registration certificate, a walkthrough of taxing a car online,
  and a guide to taxing a car, declaring it off the road, and claiming a
  refund, clearing its platform-source requirement. Action 526 rests on a
  chatbot provider's own announcement of parental controls (opened and
  verified), a guide to setting up a chatbot's parental controls, a
  child-safety organisation's guide to a chatbot's parental controls, a
  guide to a chatbot's two layers of teen protection, a safety guide to
  companion apps for parents, a parent's guide to companion apps and
  chatbots, and a guide to chatbots, children, and safe settings, clearing
  its platform-source requirement. Three open actions are unblocked by new
  platform sources recorded this run: 330 meal kit delivery subscription,
  366 house moving and removals booking, and 471 and 500 salon and spa
  appointment booking. No row was implemented in this run: the top
  improvement is a full pattern row, so implementation is left to the deep
  cycle. 24 new source records (1594 total).

- - Standards outlook: `@scope` cross-browser completion recorded — the
  at-rule limits a block of rules to part of the document with an
  optional lower boundary, so component styles stay inside their own
  subtree; completed in Safari 26.4 (24 March 2026) after Chrome 118 and
  Firefox 146. Two new source records (March 2026 release notes; 2026 CSS
  roundup).
- - Pattern rows: tennis and padel court booking, self-storage unit
  rental booking, and campervan rental booking — completing roadmap
  actions 513, 514, and 515. The court row covers court then slot from a
  live grid, price per court hour with peak and off-peak rates, slot
  length and player count, lessons only when coach and court are both
  free, court rules confirmed at booking, and 24-hour cancellation with
  a refund tier. The storage row covers facility then size with a size
  guide, the full first payment before booking, free reservation or full
  online rental with electronic signing, a gate code and unit number by
  email, same-day move-in during access hours, and month-to-month
  billing with notice to leave. The campervan row covers vehicle then
  dates, the total with minimum hire and mileage stated before payment,
  deposit or full payment with a security bond, driver rules and
  physical documents at pick-up, a handover walkthrough with the
  condition recorded, and stepped cancellation with no refund for early
  return. Three stale 'gap only' references fixed in the new rows
  (escape room in the court row; luggage storage in the storage and
  campervan rows). The peer-to-peer rental platform page behind action
  515 was opened and verified live again this cycle and matches its
  existing record. Coverage matrix updated (three rows to Full; three
  new Gap items; 522 pattern rows; Full 533; Gap 69).

- - Roadmap: three new improvement actions added — 522 theatre ticket
  booking, 523 campsite pitch booking, and 524 swimming lesson booking —
  each a genuine gap not previously named in the atlas, with its source
  position stated. Action 522 rests on a ticketing platform's own page
  (opened and verified), a production's own box-office page (opened and
  verified), a ticketing platform's step-by-step booking guide, a
  theatre operator's own online booking guide, and a theatre operator's
  own terms page, clearing its platform-source requirement. Action 523
  rests on a campsite operator's own pitch page (opened and verified), a
  booking platform's own pitch listing page, a campsite operator's own
  booking FAQ, a campsite operator's own booking terms, and a second
  campsite operator's own FAQ, clearing its platform-source requirement.
  Action 524 rests on a swim school's own enrolment page (opened and
  verified), a leisure centre's own swim school page, a lesson-booking
  platform's own page for swim schools, a guide to swim school booking
  software, and a swim school's own terms page, clearing its
  platform-source requirement. 15 new source records (1567 total).

- - Standards outlook: `display: grid-lanes` added to the single-engine additions — the declaration gives masonry-style layouts in pure CSS, placing each item in the shortest column, and shipped in Safari 26.4 (24 March 2026), with Chrome, Edge, and Firefox still behind a flag; `fit-tolerance` controls how strictly items stay in source order, renamed from `flow-tolerance` in Safari 27.2 (October 2026). Practical stance: progressive enhancement behind `@supports (display: grid-lanes)` with a CSS-columns fallback, verifying keyboard order where item order matters.

- - Standards outlook: `contrast-color()` added to the 2026 cross-browser list — the function completed the cross-browser set in 2026 (Chrome 147, Firefox 146, Safari 26), picking a text colour with guaranteed contrast against any background, so a badge or chip keeps readable text without a hand-picked pair for each background.

- - Standards outlook: `random()` added to the 2026 cross-browser list — the function completed the cross-browser set in 2026 (Chrome 156, Safari 26.2, Firefox 161, 24 November 2026), picking a value inside a range directly in the stylesheet, so scattered cards, varied sizes, or jittered rotation need no script; each element keeps its own value, and a shared key keeps one value across elements.

- - Pattern rows: luggage storage booking, escape room booking, and pet
  sitting and dog walking booking — completing roadmap actions 507, 508,
  and 509. The luggage storage row covers map search with hours and
  price, the full price before booking, cover with stated limits and
  exclusions, an identification-checked tagged handover, collection
  inside opening hours, and free cancellation before drop-off. The
  escape room row covers room then slot from a live calendar, private or
  shared stated before payment, per-person price with the group total, a
  digital waiver before arrival, early arrival with a fixed end time,
  and 48-hour cancellation or final-sale terms. The pet sitting and dog
  walking row covers service-first choice with per-unit pricing,
  profiles with a calendar before contact, a free meet and greet before
  payment, payment held until confirmed, live updates with photos, and
  one review per booking. Two stale 'gap only' references fixed in
  `catalog/patterns.md` (tradesperson in the home cleaning row; pet
  sitting in the pet grooming row). Coverage matrix updated (three rows
  to Full; three new Gap items; 519 pattern rows; Full 530; Gap 69).

- - Roadmap: three new improvement actions added — 519 cooking class
  booking, 520 dance class booking, and 521 ski lesson booking — each a
  genuine gap not previously named in the atlas, with its source
  position stated. Action 519 rests on a class-booking platform's own
  page (opened and verified), a cookery school's own booking guide
  (opened and verified), two cookery schools' own class pages, a virtual
  class platform's own page, a regional booking platform's own page, a
  cookery school's own terms page, and a booking-software guide,
  clearing its platform-source requirement. Action 520 rests on a dance
  school's own how-it-works page (opened and verified), two dance
  schools' own class and pricing pages, a class-booking platform's own
  user guide, a dance-school booking software page, a dance school's own
  rules, a first-lesson guide, and a dance school's own FAQ, clearing
  its platform-source requirement. Action 521 rests on a platform's own
  how-to-book page (opened and verified), a platform booking guide, two
  resort lesson pages (the second opened and verified), two ski-school
  pages, an operator's own lesson page, and a resort lesson guide,
  clearing its platform-source requirement. 24 new source records (1549
  total).

- Standards outlook: `field-sizing: content` recorded as the seventh
  feature to complete the cross-browser set during 2026 — a text field
  sizes itself to its content, so a composer or comment box grows as the
  person types without a resize script, with a minimum and maximum height
  to bound growth and the script kept only as a fallback behind a feature
  query.

- Standards outlook: June 2026 single-engine additions — `focusgroup`
  for declarative arrow-key navigation in composite widgets,
  `text-fit` for font sizing that fills its containing box, and
  `background-clip: border-area` for native gradient borders —
  recorded with a one-engine caution and fallback guidance.

- Pattern rows: tradesperson and plumber booking, ski pass
  purchase, and online tutoring session booking — completing
  roadmap actions 369, 501, and 502. The tradesperson row
  covers finding a verified local tradesperson, describing the
  job with photos, comparing written quotes, credentials checked
  before booking and again on arrival, the agreed price in
  writing, and payment only after sign-off. The ski pass row
  covers day, multi-day, and season passes, price by date band
  and age, advance-purchase savings, a reusable resort card, and
  the cancellation deadline and cover stated before payment. The
  tutoring row covers choosing a tutor by subject, level, and
  availability, a trial lesson, a recurring weekly series, price
  per lesson and plan, a lesson balance, parent booking for a
  child, and free cancellation up to a stated notice period.

- Roadmap: three new improvement actions added — 516 yacht and
  boat charter booking, 517 wedding venue booking, and 518 music
  lesson booking — each a genuine gap not previously named in the
  atlas, with its source position stated. Action 516 rests on an
  operator's own online-reserve page (opened and verified), a
  platform booking guide, a broker booking guide, an operator
  booking page, an operator FAQ, platform terms, two operator
  FAQs, and operator terms, clearing its platform-source
  requirement. Action 517 rests on two venue operators' own FAQs,
  a venue-booking platform's own page (opened and verified), a
  venue operator's own FAQ, a marketplace venue listing, a venue
  operator's own step-by-step guide, two step-by-step guides, and
  a marketplace guide, clearing its platform-source requirement.
  Action 518 rests on three music-lesson platforms' own pages
  (the first opened and verified), two music-school software
  pages, a guide comparing scheduling software for music
  teachers, and an operator policy document, clearing its
  platform-source requirement. Coverage matrix updated (three rows
  to Full; three new Gap items; 516 pattern rows; Full 527;
  Gap 69). 25 new source records (1523 total).

- Pattern rows: home cleaning service booking, driving test
  booking, and pet grooming appointment booking — completing
  roadmap actions 510, 511, and 512. The home cleaning row
  covers service then size, a fixed price up front, a named
  cleaner who accepts the booking, payment held or taken only
  after the clean, free cancellation before a stated notice
  period, and a missed-item report within 24 hours. The driving
  test row covers booking it yourself, licence and theory
  numbers first, centre then date, the fee shown before payment,
  a 24-week window with Monday releases, change or cancel up to
  3 working days before, and the official service as the only
  route. The pet grooming row covers service then size, a pet
  profile before booking, free slots only, a request the salon
  approves, a deposit stated before payment, and early arrival
  with handling notes.

- Roadmap: three new improvement actions added — 513 tennis
  and padel court booking, 514 self-storage unit rental
  booking, and 515 campervan rental booking — each a genuine
  gap not previously named in the atlas, with its source
  position stated. Action 513 rests on a court booking
  platform's own page, a club court booking system's own page,
  a court booking platform's own page (opened and verified),
  a racket-sport booking platform's own page, and a court
  booking system's own page, clearing its platform-source
  requirement. Action 514 rests on a guide to how storage
  units work, a storage comparison platform's own FAQ, a
  storage operator's own online rental page (opened and
  verified), a storage facility's own guide, and a storage
  provider's own guide, clearing its platform-source
  requirement. Action 515 rests on a guide to how RV rental
  works, a peer-to-peer rental platform's own page (opened and
  verified), a campervan rental company's own page, and two
  hire operators' own FAQs, clearing its platform-source
  requirement. Coverage matrix updated (three rows to Full;
  three new Gap items; 513 pattern rows; Full 524; Gap 69).
  15 new source records (1498 total).

- Standards outlook: the `:open` pseudo-class completed the
  cross-browser set in May 2026, when the last engine shipped it —
  it matches any element with an open semantic state (a dialog, a
  disclosure, a select, or an open picker), so an open state can
  restyle its trigger, its label, or the page itself without a
  script toggling classes. 1 new source record (1483 total).

- Roadmap: three new improvement actions added — 510 home
  cleaning service booking, 511 driving test booking, and 512
  pet grooming appointment booking — each a genuine gap already
  named in the coverage-matrix Gap cell, with its source
  position stated. Action 510 rests on a cleaning platform's
  own how-it-works page, a second platform's own how-it-works
  page, a cleaning service's own page, a cleaning app's own
  booking guide, and an hourly cleaning provider's own page,
  converging on service then size, a fixed price shown up
  front, a named cleaner who accepts the booking, payment held
  or taken only after the clean, free cancellation before a
  stated notice period, and the same cleaner on repeat visits,
  with the platforms' own pages clearing the platform-source
  requirement. Action 511 rests on the official booking
  service's own page, a state government booking page, an
  official-test booking guide, a driving school's step-by-step
  guide, and a government online-services page, converging on
  booking it yourself, licence and theory numbers first,
  centre then date, the fee shown before payment, a 24-week
  window with Monday releases, change or cancel up to 3 working
  days before, and the official service as the only route, with
  the official service's own page clearing the platform-source
  requirement. Action 512 rests on a pet-care platform's own
  booking guide, a grooming booking platform's own customer
  guide, a salon booking platform's own page, a step-by-step
  booking guide, and a doorstep services help page, converging
  on service then size, a pet profile before booking, free slots
  only, a request the salon approves, a deposit stated before
  payment, and early arrival with handling notes, with the
  platforms' own pages clearing the platform-source
  requirement. Coverage matrix unchanged (all three items were
  already listed as Gap; 510 pattern rows; Full 521; Gap 69).
  15 new source records (1482 total).

- Agentic interfaces: behaviour primitives with an agent bridge — a
  public-beta library from November 2026 splits interaction behaviour
  (popup, selection, typeahead, roving focus, focus recovery, reordering,
  resizing, listbox, virtualised list) from rendered markup into more
  than 50 reusable functions, rendered through adapters for five
  frameworks; its agent bridge lets an agent read live component state
  and invoke actions through snapshot, act, and query tools, with change
  callbacks marking agent-sourced changes so the host can inspect or
  cancel them. 1 new source record (1467 total).

- Roadmap: three new improvement actions added — 507 luggage
  storage booking, 508 escape room booking, and 509 pet sitting
  and dog walking booking — each a genuine gap not previously
  named in the atlas, with its source position stated. Action 507
  rests on a luggage service's own page (opened and verified),
  a storage-network review, a comparison guide, a station storage
  guide, and a four-platform comparison, clearing its
  platform-source requirement. Action 508 rests on a venue
  operator's own FAQ, two further venue FAQs, a fourth venue's
  FAQ, and a step-by-step booking guide, clearing its
  platform-source requirement. Action 509 rests on a care
  platform's own booking page, a second platform's own
  how-it-works page, a sitter-app feature guide, a store listing,
  and a professional sitting service's step-by-step guide,
  clearing its platform-source requirement. Coverage matrix
  updated (three new Gap items; 510 pattern rows; Full 521;
  Gap 69). 15 new source records (1466 total).

- Standards outlook: the 2026 cross-browser set gains a fifth feature
  — the CSS Custom Highlight API, Baseline newly available since
  March 2026 (Firefox 149 completing the set), which paints search
  matches and annotations from ranges registered in script, styled
  with `::highlight()`, without inserting wrapper elements into the
  document; presentation only, never the sole carrier of meaning.
  1 new source record (1451 total).

- Standards outlook: the November 2026 cross-browser additions now
  also record four further features that completed the cross-browser
  set during 2026 — `text-box` for trimming the space around text so
  a label sits evenly in a button or chip, `sibling-index()` and
  `sibling-count()` for styling an item by its position among its
  siblings, container style queries for restyling children from a
  custom property value on their container, and `shape()` for
  responsive clip paths with percentages and calculated lengths.
  1 new source record (1450 total).

- Roadmap: three new improvement actions added — 504 car insurance
  quote and purchase, 505 pregnancy tracking, and 506 cruise
  booking — each a genuine gap already named in the coverage-matrix
  Gap cell, with its source position stated. Action 504 rests on an
  insurer's own quotation journey guidance (opened and verified), an
  online buying guide, a cover-level comparison guide, a
  plain-language price-factor guide, and a cancellation and refund
  guide, clearing its platform-source requirement; it supersedes
  actions 442 and 479, which specified the same row without a
  platform source. Action 505 rests on two health-service antenatal
  appointment guides (one opened and verified), a pregnancy-app
  feature guide, a store listing, and a health-data privacy guide,
  clearing its platform-source requirement; it supersedes action
  374. Action 506 rests on a cruise line's own booking help page
  (opened and verified), two booking guides, a final-payment and
  cancellation guide, a payment and refund rules guide, and a
  booking advice page, clearing its platform-source requirement.
  Coverage matrix unchanged (510 pattern rows; Full 521; Gap 66).
  16 new source records (1449 total).

- Patterns: the Install prompt row now records the Web Install API —
  the browser-owned install element, preferred when the standard
  label and presentation fit because the browser renders it, and the
  scripted install method called from the click handler, with the
  older prompt event as fallback where the newer entry points are
  absent. Both are desktop-only in the browser that ships them
  (stable November 2026), need a web app manifest, and complete
  installation only through browser-controlled consent. 2 new source
  records (1433 total).

- Primitives: the Dialog row now records invoker commands — a button
  wires to a dialog or popover declaratively with commandfor and
  command (show-modal, close, and request-close for dialogs;
  show-popover, hide-popover, and toggle-popover for popovers), so
  opening and closing need no script and the browser keeps the focus
  and state handling. Only a button can be an invoker, and older
  browsers need a script fallback. 1 new source record (1431 total).

- Roadmap: actions 501 and 502 strengthened with further sources.
  The ski pass purchase action (501) gains five records — a
  pass-type comparison guide, a resort-area lift-ticket guide, a
  resort-area pass guide, and two resort pass-shop and FAQ pages —
  clearing its platform-source requirement, so the row is ready to
  be written; the earlier statement that it had no platform or
  standards source is corrected. The online tutoring session
  booking action (502) gains four records — a trial-booking guide,
  a lesson-management policy, a tutoring pricing page, and an
  operator policy page — adding lesson balances and parent booking
  for a child to its rules. 9 new source records (1430 total).

- Roadmap: three new improvement actions added — 501 ski pass
  purchase, 502 online tutoring session booking, and 503 driving
  lesson booking — ordered by coverage impact, each a genuine gap
  with its source position stated: the ski pass action rests on a
  lift-pass price guide, a lift-pass savings guide, a resort
  dynamic-pricing guide, and a resort price list converging on pass
  types, advance-purchase savings, dynamic pricing, and season
  validity, with no platform or standards source yet; the tutoring
  action on a tutoring service's terms, a tutoring provider's
  enrolment agreement, two tutoring platform booking guides, and a
  booking guide for tutors converging on trial lessons, recurring
  weekly series, twenty-four to forty-eight hour cancellation
  windows, and credit expiry, with the service terms clearing the
  platform-source requirement; the driving lesson action on a
  driving school's terms, a driving school's booking questions, a
  booking guide for driving schools, and an intensive-course terms
  document converging on instructor and car choice, block bookings,
  twenty-four to forty-eight hour cancellation windows, and test-day
  car hire, with the school terms clearing the platform-source
  requirement. Coverage matrix updated (three new Gap items; 510
  pattern rows; Full 521; Gap 66).

- Patterns: the Medication refill request row in
  `catalog/patterns.md` gains eligibility-before-button rules —
  one plain eligibility state per prescription, no primary refill
  action on a blocked prescription, secondary actions instead, and
  blocked prescriptions kept visible on their cards — completing
  roadmap action 444, whose platform-source requirement is cleared
  by a repeat-prescription service page, a surgery
  repeat-prescription page, a health-service pharmacy services
  page, an online refill guide, and an online pharmacy guide. 18
  new source records (1421 total).

- Conversational interfaces: assistant-app navigation in
  `trends/2026/conversational-interfaces.md` — a bottom tab bar
  for multi-destination assistant apps, with pinnable tool
  shortcuts, long-press recents, and history kept behind a menu.
  2 new source records (1403 total).

- Patterns: three new pattern rows in `catalog/patterns.md` —
  Meditation and mindfulness app, Restaurant waitlist
  management, and Timed cart-hold — completing roadmap actions
  360, 375, and 483, all ready to be written from earlier
  reviews. Roadmap: three new improvement actions added — 498
  golf tee time booking, 499 national park pass purchase, and
  500 salon and spa appointment booking — ordered by coverage
  impact, each a genuine gap with its source position stated;
  the golf and park pass actions clear their platform-source
  requirements, the salon and spa action has five converging
  policy pages and no platform source yet. Coverage matrix
  updated (509 pattern rows; Full 521; Gap 63). 12 new source
  records (1401 total).

- Roadmap: three new improvement actions added — 495 birth
  registration and birth certificate, 496 divorce application,
  and 497 pet insurance claim — ordered by coverage impact, each
  a genuine gap with its source position stated: the birth
  registration action rests on three council registration pages
  and a provincial government newborn-bundle page; the divorce
  action on two legal guides to filing online, a regional
  online-filing guide, and an online-divorce guide; the pet
  insurance claim action on two insurer claim pages, two claim
  guides, and an insurer claim walkthrough. Two further topics
  researched this run — golf tee time booking and national park
  pass purchase — are held as next-cycle candidates. Coverage
  matrix gains three new Gap items (Gap 64). 13 new source
  records (1389 total).

- Standards outlook: November 2026 cross-browser additions in
  `trends/2026/standards-outlook.md` — media element
  pseudo-classes for playback-state styling, `:state()` for
  custom-element states, `light-dark()` for scheme-aware colour
  in one declaration, `text-wrap: balance` for headline line
  lengths, and layout-affecting `zoom`; with the practical
  stance of keeping a fallback for older engines and keeping
  state visible in the markup.

- Patterns: new restaurant table reservation row in
  `catalog/patterns.md` (action 478 implemented): one reservation
  entry point in a fixed position on every page, shown times as
  candidates until the service confirms a compatible table, a
  failed last check keeping the chosen time visible with nearby
  times offered, a fully-booked state offering a waitlist place,
  nearby times and the walk-in policy, confirmation on screen and
  by message at once, a reminder a day or two ahead, and a direct
  modify-or-cancel link. Coverage matrix updated (507 pattern
  rows; Full 518; Gap 61).

- Roadmap source positions strengthened: action 360 (meditation
  and mindfulness app) gains four records — a reference guide
  and encyclopedia entry, a product guide on calm wellbeing
  interfaces, and a planning guide — clearing its
  platform-or-standards requirement, so the row is ready to be
  written. Action 365 (fantasy sports app) gains five records —
  two draft-room walkthroughs, an official game-guidelines page,
  a league beginner guide, and a rules guide. Action 366 (house
  moving and removals booking) gains five records — a
  quote-accuracy guide, a step-by-step move-process guide, a
  transit-cover and waiver guide, a fixed-price-versus-hourly
  comparison, and a moving FAQ. Action 369 (tradesperson and
  plumber booking) gains five records — a booking-platform
  customer guide, a quote-comparison guide, two pricing guides,
  and a booking-platform terms document — clearing its
  platform-source requirement. Action 372 (wedding invitation
  RSVP) gains five records — an RSVP wording guide, a guest-side
  reply guide, platform help documentation for reply tracking
  and changes, a reply-tracking guide, and a meal-choice guide.
  Action 375 (restaurant waitlist management) gains five
  records — a platform waitlist integration overview and
  entry-creation method documentation, a platform feed
  specification, two waitlist guides, and a host-stand workflow
  document — clearing its platform-source requirement, so the
  row is ready to be written. Action 483 (timed cart-hold) gains
  three records — a cart-reservation guide, a platform
  reservation document, and a backend reservation guide —
  clearing its platform-source requirement, so the row is ready
  to be written. Action 484 (wedding registry and gift list)
  gains three records — three registry guides converging on
  universal versus single-store lists, price tiers, group
  gifting, cash funds and experiences, a single shareable link,
  and tracking of what arrives. Six researched topics added no
  new action: meditation and mindfulness app, fantasy sports app,
  house moving and removals booking, tradesperson and plumber
  booking, wedding invitation RSVP, and restaurant waitlist
  management are all already tracked by open actions 360, 365,
  366, 369, 372, and 375. 35 new source records (1375 total).

- Resources: new ArtisanPack UI entry in
  `resources/libraries.md` — a design-system line (1.0, November
  2026) shared by three component libraries, with one markup, one
  API, and one set of styles, and tokens rebuilt on the W3C Design
  Tokens format. 1 new source record (1306 total).

- Resources: new Industrial Experience entry in
  `resources/libraries.md` — an industrial design-system line
  (v6.0.0, November 2026) adding List and Info page components and a
  shared status vocabulary whose square information icon keeps status
  readable without relying on colour alone. 1 new source record
  (1305 total).

- Roadmap source positions strengthened: action 350 (digital
  business card sharing) gains four records — a contactless card
  guide, a six-method sharing comparison, a digital card product
  page, and an NFC card guide citing platform NFC documentation,
  all converging on QR code, NFC tap, link, and wallet pass sharing
  with no app needed by the recipient, one-tap save, and edit-once
  updates; a direct platform or standards record is still needed
  before the row is written. Action 478 (restaurant table
  reservation) gains eight records — a platform reservation feed
  specification and its companion availability specification, two
  reservation-platform widget documentation sources, and four
  booking guides converging on hold lengths, deposits, and waitlist
  offers — clearing its platform-source requirement, so the row is
  ready to be written. Action 485 (home cleaning service booking)
  gains three records — a booking-platform customer guide, a
  marketplace booking guide, and a cleaning-service booking page
  converging on price shown before confirming, recurring cadence,
  a named cleaner with rating, entry instructions carried forward,
  and a stated cancellation cutoff; a platform or standards source
  is still needed before the row is written. Three researched topics
  added no new action: meal kit delivery subscription is already
  covered by actions 330, 417 (superseded by 330), and 489; home
  cleaning service booking by actions 294 (merged into 485), 402,
  and 485; restaurant table reservation by actions 370 (merged
  into 478), 418 (superseded by 370), and 478. Coverage matrix
  unchanged. 15 new source records (1340 total).

- Roadmap: three new improvement actions added (492 lost property
  reporting, 493 online will creation, 494 community sports league
  team registration), ordered by coverage impact, each a genuine gap
  with its source position stated; the lost property action rests
  on an airline's lost-property form, a lost-property registry's
  reporting guide, a travel guide, and a tracking guide comparing
  airport procedures; the will action on two legal guides to
  validity and execution, a step-by-step will-making guide, and a
  will-creator feature guide; the league action on four league
  registration platforms with convergent rules. Roadmap source
  positions strengthened: action 287 (driving test booking) gains
  five records (five convergent booking guides, including the
  self-booking-only rule in force since May 2026 and the weekly
  slot release) and action 329 (home solar energy monitoring)
  gains two records (a solar monitoring guide and an
  energy-dashboard setup guide). Coverage matrix unchanged (all
  three new action names already listed as gaps; 506 pattern rows;
  Full 517; Gap 62). 19 new source records (1325 total).

- Trends: new "Agent–user event stream" section in
  `trends/2026/agentic-ux.md` — one ordered stream of structured
  events between the agent and the watching surface, rendered by the
  host as steps, progress, and approval requests, with the AG-UI
  protocol named as one open implementation; distinct from
  agent-described screens, which describe a surface for the host to
  draw, and from server-supplied interfaces, where the server draws
  the surface itself. 1 new source record (1304 total).

- Roadmap: three new improvement actions added (489 meal kit
  delivery subscription, 490 council tax payment and discount
  application, 491 home EV charger scheduling), ordered by coverage
  impact, each a genuine gap with its source position stated; the
  meal kit action rests on a research-institute study (950+ hours
  of testing, 128 sessions across six leading services, 350+
  guidelines), the council tax action on central-government tax
  pages and five council service pages with convergent rules, and
  the EV charger action on five vendor and app pages with
  convergent rules. Implementation of the new actions is left to
  the deep cycle. Coverage matrix unchanged (all three name gaps
  already listed; 506 pattern rows; Full 517; Gap 62). 8 new source
  records (1303 total).

- Roadmap: eight duplicate pattern-row actions merged into their keeper
  actions this review (328 school lunch ordering into 476, 279 university
  admissions application into 477, 294 home cleaning service booking into
  485, 370 restaurant table reservation into 478, 359 salon and spa
  appointment booking into 471, 285 wedding registry and gift list into
  484, 458 volunteer shift signup into 332, 291 timed cart-hold into 483),
  each merged note carrying the outgoing action's unique rules so nothing
  is lost; the connected-device prompt name collision resolved by renaming
  action 439 to connected-device action offer, now listed as a gap;
  partial implementation recorded for actions 297 (multiplayer game lobby
  and matchmaking) and 333 (peer-to-peer payment), whose rows cover the
  core flow but not the remaining rules; three new improvement actions
  added (486 pet adoption application trial-adoption, transfer and reply
  rules, 487 school lunch ordering one-checkout, provider-list, balance
  and eligibility rules, 488 water utility bill payment autopay, paperless
  and shutoff-notice rules), each extending a row specified by an open
  action with rules drawn from this review's convergent sources. Roadmap
  source positions strengthened: action 304 (pet adoption application)
  gains five records (a rescue-platform guide, shelter-portal
  documentation, a form-template guide, and two shelter process pages);
  action 476 (school lunch ordering) gains four vendor ordering-platform
  records (the fifth platform already recorded); action 373 (water utility
  bill payment) gains five records (three utility provider pages and two
  vendor billing guides); action 477 (university admissions application)
  gains two records (a vendor applicant-portal page and a single-university
  admissions guide, regional concentration remaining); action 462 (home
  care coordinator rostering) gains three vendor rostering records; action
  308 (vehicle registration renewal and car tax payment) gains three
  official government service pages with convergent rules. Coverage matrix
  updated (one new gap name, Connected-device action offer; 506 pattern
  rows; Full 517; Gap 62). 26 new source records (1295 total): the 22
  from this review plus two primary platform records for the Android 17
  resizability rule already stated in `layouts/tablet.md`, closing the
  item held pending a primary platform source, and two records for the
  airport self-service bag drop pair (actions 448/480) — a standards
  handbook and an industry guide — which stays inventoried as a live
  duplicate pair for a later cycle.

- Delivery slot picker row in `catalog/patterns.md`: where a delivery
  window closes the same day, the time left before the cut-off is shown
  as a live countdown, not only as a clock time, so the person can tell
  at a glance whether the window is still reachable; drawn from a 2026
  checkout usability benchmark covering 44,000+ scored flows, which
  found 83% of the leading sites show no countdown. No new source
  record: the benchmark is already recorded in
  `resources/sources.json`.

- Roadmap: three new improvement actions added (483 timed
  cart-hold, 484 wedding registry and gift list, 485 home cleaning
  service booking), ordered by coverage impact, each a genuine gap
  with its source position stated; the cart-hold action rests on a
  platform help page for reserved carts and countdown timers, two
  vendor guides on cart reservation, and a storefront guide on
  honest timer wording, the registry action on a vendor wishlist
  guide, an agency registry-planning case study, and a
  single-designer registry redesign with convergent rules, and the
  cleaning action on a single-author design study, a vendor build
  guide, a single-designer case study of package drop-offs, and an
  agency guide with convergent rules. Implementation of the new
  actions is left to the deep cycle. Coverage matrix updated (one
  new row to Full; 506 pattern rows; Full 517; Gap 61). 9 new source
  records (1269 total).

- Roadmap source positions strengthened: action 290 (online will
  creation) gains a fifth convergent case study — a guided
  will-creation application with a plain-language,
  one-question-at-a-time flow, progress indicators, and trust
  signals — and still awaits a platform or standards source.

- Form flow row in `catalog/patterns.md`: every field is marked as
  required or as optional, in words beside its label, so the person
  never has to guess which fields must be filled; drawn from a 2026
  checkout usability benchmark covering 44,000+ scored flows, which
  found half of the leading sites mark neither side or only one. No
  new source record: the benchmark is already recorded in
  `resources/sources.json` (1260 total).

- Cross-border transfer cost disclosure row added to
  `catalog/patterns.md`: send and receive amounts shown side by side
  before confirmation, with every fee as its own line, the exchange
  rate and the time it was set, the expected arrival window, and the
  recipient visible beside the amounts; a fresh confirmation of the
  full summary is required before the money moves. One new source
  record added to `resources/sources.json` (1260 total).

- Roadmap: three new improvement actions added (480 airport
  self-service bag drop, 481 home broadband installation and router
  setup, 482 energy supplier account), ordered by coverage impact,
  each a genuine gap with its source position stated; the bag-drop
  action rests on a vendor design-firm case study and three
  single-designer case studies with in-airport testing and
  convergent rules, the broadband action on a practitioner
  out-of-box study with in-home testing and three setup guides with
  convergent rules, and the energy action on two vendor app listings
  with convergent feature sets. Implementation of the new actions is
  left to the deep cycle. Coverage matrix unchanged (the three names
  already sit in the Gap column; 505 pattern rows; Full 516; Gap 61).
  17 new source records (1259 total).

- Roadmap source positions strengthened: action 362 (conversational
  companion safeguards for minors) now has regulator-backed sources
  behind it — recommendations for business on chatbots and
  companions (May 2026) and the KIDS Act Article 14 obligations for
  companion systems, covering memory off by default, no emotional-
  dependency design, guardian-controlled access below age 13,
  pre-deployment evaluation, post-market monitoring, and no
  automatic activation inside social, video, or game services —
  closing the "no platform or standards source" gap recorded when
  the action was written; action 290 (online will creation) gains
  four further convergent case studies and reviews (start without
  an account, one question per page in plain language, progress
  checklist, skipped-question recovery, answers changeable) and
  still awaits a platform or standards source. Both re-checks are
  left to the deep cycle.

- Automotive layout: one new rule in `layouts/automotive.md` — never
  present a data-consent decision while the vehicle is moving; defer
  consent, data-sharing, and privacy-setting decisions to a parked
  state, and audit in-vehicle consent flows as built against the
  deceptive design patterns row, since subtler steering is the hardest
  to notice. 1 new source record (1242 total).

- Roadmap: three new improvement actions added (477 university
  admissions application, 478 restaurant table reservation, 479 car
  insurance quote and purchase), ordered by coverage impact, each a
  genuine gap with its source position stated; the admissions action
  rests on two vendor research articles, a vendor application-process
  guide, and a 187-university admission-page study with convergent
  rules, the reservation action on vendor booking guides and a design
  guide with convergent rules, and the insurance action on three
  single-designer case studies and a vendor quote-flow guide with
  convergent rules. Implementation of the new actions is left to the
  deep cycle. Coverage matrix unchanged (the three names already sit
  in the Gap column; 505 pattern rows; Full 516; Gap 61). 12 new source
  records (1241 total).

- Mobile navigation layout: two new rules in `layouts/mobile-nav.md` — pinned tab-bar destinations chosen by the person, within the fixed capacity and persisting across sessions, and keeping a destination where people learned to find it, never moving a top-level destination into a nested menu or onto another navigation layer. 2 new source records (1229 total).

- Roadmap: three new improvement actions added (474 university
  student portal dashboard, 475 streaming household viewer profiles,
  476 school lunch ordering), ordered by coverage impact, each a
  genuine gap with its source position stated; the portal action rests
  on a single-author usability critique, a vendor best-practice guide,
  and two single-designer case studies with convergent rules, the
  profiles action on a platform feature guide, a vendor
  parental-controls page, and a family-media guide with per-service
  lockdown steps, and the lunch action on vendor ordering guides and
  a case study with convergent rules. Implementation of the new actions
  is left to the deep cycle. Coverage matrix unchanged (the three names
  already sit in the Gap column; 505 pattern rows; Full 516; Gap 61).
  11 new source records (1227 total).

- Two new pattern rows added to `catalog/patterns.md` — Smartwatch
  sensitive-notification reveal and Connected-device prompt —
  completing roadmap actions 388 and 459. The watch row keeps
  notification content hidden until a deliberate tap, with locked
  and wrist-down summaries and per-app choice; the device-prompt row
  shows device, place, and time on the trusted device, with a
  matching-number check, equally visible approve and deny, expiry,
  and a plain-words scope statement.

- Roadmap: three new improvement actions added (471 salon and spa
  appointment booking, 472 video doorbell visitor interface, 473
  cloud device recovery), ordered by coverage impact, each a genuine
  gap with its source position stated; the coverage matrix moves the
  two completed rows from Gap to Full (505 pattern rows; Full 516;
  Gap 61). 15 new source records added to
  `resources/sources.json` (1216 total).

- Time picker row in `catalog/patterns.md` extended with a scrolling
  picker variant: hours and minutes chosen by vertical scroll, suited
  to inline placement among other fields, with typed entry kept
  beside it; the same scrolling field form selects a measured unit —
  distance, weight, temperature — where the value set is short and
  ordered. One new source record added to `resources/sources.json`.

- Four new pattern rows added to `catalog/patterns.md` — Agent run
  controls, Recommendation feedback, Note-taking app, and Job search
  discovery — completing roadmap actions 465 and 466; the overflow
  menu row extended with a one-action restore to the earlier layout,
  completing action 463; the electric vehicle charging session row
  extended with plug-and-charge rules, and the audiobook library app
  row extended with cross-device position sync, with the podcast app
  playback interface row pointing to the same rules.

- Worked examples: automotive example added under
  `examples/automotive/`, demonstrating the driver-state adaptation
  rules, glanceable controls sized for the current task,
  emphasis-only change under load, and all seven states, completing
  roadmap action 464.

- Roadmap: three new improvement actions added (468 app-free parking
  checkout, 469 real-estate map keyboard rules, 470 EN 301 549
  citation re-check), ordered by coverage impact, each a genuine gap
  with its source position stated; the app-free checkout action rests
  on five convergent vendor pages, the map keyboard action on a
  vendor component page and an accessibility guide grounding the rules
  in WCAG criteria, and the citation action on the trackers already
  recorded. The Section 504 paragraph in
  `trends/2026/standards-outlook.md` refreshed to record that the
  comment period closed 6 July 2026 and the extension faces a court
  challenge. The EN 301 549 citation date was re-checked against
  fresh tracker results and stays disputed between 16 December 2026
  and 22 January 2027; the Title II dates were re-checked against the
  published regulation text and match the outlook as written.
  Coverage matrix updated (two Gap items to Full and two further new
  rows; 503 pattern rows; Full 514; Gap 63). 14 new source records
  (1201 total).

- Wizard: in accordion-style multi-step flows, each completed step
  collapses into a short summary of the values entered, with an edit
  control beside it, so earlier steps can be reviewed without opening
  each one; drawn from a 2026 checkout usability benchmark covering
  44,000+ scored flows across desktop, mobile, and app checkouts.

- Roadmap: three new improvement actions added (465 agent run
  controls, 466 recommendation feedback with two-intent dismissal,
  467 smart home stale-state rules), ordered by coverage impact,
  each a genuine gap with its source position stated; the run-controls
  action rests on a control-plane design essay drawing on a published
  research interface for observing and steering long-running agents,
  a vendor guide to steering a running turn, and a component
  library's run-controls component, the dismissal action on a
  published research paper on recommendation feedback, a platform
  rollout separating the two intents, and a design guide citing
  platform help centres and accessibility guidance, and the
  stale-state action on four convergent single-author guides, with a
  platform or standards source still needed before the row is
  extended. Two held topics re-checked: the disabled-button reason
  restates the disabled-state rules already in `catalog/states.md`,
  and university admissions rests on vendor help pages only.
  Coverage matrix updated (two new Gap items; 499 pattern rows;
  Full 510; Gap 65). 12 new source records (1187 total).

- Roadmap: three new improvement actions added (462 home care
  coordinator rostering, 463 overflow menu restore-earlier-layout
  rule, 464 worked automotive example), ordered by coverage impact,
  each a genuine gap with its source position stated; the rostering
  action rests on three vendor scheduling pages with tightly
  convergent rules and names a new Gap item, the restore rule rests
  on the platform release notes for the November 2026 update, which
  now record the customisable menu with a restore to the earlier
  layout, and the automotive example closes the worked-example gap
  for the automotive layout. Three open actions re-checked with
  source positions updated (378 online tutoring live class, 384
  home care visit booking, 385 ticket resale listing): the tutoring
  action gains three convergent vendor platforms, the home care
  action gains three convergent vendor scheduling pages, and the
  resale action gains three convergent vendor ticketing platforms.
  Implementation of the new actions is left to the deep cycle.
  Coverage matrix updated (one new Gap item; 499 pattern rows;
  Full 510; Gap 63). 9 new source records (1175 total).

- Roadmap: three new improvement actions added (459 connected-device
  prompt, 460 multi-pet appointment booking, 461 smart baby monitor),
  ordered by coverage impact, each a genuine gap with its source
  position stated; the connected-device action rests on the device
  authorisation standard with convergent vendor help pages, the
  multi-pet action on four booking-platform help pages with tightly
  convergent rules, and the baby monitor action on vendor pages only,
  with a platform or standards source still needed before any of the
  three rows is written. The smartwatch sensitive-notification reveal
  topic was already open as action 388, so no duplicate action was
  added: the prepared draft action was folded into 388 with a
  source-position update instead, and the re-check confirms the rules
  388 already states. Coverage matrix unchanged (the three names
  already sit in the Gap column; 499 pattern rows; Full 510; Gap 62).
  13 new source records (1166 total).

- Agent-placed call pattern row added to `catalog/patterns.md`: when an
  agent places a routine call on the person's behalf, state the task and
  its limits before dialling, show a live transcript as the call runs,
  keep a take-over control visible throughout, let the agent navigate
  recorded menus and hold time on its own, pause before any commitment
  and return the decision to the person, and state the outcome in plain
  words afterwards with the transcript kept for reading. Coverage matrix
  updated (499 pattern rows; Full 510; Gap 62). 1 new source record
  (1153 total).

- Worked examples: tablet and landing examples added under
  `examples/tablet/` and `examples/landing/` (each a README, a working
  page, and a stylesheet, all seven states shown), closing roadmap
  actions 454 and 455 — the tablet example demonstrates width-band
  navigation switching from bottom bar to rail to permanent drawer,
  list-detail side by side at or above 600dp with a supporting pane at
  roughly a 70/30 split at expanded widths, orientation-change continuity
  and posture-aware foldable arrangements; the landing example
  demonstrates an outcome-first hero with one primary action and a proof
  point before the first scroll, decision-ordered sections, a three-field
  lead form, and a compact sticky action bar. Roadmap: three new
  improvement actions added (456 cruise booking, 457 pet grooming
  appointment booking, 458 volunteer shift signup), ordered by coverage
  impact, each a genuine gap with its source position stated; the cruise
  action rests on a content-site guide and app-store listings, the
  grooming action on a single-designer case study, a commissioned
  comparison and a vendor blog, and the volunteer action on two
  commissioned comparisons, a tool-builder page and a vendor page.
  Coverage matrix updated (worked-examples row gains tablet and landing;
  498 pattern rows; Full 509; Gap 62). 9 new source records (1152 total).

- Component libraries: Astryx row added to `resources/libraries.md` — an open-source styled set under the MIT licence with 150+ accessible components, seven ready-made themes with dark mode, ready-to-ship templates, and a CLI; currently in beta. One new source record (1143 total).

- Roadmap: duplicate pattern-row actions consolidated (447 superseded by 279 university admissions application, 450 superseded by 310 council tax payment and discount application, 451 superseded by 285 wedding registry and gift list, 452 superseded by 304 pet adoption application, 443 superseded by 373 water utility bill payment), each twin's unique points folded into the surviving action so no substance is lost; three new improvement actions added (453 book on behalf, 454 tablet worked example, 455 landing worked example), ordered by coverage impact, each a genuine gap with its source position stated; the book on behalf action rests on vendor help pages and a vendor proxy-booking guide, and the two worked-example actions close the tablet and landing example gaps. Coverage matrix unchanged (the book on behalf name already sits in the Gap column; 498 pattern rows; Full 509; Gap 62). 9 new source records (1142 total).

- Roadmap: three new improvement actions added (450 council tax
  payment and discount application, 451 wedding registry and gift
  list, 452 pet adoption application), ordered by coverage impact,
  each a genuine gap with its source position stated; the council
  tax action rests on council service pages, the registry action
  on a vendor tutorial, an agency case study of one registry
  service, and a single-designer project, and the pet adoption
  action on single-designer case studies, with a platform or
  standards source still needed before any of the three rows is
  written. Coverage matrix unchanged by the actions (the three
  names already sit in the Gap column). 7 new source records
  (1133 total).

- Multiplayer game lobby and matchmaking: new pattern row in
  `catalog/patterns.md` — matchmaking gathers players and the lobby
  coordinates them before play, with named lobby states
  (assembling, staging, queued, launching), a ready check with a
  stated response time, owner removal and matchmaking replacement
  of players who do not confirm, party formation by invite and
  join-by-code with the party kept together across queue
  transitions, replacement of disconnected players through
  matchmaking, and return to the lobby after the match. Coverage
  matrix updated (one row to Full; pattern rows re-based on a
  direct count of table data rows, 498 after this review, where
  earlier notes carried 505; Full 509; Gap 62). Three new source
  records (1126 total).

- Roadmap: three new improvement actions added (447 university
  admissions application, 448 airport self-service bag drop, 449
  home broadband installation and router setup), ordered by
  coverage impact, each a genuine gap with its source position
  stated; the university admissions action rests on a
  single-designer case study and agency guides, the bag drop
  action on vendor product pages, and the broadband action on a
  vendor setup guide and content blogs, with a platform or
  standards source still needed before any of the three rows is
  written. Coverage matrix unchanged by the actions (the three
  names already sit in the Gap column).

- Roadmap: three new improvement actions added (444 medication
  refill eligibility, 445 smart baby monitor alert triage, 446 prize
  draw transparency), ordered by coverage impact, each a genuine gap
  with its source position stated; the medication refill action
  refines the request list so a blocked prescription stays visible
  with its eligibility state and secondary actions, the baby monitor
  action adds urgent-at-once and routine-to-digest alert triage, and
  the prize draw action adds a published entry list, a stated draw
  method with a verifiable trail, and a named winner-contact
  fallback. Driving test booking (287) re-checked: the transport
  department bulletin announcing the new rules now in effect adds
  that booking through a third party is against the law and that
  online access can be restricted where licence details are misused,
  recorded as a new source record; the row stays open. Coverage
  matrix unchanged (505 pattern rows; Full 508; Gap 63). One new
  source record (1123 total).

- Disabled state: new rule in `catalog/states.md` — reserve the fully
  disabled presentation for actions that cannot be attempted at all,
  such as a second submit while the first is still sending; where the
  person needs to learn why an action is unavailable, keep the control
  reachable by keyboard and focusable, show it dimmed, and place the
  reason beside it in helper text. One new source record (1122 total).

- Roadmap: three new improvement actions added (441 energy supplier
  account, 442 car insurance quote and purchase, 443 water utility
  bill payment), ordered by coverage impact, each a genuine gap with
  its source position stated; the energy supplier action rests on a
  supplier app page, an agency guide, and two case studies, and the
  car insurance action on two corroborating redesign case studies,
  with a platform or standards source still needed before either row
  is written. Coverage matrix updated (two new Gap items; 505 pattern
  rows; Full 508; Gap 63). No further new source records.

- Changelog: duplicate Personalised news feed entries in [Unreleased]
  merged into one entry stating the rule, the row extension, and the
  source record once.

- Spatial interfaces: bounded volumetric container rules added to
  `trends/2026/spatial-interfaces.md` — a system-managed
  three-dimensional box of three-dimensional content, distinct from a
  flat panel: the app suggests width, height, and depth and the system
  allocates the box, owns placement and window controls, and clips
  content outside the bounds; each container carries its own visibility
  and focus state; the step from bounded to unbounded is deliberate and
  reversible; containers can lock to a physical surface; runtime support
  is checked with a flat-panel fallback. One new source record
  (1121 total).

- Overflow menu: extended with user-customisable menu rules — the
  person can switch built-in commands on or off, add hidden commands,
  place entries added by third-party extensions in the main menu or a
  submenu, and show common commands as labelled text instead of icons;
  the menu states which entries are built in and which come from an
  add-on, and removing an entry never removes the underlying action,
  which stays reachable; the one-action restore of the default layout
  has no platform source and is not in the row. Two new source records
  (1120 total).

- Roadmap: three new improvement actions added (438 per-display
  magnification rules, 439 connected-device prompt, 440 cloud device
  recovery), ordered by coverage impact, each a genuine gap with its
  source position stated; the per-display action extends an existing
  Full row and rests on the platform release notes for the October 2026
  preview update, while the other two name new Gap items. One open
  action implemented (435 user-customisable menu rules); two open
  actions re-checked (287 driving test booking, 436 booking
  change-allowance rules) with the government booking-rules guidance
  recorded as a new source record and the refund cutoff corrected to
  ten full working days. Coverage matrix updated (two new Gap items;
  505 pattern rows; Full 508; Gap 61; the previous review note's Full
  507 and Gap 60 counts were stale — the matrix itself already held
  Full 508 and Gap 59 after the food-rescue move). Five new source
  records (1120 total).

- Accessibility standards outlook: the citation-date sentence for the
  harmonised ICT accessibility standard now names the two tracker
  dates precisely — 16 December 2026 and 22 January 2027 — instead of
  the approximate months; the dates still disagree, so the held item
  stays held.

- Food rescue and surplus food pickup: new layout page in
  `layouts/food-rescue.md` — nearby offers in map and list views ordered
  by pickup window, the window and price beside each offer, a plain
  statement that the contents are a surprise assortment, a reserve step
  that repeats place, window, and full price before payment, a handover
  code for collection, a stated rule for a missed window, and favourites
  with alerts; coverage matrix updated (food rescue and surplus food
  pickup moves from Gap to Full; 505 pattern rows; Full 508; Gap 59).

- Roadmap: three new improvement actions added (435 user-customizable
  menu rules, 436 booking change-allowance rules, 437 discreet decline
  for supervised payments), ordered by coverage impact, each a genuine
  gap with its source position stated; two open actions re-checked
  (287 driving test booking, 368 children's pocket money and
  allowance); coverage matrix unchanged (the three actions extend
  existing Full rows; 505 pattern rows; Full 507; Gap 60). No new
  source records.

- Personalised news feed: row extended with a rule separating a one-off
  removal from a lasting preference signal — where a feed offers both
  removing one item and asking for less of something, the two actions
  stay visibly distinct and labelled: removal clears that item from the
  current view only and changes nothing about what is recommended next,
  while a preference signal changes what appears in future. One new
  source record (1115 total).

- Agentic interfaces: new "Show the track record before delegating"
  section in `trends/2026/agentic-ux.md` — before a kind of task is
  handed to an agent, show how often "done" was verified for that
  kind of task, measured from what happened rather than the agent's
  own report; permissions are earned one kind of action at a time,
  only a person raises the level, irreversible actions always ask,
  and an incident sends the rule back to asking. Two new source
  records (1115 total).

- Roadmap: three new improvement actions added (432 recipient-side
  agent action, 433 free-agent pool placement, 434 multi-pet
  appointment booking), ordered by coverage impact, each a genuine
  new gap with its source position stated; five open actions
  re-checked (307 community sports league team registration, 308
  vehicle registration renewal and car tax payment, 327 pet grooming
  appointment booking, 329 home solar energy monitoring, 332
  volunteer shift signup); coverage matrix updated (three new Gap
  items; 505 pattern rows; Full 507; Gap 60).

- Roadmap: three new improvement actions added (429 split button, 430
  guardian falling-behind alert, 431 bounded neighbourhood
  noticeboard), ordered by coverage impact, each a genuine gap with its
  source position stated; five open actions re-checked with source
  positions updated (381 video doorbell visitor interface, 350 digital
  business card sharing, 336 food rescue and surplus food pickup, 356
  smart fridge and food inventory, 352 home EV charger scheduling);
  coverage matrix updated (two new Gap items; 505 pattern rows; Full
  507; Gap 57; one new primitives gap: split button). No new source
  records.

- Roadmap: three new improvement actions added (426 volunteer shift
  cover and substitute request, 427 cruise embarkation and onboard
  check-in, 428 sensitive lifecycle change in a health tracker),
  ordered by coverage impact, each a genuine gap with its source
  position stated; five open actions re-checked with source positions
  updated (287 driving test booking gains the national booking
  platform trial of July 2026 and the 12 November 2026 booking-rules
  update, 413 cruise booking, 279 university admissions application,
  332 volunteer shift signup, and 374 pregnancy tracking); coverage
  matrix updated (three new Gap items; 497 pattern rows; Full 507;
  Gap 55). No new source records.

- Customizable native select: the Select row in `catalog/primitives.md`
  now records that the native select is styleable in Chrome 135 and
  Safari 27 with `appearance: base-select` — picker list through
  `::picker(select)`, chosen value through `<selectedcontent>`, picked
  text through `::field-content` from Safari 27.2 — with rules to
  prefer the native control over a rebuilt list, gate the styling
  behind a support check, keep meaning in text, give options an
  explicit value where they carry description text, and set the width
  deliberately since the styled control no longer opens the mobile
  operating system's own picker or sizes to the longest option.
  1 new source record (1112 total).

- Roadmap: duplicate pattern-row actions consolidated (nine pairs
  merged into the fuller original action with the distinctive rules
  carried across — 402 into 294, 418 into 370, 420 into 359, 419 into
  369, 415 into 279, 404 into 332, 422 into 373, 421 into 372, 416
  into 310 — and three stale open actions closed as implemented
  through their duplicate numbers — 335 through 407, 379 through 403,
  380 through 408); two pattern rows extended with rules from the
  consolidated actions (the camera row gains a multi-camera grid with
  still previews and an event-kind filter; the theme park row gains an
  accessible queuing route with the same wait as the standard queue);
  three new improvement actions added (423 service-provider booking
  intake, 424 multi-role availability, 425 book on behalf), ordered by
  coverage impact, each a genuine gap with its source position stated;
  coverage matrix updated (three new Gap items; 497 pattern rows; Full
  507; Gap 52). No new source records.

- Status announcements: new bullets in `catalog/states.md` — prefer
  the platform announcement call `document.ariaNotify()` for one-off
  messages, match normal and high priority to polite and assertive
  live regions, and combine several updates into one message since
  only the most recent is reliably spoken; the live region stays as
  the fallback. 1 new source record (1111 total).
- Title II web and mobile accessibility deadlines: new bullet in
  `trends/2026/standards-outlook.md` — the rule sets WCAG 2.1 Level AA
  for state and local government web content and mobile applications,
  with the interim final rule of 20 April 2026 moving compliance to
  26 April 2027 for entities serving 50,000 or more and 26 April 2028
  for smaller entities and special district governments, the standard
  itself unchanged. 1 new source record (1110 total).
- Cinema ticket booking, Driving licence renewal, Ferry booking,
  Student loan application, and Travel insurance purchase: new
  pattern rows in `catalog/patterns.md` — the cinema row shows the
  total price including mandatory fees first, makes accessible
  seating purchasable on the same terms with a list-based
  alternative to the seat map, and holds seats during payment with
  a stated expiry; the licence row gates the online route with an
  eligibility check, reuses a verified photo by default, separates
  the medical declaration, and states the fee, delivery time, and
  reminder; the ferry row prices the vehicle separately, asks exact
  vehicle dimensions, states check-in times per passenger type, and
  puts the assistance request inside the booking flow; the student
  loan row checks eligibility first, collects household income as a
  separate step, and compares repayment plans side by side; the
  travel insurance row asks trip details first, makes medical
  disclosure an explicit step, shows the excess per claim type, and
  gives a standardised policy summary before payment — completing
  roadmap actions 403, 410, 411, 412, and 414. The cruise booking
  row stays open (413): no regulator, platform, or industry-body
  guidance specific to cruise booking interfaces was found. 33 new
  source records (1109 total).

- Roadmap: three new improvement actions added (415 university
  admissions application, 416 council tax payment and discount
  application, 417 meal kit delivery subscription), ordered by
  coverage impact, each a genuine gap with its source position
  stated; coverage matrix updated with the five new rows (497
  pattern rows; Full 507; Gap 49).

- Driver-state adaptation in the automotive layout: three rules in
  `layouts/automotive.md` — adapt to the driver's state without
  moving anything while driving, split adaptation into long-term
  layout following the driver's own use and short-term emphasis-only
  changes under load, and enlarge only the controls needed for the
  current task, since larger targets speed selection by about 0.3
  seconds but cost extra pages. 1 new source record (1076 total).

- Smart home security camera, Theme park virtual queue
  reservation, Road toll and congestion charge payment, and
  Agent-described interface: new pattern rows in
  `catalog/patterns.md` — the camera row opens on one calm live view
  with alerts ordered by severity and a two-step arm, and states
  plainly what recording is kept, where, for how long, and who can
  see it; the virtual queue row holds a boarding group with a stated
  return window and a day plan in time order, with a stated rule for
  a lost signal; the road toll row states the charge, the hours, and
  the payment deadline before payment, with one-off payment by
  registration number and a warning against unofficial payment sites;
  the agent-described row lets an automated agent answer with a
  screen the host app draws from a description, using only registered
  components and checking live facts before showing them —
  completing roadmap actions 407, 408, and 409. 16 new source
  records (1075 total).

- Adaptive quality on foldable and large-screen devices: a
  standards-outlook paragraph records the app store's Tier 3
  adaptive-ready enforcement — baseline and foldable screenshots from
  April 2027, the next platform release as the target from August
  2027 — and the tablet layout records the Tier 3 baseline as the
  testable bar for foldable layouts, resolving the held
  adaptive-quality item with the platform's developer blog post and
  guideline page recorded as new source records.

- Roadmap: three new improvement actions added (412 cinema ticket
  booking, 413 cruise booking, 414 driving licence renewal), ordered
  by coverage impact, each a genuine gap with its source position
  stated; coverage matrix updated with the four new rows (492 pattern
  rows; Full 502; Gap 52). Bag drop, home cleaning booking, and
  driving test booking were checked and already carry open actions
  (301, 402, 287), so no duplicate actions were created.

- Drive-through and curbside pickup, Government citizen services
  portal, and Weather app interface: new pattern rows in
  `catalog/patterns.md` — the drive-through row states the pickup
  point and arrival signal before payment, a live wait with updates,
  check-in and handover verification at the vehicle, a fix stated at
  once for a wrong or missing item, and a non-voice route at the
  order point; the portal row organises services by the task at hand
  with plain service cards, a transaction begun before account
  creation, one sign-on across services, and a visible progress view
  with save-and-return; the weather row anchors the screen on one
  answer with hourly and daily views, labelled radar frames, stated
  uncertainty, and alerts carrying type, severity, area, issuer,
  timing, and an action summary — completing roadmap actions 252,
  347, and 348, and the duplicate actions 405 and 406 with them.
  9 new source records (1059 total).

- Roadmap: three new improvement actions added (409 road toll and
  congestion charge payment, 410 student loan application, 411
  travel insurance purchase), ordered by coverage impact, each a
  genuine gap with its source position stated; eleven further open
  actions reconciled as already implemented (259 laundry pickup and
  delivery, 265 childcare booking, 277 dating app profile and
  matching, 280 gym and fitness class booking, 286 hot-desk and
  co-working booking, 292 digital parking permit application, 296
  school admissions application portal, 334 parcel sending and
  courier booking, 341 public library borrowing, 342 energy tariff
  comparison and switching, 346 video streaming player interface),
  and an incorrect implemented marker removed from action 290
  (online will creation), which stays open; coverage matrix updated
  with the three new rows (488 pattern rows; Full 498; Gap 51).

- Roadmap: three new improvement actions added (406 government
  citizen services portal, 407 smart home security camera, 408 theme
  park virtual queue reservation), ordered by coverage impact, each
  a genuine gap with its source position stated; no new pattern
  rows, as each still needs a platform or standards source before
  the row is written. 9 new source records (1050 total).

- Concert and festival ticket booking: extended pattern row in
  `catalog/patterns.md` — ask how many tickets are needed before the
  seat map opens and mark sold-out dates and performances on the
  listing, so a group buyer is not sent through seat map after seat
  map to find only scattered single seats; keep the map and the
  listings in step, so choosing a section filters the listings to
  that section, and offer a view from the seat or section before
  purchase — grounded in a qualitative study of event ticketing
  sites (463 participant/site sessions, 2,800+ usability issues).
  1 new source record (1041 total).

- Laundry pickup and delivery: new pattern row in
  `catalog/patterns.md` — a pickup window in one-to-two-hour slots
  blocked once capacity is full, access notes for the driver carried
  forward to repeat orders, pricing by weight with the weighing basis
  stated and any change at weighing shown before charging, one staged
  timeline from scheduled to delivered with the expected return day
  beside it, a repeat of a past order in a few actions, and reschedule
  or cancel up to a stated cutoff with photo proof at handover —
  completing roadmap action 395. 3 new source records (1028 total).

- Dating app profile and matching: new pattern row in
  `catalog/patterns.md` — profile creation as self-expression with
  prompts, photo order, and a completion score naming the next step,
  discovery by swipe cards, a browse list, or curated picks,
  decision-ready cards with one personality signal and a trust cue,
  likes that attach to a specific photo or prompt answer, a brief
  match moment with one next step, plain no-more-profiles handling
  with next steps, and verification, blocking, and reporting kept
  central with location shown as an approximate distance —
  completing roadmap action 400. 3 new source records (1031 total).

- Hot-desk and co-working booking: new pattern row in
  `catalog/patterns.md` — floor-plan and list views with the same
  availability in both, filters by equipment and area with the first
  available desk shown by default, one booking flow for every space
  type with day-pass and hourly prices stated before confirming, an
  account asked for only once a desk worth booking is found, a
  colleague finder with visibility the colleague controls, door
  access tied to the booked window, check-in on arrival with
  unclaimed desks released after a stated grace period, and
  cancellation through the same route as booking — completing
  roadmap action 401. 3 new source records (1034 total).

- Desktop context menus: the rule in `layouts/desktop.md` now
  covers pruning — keep the list short, let people remove entries
  they never use (including entries added by other software), and
  offer a way back to the full or earlier set, following the
  November 2026 platform update that cut the file-manager context
  menu to eight entries with user control. 1 new source record
  (1025 total).

- Deceptive design patterns: banking and lending conduct layer
  added to the row in `catalog/patterns.md` — from 1 January 2027,
  eleven named patterns are prohibited in banking and lending
  journeys (false urgency, basket sneaking, confirm shaming, forced
  action, subscription trap, interface interference, bait and switch,
  drip pricing, disguised advertisement, nagging, and trick wording),
  consent defaults to refusal and counts only once the terms have
  been shown, no third-party product is sold only as a bundle with
  the lender's own product, and interfaces are checked by user
  testing and periodic internal audit. 1 new source record
  (1024 total).

- Childcare booking: new pattern row in `catalog/patterns.md` —
  sessions booked by room and age group with capacity shown, a
  waitlist that fills cancelled places in order, settling-in sessions
  and a show-round visit before a regular place starts, funded hours
  free at the point of use with no mandatory charge, an invoice that
  breaks down separately into funded hours, additional paid hours,
  food, non-food consumables, and activities, and a stated
  cancellation and rescheduling notice period — completing roadmap
  action 397. 3 new source records (1017 total).

- Gym and fitness class booking: new pattern row in
  `catalog/patterns.md` — booking window and class capacity shown,
  a waitlist that fills places in order and stops promoting inside a
  stated window before the class, the free-cancellation cutoff stated
  at booking with cancellation through the same route as booking, a
  stated consequence for late cancellation or no-show, a stated
  minimum attendance for the class to run, and check-in before the
  class starts — completing roadmap action 398. 3 new source records
  (1020 total).

- Public library borrowing: new pattern row in `catalog/patterns.md`
  — holds with a place in line and a pickup window that expires,
  automatic renewal where no one is waiting with the blockers stated,
  a stated loan period per format with automatic return for digital
  loans, and a digital library card with fines and fees shown —
  completing roadmap action 399. 3 new source records (1023 total).

- Compose Material 3 1.5.0 stable: `resources/libraries.md` row updated — the stable line moves from 1.4.0 to 1.5.0 with Compose 1.13, released 18 November 2026; FlexBox and Grid are now stable for adaptive layouts, progressive blur and polygon shape morphing are available, and the previous Material line, legacy text-field APIs, and the ConstraintLayout toolkit are deprecated. 1 new source record (1014 total).

- Ride booking: pre-ride tipping and price-setting rules added to the
  pattern row in `catalog/patterns.md` — a voluntary tip is offered
  only after the trip is complete, never before or during the ride,
  with no prompt tying confirmation or a faster match to paying above
  the fare already quoted; where the person sets their own price, the
  control stays symmetric with equal steps up and down and no colour,
  wording, or layout steering toward a higher price, and the fare
  agreed at booking stays fixed. 1 new source record (1013 total).

- United States Section 504 web and mobile accessibility deadlines: new
  note in `trends/2026/standards-outlook.md` — WCAG 2.1 Level AA as the
  technical standard for the web content and mobile applications of
  recipients of federal health funding, including patient portals,
  telehealth platforms, online scheduling and payment systems, and
  kiosks; interim final rule effective 7 May 2026 moves the compliance
  dates to 11 May 2027 for recipients with 15 or more employees and
  10 May 2028 for smaller recipients, with the standard itself
  unchanged. 1 new source record (1012 total).

- Digital parking permit application: new pattern row in
  `catalog/patterns.md` — permit linked to the vehicle
  registration number with no physical display, eligibility stated
  before the form, automatic vehicle-record check with manual
  review where it cannot resolve, proof of residency and
  vehicle-keeper documents, visitor permits, expiry reminders with
  renewal from the reminder, same-day issue where no documents are
  needed, and a phone or in-person route without internet access —
  completing roadmap action 396. 3 new source records (1003 total).

- Parcel sending and courier booking: new pattern row in
  `catalog/patterns.md` — quote by size, weight, and distance
  before booking with the chargeable-weight basis stated, label as
  a printable file or a code, drop-off point choice, pickup window
  with access notes, pickup-code handover, live tracking as one
  timeline, and proof of delivery — completing roadmap action 394.
  3 new source records (1006 total).

- Video streaming player interface: new pattern row in
  `catalog/patterns.md` — five-way remote control with centre to
  pause and resume and left and right to seek, controls that hide
  during playback, chapters listed by name, audio and subtitle
  tracks with playback speed in one menu, continue watching from
  the saved position, skip-intro and skip-credits markers, and
  picture-in-picture with a return action — closing a gap with no
  action number. 3 new source records (1009 total).

- School admissions application portal: new pattern row in
  `catalog/patterns.md` — schools listed in order of preference
  with admission criteria shown, side-by-side comparison that
  never promises a place, closing and offer dates stated, changes
  allowed until the closing date with resubmit, evidence asked
  only where needed, application reference on submission, and a
  paper form with the same deadlines — closing a gap with no
  action number. 2 new source records (1011 total).

- Roadmap: three new improvement actions added (397 childcare
  booking, 398 gym and fitness class booking, 399 public library
  borrowing), ordered by coverage impact, each a genuine gap with
  its source position stated; actions 394 and 396 completed by the
  new pattern rows, and the coverage matrix updated with the four
  new rows (479 pattern rows, Full 489, Gap 60).

- Roadmap: three new improvement actions added (394 parcel sending
  and courier booking, 395 laundry pickup and delivery, 396 digital
  parking permit application), ordered by coverage impact, each a
  genuine gap with its source position stated; no new pattern rows,
  as each still needs a platform or standards source before the row
  is written.

- Standards outlook: the EN 301 549 v4.1.1 note in
  `trends/2026/standards-outlook.md` corrected — the Official
  Journal citation date is now recorded as disputed between
  trackers (mid-December 2026 against late January 2027) rather
  than a single expected date, and the EN 303 919 note now states
  plainly that the companion standard was published 17 November
  2026 and announced together with the fourth edition (published
  2 September 2026). 1 new source record (1000 total).

- Energy tariff comparison and switching: new pattern row in
  `catalog/patterns.md` — compare by the annual cost at the
  household's actual consumption with unit price and standing
  charge side by side, state the scope of the results with a
  route to the whole-market view, state commission plainly with
  ranking never driven by it, and confirm a switch with the new
  supplier, start date, cooling-off period, and meter readings —
  completing roadmap action 342. 1 new source record (999 total).

- Mobile banking app: new pattern row in `catalog/patterns.md` —
  balance, one next action, and any fraud or security notice
  first; device-check sign-in; deliberate pauses with amount,
  recipient, and effect shown before irreversible or high-value
  actions; fees before commitment; card freeze, limit changes,
  and dispute reporting from the account view; support and a
  vulnerability-disclosure route on every screen, including a
  human route. 3 new source records (998 total).

- Roadmap: coverage matrix repaired — the gap list moved from the
  Partial column to the Gap column and the State row restored as
  its own row — and updated with the two new rows (Mobile banking
  app, Energy tariff comparison and switching) and one newly
  named gap (School homework assignment tracking); three new
  improvement actions added (391 school homework assignment
  tracking, 392 worked mobile banking example, 393
  total-conversation rules for the Emergency assistance request
  row).

- Standards outlook: new note in `trends/2026/standards-outlook.md` —
  EN 303 919 for accessible emergency communications, published
  17 November 2026 and announced together with the fourth edition
  of the ICT accessibility standard (EN 301 549 V4.1.1, published
  2 September 2026), setting accessibility and interoperability
  requirements for emergency communications services — voice,
  real-time text, and video in one session — across user equipment,
  communication networks, relay services, and public safety answering
  points. 1 new source record (995 total).

- ATM interface: new pattern row in `catalog/patterns.md` — one
  transaction at a time with the amount, account, and any fee shown
  before confirming, speech output and tactile keys for every step,
  multi-sense session warnings with an extension, and headphone
  privacy with the screen blanked — completing roadmap action 340.

- Roadmap: actions 252 (drive-through and curbside pickup), 259
  (laundry pickup and delivery), and 265 (childcare booking)
  re-checked with source positions updated; all three stay open
  for want of a platform or standards source. Three new
  improvement actions added (388 smartwatch sensitive-notification
  reveal, 389 pickup wait-time rules for the order tracking row,
  390 multi-person, multi-day booking for the appointment
  management row). 4 new source records (994 total).

- Agentic interfaces: new "Server-supplied interfaces in the
  conversation" section in `trends/2026/agentic-ux.md` — a connected
  server can answer a tool call with an interactive interface that the
  host renders in a sandboxed frame (MCP Apps, stable January 2026),
  with rules for origin labelling, progressive enhancement, checkpoints
  for consequential actions, and trace recording. 1 new source record
  (990 total).

- Four new pattern rows in `catalog/patterns.md`: Smart-display voice
  screen, Hotel room service ordering, Concert and festival ticket
  booking, and Appliance and device repair booking — completing
  roadmap actions 376 and 383. 13 new source records (989 total).

- Roadmap: duplicate actions reconciled — 266 merged into 341 (public
  library borrowing), 268 into 340 (ATM interface), 312 into 342
  (energy tariff comparison and switching), with each pair's substance
  combined into the surviving action; three new improvement actions
  added (385 ticket resale listing, 386 repair information form, 387
  recurring scheduled grocery order).

- Component libraries: UI SDK row added to
  `resources/libraries.md` — an unstyled agent-operable behaviour
  library in beta at 0.1.0-beta.1 (November 2026), whose components
  expose structured tools so an automated agent can read and operate
  them. 1 new source record (976 total).

- Standards outlook: the EN 301 549 v4.1.1 note in
  `trends/2026/standards-outlook.md` refreshed — Official Journal
  citation now expected 22 January 2027 (moved from late November
  2026), adoption 24 August 2026 and publication 2 September 2026
  stated, with the new user-preference clause, the rewritten
  information-about-products clause, and total-conversation
  real-time communication noted. 2 new source records (975 total).

- Roadmap: three new improvement actions added (382 tiered
  permission gates and batch approval for the Agent checkpoint row,
  383 appliance and device repair booking, 384 home care visit
  booking), ordered by coverage impact, each a genuine gap with its
  source position stated; no new pattern rows for these three this
  review.

- Roadmap: five new improvement actions added (418 restaurant table
  reservation, 419 tradesperson and plumber booking, 420 salon and
  spa appointment booking, 421 wedding invitation RSVP, 422 water
  utility bill payment), ordered by coverage impact, each a genuine
  gap with its source position stated; duplicate meal kit delivery
  subscription actions consolidated (417 superseded by 330, same row
  specified twice); driving test booking (287) re-checked against
  the national booking-rules consultation with no new interface
  rule, so the row stays open; coverage matrix unchanged (the five
  names already sit in the Gap column; 497 pattern rows; Full 507;
  Gap 49). No new source records.

### Fixed

- Source records: the accessibility-standard tracker page appeared
  twice in `resources/sources.json` with different notes and now
  appears once, keeping the newer record.

- Loyalty rewards: fixed a missing closing table cell in
  `catalog/patterns.md` — the row ended without its final pipe.

- Source records: `resources/sources.json` rebuilt from the
  published branch (963 records) after a local loss, with the 10
  records added since that publish re-derived from fresh searches
  on the same grounding topics (2 open-protocol records for EV
  charging reservation, 2 season-ticket records, 2 peer-to-peer
  payment records, 2 driving-test booking records, 2 bag-drop
  records); the re-derived records replace the lost ones and the
  total is restored to 975 with the 2 new records above.

- Roadmap: duplicate actions reconciled — 306 merged into 381
  (video doorbell visitor interface), 311 into 379 (ferry
  booking), 319 into 380 (theme park virtual queue reservation),
  with each pair's substance combined into the surviving action;
  the open-actions list now also drops 289 and 333, completed by
  the season-ticket and peer-to-peer payment rows. Coverage matrix
  re-checked (468 pattern rows, all in Full; Full 478; Partial
  65; no duplicates, no overlap) and unchanged by this review.

- Patterns catalogue: two new pattern rows added to
  `catalog/patterns.md` — Public transport season ticket purchase
  (route or zone choice before the price, weekly to annual periods
  with a stated start date, flexible-day activation before
  boarding, refund on surrender before expiry, photocard
  remembered on renewal, automatic renewal stated with its cancel
  route) and Peer-to-peer payment (contacts listed as recipients,
  entered-name check against the account on record with match,
  close-match, mismatch, and check-unavailable outcomes shown
  before authorisation, device-check approval, sending limits
  stated before the amount). Roadmap action 289 completed.
  Coverage matrix updated (two rows to Full; 468 pattern rows,
  Partial 65). Matrix reconciliation this review: Full 478 = 468
  pattern rows plus 10 layout-level items (dashboard, mobile
  navigation, checkout variants, voice hybrid flows, stepper,
  landing, authentication, settings, commerce, consent); every
  pattern row appears in Full; no duplicates in either cell. 8 new
  source records (973 total).

- Roadmap: three new improvement actions added (379 ferry booking,
  380 theme park virtual queue reservation, 381 video doorbell
  visitor interface), ordered by coverage impact, each a genuine
  gap with its source position stated; no new pattern rows for
  these three this review — all stay below the source bar for want
  of a platform or standards source.

- Patterns catalogue: the Electric vehicle charging session row
  in `catalog/patterns.md` now covers advance reservation — query
  future availability as well as live availability, book a named
  charger for a stated window with the price shown before
  commitment, present a check-in code or token at the charge
  point, watch a countdown to the window end, and cancel and
  rebook rather than letting a missed window lapse silently, with
  no-show terms stated at booking. Grounded in the open protocol
  specification for EV charging networks (reservation details in
  its session records; a bounded authorisation token in its
  confirm step). Coverage matrix re-verified against the catalogue
  (466 pattern rows, all in Full; Full 476; Partial 67). Three new
  roadmap actions added (376 concert and festival ticket booking,
  377 dentist appointment booking, 378 online tutoring live
  class); no new pattern rows for these three — all three stay
  below the source bar for want of a platform or standards source.
  2 new source records (965 total).

- Patterns catalogue: five new pattern rows added to
  `catalog/patterns.md` — Civic issue reporting (standard category
  list with category-specific questions, location in one of three
  forms, reference number with open or closed status, no mandatory
  account); Freelancer invoicing (mandatory invoice fields, payment
  means and terms, deposit and milestone billing through defined
  invoice processes, credit notes, hybrid PDF output); Stock trading
  and investing (prescribed risk warning kept prominent, 24-hour
  cooling-off, personalised risk warning, appropriateness checks
  that genuinely test understanding, positive friction before
  high-risk trades, order review and confirm); Food delivery
  courier/driver app (offer facts before acceptance, earnings net
  of fees, in-motion lockout, report-issue route at every stage,
  no undue pressure from timers or incentives); Grocery price
  comparison (selling price and unit price for every product, one
  unit per category, like-for-like matching, barcode scan by
  product number, cheapest-store split). Roadmap action 371
  completed. Coverage matrix updated (five rows to Full; 466
  pattern rows, Partial 67). Matrix reconciliation this review:
  Full 476 = 466 pattern rows plus 10 layout-level items
  (dashboard, mobile navigation, checkout variants, voice hybrid
  flows, stepper, landing, authentication, settings, commerce,
  consent) that have no pattern row; every pattern row appears in
  Full; no duplicates in either cell. 19 new source records
  (963 total).

- Roadmap: three new improvement actions added (373 water utility
  bill payment, 374 pregnancy tracking, 375 restaurant waitlist
  management), ordered by coverage impact, each a genuine gap with
  its source position stated; no new pattern rows for these three
  this review — all stay below the source bar for want of a
  platform or standards source. Coverage matrix updated (three new
  Partial items; 466 pattern rows, Partial 67). No new source
  records for these three.

- Patterns catalogue: one new pattern row added to
  `catalog/patterns.md` — Appliance remote control (remote start
  armed locally at the appliance and cancelled when the door
  opens, remote stop and pause always available, heat sources
  most restricted, live status with remaining time, cycle-end and
  fault notices, finish-by scheduling, and a stated support period
  with full local operation kept). Coverage matrix updated (one
  row to Full; 461 pattern rows, Partial 65). 3 new source records
  (944 total).

- Roadmap: three new improvement actions added (370 restaurant
  table reservation, 371 food delivery courier/driver app, 372
  wedding invitation RSVP), ordered by coverage impact, each a
  genuine gap with its source position stated; no new pattern rows
  for these three this review — all stay below the source bar for
  want of a platform or standards source. Matrix reconciliation
  this review: measured counts correct a stale figure carried in
  earlier notes (Partial 62, not 57, before this run). Coverage
  matrix updated (three new Gap items; 461 pattern rows, Partial
  65).

- Roadmap: five new improvement actions added (365 fantasy sports
  app, 366 house moving and removals booking, 367 baby feeding and
  sleep tracking, 368 children's pocket money and allowance, 369
  tradesperson and plumber booking), ordered by coverage impact, each
  a genuine gap with its source position stated; no new pattern rows
  for these five this review — all stay below the source bar for want
  of a platform or standards source. Coverage matrix updated (five
  new Gap items; 460 pattern rows, Partial 57).

- Resources: Material Design 3 Expressive row added to
  `resources/libraries.md` — the expressive layer for Compose
  with 14 new or updated components, a token-driven motion
  scheme, a 35-shape library with shape morphing, and the stable
  1.4.0 line with 1.5.0-rc01 current; Chakra UI row updated with
  the v3.38.0 Command component. 5 new source records (941
  total).

- Patterns catalogue: two new pattern rows added to
  `catalog/patterns.md` — Age assurance flow (protective defaults
  kept on for everyone until a check establishes an age band, a
  band rather than a birth date, a certified check or a
  device-held identity wallet, a supervised account route for
  ages 13 to 14, and a challenge and retry route); Museum
  timed-entry ticket booking (timed sessions with pre-defined
  capacity, entry window and late-arrival rule stated before
  payment and repeated on the ticket, accessibility and companion
  tickets in each slot, and a stated share held for walk-ins).
  Roadmap action 278 completed; actions 252, 259, and 344
  re-checked with source positions updated. Coverage matrix
  updated (two rows to Full; 460 pattern rows, Partial 54).
  10 new source records (936 total).

- Roadmap: three new improvement actions added (362 conversational
  companion safeguards for minors, 363 spending controls for
  minors, 364 car wash booking and membership), ordered by
  coverage impact, each a genuine gap with its source position
  stated; no new pattern rows for these three this review — all
  stay below the source bar for want of a platform or standards
  source. Coverage matrix updated (three new Gap items; 460
  pattern rows, Partial 57).

- Patterns catalogue: Parcel locker pickup row in
  `catalog/patterns.md` extended with kiosk accessibility rules
  — every function in visual text and audible speech, started
  from a tactile control and heard through a headphone jack for
  private listening, a tactile keypad alternative to the
  touchscreen, and spoken guidance to the open compartment with
  the position stated in words. 4 new source records (926
  total).
- Roadmap: three new improvement actions added (359 salon and
  spa appointment booking, 360 meditation and mindfulness app,
  361 smartwatch sensitive-notification reveal), ordered by
  coverage impact, each a genuine gap with its source position
  stated; home solar energy monitoring action 329 source
  position updated with two corroborating homeowner guides, gap
  stays open for want of a platform or standards source.
  Coverage matrix updated (three new Gap items; 458 pattern
  rows, Partial 52).

- Patterns catalogue: three new pattern rows added to
  `catalog/patterns.md` — Phone-side fitness workout logging
  (three-second countdown, glance-readable live figures,
  lock-screen and voice-assistant controls without unlocking,
  heart rate only from a paired sensor, and session restore
  after a crash); Digital loyalty card wallet pass (the reward
  itself in the primary field, balance, tier, and expiry on the
  pass face, and pass updates that change only the fields that
  moved); Online therapy booking (self-referral online, a choice
  of phone, video, messaging, or a guided programme, online
  booking of first and follow-up appointments, and a stated
  privacy and drop-out rule). Roadmap actions 353 and 354
  completed. Coverage matrix updated (three rows to Full; 458
  pattern rows, Partial 52). 5 new source records (922 total).
- Roadmap: three new improvement actions added (356 smart fridge
  and food inventory, 357 smart baby monitor, 358 smart garden
  and plant care), ordered by coverage impact, each a genuine gap
  with its source position stated; no new pattern rows for these
  three this review — all stay below the source bar for want of a
  platform or standards source. Coverage matrix updated (three
  new Gap items; 458 pattern rows, Partial 52).
- Primitives catalogue: Translucent control material row added to
  `catalog/primitives.md` — a refractive translucent surface for the
  control and navigation layer only (tab bars, toolbars, sidebars,
  buttons, floating controls), never in the content layer, with
  regular and clear variants, scroll-driven simplification of bars
  and controls, contrast testing over moving content, reduce
  transparency and increase contrast honoured, and a user clarity
  control from translucent to opaque. 1 new source record (917
  total).
- Patterns catalogue: six new pattern rows added to
  `catalog/patterns.md` — Self-service food ordering kiosk
  (reach band, one-hand operation, target size, contrast, and
  calorie disclosure for larger chains, with flow figures stated
  as practical limits); Personalised news feed (ranking factors
  stated in plain language, an in-feed preference control, a
  non-personalised ordering, and follow/mute from the card);
  Kids' launcher / curated home screen (approved-app list only,
  age profiles, guardian approval from the guardian's own device,
  time allowances and schedules, and monitoring disclosed to the
  child); Real estate property search (total price on the card,
  material facts with source and check date, and genuine trust
  signals only); Smart lock guest access (per-person codes tied
  to a stay window, instant revoke, an entry record, and unique
  changeable codes, with one-tap lock and unlock, an offline
  fallback statement, and a battery warning); Carpool coordination
  (route, seats, and pickup agreed before departure, cost share
  with no profit, identity and vehicle checks, no extra passenger
  without agreement, live trip sharing, and stated cancellation
  rules). Roadmap actions 345 and 351 completed. Coverage matrix
  updated (six rows to Full; 455 pattern rows, Partial 49). 13
  new source records (916 total).
- Roadmap: three new improvement actions added (353 phone-side
  fitness workout logging, 354 digital loyalty card wallet pass
  presentation, 355 online discussion forum / community board),
  ordered by coverage impact, each a genuine gap with its source
  position stated. Coverage matrix reconciliation this review
  corrected two stale counts carried in earlier notes (pattern
  rows 449, not 448; Partial 50, not 43, before this run).
- Patterns catalogue: Email list unsubscribe row added to
  `catalog/patterns.md` — a one-click unsubscribe in every marketing
  and subscribed message, honoured within two days with no sign-in,
  survey, or confirmation email; a legible body link labelled
  "unsubscribe" that stays working for at least 30 days; a preference
  centre beside the unsubscribe, never a gate to it; confirmation on
  a page naming the address and list removed; and a suppression
  record so a removed address is never added back without a fresh,
  explicit opt-in. Two new source records: the one-click unsubscribe
  standard and the bulk-sender unsubscribe guide. Coverage matrix
  updated (Email list unsubscribe added to Full; 449 pattern rows,
  Partial 43). 2 new source records (903 total).
- Roadmap: four new improvement actions added (349 neighbourhood
  noticeboard, 350 digital business card sharing, 351 carpool
  coordination, 352 home EV charger scheduling), ordered by
  coverage impact, each a genuine gap with its source position
  stated; no new pattern rows this review — all four candidates
  stay below the source bar for want of a platform or standards
  source. Coverage matrix updated (four new Gap items; 448
  pattern rows, Partial 43). 0 new source records (901 total).
- Patterns catalogue: Shared family calendar row added to
  `catalog/patterns.md` — a week-at-a-glance default view, one
  colour per person that never changes, the owner named in each
  event title, claiming over assigning, preparation reminders tied
  to a specific action, and a wall display mode that opens on
  today. Five new source records: the family-calendar failure
  analysis, two colour-coding guides, and the calendar colour
  documentation.
- Patterns catalogue: Peer-to-peer marketplace selling row added
  to `catalog/patterns.md` — a short photo-first sell flow,
  structured condition and attribute fields, a pricing suggestion
  from comparable sales, every fee stated before publishing,
  listing states with reasons for holds, trust signals on the item
  page, and a seller dashboard. Five new source records: the
  consumer-to-consumer design guides, the marketplace wireframe
  template, and the marketplace interface studies.
- Trends: Site-registered agent tools section added to
  `trends/2026/agentic-ux.md` — script registration on the
  document object, the entry-point move from the navigator object,
  the dropped form-based form, behaviour where the entry point is
  absent, and a checkpoint for anything irreversible, costly, or
  privacy-sensitive. Five new source records: the implementation
  guide and four explainers.
- Roadmap: three new improvement actions added (343 crypto wallet
  app, 344 drone and robot delivery tracking, 345 smart door lock
  and keyless entry), ordered by coverage impact, each a genuine
  gap with its source position stated; action 317 completed this
  review. Coverage matrix updated (Shared family calendar moved
  from Partial to Full, Peer-to-peer marketplace selling added to
  Full; 448 pattern rows, Partial 43). 15 new source records (901
  total).
- Roadmap: three new improvement actions added (340 ATM interface,
  341 public library borrowing, 342 energy tariff comparison and
  switching), ordered by coverage impact, each a genuine gap with
  its source position stated; actions 337, 338, and 339 completed
  this review. Coverage matrix updated (Period and fertility
  tracking, Airport lounge access, and Smart thermostat heating
  schedule moved from Partial to Full; 446 pattern rows,
  Partial 44). 8 new source records (886 total).
- Patterns catalogue: Period and fertility tracking row added to
  `catalog/patterns.md` — a prediction shown as a window drawn
  from recent cycles rather than a single date, the window
  widening for irregular cycles, no phase named without evidence
  of ovulation, calm wording when a period is late, privacy by
  default, and never diagnosing. Two new source records: the
  cycle-app privacy guide and the platform health-data guideline.
- Patterns catalogue: Airport lounge access row added to
  `catalog/patterns.md` — a digital membership card with a
  scannable code, entitlement and remaining visits stated before
  entry, walk-in versus pre-booked entry, charges stated before
  entry, and an offline card. Three new source records: the
  shipped lounge membership case study, the wallet pass
  reference, and the lounge programme enrolment guide.
- Patterns catalogue: Smart thermostat heating schedule row
  added to `catalog/patterns.md` — one target temperature with
  the system choosing heat or cool, a vertical schedule timeline,
  reusable named schedule events applied across days, and system
  state first. Three new source records: the open-standard
  thermostat cluster survey, the thermostat redesign case study,
  and the smart-home standard explainer for heating and cooling.
- Roadmap: three new improvement actions added (337 period and
  fertility tracking, 338 airport lounge access, 339 smart
  thermostat heating schedule), ordered by coverage impact, each
  a genuine gap whose fresh sources stay below the source-quality
  bar for want of a platform or standards source. Coverage matrix
  updated (Train ticket booking, Public transport ticket
  purchase, and Mental health journaling and mood tracking added
  to Full; Period and fertility tracking, Airport lounge access,
  and Smart thermostat heating schedule added to Partial; 443
  pattern rows, Partial 47). 10 new source records (878 total).
- Patterns catalogue: Train ticket booking row added to
  `catalog/patterns.md` — fares, times, and class shown before
  traveller details, the lowest fare highlighted, seat or berth
  stated as preference, allocation, or confirmed choice, fare and
  seat held to payment with the expiry shown and the price fixed,
  live service status, and change and cancel routes with fees
  stated in advance. Three new source records: the rail
  passenger-rights regulation, national rail advance-ticket
  terms, and a ticket vendor's hold guidance.
- Patterns catalogue: Public transport ticket purchase row added
  to `catalog/patterns.md` — ticket type, fare class, zones, and
  dates before payment, activation kept separate from purchase, a
  three-group ticket wallet, a scannable code at full brightness,
  offline display of an activated ticket, and one-tap repurchase.
  Four new source records: a sector fare-technology guidebook, a
  transport authority's published purchase rules, the same
  authority's validation rules, and platform wallet documentation
  for transit passes.
- Patterns catalogue: Mental health journaling and mood tracking
  row added to `catalog/patterns.md` — a one-screen check-in in
  three taps or fewer, feelings in plain words with text labels,
  optional private journaling, progress that never punishes a gap,
  privacy on by default, a fixed support button on every screen,
  one suggested next step after saving, and the limits of the app
  stated plainly. The mood-scale wording and the non-punitive
  progress rule rest on the simplicity, acceptability, and care
  principles rather than a direct prescription, and are framed as
  such in the row. Three new source records: national guidelines
  for digital mental-health applications, a health-service
  standard, and an evidence standards framework for digital
  health technologies.
- Roadmap: action 316 corrected — the Personal budgeting
  dashboard row already existed in `catalog/patterns.md` and is
  now marked implemented (bookkeeping only).
- Roadmap: four new improvement actions added (333 peer-to-peer
  payment, 334 parcel sending and courier booking, 335 smart home
  security camera, 336 food rescue and surplus food pickup),
  ordered by coverage impact, each a genuine gap whose fresh
  sources stay below the source-quality bar for want of a platform
  or standards source. Coverage matrix Partial list corrected
  (Council tax payment and discount application, Ferry booking,
  and Energy tariff comparison and switching — open actions 310,
  311, and 312 — and Meal kit delivery subscription and Volunteer
  shift signup — open actions 330 and 332 — were missing from it
  and are now listed; 440 pattern rows, Partial 44). No new source
  records (868 total).
- Patterns catalogue: Podcast app playback interface row added to
  `catalog/patterns.md`, completing roadmap action 322 — a now-playing
  view with chapter marks and a chapter list that follows playback, a
  synced transcript with a search, skip back and forward in stated
  seconds, speed in steps of a tenth, a sleep timer with an
  end-of-episode or end-of-chapter choice, a mini player pinned above
  the tab bar, a resume position kept across sessions, and playback
  controllable from the lock screen, notification shade, headset
  buttons, and keyboard media keys. Bookmarks at a position have no
  platform or standards source and are not in the row. Three new
  source records: the media session standard, its reference
  documentation, and the podcast player controls article.
- Patterns catalogue: Audiobook library app row added to
  `catalog/patterns.md`, completing roadmap action 326 — a library
  organised by book with the listening position kept per title, a
  chapter list with durations taken from the table of contents, and a
  player with skip, speed, and a sleep timer with an end-of-chapter
  choice. Bookmarks with a note, downloads with size and a remove
  control, and a resume position kept across devices have no platform
  or standards source and are not in the row. One new source record:
  the audiobook profile of the publication manifest.
- Patterns catalogue: Student accommodation booking row added to
  `catalog/patterns.md` — term-time search with the term total beside
  the rent, the full cost stated on the room before booking starts,
  accreditation under the recognised national code of practice shown
  on the listing, contract terms, deposit protection, guarantor
  requirement, and a named complaints route with independent review.
  Three new source records: the national code of practice for larger
  student developments, university accommodation guidance, and a
  student housing costs article.
- Roadmap: three new improvement actions added (330 meal kit delivery
  subscription, 331 online ticket resale transfer extension, 332
  volunteer shift signup), each a genuine gap whose fresh sources stay
  below the source-quality bar for want of a platform or standards
  source. Coverage matrix updated (Podcast app playback interface and
  Audiobook library app moved from Partial to Full, Student
  accommodation booking added to Full; 440 pattern rows, Partial 35).
  Seven new source records (867 total).
- Patterns catalogue: Digital health record patient portal row added to
  `catalog/patterns.md`, completing roadmap action 325 — a home showing
  results, medicines, appointments, and messages as separate tasks; every
  result opened with one plain-language sentence stating what it means,
  whether action is needed, and when the care team will follow up, with a
  route to a clinician from the result itself and a choice of how and when
  new results are told; proxy access with its own credentials, a stated
  scope per proxy, plain-language consent at the point it is given, and
  withdrawal at any time without losing the person's own access; records
  shared outward as a short summary agreed with the person first; and a
  session-timeout warning at least 2 minutes before the end, with a way to
  stay signed in. Four new source records: the patient portal building
  guide, the proxy access guidance, the test-results delivery guidance,
  and the session-timeout pattern. Coverage matrix updated (Banking fraud
  alert and Digital health record patient portal moved to Full; Pet
  grooming appointment booking, School lunch ordering, and Home solar
  energy monitoring added to Partial; 437 pattern rows, Partial 37).
- Patterns catalogue: Banking fraud alert row added to
  `catalog/patterns.md`, completing roadmap action 324 — an alert sent
  at the moment of the decision by text message and email as well as any
  in-app or push alert, naming the exact transaction with its date,
  amount, and parties; a plain statement that a delay, limit, restriction,
  or closure may relate to suspected fraud; a direct reply path inside the
  alert itself; round-the-clock reporting; immediate acknowledgement with
  a reference number and timestamp; immediate steps to prevent further
  unauthorised transactions; a response inside a stated window of no
  longer than 30 days; and a rule never to state or imply that a report
  exists or that a transaction has been reported. The three-way confirm,
  deny, and unsure-freeze choice, keeping recurring payments flowing
  while frozen, and merchant-name enrichment have no platform or standards
  source and are not in the row. Two new source records: the joint
  regulator statement on report confidentiality in customer
  communications and the draft central-bank directions on customer
  protection in electronic banking transactions (860 sources total).
- Roadmap: three new improvement actions added (327 pet grooming
  appointment booking, 328 school lunch ordering, 329 home solar energy
  monitoring), each a genuine gap whose fresh sources stay below the
  source-quality bar for want of a platform or standards source.
  Audiobook library app (326) re-checked against deeper platform sources
  and stays open: the sources found cover the generic player, chapter
  navigation, and single-device resume, but the sleep timer, speed steps,
  bookmarks, downloads, cross-device resume, and library organisation
  have no platform or standards source.
- Component libraries index: new entry in `resources/libraries.md` for a mature styled component set whose current major line renames its tokens, mirrors every component for right-to-left layouts, replaces the light prop with a layer system, and adds a chat set, a content-labelling component, and feedback and navigation components such as empty state, stepper, splitter, countdown, and table of contents; the date picker now ships a built-in calendar. One new source record: the release notes for the current major line (854 sources total).
- Patterns catalogue: Music streaming playlist and queue row added to
  `catalog/patterns.md`, completing roadmap action 321 — a now-playing
  view with large artwork, a progress bar with elapsed and remaining
  time, and transport controls in the thumb zone; a queue in three
  labelled parts — now playing, next, and played — with a visible
  indicator on the current item; primary controls in the order queue,
  previous, play or pause, next, with further actions behind an
  overflow control; drag handles and a remove control on every queued
  track, with shuffle and repeat states kept across the session; a mini
  player pinned above the tab bar while browsing; and per-track menus
  with add to playlist, add to queue, and save to library as one action
  each. Two new source records: the platform media-playback design
  guides for the playback view and the queue. Coverage matrix updated
  (Music streaming playlist and queue moved to Full; 435 pattern rows,
  Partial 36).
- Patterns catalogue: Digital wallet add-card and tap-to-pay setup row
  in `catalog/patterns.md` extended with the pass-display element,
  completing roadmap action 323 — a pass style chosen to match the use,
  essential information kept visible where the pass is collapsed, a
  contactless-compatible pass preferred with a barcode or QR code where
  one is needed, the pass designed to look right on every device, and
  text kept in pass fields rather than inside images. Two new source
  records: the official platform pass design and creation guide and the
  wallet getting-started guide (853 sources total).
- Roadmap: three new improvement actions added (324 banking fraud alert,
  325 digital health record patient portal, 326 audiobook library app),
  each a genuine gap whose fresh sources stay below the
  source-quality bar for want of a platform or standards source.
  Podcast app playback interface added to the coverage matrix Partial
  list, correcting an earlier omission.
- Patterns catalogue: Digital wallet add-card and tap-to-pay setup row added to
  `catalog/patterns.md`, completing roadmap action 323 — adding a card by tapping it,
  scanning it, or typing the details by hand, issuer verification before the card is
  usable, a stated choice of default card, a tap-to-pay setup check covering NFC, the
  default payment app, and the screen lock, adding the card to a paired watch, and
  removal from every device at once. Two new source records: the platform wallet setup
  guides. Coverage matrix updated (Digital wallet add-card and tap-to-pay setup moved
  to Full; 434 pattern rows, Partial 32).
- Patterns catalogue: Board game app interface row added to
  `catalog/patterns.md`, completing roadmap action 320 — the
  board as the primary area in a square ratio centred on every
  device, both drag-and-drop and tap-to-move with single-tap
  play throughout, legal moves shown on selection, an action bar
  of at most four actions that never replaces a board action,
  compact player panels, time controls in plain words, a
  high-contrast board and piece option with the standard contrast
  minimum, a move history and game log that survives a page
  refresh, full-scale play without zoom controls, and an
  intent-based first run. Two new source records: the board-game
  platform studio guidelines and the publisher art and interface
  guide. Coverage matrix updated (Board game app interface moved
  from Partial to Full; 433 pattern rows, Partial 32).
- Patterns catalogue: Language learning lesson row added to
  `catalog/patterns.md` — placement onboarding that starts the
  first lesson at the learner's level, a labelled lesson path
  with the next lesson marked, short lessons in one exercise
  frame for every question type, feedback on every answer with a
  retry rather than an end, a lesson-complete summary of points,
  accuracy, and time, and streak and quest views. Three new
  source records: a peer-reviewed 2026 study of child-centred
  language learning interfaces, a language learning app wireframe
  template, and a learning-app design guide (847 sources total).
- Roadmap: three new improvement actions added (321 music
  streaming playlist and queue, 322 podcast app playback
  interface, 323 digital wallet add-card and tap-to-pay setup),
  each a genuine gap whose fresh sources stay below the
  source-quality bar for want of a platform or standards source.
- Patterns catalogue: Personal budgeting dashboard row added to
  `catalog/patterns.md` — a period view with planned, spent, and
  remaining amounts beside one safe-to-spend figure, category budgets
  with spent-against-planned indicators, charts as labelled
  navigational summaries with drill-down, posted, pending, forecast,
  and manually entered values kept distinct with freshness stated,
  and over-budget states in plain figures without judgement. 2 new
  source records (842 total); coverage matrix updated (Personal
  budgeting and expense tracking dashboard moved from Partial to
  Full; 431 pattern rows, Partial 33).
- Roadmap: five new improvement actions added (316 personal
  budgeting and expense tracking dashboard, 317 shared family
  calendar, 318 wedding planning app, 319 theme park virtual
  queue reservation, 320 board game app interface), ordered by
  coverage impact; coverage matrix Partial list updated with the
  five new named items (430 pattern rows, all in Full; Partial
  34).
- Automotive layout: ambient visual feedback rule for in-car voice
  assistants added to `layouts/automotive.md` — voice-assistant
  state (listening, working, done) is shown as a soft ambient
  colour change at the screen edge or around the display, in the
  periphery rather than the centre of the glance zone; head-up
  text stays to essential keywords only; colour is never the only
  carrier of meaning; and the visual state is always paired with
  an audio cue. Two new source records: the head-up display
  feedback study and the ambient in-car voice feedback study.
- Patterns catalogue: Flight search and booking row added to
  `catalog/patterns.md` — the search is put first and kept
  prominent with suggestions as the traveller types; the total
  price is shown on every result with the comparable facts
  beside it, and a lower base fare never hides charges that
  appear later; the fare choice states what is included before
  the fare is picked; passenger and payment forms keep to
  purposeful fields with the booking details visible through
  checkout; the loyalty balance and its value are shown on the
  account and beside the booking with the history of points
  earned and redeemed easy to reach; hotels, cars, insurance,
  and parking are offered only after the flight is secure,
  visible by default but never pushed aggressively; and the flow
  ends with a review step showing the whole booking and its
  total before payment, then a confirmation with the booking
  reference and the next step. Two new source records: the
  flight booking research library and its 2026 quantitative
  study of 3,125 shoppers.
- Patterns catalogue: Ballot row in `catalog/patterns.md`
  extended with electronic ballot interface rules — a choice of
  text sizes from about 3.5 mm to about 9 mm, with a default
  near 5 mm, in a sans-serif face, with no horizontal scrolling
  or panning when the text is enlarged; touch targets at least
  about 13 mm across with at least about 2.5 mm between them;
  and every function available in each display format and
  interaction mode, with settings and selections carried across
  when the person switches format mid-session. Three new source
  records: the voting system guidelines handbook, the
  application of those guidelines to remote ballot marking
  systems, and the field guide to designing usable ballots.
- Roadmap: three new improvement actions added (313 virtual
  court hearing extension, 314 flight booking worked example,
  315 remote ballot marking extension); coverage matrix updated
  with the Flight search and booking row (430 pattern rows, all
  in Full; Partial 29).
- Patterns catalogue: Smartwatch workout tracking row added to
  `catalog/patterns.md`, completing roadmap action 298 — the live
  screen keeps only the figures the person is most likely to care
  about for the workout, each large enough to read at a glance
  while moving; session controls sit large and easy to find on
  their own screen with the live figures on a dedicated screen
  beside them; the active workout is marked plainly; nothing
  irrelevant is shown during the workout; start, stop, pause, and
  lap are confirmed with a haptic pulse as well as a visual
  change; touch is locked while the workout runs; the workout
  keeps running and visible when the person leaves the app and
  keeps working without the phone; the watch shows a short
  summary at the end with the fuller breakdown on the phone; and
  a missing sensor figure is stated plainly rather than shown
  blank or stale. The field-count, sport-specific-default,
  zone-colouring, focus-page, smoothing, and split-card specifics
  in the action as written have no platform source and are not in
  the row. Three new source records (833 total): watch design
  guidance, workout guidance, and watch development guidance.
- Patterns catalogue: Hotel self check-in row in
  `catalog/patterns.md` extended with wallet-pass key delivery
  rules — the room key is offered as a wallet pass beside the
  app-based key, added from a link or button at the end of online
  check-in with no separate app download and ready on the phone
  and paired watch; the key's state is shown and it becomes
  active only once check-in is complete and the room is assigned;
  it opens the door by holding the device near the lock without
  waking or unlocking it, works without a connection at the door,
  and on supported phones keeps working for a stated time after
  the battery runs out, with the limit stated plainly where the
  battery reserve does not apply; a physical card route is always
  kept; and the key deactivates by itself when the stay ends. Two
  new source records.
- Patterns catalogue: Electric vehicle charging session row in
  `catalog/patterns.md` extended with availability-freshness and
  fault-report rules — the time the availability was last checked
  is shown and a stale reading is never presented as live, and a
  charger shown as available but out of service on arrival offers
  a report route on the same screen. One new source record: the
  public charge point rules on reliability and accurate,
  real-time data.
- Roadmap: three new improvement actions added (310 council tax
  payment and discount application, 311 ferry booking, 312 energy
  tariff comparison and switching); coverage matrix updated with
  the Smartwatch workout tracking row moving from Partial to Full
  (429 pattern rows, all in Full; Partial 29).
- Agentic interfaces trend: agent-described screens section added to
  `trends/2026/agentic-ux.md` — the agent describes the screen and the
  app draws it with its own native components from a registered
  catalogue, private values are bound on the server, live facts are
  checked on the spot through a two-way call, and the layout stays
  stable while the screen streams in. Source record for the November
  2026 protocol release notes in `resources/sources.json`.
- Patterns catalogue: Passport renewal, Meal planning, Online
  course lesson player and progress, Online voter registration
  and mail-in ballot tracking, and Jury duty summons response
  rows added to `catalog/patterns.md`, completing roadmap
  actions 263 and 300: the passport renewal row checks
  eligibility before the first step and lets the answers decide
  the route, states the fee total and the expected wait before
  payment, asks for the digital photo with the requirements
  stated before upload and a plain-words rejection reason with a
  retake route, shows a review before submission, states before
  submission that the current document becomes invalid the
  moment the renewal is submitted, and tracks by named stages
  with a deadline where more information is needed; the meal
  planning row puts recipes on a calendar by day and meal,
  generates one combined list from the whole plan with repeated
  ingredients merged into summed lines naming each contributing
  recipe, carries serving counts into the combined amounts,
  sorts the list by shop department, and hands it to a shared
  household list without duplicates — the pantry-marking element
  had only vendor corroboration and is not in the row; the
  lesson-player row keeps lessons in short chunks with a resume
  position, states completion separately from mastery with its
  own threshold, shows progress at lesson, module, and course
  level with a reference frame and one actionable next step,
  asks checkpoint questions before the next lesson unlocks,
  allows three attempts per practice question with immediate
  feedback and a worked explanation once the answer is right or
  the attempts run out, and offers a review queue of due items
  ordered by predicted recall; the voter registration row starts
  with eligibility and routing questions, asks one question per
  page with the heading as the question, keeps the ballot
  request and its tracking in one flow with named stages sent,
  received, and accepted and a signature-cure route, and returns
  the assigned polling place with hours and directions from a
  full address; the jury summons row signs in with the
  identifiers printed on the paper summons, puts the eligibility
  questionnaire first, keeps deferral and excusal as separate
  actions, lets answers be saved or downloaded, states the
  evening-before reporting check by group or participant number,
  and carries a scam warning on the entry page. Coverage matrix
  updated. 32 new source records (826 total).
- Patterns catalogue: Order substitution choice row in
  `catalog/patterns.md` extended with substitution-acceptance
  rules — suggest substitutes from past purchases first and
  match the quality that matters most for the category, make a
  stock-out visible at once with a suggested replacement, and
  treat substitution as a fix that is never neutral, keeping
  refund or removal the easy alternative where the substitute
  does not fit. 3 new source records, included in the 32 above.
- Roadmap: three new improvement actions added (307 community
  sports league team registration, 308 vehicle registration
  renewal and car tax payment, 309 voice dictation entry-control
  distinction), ordered by coverage impact; coverage matrix
  reconciled with the catalogue (428 pattern rows, all in Full;
  Partial 30 — Passport renewal and the lesson player moved to
  Full; online will creation, timed cart-hold, and digital
  parking permit application added as named open actions; the
  two new actions added). Re-checked against deeper sources:
  online grocery delivery is covered in substance by existing
  rows, and community sports league team registration stays open
  for want of a governing-body, regulator, or peer-reviewed
  source.
- Patterns catalogue: Live-viewing app row added to
  `catalog/patterns.md`: live content featured in its own section or
  first tab with a plain live label that sets it apart from recorded
  titles, a join-in-progress statement with the remaining time shown,
  playback as the primary action with secondary actions in a fixed
  order, browsing of other channels without leaving playback through
  a footer that opens and closes by the same gesture, instant
  feedback on a channel change, no playback starting on its own,
  thumbnail previews while scrubbing long-form video, and every
  player control reachable by keyboard as well as touch. 1 new source
  record (794 total).
- Patterns catalogue: Chat and messaging row in `catalog/patterns.md`
  extended with site chatbot widget rules — one consolidated entry
  point reachable on every page with the conversation carried across
  pages, answers kept short through progressive disclosure, no
  scrolling to the end of a long answer while it is being read, a
  resizable chat window, save or share of chat content, and voice
  input beside typing. 1 new source record (793 total).
- Patterns catalogue: Vaccination appointment booking and digital
  certificate row added to `catalog/patterns.md`: the row checks
  eligibility before offering times, books the next dose at the
  same time as the first where a course needs more than one, keeps
  booking to short steps with a phone route offering the same times
  as online, confirms the appointment with place, date, time, and
  what to bring, checks the person in on arrival, and keeps the
  certificate beside the appointment with a scannable code
  prominent for fast access and the same record available on paper
  with the same code, the code itself unreadable to a bystander,
  with a correction route where a detail is wrong. Coverage matrix
  updated. 5 new source records (792 total).
- Kiosk layout: headset, privacy-mode, tactile-key, and
  non-biometric-route rules added to `layouts/kiosk.md` — a socket
  for a personal headset with the screen blanked while spoken
  output is in use, tactilely discernible keys where the terminal
  has them, a non-biometric route beside any biometric check, and
  spoken output that works with hearing aids.
- Roadmap: three new improvement actions added (304 pet adoption
  application, 305 lost property reporting, 306 video doorbell
  visitor interface), ordered by coverage impact; coverage matrix
  Partial list updated with the three new named items. Re-checked
  against deeper sources: ATM interface (268), driving test
  booking (287), public transport season ticket purchase (289),
  online will creation (290), and timed cart-hold (291) all stay
  open for want of a platform or standards source.

- Roadmap: five new improvement actions added (299 university
  student portal dashboard, 300 online course lesson player and
  progress, 301 airport self-service bag drop kiosk, 302 online
  prize draw and raffle entry, 303 streaming household viewer
  profiles with PIN lock), ordered by coverage impact; coverage
  matrix Partial list updated with the five new named items. No
  new source records — the five searches returned only vendor
  blogs, agency blogs, single-app guides, vendor help pages, and
  content sites below the source-quality bar, with two partial
  exceptions: an accessibility-organisation baseline standard for
  e-learning covering captions, keyboard access, and plain
  language but not the lesson-player flow, and regulator material
  for bag-drop kiosk accessibility and prize-draw free entry
  grounding only part of each pattern.
- Patterns catalogue: Contact a GP surgery online row added to
  `catalog/patterns.md`: the row offers two routes under one entry
  point — describe a health problem in a structured form, or book a
  directly bookable slot where the practice offers one — states
  before sending that the practice decides the next step and when
  and where the reply arrives, delivers replies in a messages area,
  keeps document requests in the same entry point, and keeps an
  urgent-care route visible on the same screen.
- Patterns catalogue: Job application portal, Waste collection
  schedule and missed bin reporting, and Smart TV programme guide
  rows added to `catalog/patterns.md`, completing roadmap actions
  281, 293, and 295: the job portal row makes every page of a
  long multi-page application keyboard-navigable with labelled
  controls and error messages beside the field, shows progress
  across the whole application, lets a draft be saved at any time
  and returned to later, states before submission that a submitted
  application cannot be changed with a review step first, and keeps
  the submitted application visible in the account with its state
  named; the waste collection row shows the schedule for the
  address entered with each bin type and its day, states the
  present-by time and the collection window, sends an evening
  reminder stating which bins go out, lets a missed collection be
  reported after the stated time with the re-collection date stated
  and a reference where issued, and states plainly why a bin was
  not collected with what to fix; the programme guide row shows a
  channel grid against a time axis with the current programme
  marked, keeps a now-and-next strip over the picture, shows start
  and end times with a description before tuning in, lets a
  reminder be set on a future programme, and keeps the guide
  legible and usable by people with visual or hearing impairments.
  Coverage matrix updated. 10 new source records (786 total).

- Roadmap: three new improvement actions added (296 school
  admissions application portal, 297 multiplayer game lobby and
  matchmaking, 298 smartwatch workout tracking data screens),
  ordered by coverage impact; coverage matrix Partial list updated
  with the three new named items. Re-checked against deeper
  sources: drive-through and curbside pickup (252), laundry pickup
  and delivery (259), and museum timed-entry ticket booking (278)
  stay open — the qualifying sources found cover only parts of
  each pattern (order-ahead queueing concepts and a non-spoken
  drive-through ordering route; a laundry prototyping study with
  staged tracking; timed slots as crowd management), with the
  interface substance still ungrounded; the source classes found
  are now recorded in those actions. No new source records for the
  re-checks.

- Patterns catalogue: Virtual museum tour row added to
  `catalog/patterns.md`: the row keeps a persistent map or
  mini-map visible at all times showing where the visitor is,
  which rooms have been visited and which have not, and what each
  room holds, lets the visitor jump to any room from the map, uses
  colour coding and plain symbolic markers, offers a set tour
  order and freestyle exploration, keeps each exhibit's
  information accurate and complete beside the work with a deep
  zoom that keeps colours true, keeps movement between rooms slow
  and calm honouring the reduced-motion setting, keeps titles,
  dates, provenance, and wall text in plain page markup behind
  any three-dimensional layer, keeps narration short with pause,
  replay, and skip, and states connection and loading needs
  before entry. Coverage matrix updated. 1 new source record
  (776 total).

- Roadmap: three new improvement actions added (293 waste
  collection schedule and missed bin reporting, 294 home cleaning
  service booking, 295 smart TV programme guide), ordered by
  coverage impact; coverage matrix Partial list updated with the
  three new named items. Re-checked against deeper sources:
  driving test booking (287), public transport season ticket
  purchase (289), home broadband installation and router setup
  (288), and timed cart-hold (291) stay open — no platform or
  standards source for the remaining elements; the source classes
  found for 287, 288, and 289 are now recorded in those actions.
  No new source records (775 total).

- Patterns catalogue: Proctored exam and Restaurant online
  ordering rows added to `catalog/patterns.md`: the exam row checks
  identity with a photo document before the timer starts, checks
  the room and desk in plain steps, gives numbered question
  navigation with any-order answering and autosave after every
  answer, keeps the remaining time visible, states plainly what is
  monitored and how any recording is used, warns on each detected
  breach and locks the exam only after a stated number of warnings
  with a resume route where the rules allow it, and states the
  result only after submission; the ordering row shows the menu as
  readable web content with an order action at the top of every
  page, states every choice with its price before the dish reaches
  the cart, offers dietary filters that work, settles pickup or
  delivery, the time, and the full cost early with each line
  labelled, keeps favourites and a one-tap reorder, and lets the
  person check out as a guest. Coverage matrix updated. 5 new
  source records (775 total).

- Roadmap: three new improvement actions added (290 online will
  creation, 291 timed cart-hold, 292 digital parking permit
  application), ordered by coverage impact; coverage matrix
  Partial list corrected — Passport renewal, an open named gap,
  was missing from it and is now listed — and Proctored exam moved
  from Partial to Full. Roadmap action 284 completed.

- Patterns catalogue: Remote online notarization row added to
  `catalog/patterns.md`: the row states the session carries the
  same effect as signing in person, checks identity and the device
  before the session with a test run offered, holds the person in
  a waiting room until admitted, verifies identity on camera with
  a photo ID and identity questions, switches the view to the
  document for review, signs inside the session where the act
  requires it, states the recording rule with consent before the
  session starts, and delivers the sealed document at once with
  the retention period stated. Coverage matrix updated. 2 new
  source records (770 total).

- Patterns catalogue: Blood donation appointment booking and
  Virtual court hearing rows added to `catalog/patterns.md`: the
  blood donation row checks eligibility first with the next
  eligible date named, offers whole blood, plasma, and platelets
  before the centre, remembers a preferred centre with hours and
  directions, lets the health questionnaire be answered before
  arrival, books, moves, and cancels from one place, and reminds
  the person before the appointment and when the next donation is
  due; the court hearing row states the hearing is formal with
  the same rules as in person, sends the join link with the
  notice, offers a test call, holds the person in a waiting room
  until the court opens the hearing with name and role visible,
  keeps the microphone muted when not speaking, states the
  recording rule at joining, and gives a phone route and a
  reconnection route. Coverage matrix updated. 6 new source
  records (768 total).

- Roadmap: three new improvement actions added (287 driving test
  booking, 288 home broadband installation and router setup, 289
  public transport season ticket purchase), ordered by coverage
  impact; coverage matrix Partial list updated with the three new
  named items and with the two completed items (282 blood donation
  appointment booking, 283 virtual court hearing) moved to Full.
  ATM interface (268) and museum timed-entry ticket booking (278)
  re-checked against deeper sources and stay open — no platform or
  standards source for the remaining elements.

- Roadmap: five new improvement actions added (282 blood donation
  appointment booking, 283 virtual court hearing, 284 proctored
  exam, 285 wedding registry and gift list, 286 hot-desk and
  co-working booking), ordered by coverage impact; coverage matrix
  Partial list updated with the five new named items and with the
  five open named items from earlier reviews (277 dating app
  profile and matching, 278 museum timed-entry ticket booking, 279
  university admissions application, 280 gym and fitness class
  booking, 281 job application portal) that were missing from it.
  No new source records.

- Patterns catalogue: Benefits claim application row added to
  `catalog/patterns.md`: the row starts from the life event or
  need rather than the programme name, lets one application cover
  every programme the person may qualify for with each answer
  shared across programmes, shows eligibility as answers are
  given, lets anyone check eligibility without an account, asks
  questions in plain language a small set per screen with help
  beside the question, saves at every step, lets the application
  be sent with documents still missing where what is needed and
  its due date are named, and states the decision wait and first
  payment date before submission with tracking by named stages.
  Coverage matrix updated. 5 new source records (762 total).

- Patterns catalogue: Mobile cheque deposit and Home energy usage
  dashboard rows added to `catalog/patterns.md`: the cheque row
  asks for the restrictive endorsement before capture, gives
  capture guidance that keeps all four corners and the printed
  line legible, matches the entered amount against the amount read
  from the image, states the cut-off time before sending, and
  tells the person to keep the paper cheque until the deposit is
  confirmed; the energy row shows use over time with cost beside
  it in money as well as in units, breaks use down by appliance
  or circuit where the meter supports it, compares against a
  previous period, and alerts when use or cost passes a threshold
  the person set. Coverage matrix updated. 4 new source records
  (757 total).

- Patterns catalogue: Visa application, Parking fine payment and
  appeal, and Phone voice menu rows added to
  `catalog/patterns.md`: the visa row starts from the trip itself
  with purpose and dates before the detail that depends on them,
  gives a document checklist with what each document must show,
  offers a biometrics appointment at a stated place within a
  stated window, states the decision wait and tells the person not
  to book travel until the decision arrives, tracks by named
  stages, and states the reason and the challenge route with its
  time limit where refused; the parking fine row states the fine
  amount, the reduced amount and its deadline, and the evidence
  window at once, lets the person pay by the notice reference and
  vehicle registration without an account, keeps payment and
  appeal side by side, and states plainly that paying counts as
  an admission and closes any open challenge; the phone voice menu
  row offers a reserved digit or word that skips the menu at any
  time and names it in the first option, uses plain words with
  each option stated before its number, waits for slow speakers,
  and moves the person to a human where the menu cannot serve the
  task or an error persists. Coverage matrix updated. 9 new source
  records (750 total).

- Examples: worked examples for the authentication and settings
  layouts added under `examples/`: the authentication example
  demonstrates the sign-in form with a show-and-hide control, the
  passkey-first route with a visible fallback chain, the
  second-factor code step with a resend control and a backup-code
  route, and the recovery route, with wrong-code and lockout
  variants; the settings example demonstrates grouped preferences
  with scope labels, a stated save behaviour, settings search, and
  a danger zone for irreversible actions, with a failed-save
  variant that keeps the entered values. Roadmap actions 274 and
  275 completed.

- Roadmap: actions 252, 259, 265, 268, and 271 updated with new
  source findings — platform guidance for simplified in-car
  ordering and a confirmation step for 252, government guidance
  for the visit before committing and the child's age as a first
  factor for 265, a regulator consultation paper for denomination
  stocking and receipt-on-request in part for 268, and verification
  of the 2010 programme document as consultation proposals for
  271; 3 new source records for the re-checked actions (753
  total). Three new improvement actions added (276 mobile cheque
  deposit, 277 dating app profile and matching, 278 museum
  timed-entry ticket booking); coverage matrix updated (three new
  rows to Full; Authentication and Settings moved from
  worked-example gaps to Full).

- Patterns catalogue: Virtual try-on row added to `catalog/patterns.md`: items that can be tried on are marked, the try-on entry sits on the product view and applies the item at once, size and colour choice and the add-to-cart control stay on the try-on screen, the camera is asked for only when a try-on starts with the trade stated first and a manual-measurement or size-chart route where the camera is refused or unavailable, a store mirror keeps catalogue and fitting separate with chrome at the edges, gestures are kept low and brief with a touch or phone route beside them, the starting point is marked with short on-screen guidance, and measurement is treated as private with an at-home route. Choice items are laid out as a grid and instruction text is kept dark on a light ground. Coverage matrix updated. 2 new source records (740 total).

- Patterns catalogue: Pension dashboard row added to `catalog/patterns.md`: the total saved so far sits beside the projected retirement income stated in today's money, every income source (state, workplace, private) is combined into one total and one projection, detail is layered (total and projection first, breakdown by source second, plan specifics third), a calculator shows how changing the retirement age moves the projection with optimistic, neutral, and pessimistic outcomes and stated assumptions, lost accounts can be located, money terms are in plain words with bar charts for comparison, and a dashboard that cannot change figures says so and points to where the change is made. Coverage matrix updated. 1 new source record (741 total).

- Patterns catalogue: Government document application, Mortgage
  application, and Smartwatch fall detection and emergency SOS rows
  added to `catalog/patterns.md`: the document-application row
  states eligibility, fee, and timescale first, uses a stepped form
  with save and return, asks for documents only when the step needs
  them with capture guidance before upload, confirms identity
  through a stated route, shows a review before submission, states
  before submission that the current document becomes invalid on
  submission, and tracks by named stages with dates; the mortgage
  row gives an affordability estimate before detail with a
  rate-rise view, shows the full document checklist first,
  acknowledges complete and incomplete applications with the
  missing documents named, gives the decision within a stated time
  or the reasons and expected timeframe, gives refusal reasons in
  writing, and tracks by named stages; the fall-detection row taps
  the wrist and sounds an alarm on a hard fall, waits where the
  wearer is moving, starts a stated countdown with a large cancel
  control where the wearer stays still, calls emergency services
  on its own with location and a recorded message when the
  countdown ends, and offers a press-and-hold manual SOS that
  cancels on release. Coverage matrix updated. 15 new source
  records (738 total). Roadmap actions 263, 270, and 272 completed.

- States catalogue: four rules from the current accessibility
  standard added to `catalog/states.md`: a single-pointer route
  without dragging for every dragging movement, help entries
  keeping the same relative order across pages, no repeated entry
  of information already given in the same process, and sign-in
  steps that never require remembering a password or solving a
  puzzle without an alternative or an assisting mechanism. The
  source record for the standard is included in the 15 above.

- Roadmap: action 252 updated with a city disability office's
  drive-through guidelines now covering the exception route
  directly, and actions 264, 268, and 271 updated with new source
  findings — the shared document-application flow for 264, fee
  disclosure and receipt rules for 268, and an energy-regulator
  programme document for 271; 1 new source record for the
  drive-through guidelines. Three new improvement actions added
  (273 phone voice menu, 274 authentication worked example, 275
  settings worked example); coverage matrix updated (Cooking mode
  added to Full; Passport renewal moved from Partial to Full;
  Home energy usage dashboard and Phone voice menu added to
  Partial; Authentication and Settings added as worked-example
  gaps).

- Patterns catalogue: Cooking mode row added to `catalog/patterns.md`: one large readable step at a time with visible progress and previous and next controls that always work, quantities in the instruction or one tap away, several labelled timers at once, the screen kept awake only while cooking is in progress with the benefit stated plainly, the current step and every timer saved on the device and restored after backgrounding or sleep, and voice actions confirmed before changing a timer or moving a step with a touch route always kept. 1 new source record (722 total).

- Patterns catalogue: Temporary home access code and Car rental
  and car sharing booking rows added to `catalog/patterns.md`:
  the access-code row creates a code for one person and one door
  with the validity window stated as a date and time range or a
  recurring slot, sends the code to the person it is for with its
  limits stated, offers single-use codes for deliveries or service
  visits, keeps a list of everyone with access and their
  authorised periods, revokes at once when a code is lost or no
  longer trusted, and keeps a plain entry record; the car rental
  row states the full cost including every compulsory charge and
  the deposit and excess before payment, the fuel policy and the
  fuel or charge level at handover, the pickup window and the
  return procedure with inspection timescales, a condition check
  with a diagram and photographs at pickup and return, and a
  damage-dispute route with the right to challenge and a
  reasonable time to challenge before the charge is taken.
  Coverage matrix updated. 4 new source records (721 total).
  Roadmap actions 247 and 267 completed.

- Patterns catalogue: Passkey sign-in, Code scanner, and
  Conversation mute rows consolidated in `catalog/patterns.md`:
  the two Passkey sign-in rows, the Code scanner and Code scanning
  rows, and the Conversation mute and Mute conversation rows each
  become one row keeping the union of their rules, with
  cross-references updated in the Scan-to-pay, QR code payment at
  a till, and Mobile plan setup rows. Coverage matrix updated;
  399 unique rows remain.

- Roadmap: three new improvement actions added (270 mortgage
  application, 271 home energy usage dashboard, 272 smartwatch
  fall detection and emergency SOS), ordered by coverage impact;
  each states its done condition and the files it touches, and
  notes that a platform or standards source is still needed before
  the row is written. Coverage matrix Partial list corrected —
  the three named gaps from the last review (passport renewal,
  visa application, childcare booking) were missing and are now
  listed, and the car rental item moved to full. No new source
  records for the actions themselves. Open actions 252, 259, 263,
  264, 265, 266, 268, and 269 re-checked against deeper sources
  and still below the source-quality bar, with their source notes
  updated where partial qualifying material turned up.

- Roadmap: four new improvement actions added (266 public library
  borrowing, holds and renewals, 267 car rental and car sharing
  booking, 268 ATM interface, 269 parking fine payment and
  appeal), ordered by coverage impact; each states its done
  condition and the files it touches, and notes that a platform
  or standards source is still needed before the row is written.
  Coverage matrix Partial list updated with the four new named
  items. No new source records (717 total). Open actions 247, 252,
  259, 263, 264, and 265 re-checked against fresh searches and
  still below the source-quality bar; home insurance claim
  submission is covered by the existing Insurance claim submission
  row, so no new action for it.

- Patterns catalogue: Veterinary appointment booking, Rental
  property viewing and tenancy application, Insurance claim
  submission, and Tax filing and self-assessment rows added to
  `catalog/patterns.md`: the vet row starts from the animal's saved
  profile, offers video only for minor concerns where a care
  relationship already exists, states the fee when booking, and
  sends a history form ahead of the visit; the rental row pairs
  scannable listing cards with a step-based application that asks
  only for what the decision needs; the insurance row states what
  the claim needs, how long there is to file, and the decision and
  settlement times at notification; the tax row takes the return
  one section at a time with save-and-resume and a review step
  before sending. Coverage matrix updated. 8 new source records
  (717 total). Roadmap actions 258, 260, 261, and 262 completed.

- Patterns catalogue: Crowdfunding campaign page row in
  `catalog/patterns.md` extended: keep reward tiers few and
  comparable, treat every delivery date as an estimate, explain
  the fulfilment plan on the page, and update backers regularly
  and at the first sign of a roadblock with status, cause,
  response, new timeline, and next steps. Roadmap action 237
  completed.

- Patterns catalogue: Accessibility labels on a store listing row
  in `catalog/patterns.md` extended: one fixed set of labels with
  the same wording and order on every listing, claimed only
  against the published criteria for that feature and tested on
  every device the app supports. The source was already recorded.
  Roadmap action 244 completed.

- Worked examples: Checkout worked example added under
  `examples/`: a worked example demonstrating the ecommerce
  layout and the checkout pattern rows — guest checkout, saved
  payment method selection, delivery slot picker, and promo-code
  entry — with all seven states. Roadmap action 154 completed.

- Patterns catalogue: Document signing row in
  `catalog/patterns.md` extended: where the signature is a ticked
  box or a typed name rather than a drawn mark, state plainly
  before signing that it carries the same effect as a handwritten
  signature, ask the signer to confirm they understand that
  before the signature is applied, and place guidance about
  signing in the journey before the signing step. 1 new source
  record (709 total).

- Patterns catalogue: Pass and ticket display row in
  `catalog/patterns.md` extended: where the platform allows actions
  on the pass, at most two relevant actions appear below the pass
  face, each labelled with what it does and kept about the pass
  itself. 1 new source record (708 total).

- Patterns catalogue: Recurring donation, Indoor wayfinding,
  Hotel room controls, and University course registration rows
  added to `catalog/patterns.md`: the donation row answers what
  the work is and how donations are used on the same page, keeps
  the donation action findable, presents the recurring choice as
  an equally weighted option beside the one-time gift, and states
  the recurring terms in full at the point of commitment; the
  wayfinding row uses one name per destination across directory,
  signs, and maps, with raised characters and contracted Braille
  on room signs and visual characters sized to viewing distance;
  the room-controls row places controls within reach, operable
  with one hand and no more than 5 pounds of force, grouped by
  what they do with the state shown in words; the registration
  row plans first and registers second from a saved plan,
  surfaces clashes, missing prerequisites, and full sections
  while planning, and leads a failed step directly to its fix.
  Coverage matrix updated. 8 new source records (707 total).
  Roadmap actions 246, 250, 254, and 257 completed.

- Roadmap: improvement-actions list reconciled with the
  catalogue (roadmap action 239): 76 actions marked implemented,
  66 of them implemented in earlier runs without the marker;
  actions 120, 242, 243, 245, 248, and 253 already carried a
  variant marker and were left as written. Four partly-
  implemented actions completed: 20 (form validation timing:
  single-invalid-field focus and input retention after a failed
  submission), 21 (contextual guidance rules in the Onboarding
  row and `layouts/onboarding.md`), 22 (empty-state fallback
  rule in `catalog/states.md`), and 57 (no-results recovery rule
  in the Search row). Three new improvement actions added (260
  rental property viewing and tenancy application, 261 insurance
  claim submission, 262 tax filing and self-assessment).
  Coverage matrix updated with the new named gaps.

- Patterns catalogue: Real-time departure board row added to
  `catalog/patterns.md`: the board stays static with departures
  grouped by transport kind, shows bus and tram times as a
  countdown and train times as clock times, states delays as
  added minutes, and marks disruptions in shape and words as
  well as colour. Coverage matrix updated. 1 new source record
  (698 total).

- Patterns catalogue: Care decision card row added to
  `catalog/patterns.md`: three urgency tiers — routine, urgent,
  emergency — each with one action heading followed by a short
  symptom list, urgency stated in words rather than colour alone,
  one signposted service per heading, and cards ordered by
  likelihood and seriousness. Coverage matrix updated. 1 new source
  record (699 total).

- Patterns catalogue: Self-checkout grocery kiosk, School
  parent portal, and Live translated captions rows added to
  `catalog/patterns.md`: the kiosk keeps a running total visible
  with each scanned item priced as it is added, holds
  age-restricted items aside for a check without blocking the
  shop, warns before any time limit in more than one sense with
  a way to extend it, and offers spoken guidance with a private
  listening route and tactile keys; the portal keeps each child
  separate, reaches guardians by invitation with daily or weekly
  summaries that carry no grades, and lets a guardian unsubscribe
  or remove themselves at any time; translated captions keep the
  translated text beside the speaker's words, state the source
  and target languages, and never store caption text unless a
  transcript is asked for. Coverage matrix updated. 3 new source
  records (697 total). Roadmap actions 249, 251, and 255
  completed. Three new improvement actions added (257 university
  course registration, 258 veterinary appointment booking, 259
  laundry pickup and delivery).

- Patterns catalogue: Keyless shared-car pickup row added to
  `catalog/patterns.md`: the booking states whether the car opens
  by phone or by card before the person leaves home, check-in
  opens a stated time before the booking starts, one clear unlock
  step with a visible failure state and a retry, lock and unlock
  work without a signal, a guided condition check with a fault
  report before driving off, extra drivers activate on their own
  phones, and the trip ends with a lock confirmation and a summary
  of time, distance, and cost. Coverage matrix updated. 1 new
  source record (694 total).

- Patterns catalogue: Flight disruption compensation claim row
  added to `catalog/patterns.md`: eligibility bands with the
  fixed amount for each distance band shown before the claim is
  sent, flight and booking details carried from the booking,
  compensation, expenses, and refund kept as separate amounts,
  an evidence file the person can add to after sending, claim
  states from sent to paid, a case reference given at once, and
  a route to the national enforcement body where the carrier
  does not answer. Coverage matrix updated. 2 new source
  records (693 total). Roadmap action 256 completed.

- Patterns catalogue: Ballot row added to `catalog/patterns.md`:
  sentence case and left-aligned text, candidates in a single
  column with contests clearly separated, instructions at the
  start in plain words stating the result before the action, a
  grid or column layout for ranked choices rather than
  hand-numbered entry, a review screen before casting, a plain
  invalid-selection notice, a cast confirmation, and large-print
  and tactile options for the same ballot. Coverage matrix
  updated. 3 new source records (691 total).

- Patterns catalogue: Health record sharing and E-reader and
  reading app rows added to `catalog/patterns.md`: sharing a
  health record states the scope and the expiry before sharing,
  protects a link or code with a separately shared passcode,
  and keeps a revoke control with a record of who had access
  and when; the reading app keeps type, spacing, and margin
  choices between sessions, keeps the reading position across
  devices, and offers chapter navigation, word lookup without
  losing the page, and a low-glare mode. Coverage matrix
  updated. 5 new source records (688 total). Roadmap actions
  248 and 253 completed.

- Desktop worked example added under `examples/desktop/`: a
  menu bar, toolbar, two panes with drag-and-drop and a
  keyboard path, window strip, status bar, and all seven
  states, demonstrating the desktop layout rules. Coverage
  matrix updated. Roadmap action 245 completed.

- Roadmap: three new improvement actions added (254 hotel room
  controls, 255 school parent portal, 256 flight disruption
  compensation claim), ordered by coverage impact; each states
  its done condition and the files it touches, and notes that a
  platform or standards source is still needed before the row
  is written.

- Roadmap: five new improvement actions added (249 self-checkout
  grocery kiosk, 250 indoor wayfinding, 251 live translated
  captions, 252 drive-through and curbside pickup, 253 e-reader
  and reading app), ordered by coverage impact; each states its
  done condition and the files it touches, and notes that a
  platform or standards source is still needed before the row is
  written.

- Coverage matrix: Gap column corrected in `roadmap.md` — six
  rows implemented since the last review (transit card top-up,
  in-flight entertainment, hotel self check-in, tenant portal, QR
  table ordering, screen time dashboard) were listed as gaps
  while also listed as full; they are removed from the gap list,
  replaced by the five new named gaps (live translated captions,
  self-checkout grocery kiosk, indoor wayfinding, drive-through
  and curbside pickup, e-reader and reading app).

- Patterns catalogue: Tenant portal, QR table ordering, and
  Screen time dashboard rows added to `catalog/patterns.md`:
  the portal gathers rent payment with a stated due date and
  receipt, maintenance requests tracked from report to fix with
  a stated response time, document access, and messaging with
  the property contact; table ordering scans one code per table
  to open the menu with the table already known, keeps a
  call-staff action on the same screen, and states how to tell
  the code is genuine; the dashboard shows time spent per app or
  category over a stated period with a person-set daily limit, a
  warning before the limit, and a plain route to change or remove
  it. Coverage matrix updated. 6 new source records (683 total).
  Roadmap actions 226, 242, and 243 completed.

- Roadmap: three new improvement actions added (246 recurring
  donation, 247 temporary home access code, 248 health record
  sharing).

- Patterns catalogue: Hotel self check-in row added to
  `catalog/patterns.md`: pre-registration is invited before
  arrival with the benefit stated in plain terms, arrival
  instructions are sent on the day of arrival, document capture
  is handed to the guest's own phone by scannable code, the stay
  ends with a digital or physical key and plain directions to
  the room, and the kiosk clears the previous guest's details at
  once. Coverage matrix updated. 2 new source records (677 total).

- Patterns catalogue: Transit card top-up row added to
  `catalog/patterns.md`: the balance and the fare for the next
  journey are shown before paying, with preset and custom amounts,
  a stated smallest top-up and card limit, an auto top-up with a
  stated threshold and amount, a stated wait before the value
  reaches the card, and a receipt stating the new balance.
  Coverage matrix updated. 2 new source records. Roadmap action
  240 completed.

- Patterns catalogue: In-flight entertainment row added to
  `catalog/patterns.md`: language is set first at the welcome step,
  browse and search run over content held on board, titles are
  marked for captions, audio description, and a signed
  alternative, captions can be resized and recoloured,
  announcements appear on screen as text, a nonvisual way to work
  the controls is offered, and an alternative device is offered
  where the seatback screen cannot be used. Coverage matrix
  updated. 2 new source records (675 total). Roadmap action 241
  completed.

- Coverage matrix: reconciled with the catalogue in `roadmap.md`:
  47 pattern rows that existed in `catalog/patterns.md` without a
  matrix entry were added, and two stale entries were removed (a
  stray separator and a hyphenated duplicate of the converted-price
  display entry), so the matrix now matches the catalogue.

- Roadmap: three new improvement actions added (243 screen time
  dashboard, 244 standardised accessibility labels, 245 desktop
  worked example); actions 240 and 241 completed; action 242
  (QR table ordering) re-checked and left open — the order-and-pay
  flow still rests only on vendor guides.

- Patterns catalogue: Live auction bidding row added to
  `catalog/patterns.md`: a bid on a lot shows the current bid, the
  next step, and the exact amount before it is placed, with every
  bid stated as binding; a maximum-bid control bids in steps up to
  a stated cap and never past it; the countdown runs on the server
  clock with a stated extension rule for late bids; bid history in
  time order with an at-once outbid notice; and the outcome shown
  at once when the close passes. Coverage matrix updated. 2 new
  source records (671 total).

- Patterns catalogue: Guest mode row added to
  `catalog/patterns.md`: lend a device to someone else for a
  short session without signing in, with a stated scope of what
  the guest can and cannot reach, the owner's profile kept behind
  its own lock, everything the guest did cleared on exit, a
  visible sign-out with a stated maximum length and a warning
  before the session ends, and a named profile offered for
  regular borrowers. Coverage matrix updated. 2 new source
  records (669 total). Roadmap action 231 completed.

- Worked examples: Kiosk example added under `examples/kiosk/`:
  a single-task public surface demonstrating the reach range, one
  task per screen, glance budgets, an assistive entry point usable
  without vision, a session reset after inactivity, and all seven
  states. Roadmap action 232 completed; coverage matrix updated.

- Worked examples: Television example added under `examples/tv/`:
  a row-and-column shelf surface demonstrating visible focus,
  focus memory, Back-button behaviour, and 10-foot legibility
  with all seven states. Roadmap action 227 completed; coverage
  matrix updated.

- Primitives catalogue: Date picker row extended with a
  range-band refinement: where two months are shown side by side,
  a range band follows the pointer across both grids so the span
  under consideration stays visible while the person moves.
  Roadmap action 233 completed.

- Roadmap: three new improvement actions added (240 transit card
  top-up, 241 in-flight entertainment, 242 QR table ordering);
  two duplicate source records removed from
  `resources/sources.json` (the same URL recorded twice), leaving
  669 unique records.

- Spatial interfaces trend: audio-only and display glasses rules added
  to `trends/2026/spatial-interfaces.md`: spoken responses as the whole
  interface on audio-only glasses, with short self-contained replies,
  spoken confirmation before consequential actions, and a spoken repeat
  on request; small high-contrast visuals on display glasses that appear
  only when they carry something speech cannot and disappear once read.
  1 new source record (669 total).

- Patterns catalogue: Voice dictation input row added to
  `catalog/patterns.md`: enter text by speaking into a text
  field, with the field kept visible and editable, interim
  words shown until confirmed, microphone access asked for
  before listening starts, pause and resume while dictating,
  single-word correction of uncertain words, and a plain
  statement with captured text kept when the connection
  drops. Coverage matrix updated. 2 new source records
  (668 total).

- Patterns catalogue: Mobile plan setup (eSIM) row added to
  `catalog/patterns.md`: activate, transfer, or switch a mobile
  plan on a built-in SIM, with activation-route choice, the
  switch-versus-transfer distinction, number-porting order,
  keep-the-old-plan-until-signal rule, line labels and default
  lines, transfer confirmation on both phones, and removal
  rules. Coverage matrix updated. 2 new source records
  (666 total).

- Interfaces catalogue: Screenless sensor interfaces section added to
  `catalog/interfaces.md`: a ring or band with no screen of its own, where
  the paired phone app carries the whole interface, haptics alone carry
  alerts with one fixed meaning per pattern, daily scores pair a value with
  a plain-language reason and a next step, a short check-in pairs measured
  data with how the person feels, and on-device gestures stay minimal and
  mapped to one phone action each. 1 new source record (664 total).

- Patterns catalogue: Parcel locker pickup row added to
  `catalog/patterns.md`: collect a parcel from an unattended
  locker with a one-time code or QR, with the expiry stated in
  the notice and a reminder before it ends, single-use code
  rules, a second identity check for high-value or
  age-restricted parcels, and an easy-access compartment on
  request. Coverage matrix updated. 2 new source records
  (663 total).

- Patterns catalogue: Digital car key sharing row added to
  `catalog/patterns.md`: share a key held in a wallet with a named
  recipient, with guest, co-owner and service access levels, an
  expiry stated with the guest role, reshare control, first-use
  activation, per-recipient removal, and a stated distinction
  between a key that only unlocks and one that also starts the
  vehicle. Coverage matrix updated. 2 new source records
  (661 total).

- Watch worked example added under `examples/watch/`: a
  glance-first watch surface demonstrating the two-tap rule,
  complications-first placement, the ambient always-on variant as a
  separate layout, and all seven states. Roadmap action 225
  completed; coverage matrix updated (television worked example
  remains the gap, action 227).

- Patterns catalogue: Telehealth video consultation, Museum audio
  guide, QR code payment at a till, Crowdfunding campaign page,
  and Shared bike and scooter rental rows added to
  `catalog/patterns.md`: telehealth covers a pre-call device and
  connection check, clinician identity, privacy confirmation,
  large labelled controls, a phone fallback, and a written
  post-call summary naming the next step; museum audio guide
  covers language first, a word-for-word transcript beside each
  track, audio description and signed-language video, and short
  tracks with pause, replay, and skip; QR code payment at a till
  covers merchant- and consumer-presented modes stated in words,
  dynamic codes carrying the exact amount, printed-code placement
  and labelling, confirmation on both sides of the till, and the
  authenticated-app rule; crowdfunding covers purpose, organiser
  identity, fees disclosed before payment details, target and
  time limit; shared rental covers price before unlock,
  designated parking, end-of-ride confirmation, and assistive
  technology support. Coverage matrix updated; roadmap actions
  235 and 236 completed; three new improvement actions added to
  `roadmap.md` (237 crowdfunding reward tiers and backer updates,
  238 shared-rental interaction flow, 239 actions-list
  reconciliation). 9 new source records (659 total).

- Patterns catalogue: Device pairing row in `catalog/patterns.md`
  extended with a reconnection rule: a device that drops off the
  network and must connect again goes through the same guided flow
  as first-time setup, rather than relying on the person remembering
  the steps. 1 new source record (650 total).

- Patterns catalogue: Sleep and rest data row added to
  `catalog/patterns.md`: a morning view that leads with the
  seven-day trend rather than a single night's grade, plain words
  with no judgement language and no red grading, stated measurement
  limits, missing nights stated rather than filled in, and at most
  one suggested change tied to the pattern. Coverage matrix updated;
  roadmap action 234 completed; three new improvement actions added
  to `roadmap.md` (234 sleep and rest data, 235 telehealth video
  consultation, 236 museum audio guide). No new source records (649
  total).

- Spatial interfaces trend: glasses and on-the-move placement section
  added to `trends/2026/spatial-interfaces.md`: world-fixed and
  path-following placement for walking users, head-locked placement
  reserved for brief alerts, additive-display colour rules, depth as
  hierarchy, and three-dimensional forms for interactive elements with
  flat planes for text. 2 new source records (649 total).

- Patterns catalogue: Call forwarding, Voicemail greeting, Hotel
  booking, Electric vehicle charging session, and Smart home
  dashboard rows added to `catalog/patterns.md`: forwarding
  covers per-rule destinations with a one-action turn-off and a
  voicemail-override warning; greeting covers recording with
  playback before saving, re-recording without losing the
  previous greeting, a stated length limit, and a plain return
  to the default; hotel booking covers full-cost comparison,
  rate cards with identical attributes in identical order,
  cancellation deadlines in the rate label, sold-out and
  closed-to-arrival dates, a price hold with a stated expiry,
  and a confirmation restating the chosen rate; charging covers
  live availability and connector choice, the price per unit
  shown before the session and fixed once started, contactless
  payment without an account, a pre-authorisation hold explained
  before payment, a live session view, a stop control, a session
  summary with a receipt, and a staffed helpline; smart home
  covers room-first organisation, scenes above device controls,
  state before controls, per-tile battery, updating, error, and
  offline states, plain household language, per-context views,
  and access scoped by person. Coverage matrix updated; roadmap
  actions 220, 221, 228, 229, and 230 completed; three new
  improvement actions added to `roadmap.md` (231 guest mode, 232
  kiosk worked example, 233 date picker range band). 6 new
  source records (647 total).

- Patterns catalogue: Parking session payment, Screenshot
  markup, and Group chat administration rows added to
  `catalog/patterns.md`: parking covers zone entry by number
  or map, vehicle and duration choice, rate and total cost
  before payment, a live countdown, an expiry reminder that
  extends from the notice itself, a stated maximum stay, and
  a receipt; markup covers crop-first, at most three
  callouts in one colour, arrows that touch their target,
  numbered steps, solid or pixelated cover for private
  details before sharing, editable marks, and the original
  capture kept unchanged; group administration covers owner,
  admin, and member roles with per-permission toggles, a
  named ownership transfer, demotion back to member, and
  blocked and removed member lists with a stated route back.
  Coverage matrix updated; three new improvement actions
  added to `roadmap.md` (228 hotel booking, 229 electric
  vehicle charging session, 230 smart home dashboard). No new
  source records (641 total).

- Patterns catalogue: Cookie consent banner row added to
  `catalog/patterns.md`: the banner appears before any optional
  cookie or tracker is set, accept and reject sit on the first layer
  as real controls of equal weight and equal steps, a reject offered
  only as a faint link or with unreadable contrast does not count as
  a choice, no optional purpose is pre-ticked, no basis other than
  consent is claimed for placing or reading cookies, a category is
  labelled required only where it truly is, and withdrawal stays
  available through a permanently visible control with a record of
  each decision. Coverage matrix updated; 1 new source record
  (641 total).

- Patterns catalogue: PIN entry row added to `catalog/patterns.md`:
  a fixed telephone-layout keypad that never moves, a tactile
  alternative with a raised marker on 5, per-digit confirmation by
  count only with no digit shown or spoken, the amount stated before
  entry, and an assisted-entry mode with several activation routes,
  spoken progress and outcome, and per-transaction reset. Coverage
  matrix updated; 1 new source record (640 total).

- Patterns catalogue: Accessibility labels on a store listing row added to
  `catalog/patterns.md`: a store-listing section naming the accessibility
  features an app supports, claimed only where every common task can be
  completed with the feature on, declared per device, with an
  undeclared-support statement and a link to accessibility details.
  Coverage matrix updated; 1 new source record (639 total).
- Standards outlook: European harmonised standard note added to
  `trends/2026/standards-outlook.md`: version 4.1.1, published September
  2026, moves the web and software clauses to WCAG 2.2 Level AA, with
  citation in the Official Journal expected late November to
  mid-December 2026 and the earlier version the legal reference until
  then; the six added criteria are named in plain terms, with a build
  to 2.2 AA now as the practical stance. 1 new source record
  (638 total).
- Patterns catalogue: Deceptive design patterns row added to
  `catalog/patterns.md`: a six-trap check for any screen that asks for
  personal data — overloading, skipping, stirring, obstructing, fickle,
  and left in the dark — with neutral presentation, the least invasive
  option as the default, no re-asking after a refusal, and a plain
  route to data settings from every screen that asks. Coverage matrix
  updated; 1 new source record (637 total).
- Watch layout: complications-first placement and a quick-dismiss
  wrist gesture added to `layouts/watch.md`: the watch-face
  complication is the primary surface, offered for the most-checked
  datum with a tap into the app at that datum, and a short turn of
  the wrist away and back dismisses a notification, call, or alarm
  where the hardware supports it, always beside a visible on-screen
  dismiss. No new source record (636 total).
- Automotive layout: five safety-critical physical controls and a
  control-by-task split added to `layouts/automotive.md`: indicators,
  hazard lights, windscreen wipers, horn, and emergency call keep
  physical controls under the safety-rating protocols in force from
  2026, while urgent actions use physical controls, complex
  non-urgent tasks use voice, and touch serves the rest through
  shallow menus — voice always with a non-voice alternative and a
  visible failure with retry. 2 new source records (636 total).
- Television layout: row-and-column grid navigation and Back-button
  behaviour added to `layouts/tv.md`: left and right move within a
  row, up and down move to the neighbouring row keeping the column,
  and Back always takes the viewer one step back through the
  experience rather than acting as a second select or toggle.
  2 new source records (636 total).
- Modular card grids: independent card loading, failure, refresh,
  and stale-data age added to `trends/2026/modular-card-grids.md`:
  one card's failure never empties the grid, a failed card retries
  in place, stale data states when it was last updated, and
  refreshing one card never reloads the whole grid. No new source
  record (636 total).
- Roadmap: three new improvement actions added to `roadmap.md`
  (225 watch worked example, 226 tenant portal, 227 television
  worked example); coverage matrix updated with watch and
  television worked examples as gaps.
- Patterns catalogue: Transaction history row added to
  `catalog/patterns.md`: every movement of money in and out of an
  account as a checkable record, newest first, each entry naming the
  merchant, date, and amount with its state stated in words — pending,
  posted, reversed, or disputed — pending entries kept visibly separate
  from settled ones, search and filters for state, type, and account
  with the applied filters kept visible, a detail view showing the
  payment method, a quotable reference, and the dispute route, account
  and card numbers masked by default with a deliberate reveal action,
  and exports matching exactly the entries the current filters show.
  Coverage matrix updated; no new source record (already recorded,
  632 total).
  `catalog/patterns.md`: paying for transit by tapping a card or
  device, with a stated day or week cap, the single-ride fare charged
  per tap until the cap is reached and free rides after it, the same
  card or device required for every tap in the period, a tap-off step
  where the fare depends on the journey's end, a plainly stated
  highest fare for a missed tap-off, the full fare charged where a
  reduced fare would need another route, and a checkable payment
  history with cap progress. 2 new source records (632 total).
- Patterns catalogue: System-mediated snippet row added to
  `catalog/patterns.md`: a compact surface shown by the system for one
  quick action, with separate confirmation and result presentations,
  one clearly labelled primary action beside a cancel, no scrolling
  detail, and a route into the app where the task needs more; actions
  with effects beyond the screen always confirm first. 1 new source
  record (630 total).
- Primitives catalogue: Dialog row now states a preference for the
  platform-native dialog element where one is available, since it
  supplies focus trapping, escape handling, focus return, and an
  inert background without custom code. 1 new source record (629
  total).
- Patterns catalogue: Reading view, Add people to a live call, and
  Call history rows added to `catalog/patterns.md`, completing
  roadmap actions 215, 217, and 219: a reading view that removes
  navigation, banners, and interactive controls with text size, line
  spacing, and background controls, a fifty-to-seventy-five-character
  line measure, a kept reading position, and a one-action exit; adding
  people to a live call by dialling privately first, merging once
  connected, announcing each joiner by name, and dropping one
  participant without ending the call; a call history list grouped
  by day with call-type marks, a filter by type, one-action call
  back, grouped repeated missed calls, per-entry delete and clear-all
  with a stated retention limit, and missed calls that never clear
  themselves. Coverage matrix updated with the three new rows, and
  three new improvement actions added to `roadmap.md` (222 parking
  session payment, 223 screenshot markup, 224 group chat
  administration). No new source records (628 total).
- Patterns catalogue: Identity verification onboarding row added to
  `catalog/patterns.md`: state the step count and expected time before
  the first check, put low-friction steps first with document capture
  last, explain beside each request why it is needed, give framing and
  lighting guidance before a document photo, state the exact cause in
  plain language where a capture fails, replace indefinite waiting with
  a review status and a save-and-return path, and state the reason
  plainly where a document is rejected; 1 new source record (628 total).
- Patterns catalogue: Call screening row added to
  `catalog/patterns.md`: for an unknown caller, the phone asks
  who is calling and why before the person answers, showing the
  spoken answer as text on the incoming-call screen, with accept,
  decline, and block-and-report from the same screen, a stated rule
  that a screened call is never answered silently, and saved contacts
  ringing through without screening; 1 new source record (627 total).
- Patterns catalogue: Conference call row added to
  `catalog/patterns.md`: merge two or more live calls into
  one call, dialling each new person privately before
  merging, a participant list naming everyone on the line,
  drop-one and speak-privately controls, a stated
  participant limit, a warning where the host leaving ends
  the call for everyone, and a plain notice where merging
  is not supported; no new source records (626 total).
- Interfaces catalogue: Game interfaces section added to
  `catalog/interfaces.md`: show only what the player needs this second
  in the heads-up display, readability tested under motion with stable
  positions and background-proof text treatment, text sized for the
  viewing distance and scalable to at least twice the default, 4.5:1
  text and 3:1 large-element contrast, never colour alone, subtitles on
  by default, full control remapping with hold-versus-toggle choice,
  motion-reduction controls, and critical elements kept inside the safe
  area on room-distance screens; 2 new source records (626 total).
- Patterns catalogue: Digital identity wallet presentation row added to
  `catalog/patterns.md`: a request summary naming who asks and why,
  per-item disclosure choice with optional items unshared by default,
  explicit consent to the exact set shown, wallet unlock before sending,
  a stated outcome naming what was shared and with whom, and a scannable-code
  route for in-person presentation with a typed or staff fallback; 1 new
  source record (624 total).
- Patterns catalogue: Suspected spam call warning row added to
  `catalog/patterns.md`: a plain-words warning on the
  incoming-call screen with the reason where known, stating
  what the warning does not prove, spoken as well as shown,
  with answer, decline, silence, and block-and-report from
  the same screen, a mark-as-not-unwanted control, and a
  stated place where a blocked number's calls go; 1 new
  source record (623 total).
- Patterns catalogue: Call transfer row added to
  `catalog/patterns.md`: direct and announced transfers with
  the kind stated before the move, the caller told who they
  are being passed to and why, the caller's name, reason, and
  details already given travelling with the call, a stated
  hold with a short wait, return to the caller where the
  next person cannot take the call, and a plain failure
  notice with retry or message; 1 new source record
  (622 total).
- Patterns catalogue: Breakout rooms in video calls row added
  to `catalog/patterns.md`: host-created rooms with a stated
  size and purpose, assignment shown before joining, the
  task and return time in writing in every room, a visible
  countdown before rooms close, stated rules for who can
  move between rooms, help from inside a room, late-joiner
  handling, and a plain recording statement; 1 new source
  record (621 total).
- Patterns catalogue: Safety check-in row added to
  `catalog/patterns.md`: a timed or destination-based check-in with
  chosen trusted contacts, a stated data-sharing level, a prompt to
  confirm safety at the end of the chosen time with a short window to
  answer, an alert with the last known position if there is no answer,
  an add-time control, and a one-action stop confirmed to the contacts;
  1 new source record (620 total).
- Patterns catalogue: Live captions row in
  `catalog/patterns.md` extended: where a person brings their own
  captioning service, its captions are shown on the same call screen
  rather than on a separate screen, with size, font, position, and
  the colour and opacity of the text and its background adjustable
  without asking the host; where a person follows the call through
  sign language, the interpreter stays visible beside the speaker,
  pinned in place, with video clear enough to read the signing;
  1 new source record (619 total).
- Patterns catalogue: Visual voicemail row added to
  `catalog/patterns.md`: recorded messages shown as a list with the
  caller's identity, the time, and the length, each playable in any
  order with pause and scrub controls, a written transcript labelled
  as a transcript and never trusted for exact details without
  listening, heard marking only after play or read, one-at-a-time
  save, share, and confirmed delete, an unheard count, live-arrival
  transcription with one-action pick-up, and a plain statement where
  the list is unavailable or the mailbox is full; 1 new source record
  (618 total).
- Patterns catalogue: Data visualisation row in
  `catalog/patterns.md` extended: for a single goal-progress read,
  such as daily activity against a target, prefer a bar over a ring
  where a quick accurate read matters, and state the value and the
  target in words beside either form so progress never depends on
  judging an arc by eye; 1 new source record (617 total).
- Patterns catalogue: Notification list row in
  `catalog/patterns.md` extended: read state, triage state, and
  following are separate dimensions — reading an item says only that
  it has been seen and never removes it from the active queue, a done
  action moves it out of the active queue without changing its read
  state, and following controls whether future updates arrive, with
  the effect of stopping updates stated plainly; the badge counts one
  stated unit, unread threads in the active queue excluding items
  marked done, so several updates on one thread count once; 1 new
  source record (616 total).
- Patterns catalogue: Subscription cancellation row in
  `catalog/patterns.md` extended: where the flow asks why the person
  is leaving, it asks one short question with a small set of reasons
  and an optional comment, then matches the single alternative to the
  answer — a cheaper plan where price is the reason, a pause where
  use has dropped, a fix or a support route where something is
  broken — and shows that one alternative once, with declining it
  exactly as easy as accepting it, never repeating an offer after it
  has been declined and never showing the same generic offer
  whatever the reason given; 1 new source record (615 total).
- Patterns catalogue: In-app browser row in `catalog/patterns.md`: a
  linked page opens inside the app only where the person needs to stay
  in the task, the platform in-app browser carries pages the app does
  not control, the address and security state are stated before
  anything is entered, a close action returns to the exact place left,
  forward and back controls cover onward navigation, an open-in-browser
  action is always offered, and sign-in to another service is handed
  to the system browser; coverage matrix updated; 1 new source record
  (614 total).
- Patterns catalogue: Call waiting, Outgoing call, and Call quality
  and reconnection rows in `catalog/patterns.md`: a second call
  during a live call offers hold-and-accept, end-and-accept, and
  decline with the effect of each stated before use, a held call
  with a one-action return and a swap control, and merge only where
  the call supports it; an outgoing call states each stage —
  dialling, ringing, connected, busy, no-answer, and failed — with
  a one-action cancel while ringing and a stated cause plus retry
  or message where a call fails; a weakening connection warns
  plainly on the affected tile with an audio-only fallback, and a
  dropped connection reconnects automatically where possible with
  a plain statement of what was lost and what was kept; coverage
  matrix updated; 2 new source records (613 total).
- Patterns catalogue: Confirmation row in `catalog/patterns.md`
  extended with the heaviest confirmation rung: the highest-stakes
  irreversible actions — deleting a whole workspace, removing every
  member, closing an account with data loss — ask the person to type
  the item's name or a confirmation word, so the action cannot be
  completed by habit; 1 new source record (611 total).
- Patterns catalogue: Form flow row in `catalog/patterns.md`
  extended with mistake-prevention rules: accept the common formats
  for a field rather than one rigid shape, divide long numbers into
  chunks that autocomplete across fields, offer a reliable correction
  beside the entered value instead of silently rewriting it, and word
  errors about what the system could not recognise rather than blaming
  the person; 1 new source record (610 total).
- Patterns catalogue: Launch screen row in `catalog/patterns.md`: shown
  only as long as loading genuinely takes, with no artificial delay and
  never used to show loading progress or data; minimal content with no
  text, complex imagery, or advertising; mirrors the first screen where
  platform guidance favours it, or a centred mark on a plain background
  otherwise; dismissed only when the first screen is stable and ready,
  never shown again on a warm start, with light and dark variants that
  match the first screen; coverage matrix updated; 1 new source record
  (609 total).
- Patterns catalogue: Scan-to-pay row in `catalog/patterns.md`: two
  modes — scanning a code the seller shows, or showing a personal code
  for the seller to scan — with the recipient confirmed before any
  amount is entered, a review step showing amount, fee, and total as
  separate lines, a receipt as a distinct state after confirmation,
  large high-contrast shown codes with a full-screen option, and no
  forced sign-in before the scan where the payment needs no account;
  coverage matrix updated; 1 new source record (608 total).
- Primitives catalogue: text-scaling rules added in
  `catalog/primitives.md`: containers wrap and grow with the text and
  truncation is a deliberate choice, fixed bars keep their size with
  another way to read their text at the chosen size, fixed heights are
  avoided, every text element sits inside a scrollable region, and
  side-by-side arrangements stack at large sizes; screens are checked
  at 100%, 150%, and 200% text size; 1 new source record (607 total).
- Patterns catalogue: Call recording notice, Incoming call, and Missed
  call rows in `catalog/patterns.md`: a plain statement before
  recording starts, shown to everyone in the call with a visible
  recording state, a stated rule for who can start and stop it, and a
  stated place and retention period for the recording; an incoming
  call with the caller's identity stated plainly, accept and decline
  controls that work without unlocking the device, a quick reply for a
  declined call, and a silence control that does not decline; and a
  missed-call entry with the caller's identity and the time, a
  one-action call back, a called-back mark that keeps the entry, and a
  rule that a missed call never clears itself — completing roadmap
  actions 206, 207, and 208; coverage matrix updated; three new
  improvement actions added (209 call waiting, 210 outgoing call,
  211 call quality and reconnection); 3 new source records (606 total).
- Patterns catalogue: data-table numeric alignment and totals-row rules added in
  `catalog/patterns.md`: numbers, currency, and percentages align right with
  consistent decimals so digits line up by place value, while text stays left;
  where a column total matters, a totals row in the footer stays pinned while
  the table scrolls and stays out of the sort order so totals never sort as if
  they were a record; 1 new source record (603 total).
- Patterns catalogue: honest wizard progress rule added in
  `catalog/patterns.md`: the step indicator reflects the effort left,
  not just the screens left, and a branching path shows its
  conditional route instead of a percentage that can move backwards;
  1 new source record (602 total).
- Trends: long-output-beside-conversation rule added in
  `trends/2026/conversational-interfaces.md`: a long result opens in a
  pane beside the conversation, stays linked to the turn that produced
  it, updates in place on revision, and changes only after the person
  reviews and accepts them; 1 new source record (601 total).
- Primitives catalogue: language-detection rule added in
  `catalog/primitives.md`: choose the starting language from the saved
  preference first, then the browser or device language, never from
  place; where the detected language is unavailable, say so up front
  and offer a choice instead of silently showing another language;
  1 new source record (600 total).
- States catalogue: first-use empty-state rule added in
  `catalog/states.md`: where the first action can be undone or changed
  afterwards, say so plainly, and never imply that a wrong first choice
  carries lasting cost; where it cannot be undone, state what happens
  before the person acts; 1 new source record (599 total).
- Patterns catalogue: Checkout upsell and cross-sell offer row in
  `catalog/patterns.md`: one addition per surface, with a placement map
  from product view to post-purchase, relevance and price rules, no
  preselected paid extra, and no accept-or-reject step inside payment;
  1 new source record (598 total).
- Watch layout: proactive surfacing rule added in
  `layouts/watch.md`: when time, place, or current activity makes one
  item clearly relevant, surface it at that moment instead of waiting
  for the person to open the app and look for it; the surfaced item
  still shows one datum and one action, it appears only while it stays
  relevant and leaves when it no longer does, and the person can
  dismiss it or switch the surfacing off without losing the underlying
  content; 1 new source record (597 total).
- Automotive layout: head-up display rules added in
  `layouts/automotive.md`: projections show only speed, the next
  manoeuvre, and critical warnings; overlays that annotate the road stay
  fixed to what they mark and never cover hazards or sightlines;
  brightness adapts to ambient light; 1 new source record (596 total).
- Patterns catalogue: Screen sharing in video calls, Mute conversation,
  and Disappearing messages rows in `catalog/patterns.md`: a share
  control that states what will be visible before sharing starts, a
  choice between one window and the whole screen with a live preview,
  a visible sharing state with a one-action stop, and a stated rule
  that private content stays hidden; a mute control with a stated
  duration that silences alerts without stopping delivery, a muted
  mark in the list, and one-action unmute; and a per-conversation
  disappearing-messages timer with a visible countdown, a change
  notice, and a plain statement that a screenshot or a second device
  can keep a copy — completing roadmap actions 200, 201, and 204;
  coverage matrix updated; three new improvement actions added (206
  call recording notice, 207 incoming call, 208 missed call); 3 new
  source records (595 total).
- Desktop layout: scrolling window strip rule added in
  `layouts/desktop.md`: windows sit as columns on a horizontal strip
  wider than the screen, opening a window adds a column without
  shrinking the others, focus slides the strip to the column in use,
  column count and off-screen columns are stated, and tiling is
  preferred where every window must stay visible at once; 1 new
  source record (592 total).
- Patterns catalogue: Raise hand in video calls row in
  `catalog/patterns.md`: one control in the call controls
  and the participants panel, a raised-hand mark on the tile
  and in the list, a visible queue in the order hands were
  raised, moderator lower-one and lower-all controls,
  auto-lower on speaking with a cancel step to keep the hand
  raised, and gesture detection off by default — completing
  roadmap action 203; coverage matrix updated; three new
  improvement actions added (204 disappearing messages, 205
  breakout rooms in video calls); 3 new source records (591
  total).
- Patterns catalogue: Machine-composed content disclosure row in
  `catalog/patterns.md` extended: carry the composed label as a
  machine-readable mark attached to the content itself, so it
  survives copying, sharing, and re-posting instead of living only
  in the surrounding page; no new source record (already recorded,
  588 total).
- Tablet layout: large-screen orientation rule added in
  `layouts/tablet.md`: never depend on a fixed orientation or a
  locked aspect ratio on wide screens — the platform ignores
  those restrictions, so the layout works in both orientations
  and at any window aspect ratio, with capped content width in
  wide landscape, primary actions kept reachable, and preview
  surfaces re-measured on every orientation change; 1 new
  source record (588 total).
- Patterns catalogue: Human verification challenge row in
  `catalog/patterns.md`: a background check first, a visible challenge
  only where needed, never a puzzle as the only route, with an
  alternative path, an audio alternative, and no tight time limit;
  1 new source record (587 total).
- Patterns catalogue: Neuro-inclusive design row in
  `catalog/patterns.md`: steady placement and wording, limited
  sensory load, unhurried timing, short steps with progress
  shown, and a calmer view kept as a stored preference; no new
  source record (already recorded, 586 total).
- Mobile navigation layout: top app bar rule added in
  `layouts/mobile-nav.md`: the bar steps aside while the person
  scrolls down a long reading page and returns slimmer on the
  first upward movement; 1 new source record (586 total).
- Patterns catalogue: Page not found row in
  `catalog/patterns.md`: a plain statement that the page does
  not exist, with the address kept visible, a way back to a
  known place, and a search offer — completing roadmap action
  202; 1 new source record (585 total).
- Patterns catalogue: Paywall and upgrade prompt row in
  `catalog/patterns.md` extended with an exit-offer rule: at most
  one alternative offer follows a dismissal, shown once per
  session, and a second dismissal returns to the task; 1 new
  source record (584 total).
- Patterns catalogue: Sticker and GIF picker row in
  `catalog/patterns.md`: a searchable picker inside the
  compose view with recent and saved items first, a plain
  text description for every item announced to assistive
  technology, and a full-size animated preview before
  sending — completing roadmap action 198; actions 197
  (video-call waiting room) and 199 (focus mode schedule)
  marked implemented to match rows already in the
  catalogue; coverage matrix updated with the five rows
  added by earlier runs; three new improvement actions
  added (200 screen sharing in video calls, 201 mute
  conversation, 202 page not found); 3 new source records
  (583 total).
- Primitives catalogue: Toggle button row in
  `catalog/primitives.md`: a button that stays pressed while its
  mode is on — bold in an editor, mute in a call, a filter chip —
  with the label naming the function while the pressed state is
  announced separately, the pressed state shown by shape and
  wording as well as colour, and the choice rules against a switch
  and a segmented control; 1 new source record (580 total).
- Patterns catalogue: Multi-device handoff row in
  `catalog/patterns.md` extended with scannable-code initiation:
  a short-lived code on the first screen beside a short typed link
  and an emailed link, with its expiry stated and confirmation on
  the originating device when the second device connects; 1 new
  source record (579 total).
  `catalog/patterns.md`: named modes per activity with
  their own allowlists of people and apps, schedules by
  time, place, or app launch with days stated, a visible
  state while on with a stated end, held notifications
  returning in one grouped summary, an automatic reply,
  and sync across devices — completing roadmap action
  199; 1 new source record (578 total).

- Patterns catalogue: search suggestions made operable for assistive
  technology in `catalog/patterns.md`: focus stays in the input while
  moving through suggestions, with each highlighted suggestion
  announced as the current option, the suggestion count or a
  no-matches state announced as a status message without moving
  focus, and the panel's open or closed state exposed; 1 new source
  record (577 total).

- Authentication layout: passkey fast-path rules added to
  `layouts/auth.md`: an immediate-credential check that skips the
  account picker where sign-in intent is already clear, automatic
  passkey upgrade after a successful password sign-in, and removal
  of stale credentials from the credential manager; 1 new source
  record (576 total).

- Patterns catalogue: new Video-call waiting room row in
  `catalog/patterns.md`: people who join before the host wait
  in a holding view with a plain statement of what happens
  next, the host admits or declines each person by name, and
  nobody joins the call unannounced — completing roadmap
  action 197; 1 new source record (575 total).

- Patterns catalogue: new Expense claim submission row in
  `catalog/patterns.md`: a claim built from its items with
  amount, date, and category stated for each, receipts
  attached where required, the approval route stated before
  submission, and one plain state per claim — draft,
  submitted, approved, paid, or returned with a reason —
  completing roadmap action 180, which was marked
  implemented but had no row in the catalogue; 1 new source
  record (572 total).

- Patterns catalogue: new Read receipt row in
  `catalog/patterns.md`: sending, sent, delivered, and read
  states shown on the sender's own messages only, reader
  names on request in groups, a privacy control that stops
  sending read states with its mutual effect stated plainly,
  and a mark-as-unread control that moves the read position
  back to a chosen message; 1 new source record (573 total).

- Patterns catalogue: new Typing indicator row in
  `catalog/patterns.md`: shown only while someone is
  actually composing, named in words with an aggregated
  statement for several typers, expired at once on
  disconnect, and announced to assistive technology without
  repeating on every keystroke, with a still label under
  reduced-motion settings; 1 new source record (574 total).

- Patterns catalogue: new Broadcast emergency alert row in
  `catalog/patterns.md`: two-tier cell-broadcast safety warnings
  where the highest tier overrides silent mode and do-not-disturb
  settings and cannot be turned off, the message states what the
  emergency is, where it is, how serious it is, what action to
  take, who issued it and where to find more, the full-screen
  modal stays until acknowledged and a dismissed warning is kept
  in the notification centre, and no registration, app, or phone
  number is needed; 1 new source record (571 total).

- Conversational interfaces: new earcons section in
  `trends/2026/conversational-interfaces.md`: short non-verbal sounds
  that confirm outcomes and mark state changes, one distinct sound per
  outcome, always paired with a visual or haptic signal, a small set
  shared across the whole product, and urgency carried by pattern
  rather than loudness; 1 new source record (570 total).

- Patterns catalogue: strengthened Collaborative editing presence
  row in `catalog/patterns.md`: keep presence, cursor motion, and
  document state separate, treat the roster as uncertain after a
  disconnect and replace it from a fresh snapshot on reconnect,
  and undo only your own edits; 1 new source record (569 total).

- Patterns catalogue: new Shared whiteboard row in
  `catalog/patterns.md`: a shared infinite canvas where several
  people draw, write, and arrange ideas at the same time, with
  sticky notes, shapes and connectors, named frames, live
  cursors, follow and bring-everyone-here controls, silent
  brainstorming with a reveal, voting, templates, draw and
  view access levels, and export; 1 new source record (568 total).

- Patterns catalogue: new Lightweight app entry row in
  `catalog/patterns.md`: a single-task slice of an app that opens
  from a code, link, or tag without a full install, with a system
  entry card naming the app and the task, no account needed before
  the task, platform sign-in and payment, a one-time full-app
  install offer after the task, and nothing left behind when
  unused; 1 new source record (567 total).

- Patterns catalogue: new Product questions and answers row in
  `catalog/patterns.md`: a questions-and-answers section on a
  product page where shoppers ask about one item and read
  answers from the seller or other shoppers, with review
  before publishing, helpfulness-sorted answers, seller
  answers marked distinctly, a stated sort, and private
  questions kept private; 1 new source record (566 total).

- Patterns catalogue: new Verified account badge row in
  `catalog/patterns.md`: a badge shown beside the name only
  once a check is confirmed, stating what was checked and
  when, with levels named where they differ, never added by
  the person themselves, and removed at once when the check
  no longer holds; 1 new source record (563 total).

- Patterns catalogue: new Virtual background in video calls
  row in `catalog/patterns.md`: background blur as the plain
  default with a preview before joining, a stated limit that
  blur hides detail and not movement, a still-image
  replacement choice, a per-device setting changeable
  mid-call, and a camera-off offer where the device cannot
  run the effect; 1 new source record (564 total).

- Patterns catalogue: new World clock row in
  `catalog/patterns.md`: several places shown at once with
  local time, date, and offset in plain figures, day-or-night
  marks and working-hours bands on a shared timeline, an
  overlap finder naming the shared window, and a share
  control stating every local time for a chosen moment;
  1 new source record (565 total).

- Patterns catalogue: new Gift card purchase row in
  `catalog/patterns.md`: a purchase path of its own for buying
  stored value as a gift — format and design choice, preset or
  custom value, delivery method and scheduled date, recipient
  details kept separate from the buyer's billing, an optional
  message, a balance-check route, and a confirmation stating value,
  recipient, delivery method and date; no new source (already
  recorded).

- Authentication layout: new sign-in restoration rule in
  `layouts/auth.md`: when the person moves to a new device and
  restores their data, the app opens already signed in on first
  launch, with no sign-in screen in between; where no restore
  credential was saved or restoration fails, the ordinary sign-in
  screen appears with the visible fallback chain and a plain
  statement that sign-in is needed again; 1 new source record
  (562 total).

- Patterns catalogue: new Shared shopping list row in
  `catalog/patterns.md`: one household list shared in real time,
  per-item claiming so nobody buys the same item twice, duplicate
  warnings, bought items kept in a separate section, changes by
  others kept visible on next open with an unseen-changes count,
  per-item quantity, unit, category, note and photo detail, a
  shopping mode collapsing several lists into one trip list, and
  saved templates for repeated lists; 1 new source record
  (561 total).

- Patterns catalogue: new Group conversation participant management row
  in `catalog/patterns.md`, completing roadmap action 178: a member
  list in the conversation details with roles stated in words, add
  and remove controls shown only to those allowed to use them, a
  stated history rule for a new joiner, in-conversation
  announcements of every membership change, role changes and
  ownership transfer with confirmation, and a plain leaving flow;
  1 new source record (560 total).

- Patterns catalogue: new Message translation row in
  `catalog/patterns.md`: a per-message translate action in the
  message menu, a translation bar that translates a whole
  conversation including new messages as they arrive, the
  original kept one action away, the chosen language remembered,
  unsupported languages stated before translation is requested,
  and a check of the translated wording before a message is sent
  in another language; 1 new source record (559 total).

- Patterns catalogue: new Recurring payment setup row in
  `catalog/patterns.md`, completing roadmap action 190: a setup
  flow kept separate from a one-time payment, stating the
  amount, the date of the first charge and the repeat schedule,
  and the payment method before authorisation, with pause,
  change, and cancel from the setup itself, a plain notice
  before each charge and after a failed charge, and a stated
  rule for what happens when the payment method changes; no
  new source record (source already recorded, 558 total).

- Patterns catalogue: new Appointment preparation checklist row
  in `catalog/patterns.md`, completing roadmap action 191: one
  short list of what to bring, do, and expect before a booked
  appointment, shown with the booking and again in the reminder,
  with checkable items, time-gated items shown greyed out with
  the date they become available, a done-against-total progress
  count, a stated route where a preparation step cannot be
  completed, and completed items collapsible into a reopenable
  view; 1 new source record (558 total).

- Patterns catalogue: new Deposit refund status row in
  `catalog/patterns.md`, completing roadmap action 192: a
  plain statement of where a deposit refund stands after a
  cancellation — requested, sent, or received — with the
  amount, the method it returns to, and how long it takes to
  appear, a stated route where a refund is delayed or
  missing, a plain reason and retry where a refund fails, and
  the refund action disabled once a refund is complete; 1
  new source record (557 total).

- Patterns catalogue: new Medication refill request row in
  `catalog/patterns.md`, completing roadmap action 193: a
  request sent before the supply runs out, stating how much
  is left and when it runs out, with a choice of delivery or
  pickup and a plain state — sent, confirmed, or ready —
  for each request; 1 new source record (556 total).

- Patterns catalogue: new Booking deposit, Appointment
  standby list, and Medication reminder rows in
  `catalog/patterns.md`, completing roadmap actions 186, 187,
  and 189: a deposit stated with its amount, what it secures,
  and the refund rule for on-time cancellation, late
  cancellation, and a no-show before payment, with the
  remaining balance and its due date shown beside it; a
  standby list that states the person's place, asks for the
  details a match needs at joining, and offers a freed slot
  with a stated window and a one-action accept; and a
  medication reminder naming each dose in plain words with
  its amount and time, a flexible schedule with a snooze,
  taken-or-missed marks from the reminder itself, and a
  visible history kept when the schedule changes; coverage
  matrix updated with the three new rows and four rows added
  by earlier runs; three new roadmap actions (191 appointment
  preparation checklist, 192 deposit refund status, 193
  medication refill request); 3 new source records (555
  total).

- Patterns catalogue: new Ride booking row in
  `catalog/patterns.md`: pickup confirmation as a separate
  decision with a labelled pin and a readable description,
  one-card fare estimates carrying vehicle, arrival estimate,
  and fare with the reason stated where a fare changes,
  live driver tracking as a coordination view with named
  stages, identity confirmation on both sides with a short
  handoff code before the trip starts, and an itemised
  receipt after the trip; 1 new source record (552 total).

- Patterns catalogue: new Emergency assistance request row in
  `catalog/patterns.md`, completing roadmap action 188: a
  request sent with one action from wherever the person is,
  stating the kind of help needed and sharing location at
  once, a short cancel window for accidental requests, a
  plain receipt stating what was sent and to whom, separate
  states for sent, received, and accepted, and a route to
  add essential details after the request; coverage matrix
  updated with the new row; three new roadmap actions
  (189 medication reminder, 190 recurring payment setup);
  3 new source records (551 total).

- Patterns catalogue: new Bottom sheet choice row in
  `catalog/patterns.md`: one short task per sheet, a single
  pending-or-immediate behaviour kept everywhere, a named
  apply control for pending choices, the same discard rule
  for every closing route, a drag handle as a cue only,
  and a search field checked with the on-screen keyboard
  open; 1 new source record (548 total).

- Patterns catalogue: new Trigger-character suggestion menu row in
  `catalog/patterns.md`: a floating list opened by a typed trigger
  character, filtered by the characters after the trigger, with
  keyboard and pointer routes, Escape closing without inserting,
  and a plain no-match state that inserts nothing unasked;
  1 new source record (547 total).

- Patterns catalogue: new Shared trip itinerary row in
  `catalog/patterns.md`, completing roadmap action 185:
  per-person view-only or editable access, one live trip
  seen by every companion with changes naming affected
  bookings, proposals marked with who suggested them and
  what joining costs that person, sensitive details kept
  out of view-only links, and a stop-sharing control that
  leaves each companion with their own copy; 1 new source
  record (546 total).

- Patterns catalogue: new Travel itinerary view,
  Bill explanation, and Appointment late-cancellation
  and no-show policy rows in `catalog/patterns.md`,
  completing roadmap actions 182, 183, and 184: a trip
  shown day by day with local place times, an overnight
  stay anchoring each day, and changes naming affected
  bookings, kept reachable without a connection; one
  bill broken down line by line with each charge named
  and dated, discounts, credits, and fees as their own
  lines, and a dispute route from any line; and a
  cancellation deadline with late-cancellation and
  no-show fees stated before booking, repeated at
  confirmation, with a late-cancel route and a plain
  prepayment statement; coverage matrix updated with
  the three new rows; three new roadmap actions (185
  shared trip itinerary, 186 booking deposit, 187
  appointment standby list); 3 new source records
  (545 total).

- Patterns catalogue: new Aggregate rating display,
  Recurring appointment series, and Travel document
  checklist rows in `catalog/patterns.md`, completing
  roadmap actions 63, 177, and 179: a read-only rating
  summary stating its scale, count, and which ratings
  count, with a verified-only view where verification
  exists; a repeating booking with a stated series rule,
  an edit and cancel scope choice, changed-occurrence
  marks, and pause and end-series routes that keep past
  occurrences; and a pre-travel document list checked
  against trip dates with renewal routes and a plain
  blocking warning where a missing document blocks
  boarding; coverage matrix updated with the three new
  rows; three new roadmap actions (182 travel itinerary
  view, 183 bill explanation, 184 appointment
  late-cancellation and no-show policy); 2 new source
  records (542 total).

- Patterns catalogue: new Shared subscription plan row in
  `catalog/patterns.md`: one paying manager, stated seat limit
  with seats used and left, separate member accounts, pending
  invites with resend and withdrawal, removal or self-leaving
  that downgrades the member to the free tier without deleting
  their account, and a shared end date on plan cancellation;
  1 new source record (540 total).

- Patterns catalogue: new Back to top row in
  `catalog/patterns.md`: shown only on long pages after a
  stated scroll distance, fixed clear of content and other
  floating controls, focus moved to the top landmark on
  activation, smooth scroll honouring reduced-motion
  settings; completing roadmap action 181; 1 new source
  record (539 total).

- Patterns catalogue: new Group scheduling poll row in
  `catalog/patterns.md`: shortlist votes or a blank availability grid,
  overlap shown as a heatmap plus counts in text, best windows ranked
  by required people free, per-person zones with the organiser zone
  beside them, editable responses before close, and the chosen time
  issued as a calendar invitation; 1 new source record (538 total).

- Patterns catalogue: new Appointment check-in row in
  `catalog/patterns.md`: check-in from the booking or
  its reminder, arrival window stated separately from
  the service start, visible queue position, and plain
  early, on-time, and late arrival states with a next
  step after check-in; new Travel check-in row:
  check-in window in the trip timezone, seat and bag
  choices settled in the same flow, a pass issued at
  once with a saved copy reachable without a
  connection, and a plain bag-drop or direct-boarding
  next step; and new Stored payment method removal
  row: every affected subscription and saved checkout
  listed with its outcome stated before confirming,
  confirmation naming the method by label, and a
  replacement required where the method is the only
  method for a subscription; completing roadmap
  actions 174, 175, and 176; coverage matrix updated
  with the three new rows; three new roadmap actions
  (179 travel document checklist, 180 expense claim
  submission, 181 back-to-top control); 1 new source
  record (537 total).


- Patterns catalogue: Address entry row in
  `catalog/patterns.md` extended with post-entry
  correction rules: where a check finds a close
  standardized match, show the entered address beside
  the suggested address with changes highlighted and let
  the person accept the suggestion or keep the address as
  entered; where no close match is found, warn plainly
  that the address could not be verified without blocking
  the task; no new source (already recorded).

- Patterns catalogue: Appointment management row in
  `catalog/patterns.md` extended with booking-flow order
  rules: service, then staff, then time, then details, then
  confirmation; no account creation demanded before a first
  booking; slot picker opening on the next days holding
  slots, leading with the first available appointment and
  grouping times into morning, afternoon, and evening;
  no new source (already recorded).

- Patterns catalogue: new Shoppable video row in
  `catalog/patterns.md`: buying a product shown in a video
  without leaving the player, with tags shown only while the
  product is on screen, a card that pauses playback while open
  and resumes at the same point, in-place cart confirmation,
  sold-out handling before the add action, and a post-play
  product list; distinct from the product variant selection,
  live broadcast chat overlay, and carousel rows; coverage
  matrix updated; 1 new source record (536 total).

- Patterns catalogue: new Stored payment method label
  row in `catalog/patterns.md`: a plain name chosen by
  the person for each stored method, shown beside its
  type and last digits wherever methods are listed, so
  two methods of the same type are told apart without
  opening either; new Conversation export row: a copy
  of one conversation as a file with the scope stated
  before it starts, a media choice with a size warning,
  omitted attachments marked in place, and a plain
  warning that the exported file is a readable copy;
  and new Appointment reminder row: a reminder carrying
  time with timezone, place or join link, duration, and
  preparation, with confirm, reschedule, and cancel
  routes, quiet-hours respect, and suppression of stale
  reminders after a booking changes; completing roadmap
  actions 170, 171, and 172; coverage matrix updated
  with the three new rows; three new roadmap actions
  (176 stored payment method removal, 177 recurring
  appointment series, 178 group conversation
  participant management); 3 new source records (535
  total).

- Patterns catalogue: new Supervised usage limits row in
  `catalog/patterns.md`: daily and per-app or per-category
  limits counted inside the daily total, downtime schedules
  with a named always-allowed list, remaining-time warnings,
  a limit-reached state that keeps help and guardian routes
  open, and a scoped extension request; distinct from the
  usage allowance row and the guardian approval request row;
  1 new source record (532 total).

- Patterns catalogue: new Dual approval row in
  `catalog/patterns.md`: a sensitive change taking effect
  only after a second, different person approves it, with
  the exact change stated in the request, a pending state
  blocking any partial effect, approval bound to the
  request as written and used once, a stated expiry, and
  a decision record naming who requested and who decided;
  coverage matrix updated; three new roadmap actions
  (174 appointment check-in, 175 travel check-in);
  1 new source record (531 total).


- Patterns catalogue: new Paired handover record row in
  `catalog/patterns.md`: recording an item's condition at
  handover and again at return with the same fields and
  standard, timestamped photos, dual meter readings, and
  a countersign at each end, showing only differences as
  new with their charge effect stated before billing;
  1 new source record (530 total).

- Patterns catalogue: new In-conversation message search
  row in `catalog/patterns.md`: searching inside one
  conversation with a match count, jump-to-match controls,
  highlighted matches, and a plain route back to the
  latest message; and new Expiring payment method
  replacement row: replacing a stored method from its
  warning, carrying the replacement into every subscription
  and saved checkout that used the old method, with a
  stated effective date and a plain statement where a
  payment cannot move; coverage matrix updated with both
  rows; 2 new source records (529 total).

- Patterns catalogue: new Turn-by-turn guidance row in
  `catalog/patterns.md`: showing the current step with
  direction, distance, and plain cue text, previewing a
  close-following next step, keeping the map oriented to
  travel with travelled and remaining route in distinct
  styles, showing arrival time with time and distance
  remaining, offering overview with a single recenter
  action, stating recalculation plainly on leaving the
  route, keeping the end-navigation action visible, and
  showing lane guidance before junctions; distinct from
  the route planning row; no new source record (already
  recorded, 527 total).

- Patterns catalogue: new Receipt capture row in
  `catalog/patterns.md`: capturing a receipt in labelled
  sections where it is long or double-sided, showing
  recognised merchant, date, amount, and line items beside
  the image for review and correction before saving,
  marking uncertain fields for checking, merging duplicates
  with confirmation, and marking a checked record as
  reviewed with the image kept; 1 new source record
  (527 total).

- Patterns catalogue: extended the Contact picker row in
  `catalog/patterns.md` to cover choosing several contacts in
  the same picker, with the chosen set shown for review before
  confirming, each chosen contact removable on its own, and the
  needed field still asked for where a chosen contact holds
  several; 1 new source record (526 total).

- Mobile navigation layout: predictive back preview rule in
  `layouts/mobile-nav.md`: an edge swipe shows the destination
  before it commits, releasing before the commit threshold
  returns the current surface unchanged and releasing past it
  completes the move, with touch targets and drag handles kept
  out of the system gesture areas at the screen edges;
  1 new source record (525 total).

- Patterns catalogue: new Pinned conversation row in
  `catalog/patterns.md`, completing roadmap action
  169: keeping a few chosen conversations fixed in a
  pinned section above the chronological list, with a
  plain pinned mark, a stated small pin limit, pinning
  that changes position only and never alert behaviour,
  and a one-action unpin that returns the conversation
  to its place by latest message; distinct from the
  pinned message row and the conversation mute row;
  1 new source record (524 total).

- Patterns catalogue: new Reduced-motion preference row
  in `catalog/patterns.md`, completing roadmap action
  165: honouring a system-level preference for less
  movement on every screen, replacing large, continuous,
  or self-starting movement with instant or faded
  changes while keeping brief state feedback, never
  carrying essential information by motion alone, and
  applying the preference mid-session; and a new
  Archive conversation row, completing roadmap action
  166: moving a finished conversation out of the main
  list without deleting it, with a named archive
  location, search still finding archived conversations,
  a stated new-message rule, and a one-action restore;
  distinct from the message edit and delete row and the
  saved-item collection row. Landing layout: a
  reduced-motion rule for hero media in
  `layouts/landing.md`. Roadmap: three new improvement
  actions added (167 in-conversation message search,
  168 expiring payment method replacement, 169 pinned
  conversation); coverage matrix updated with the two
  new rows; 2 new source records (523 total).

- Patterns catalogue: new Sleep timer row in
  `catalog/patterns.md`: stopping long-form playback on its
  own after a chosen time, with fixed durations and an
  end-of-current-chapter choice, a visible remaining time,
  a fade-out rather than a cut, resume from the stop
  position, and one-action extend or cancel from the
  player; distinct from the media chapters row and the
  playback queue row; 1 new source record (521 total).

- Patterns catalogue: extended the List reorder row in
  `catalog/patterns.md` with a move-to-position control for
  long lists — a destination choice or a position number —
  so reaching a distant position never needs repeated
  single steps, and a tap-to-select then tap-to-place route
  on touch screens, so reordering never requires a
  press-hold-drag gesture; no new source record, the
  existing accessible drag-and-drop source already covers
  these rules (520 total).

- Patterns catalogue: new Recipe serving scaling row in
  `catalog/patterns.md`: changing the serving count scales
  every scalable ingredient amount by the chosen count
  divided by the original count, rounds to a usable kitchen
  measure with rounded amounts marked, keeps fixed
  quantities unchanged and marked as such, states where
  seasoning and leavening do not scale in proportion, and
  carries the chosen count into the printed list; 1 new
  source record (520 total).

- Patterns catalogue: new Conversation mute row in
  `catalog/patterns.md`, completing roadmap action 164:
  silencing one conversation without leaving it, with a
  stated mute length or until-unmuted choice, a plain
  muted mark visible in the list, messages still arriving
  without an alert, a stated rule for mentions while
  muted, and a one-action unmute from the conversation
  itself; distinct from the pinned message row and the
  notification preferences row; 1 new source record
  (519 total).

- Patterns catalogue: help-search recovery rule in the
  In-product help row, completing roadmap action 29: a
  search with no matches states plainly that nothing
  matched, suggests the nearest topics by wording, keeps
  the query editable in place with a route back to the
  full help list, and carries the failed query into the
  escalation path so it is never retyped; link-preview
  rule in the Share link row, completing roadmap action
  30: before sending, the sender sees the item title or
  description the link opens, who can open it, and when
  access ends, with an edit step for scope and expiry
  from the same screen; second-factor method-change rule
  in the Second-factor sign-in row, completing roadmap
  action 31: changing the method requires a successful
  check with the current method first, and the old method
  stays active until the new one verifies; 3 new source
  records (518 total).

- Patterns catalogue: new Conversation catch-up summary row in
  `catalog/patterns.md`: catching up on unread messages in a
  conversation with a condensed summary that states its covered
  range, links each point to its message, offers a jump to the
  first unread message, surfaces anything needing a decision or
  reply separately, and never marks the underlying messages read;
  distinct from the notification digest row and the threaded
  message reply row; 1 new source record (515 total).

- Patterns catalogue: new Shared presentation control row in
  `catalog/patterns.md`: letting another participant advance shared
  slides or operate shared content during a live share, with a
  stated grant scope, a visible holder list, session-only grants,
  per-holder or all-holder revocation, and instant take-back;
  distinct from the live call controls row and the meeting and
  event creation row; 1 new source record (514 total).

- Patterns catalogue: new Read-along narration row in
  `catalog/patterns.md`: following spoken narration in written
  text with a whole-word current-passage highlight kept in view,
  a follow control that pauses automatic scrolling, and
  play-from-word control; distinct from the voice message
  transcript row, the live captions row, and the transcript
  editing row; 1 new source record (513 total).

- Patterns catalogue: new Saved collection sharing row in
  `catalog/patterns.md`, completing roadmap action 163: sharing
  a saved collection with another person, stating the scope
  of what is shared, offering a view-only or editable choice,
  keeping sharing changes with the owner, and stating what
  happens to shared items when access is revoked; distinct
  from the saved-item collection row and the shared cart row;
  1 new source record (512 total).

- Patterns catalogue: new Return label and drop-off row in
  `catalog/patterns.md`, completing roadmap action 162: returning
  an item with a label and a drop-off route, stating where the
  label is found, how long it stays valid, what to show at
  drop-off, and the refund timing after the return is scanned;
  distinct from the return and exchange request row and the
  order tracking row; 1 new source record (511 total).

- Patterns catalogue: new Message forwarding row in
  `catalog/patterns.md`, completing roadmap action 161: forwarding
  a message to another conversation with a preview of the message
  being sent, a recipient choice that states where it will land, an
  edit route before sending, and a stated rule for forwarded media
  and links; distinct from the quote reply row and the threaded
  message reply row; 1 new source record (510 total).

- Patterns catalogue: new Group checkout, Gift receipt,
  and Store pickup rows in `catalog/patterns.md`,
  completing roadmap action 148: a group checkout where
  each participant pays a stated share with a stated
  deadline and refund route for unpaid shares; a gift
  receipt that proves a purchase for exchange without
  showing prices, discounts, or payment details; and a
  store pickup flow with per-store stock, a stated ready
  time, a check-in control, and a stated hold period for
  uncollected orders; 3 new source records (509 total).

- Roadmap: three new improvement actions (161 message
  forwarding, 162 return label and drop-off, 163 saved
  collection sharing), ordered by coverage impact;
  coverage matrix updated with the three new rows.

- Patterns catalogue: Document scanner row extended in
  `catalog/patterns.md`: capture guidance before shooting — fill
  the frame, hold the camera flat and straight, and move glare
  and shadows off the text — a short good-versus-poor example,
  a pre-submission check that names the fault to fix, and
  legibility judged rather than an exact file size; 1 new
  source record (506 total).

- Patterns catalogue: new Loyalty tier progress row in
  `catalog/patterns.md`, completing roadmap action 160: the
  current tier stated with progress toward the next tier in
  plain figures, the next tier benefits listed beside the
  gap, a stated rule for how the tier is kept or lost with a
  warning before loss, and progress never shown by shape or
  colour alone; 1 new source record (505 total).

- Patterns catalogue: new Delivery reschedule row in
  `catalog/patterns.md`, completing roadmap action 159: a
  delivery window changed from the placed order itself, with
  the cut-off stated before any change is started, only open
  windows offered and re-checked at confirmation, any fee
  difference stated before confirmation, the new window
  carried into the tracking view, and a plain statement
  where rescheduling is no longer possible rather than a
  missing control; 1 new source record (504 total).

- Patterns catalogue: new Subscription gifting row in
  `catalog/patterns.md`, completing roadmap action 157: a
  subscription given to another person for a set period, paid
  once by the giver, with the gift length and included access
  stated before purchase, acceptance by the recipient before
  access starts, a stated rule for who pays on renewal and
  for a recipient who already holds a plan, and a plain
  decline route so the giver is not charged for access never
  taken; 1 new source record (503 total).

- Patterns catalogue: new Price history display row in
  `catalog/patterns.md`, completing roadmap action 156: past
  prices for one item shown in date order with a stated
  history range, a table beside any chart, separate lines for
  different variants or conditions, and a sale label used only
  where a higher price genuinely applied before; 1 new
  source record (502 total).

- Patterns catalogue: new QR sign-in row in
  `catalog/patterns.md`, completing roadmap action 158: a
  sign-in on a screen with awkward input approved on a phone
  already signed in, with the account and the asking device
  named on the approving phone, an explicit approval before
  sign-in completes, a typed short code beside the QR code,
  a stated code expiry, and a cancel control that ends the
  attempt on both screens; 1 new source record (501 total).

- Roadmap: three new improvement actions (158 QR sign-in,
  159 delivery reschedule, 160 loyalty tier progress),
  ordered by coverage impact; coverage matrix updated with
  the QR sign-in row and the previously missing high-demand
  queue row.

- Patterns catalogue: new High-demand queue row in
  `catalog/patterns.md`, completing roadmap action 155: a
  queue entered when demand exceeds capacity, with the
  person's position stated, a wait estimate revised as the
  line moves, a place kept through a brief interruption, and
  a plain route out that releases the place at once; 1 new
  source record (500 total).


- Patterns catalogue: new Product recall notice, Account
  merge, and Loyalty points expiry warning rows in
  `catalog/patterns.md`, completing roadmap actions 149, 150,
  and 151: a recall notice stating affected items, risk, and
  remedy with a kept remedy record; a merge preview stating
  what moves, what is kept, and what is lost with an undo
  window stated; and an expiry warning stating the amount at
  risk, the exact date, and the smallest saving use with a
  use-from-warning route; 3 new source records (499 total).


- Patterns catalogue: new Download manager row in
  `catalog/patterns.md`, completing roadmap action 152: a list
  of files being fetched or already fetched, each with name,
  size, progress, and a stated state, per-item pause and
  resume that keep already-fetched progress, cancel and
  remove controls, a retry route for a failed item alone,
  and an open action for a finished download; 1 new source
  record (496 total).

- Patterns catalogue: extended Invitation response row in
  `catalog/patterns.md` with guest-count rules: the allowed
  number stated beside the reply before it is chosen, a name
  collected for each additional guest, in-place headcount
  updates on a changed count, and removal of additional guests
  on declining; 1 new source record (495 total).

- Patterns catalogue: new File preview, Search history, and
  Passkey sign-in rows in `catalog/patterns.md`, completing
  roadmap actions 48, 49, and 67: a preview shown before
  opening or downloading a file with name, type, and size
  stated, an excerpt or thumbnail where the type allows one,
  and a plain fallback where no preview exists; a list of
  past queries that can be re-run, edited, or deleted one at
  a time or all at once with a stated retention scope; and
  sign-in with a device-held credential explained before the
  device prompt, offered beside a visible fallback, with a
  cross-device route and a recovery path that never strands
  the account; coverage matrix updated; 3 new source records
  (494 total).

- Roadmap: three new improvement actions (152 download
  manager, 153 voice message transcript, 154 checkout worked
  example), ordered by coverage impact; coverage matrix updated
  with the new rows.

- Patterns catalogue: new Automation routine builder row in
  `catalog/patterns.md`: trigger, condition, and action lists kept
  separate, a plain-sentence summary of the whole rule, an
  all-or-any choice for several conditions, a test run, an
  enable switch that pauses without deleting, warnings for
  irreversible actions and self-firing loops, and a last-run
  record for diagnosis; 1 new source record (491 total).

- Patterns catalogue: new Order editing after placement row in
  `catalog/patterns.md`: editing from the order itself within a stated
  window, what can change at each stage, a full changed-order summary
  with the price difference stated before confirmation, and the change
  carried into the tracking view; 1 new source record (490 total).

- Patterns catalogue: new Profile photo upload and crop,
  Playback queue, and Security incident notice rows in
  `catalog/patterns.md`, completing roadmap actions 144,
  145, and 146: a crop preview in exactly the shape shown
  to others with a stated size and format limit and a
  keyboard-operable crop alternative; a playback list with
  the current item marked in text as well as in shape,
  shuffle that plays each item once before repeating, and
  stated repeat and end-of-queue rules; and a plain
  incident notice stating what happened, what data was
  involved, the actions matched to that data, and what is
  already being done, with a dated update route; coverage
  matrix updated; 3 new source records (489 total).

- Roadmap: three new improvement actions (149 product
  recall notice, 150 account merge, 151 loyalty points
  expiry warning), ordered by coverage impact; coverage
  matrix updated with the three new rows.

- Patterns catalogue: expanded Consent choice row in
  `catalog/patterns.md`: accept and decline on the first layer
  with equal size, weight, and steps, dismissal without choosing
  treated as no agreement, a locked required category and
  accept-all and decline-all shortcuts inside the preferences
  panel, and a persistent change route; 1 new source record
  (486 total).
- Patterns catalogue: new Donation at checkout row in
  `catalog/patterns.md`: an optional charitable contribution
  that is never preselected, with a named beneficiary, preset
  and custom amounts, a round-up choice stating the exact
  amount for the order, a separate line item and receipt
  line, and a stated change or refund route; 1 new source
  record (485 total).
- Patterns catalogue: new Recording consent row in
  `catalog/patterns.md`, completing roadmap action 147:
  consent asked before capture starts with a stated scope,
  equal accept and leave choices, a persistent indicator,
  spoken notices for audio-only participants, re-asking
  when the scope widens, and stopping over a stated
  objection; 1 new source record (484 total).
- Patterns catalogue: new Transaction dispute, Habit
  streak, and Contactless payment confirmation rows in
  `catalog/patterns.md`, completing roadmap actions 140,
  141, and 142: a dispute raised from the transaction
  detail with reason choices, evidence, a provisional state
  and a final outcome notice; a streak count shown with its
  longest run, a stated break rule, and a limited recovery
  or pause route; and a tap payment confirmed in more than
  one channel with a named failure cause and a fallback
  method; coverage matrix updated; 3 new source records
  (483 total).

- Roadmap: three new improvement actions (146 security
  incident notice, 147 recording consent, 148 group
  checkout), ordered by coverage impact; coverage matrix
  updated with the three new rows.

- Patterns catalogue: new Gated feature entry row in
  `catalog/patterns.md`: a feature beyond the current tier
  stays visible where it usually lives, marked in text as
  needing a higher tier, with an upgrade action that states
  the added entitlement and cost and a dismiss or return
  action that preserves the task in progress; 1 new source
  record (480 total).

- Patterns catalogue: new Live location sharing row in
  `catalog/patterns.md`: choosing recipients and a bounded
  duration before sharing starts, a persistent sharing
  indicator naming who can see the position and when it
  ends, stop and extend controls, and an expired view that
  states plainly that sharing has ended and shows only the
  last shared position as a static point; 1 new source
  record (479 total).

- Patterns catalogue: new App lock row in
  `catalog/patterns.md`, completing roadmap action 143:
  an opt-in lock behind the device's own check or a
  sign-in fallback after a stated period of inactivity,
  with a lock-on-leaving option, a visible fallback, a
  stated pause after repeated failed attempts without
  locking the account, hidden sensitive content in
  previews and notifications while locked, and a plain
  statement of what the lock does and does not protect;
  coverage matrix updated; no new source records — the
  biometric sign-in guidance source was already recorded
  (478 total).

- Roadmap: three new improvement actions (143 app lock,
  144 profile photo upload and crop, 145 playback queue),
  ordered by coverage impact; coverage matrix updated
  with the new app lock row.

- Primitives catalogue: extended Switch row in
  `catalog/primitives.md` with a keyboard contract, a
  track focus ring at 3:1 contrast, and disabled and
  waiting states announced to assistive technology;
  1 new source record (478 total).

- Patterns catalogue: new Shared item access row in
  `catalog/patterns.md`: inviting named people or groups to a
  single item with each role stated in plain words, inherited
  access shown plainly, pending invitations with resend and
  withdrawal, and role changes and removals that state their
  effect before they take hold; coverage matrix updated;
  1 new source record (477 total).

- Patterns catalogue: new Card freeze, Travel disruption
  rebooking, and Size guide and fit recommendation rows in
  `catalog/patterns.md`: a one-action card freeze with a
  plain statement of what stops and an unfreeze control in
  the same place; a disruption replacement judged on the
  whole journey, with the original held until the
  replacement is confirmed and a refund or later-date
  route where no suitable replacement exists; and a size
  guide beside the size selector stating whether values
  describe the garment or the body, with a recommendation
  that states what it rests on and stays editable;
  coverage matrix updated with the new rows and with
  three rows previously missing from it (saved reply,
  order receipt, subscription billing-date change); three
  new improvement actions added (140 transaction dispute,
  141 habit streak, 142 contactless payment
  confirmation); 3 new source records (476 total).

- States catalogue: new Produced-result states section in
  `catalog/states.md`: specific progress text while a result is being
  produced, answer-first presentation in short chunks with detail on
  demand, refine, undo, and retry controls beside the result,
  confirmation before consequential actions, and a manual route that
  does not depend on the produced result; 1 new source record
  (473 total).

- Patterns catalogue: new Saved reply row in
  `catalog/patterns.md`, completing roadmap action
  139: a reusable message template inserted from the
  compose view by trigger or picker as editable text,
  never sent at once, with placeholders filled from the
  current conversation or flagged when left empty, named
  by purpose and searchable by name and content, with its
  scope stated plainly; 1 new source record (472 total).

- Patterns catalogue: new Subscription billing-date change
  row in `catalog/patterns.md`, completing roadmap action
  138: moving a renewal date states whether only the next
  charge moves or the whole cycle shifts, the new
  next-charge date, and any prorated credit or extra charge
  for the lengthened or shortened current period before
  confirming, with a pending change cancellable until it
  takes effect; 1 new source record (471 total).

- Patterns catalogue: new Order receipt row in
  `catalog/patterns.md`, completing roadmap action 137: a
  receipt kept after purchase stating every item with its
  quantity and unit price, the subtotal, discounts, taxes,
  shipping, and final total, the masked payment method and
  order reference, and the delivery or pickup details, kept
  reachable from the order with print and download routes
  that match what was paid, and a correction route stating
  any refund or further charge before confirmation; 1 new
  source record (470 total).

- Patterns catalogue: new Converted price display and
  Scheduled message send rows in `catalog/patterns.md`,
  completing roadmap actions 135 and 136: a converted
  amount shown beside the original price with its rate,
  rate date, and rounding rule, every price in the view
  converted with the same rate, and the final charge
  re-stated in the charging currency before payment; and
  a message composed now and sent later, editable and
  cancellable until it sends, re-checked for stale
  recipients or content before sending, confirmed once
  when sent, and reported with a retry path when a send
  fails; coverage matrix updated with the new rows and
  three new improvement actions added (137 order receipt,
  138 subscription billing-date change, 139 saved reply);
  no new source records — the scheduled-message guidance
  source was already recorded, and the converted-price
  row is grounded in the existing locale formatting and
  checkout rules (469 total).

- Patterns catalogue: new Translated content row in
  `catalog/patterns.md`, completing roadmap action 134: a
  translated label naming the source language, the original
  reachable in one action with the reader's place kept,
  untranslated parts named rather than silently mixed, a
  stated controlling version and reviewed-version route for
  legal or safety-critical text, and language marking for
  reading tools; 1 new source record (469 total).

- Patterns catalogue: new Delivery photo proof, Warranty
  claim, and Overflow menu pattern rows in
  `catalog/patterns.md`, completing roadmap actions 126,
  131, and 62: a delivery photo attached to the delivered
  stage with a mismatch route, stated retention and
  visibility rules, and a plain no-photo statement; a
  warranty claim started from its order or item with proof
  stated up front, states matching established events,
  remedy options with timeframes, a return route, and a
  reasoned decision notice; and an overflow menu gathering
  secondary actions under a named trigger with plain
  destructive-action separation and close-on-selection,
  dismiss, and focus-leaving behaviour; coverage matrix
  updated with the new rows and with pattern rows
  previously missing from it; three new improvement
  actions added (134 translated content, 135
  converted-price display, 136 scheduled message send);
  3 new source records (468 total).

- Patterns catalogue: new Shared expense splitting row in
  `catalog/patterns.md`: per-expense split methods, per-expense
  participant choice, item-proportion shared charges, exact
  totals with stated rounding, running balances, and a
  fewest-transfer settle-up plan; 1 new source record
  (464 total).

- Patterns catalogue: new Live poll row in
  `catalog/patterns.md`: one-action voting with plain
  confirmation, labelled live results in counts and
  percentages, presenter control over result reveal, stated
  voting state and deadline, plain anonymity and
  vote-change statements, and results kept after closing;
  1 new source record (465 total).

- Patterns catalogue: new Guardian approval request row in
  `catalog/patterns.md`: a child request stating exactly what
  is asked, the requested thing blocked until the guardian
  decides on their own device, a pending state with a
  withdraw route for the child, a plain decline with no
  bypass, approval limited to what was asked, and later
  change or withdrawal from a guardian-only area; 1 new
  source record (463 total).

- Patterns catalogue: new Hands-busy step guidance row in
  `catalog/patterns.md`: one step at a time in large text
  readable at a distance, only the items for that step beside
  it, a keep-awake screen with a pause that holds the place,
  labelled timers that may run together with expiry announced
  in sound and in words, and voice, gesture, and large-control
  step movement with place and timers kept on leaving and
  return; 1 new source record (462 total).

- Patterns catalogue: new Delivery address validation row in
  `catalog/patterns.md`, completing roadmap action 133: a
  suggested correction shown beside the entered address for
  confirmation, never silently rewriting what was entered, the
  original kept where the person insists on it, a prompt for a
  missing unit or suite number, a warning rather than a block
  where the result is uncertain, and a re-check at
  confirmation; 1 new source record (461 total).

- Patterns catalogue: new Device pairing row in
  `catalog/patterns.md`: pairing-mode instruction stated in
  words with its indicator described, nearby discovery first
  with manual-entry and code fallbacks, network details asked
  once with staged progress, failure stated with its cause and
  a retry plus a different method keeping entered details,
  and a name, place, and test control after connection before
  leaving setup; 1 new source record (460 total).

- Patterns catalogue: new In-store availability check row in
  `catalog/patterns.md`, completing roadmap action 132: stock
  at nearby stores checked before a visit, with distance and
  opening times beside each store, the time the stock was
  checked stated, a hold or reserve route where offered, and
  the next nearest store or a delivery route where the nearest
  store has none; 1 new source record (459 total).

- Patterns catalogue: new Service status notice, Order
  substitution choice, and Commercial content disclosure
  pattern rows in `catalog/patterns.md`, completing roadmap
  actions 128, 129, and 130; coverage matrix updated with
  the three new rows; three new improvement actions added
  (131 warranty claim, 132 in-store availability check,
  133 delivery address validation); 1 new source record
  (458 total).

- Patterns catalogue: new Live call controls row in
  `catalog/patterns.md`: one fixed bar holding microphone,
  camera, share, participant, and leave controls, with
  worded toggle states, a leave-versus-end distinction, a
  share preview with a visible pause or stop control,
  speaker marking, connection-trouble indicators, queued
  raise-hand handling, and keyboard shortcuts with a
  pointer path for each; 1 new source record (457 total).
- Patterns catalogue: new Signed-in device management row in
  `catalog/patterns.md`, completing roadmap action 127: a
  list of every device and session signed in to the account
  with a recognisable name and last-activity statement, the
  device in use marked, per-device and sign-out-everywhere
  controls, and a direct route to change the password and
  review recent activity after an unfamiliar device is signed
  out; 3 new source records (456 total).
- Roadmap: four new improvement actions (127 signed-in
  device management, 128 service status notice, 129 order
  substitution choice, 130 commercial content disclosure),
  ordered by coverage impact; coverage matrix updated with
  the new signed-in device management row.

- Patterns catalogue: new Trial-end reminder row in
  `catalog/patterns.md`, completing roadmap action 124: a
  notice sent a few days before a trial's first charge,
  stating the charge date, the amount, and the plan that
  follows, with a cancel route that works before the charge
  and a stated rule for what access continues after
  cancelling; 1 new source record (453 total).
- Patterns catalogue: extended Data visualisation row in
  `catalog/patterns.md`: an audio rendering of a chart, where
  offered, complements the text alternative and data table,
  maps rising values to rising pitch, announces each value as
  it plays, and stays under the person's control with pause
  and stop, never starting on its own; 1 new source record
  (452 total).
- Patterns catalogue: new Tip selection row in
  `catalog/patterns.md`, completing roadmap action 125:
  preset amounts, a custom amount, and an explicit no-tip
  choice shown together, the total updated before
  confirmation, and a stated rule for whether the tip can
  change after the order is placed; 1 new source record
  (451 total).
- Patterns catalogue: new Split shipment display, Price-drop
  alert, and Guest order lookup rows in `catalog/patterns.md`,
  completing roadmap actions 121, 122, and 123; coverage
  matrix updated with the three new rows; three new
  improvement actions added (124 trial-end reminder, 125 tip
  selection, 126 delivery photo proof); 3 new source records
  (450 total).
- Patterns catalogue: extended What's-new announcement row in
  `catalog/patterns.md` — match the surface to the impact with a
  badge and unread count for ongoing news, a slim top bar with
  one action for a broad change, a corner card for a single
  feature worth discovering, and a modal only for a change that
  blocks a task or changes terms, shown once at a natural pause
  and never mid-task, each announcement shown only to the people
  it affects and at most once per person.
- Primitives catalogue: extended Tooltip row in
  `catalog/primitives.md` — use only for a short explanation tied
  to one element, with a richer anchored surface or guided flow
  where an action or several connected steps are needed, a
  trigger tied to a specific observable behaviour rather than
  unprompted display on load, dismissible and hoverable
  behaviour with keyboard-focus reachability, an explicit
  trigger for touch users rather than hover alone, and a switch
  to a richer anchored surface where the message outgrows a
  tap-triggered tip.
- Patterns catalogue: new Preorder purchase row in
  `catalog/patterns.md` — the item marked as a preorder wherever it
  appears and never presented as in stock, the release or shipping
  date beside the buy action, full-price or deposit terms with the
  balance, due date, and total stated before payment, a preorder
  order view with amount paid and amount still due, a delay notice
  stating the new date with a cancel route where one remains open,
  and cancellation with refund terms stated at the point of
  cancelling, distinct from the waitlist row and the back-in-stock
  alert request row.
- Patterns catalogue: new Guided route navigation row in
  `catalog/patterns.md` — one current step at a time with
  direction, distance, and plain instruction plus a next-step
  preview, a visible travel estimate updated on route change,
  immediate rerouting with the change stated and a plain
  calculating state, lane guidance before complex junctions,
  spoken guidance kept in step with a mute control that does
  not stop navigation, and a plain arrival message with an end
  control, distinct from the route planning row.
- Patterns catalogue: extended Order tracking row in
  `catalog/patterns.md` — where an order splits into several
  shipments, state the split as soon as it is known, never show a
  single order-level progress bar for a split order, list the
  items in each shipment beside that shipment, and keep the
  overall order state as a summary of its shipments.
- Patterns catalogue: new Household member management row in
  `catalog/patterns.md` — every member listed with a role stated
  in plain words and what that role can see and change, invites
  that state their scope and stay pending with resend and
  withdraw routes until accepted, role changes that state their
  effect before confirmation, and removal that states what is
  lost, takes effect at once, and never strands a household
  without a managing member.
- Patterns catalogue: new Checkout price-change confirmation row
  in `catalog/patterns.md` — on any price, fee, or discount change
  between cart view and payment, stop before charging, state the
  old total, the new total, and what changed line by line, and
  require a fresh confirmation of the new total, with edit-cart
  and cancel routes that keep entered details.

- Patterns catalogue: new Document scanner row in
  `catalog/patterns.md` — state what scanning will do before the
  camera opens, show detected edges in place with adjustable
  corners before a page is kept, capture automatically only when
  the document is steady and fully in view with a manual control
  beside it, keep captured pages as a reorderable, retakable list
  with a plain page count, offer a readable filter choice while
  keeping the original reachable, and keep an import-from-library
  route where camera access is refused, distinct from the code
  scanner, document signing, and file upload rows.
- Patterns catalogue: new Magic link sign-in row in
  `catalog/patterns.md` — ask only for the identifier, put the
  sign-in action first in the message with its stated validity,
  never complete sign-in on the first fetch alone but on an
  explicit confirmation, give expired or already-used links their
  own resend screen, replace an older link on a newer request,
  and keep an alternate sign-in route visible, distinct from the
  verification-code entry, passkey sign-in, and account recovery
  rows.
- Patterns catalogue: Order tracking row in `catalog/patterns.md`
  extended — a live position view kept secondary to the stage,
  delivery window, and arrival estimate stated in words, a stated
  last-updated time with a plain stale-position fallback to the
  last confirmed stage and window, a recalculated arrival estimate
  stated beside the stage when it moves, and a proof-of-delivery
  record attached to the delivered stage with a route where the
  proof does not match the order received.
- Patterns catalogue: Form flow row in `catalog/patterns.md`
  extended — never move focus automatically to a field when a
  form loads, and non-standard controls, or required fields that
  cannot be filled in from stored information, carry a short
  explanation and a worked example beside the control itself
  rather than only in help.
- Patterns catalogue: new In-app survey row in
  `catalog/patterns.md` — a short structured survey kept to a few
  essential, skippable questions, closed answers paired with an
  optional open field for the reason, container matched to length
  and disruption (inline, popover or sheet, or an opted-in full
  page), asked at the end of a process rather than
  mid-transaction or on every page, progress and back-navigation
  across steps, and in-place confirmation, distinct from the
  problem-report, rating-submission, and poll rows.
- Patterns catalogue: new Subscription pause row in
  `catalog/patterns.md` — pause start stated as at once or at the
  next billing date, exact resume date, access during the pause,
  and whether billing stops, fixed duration choices with stated
  limits on frequency and length, a paused-state label carrying
  the resume date, early resume restoring the same plan without
  a new sign-up, a warning before billing resumes, and the route
  to ending the plan kept visible from the paused view, distinct
  from the subscription cancellation row and the subscription
  plan change row.

- Patterns catalogue: new Saved search alert row in
  `catalog/patterns.md` — the exact criteria stated in the
  alert and repeated in each message, a plain check frequency,
  only new matches reported and nothing sent when nothing new
  matches, a stated rule that the alert follows the saved
  search as currently defined, and pause and stop controls from
  the alert itself and from the alert list, distinct from the
  back-in-stock alert request, saved-filter view, and
  saved-item collection rows.

- Patterns catalogue: new Data import row in
  `catalog/patterns.md` — expected and required fields stated
  before file choice, column-to-field mapping with unmapped
  and ambiguous matches flagged, a preview with create,
  update, skip, and blocked counts before anything is
  committed, errors tied to exact row and field, a stated
  commit rule so a failed import never leaves a silent
  half-import, and a reachable failure report with a
  retry-only-failed-rows route, distinct from the data
  export row and the file upload row.

- Patterns catalogue: new Meeting and event creation row in
  `catalog/patterns.md` — attendee and resource availability
  checked before confirming, conflicts stated in plain words
  with the next available time offered, the time zone stated
  beside every time shown, and a route to carry the confirmed
  event into the person's own calendar, distinct from the
  calendar and scheduling row and the invitation response row.

- Patterns catalogue: new Shared resource booking row in
  `catalog/patterns.md` — booking from availability with
  capacity and equipment stated for each choice, buffer time
  treated as blocked time, approval stated before submission
  where it applies, freed bookings released at once, and a
  stated rule for a bundled booking where one item is
  unavailable, distinct from the appointment management row.

- Patterns catalogue: new Backup payment method row in
  `catalog/patterns.md` — a second stored method chosen in
  advance and stated at checkout, charged only after a failed
  primary attempt with a plain notice, never charged alongside
  the primary method for one order, and falling back to
  payment failure recovery where no usable backup remains,
  distinct from the stored payment method expiry warning row.


- Patterns catalogue: new Referral invitation row in
  `catalog/patterns.md` — benefit stated for both sides before
  sharing, qualifying action stated plainly, share controls with
  copy confirmation, referral progress through invited, signed up,
  qualified, and rewarded states, and a history that exposes no
  more of the invited person's activity than the referral itself,
  distinct from the loyalty rewards and promo-code entry rows.

- Primitives catalogue: Slider row in `catalog/primitives.md`
  extended — use only where an approximate value is enough, current
  value always shown in text, keyboard contract of arrow keys for one
  step, page keys for a larger step, and Home and End for the ends,
  and two-thumb ranges with each thumb named for the end it controls
  and values kept in order, distinct from the filtering row's
  slider-and-typed-input pairing for facet ranges.

- Patterns catalogue: new Transcript editing row in
  `catalog/patterns.md` — audio and text kept in sync in both
  directions, spoken segments as editable units with stated start
  times, tentative wording marked and corrected in place, speaker
  labels in words, and a confirmed route to remove a sensitive
  passage, distinct from the live captions row.

- Patterns catalogue: Payment instalment plan row in
  `catalog/patterns.md` extended — where choosing the plan starts an
  eligibility or approval check, the check, its duration, and the
  no-order outcome if approval is not given are stated before the
  choice, an earlier check is offered where available, and
  pre-checkout instalment wording stays tied to the actual order
  total and conditional.

- Patterns catalogue: new Document signing row in
  `catalog/patterns.md` — a draw route with a redraw route before
  applying, drag placement with a keyboard or menu alternative, a
  review of the document name and page before confirming, a signed
  record carrying signer name and signing date, and sequential or
  parallel signing order stated plainly with each signer's status
  in words, distinct from the annotation and file upload rows.

- Patterns catalogue: new Timeline view row in
  `catalog/patterns.md` — work laid along a shared time axis with
  labelled scales, item bars for durations, milestone points,
  dependency links stated before dependents shift, a now marker
  keeping past, current, and planned work distinct, zoom that
  changes detail level, and grouping or clustering for dense
  stretches, distinct from the Activity feed and Calendar rows.

- Patterns catalogue: new View switcher row in
  `catalog/patterns.md` — switching one collection between list
  and grid presentations without changing its items, order, sort,
  or filters, with a labelled single-select control, preserved
  selection, focus, and scroll position, a remembered choice across
  sessions, and a list fallback where a grid would truncate
  essential facts, distinct from the List navigation row.

- Patterns catalogue: extended Subscription cancellation row in
  `catalog/patterns.md` — paused-subscription rules: what access
  continues during a pause, whether billing stops, and the exact
  resume date, a paused-state label carrying that date wherever
  the plan is shown, a reminder before billing resumes, a one-step
  resume without a new sign-up or setup, and a cancellation path
  kept visible from the paused view.

- Patterns catalogue: new Tree view row in
  `catalog/patterns.md` — a nested hierarchy navigated as a
  single tab stop with arrow-key expand and collapse, stated
  branch state, level, and sibling position, ancestor expansion
  on selection, and children loaded on expansion rather than
  a branch shown as empty while loading.

- Desktop layout: new touch-as-secondary-input rules in
  `layouts/desktop.md` — layout and control sizes stay unchanged
  when switching inputs, tap targets enlarged beyond visible
  bounds, temporary enlarged controls for small or closely spaced
  targets, tap-near-content reveal plus touch-and-hold context
  menu as the touch routes for hover-revealed actions, and touch
  designed for brief, intentional interactions.

- Patterns catalogue: new Product configurator row in
  `catalog/patterns.md` — guided questions that narrow options to
  those fitting the stated use, a live preview with price and
  availability updated on every choice, a running summary editable
  from the summary, and a full-build review before an order or
  quote request.

- Patterns catalogue: extended Search row in
  `catalog/patterns.md` — matched-substring highlighting inside
  each suggestion, previous rows kept on screen while new
  suggestions load so the panel never flashes empty, and a
  distinct refinement control that appends a suggestion to the
  query without running the search.

- Patterns catalogue: new Pass or ticket transfer row in
  `catalog/patterns.md` — the pass or ticket named in full
  before the offer is sent, a transfer that moves only on the
  recipient's acceptance, a pending state shown to both sides
  with its expiry, a sender cancel route before acceptance, a
  declined or expired offer returning the item at once, and
  the original invalidated once accepted. Completes roadmap
  action 115.

- Patterns catalogue: new Undo send row in
  `catalog/patterns.md` — a short configurable delay after the
  send action with a visible undo control for the whole window,
  returning the message to the compose view intact on undo, and
  a plain statement that the message can no longer be stopped
  once the window ends.

- Patterns catalogue: new Pass and ticket display row in
  `catalog/patterns.md` — a scannable code shown large on a
  plain high-contrast background with brightness raised while
  displayed, the pass stated in words beside the code, saved
  passes available without a connection, and a typed-code or
  staff route when a scan fails. Completes roadmap action
  109.

- Patterns catalogue: new Shared cart row in
  `catalog/patterns.md` — each item naming who added it, one
  stated checkout owner, a plain rule that only the owner may
  remove another person's item, and a stated outcome for a
  contributor's items when they leave. Completes roadmap
  action 110.

- Patterns catalogue: new Stored payment method expiry
  warning row in `catalog/patterns.md` — a warning ahead of
  expiry stating which method and its expiry month, a
  replacement route in the warning that keeps future orders
  and plans working, and no expired method offered at
  checkout. Completes roadmap action 111.

- Roadmap: three new improvement actions (115–117) — pass
  or ticket transfer, backup payment method, and checkout
  price-change confirmation; coverage matrix updated with
  the three new rows.

- Resources: 3 new source records (419 total): wallet pass
  display guidance, shared cart purchasing, and expired
  stored-card management.

- Patterns catalogue: new Route planning row in
  `catalog/patterns.md` — an ordered stop list kept in step with
  numbered map markers, typed, listed, and map-tap entry,
  fixed first and last stops, an optimise action that reorders
  only the stops between them, a stated distinction between a
  pause stop and a pass-through point, and totals recalculated
  after every change.

- Resources: 1 new source record (416 total): multi-stop
  route planning with ordered waypoints.

- Patterns catalogue: new Expandable table row in
  `catalog/patterns.md` — a named toggle per row that holds
  detail, short detail in a detail row beneath its parent row
  and long detail as a separate detail view, the expanded
  state stated in text and announced to assistive technology,
  focus kept on the toggle, and collapsing never discarding
  entered input inside the detail. Completes roadmap action
  112.

- Roadmap: three new improvement actions (112–114) —
  expandable table row, meeting and event creation, and
  shared resource booking — with action 112 marked
  implemented; coverage matrix updated with the new row.

- Resources: 3 new source records (415 total): data table
  expansion and column controls, add-to-calendar event
  creation, and shared room and resource booking rules.

- Patterns catalogue: Data visualisation row in
  `catalog/patterns.md` extended — a key value must never
  live only in a tooltip; values that matter belong on the
  chart or in the data table, since hover-only values are
  unreachable by keyboard and touch.
- Patterns catalogue: new Workspace switcher row in
  `catalog/patterns.md` — the current workspace stays legible
  on every screen, switching re-scopes all content to the new
  workspace, a single workspace collapses to its identity
  alone, and a long list gains search or filtering, distinct
  from the account switcher row.
- Patterns catalogue: new Payment instalment plan row in
  `catalog/patterns.md` — each plan states its number of
  payments, each payment's amount and date, and the total
  cost including any charges before confirmation, with a
  single place to view remaining payments and change the
  payment method, distinct from the split payment row.
- Patterns catalogue: new Subscribe-and-save purchase
  option row in `catalog/patterns.md` — a recurring choice
  beside the one-time purchase stating the repeat interval
  and repeat price, with pause, skip, change, and cancel
  taking effect before the next order's cutoff, distinct
  from the subscription plan change row.
- Patterns catalogue: new Pickup point selection row in
  `catalog/patterns.md` — each point states distance and
  opening hours, the holding period is stated at choice
  time and in the ready notice, and the point can be
  changed while the order can still be changed, distinct
  from the delivery slot picker row.
- Patterns catalogue: new Live captions row in
  `catalog/patterns.md` — captions stay visible and movable,
  speakers are labelled in words, uncertain wording is shown
  and corrected in place, caption preferences sit beside the
  other call settings and are remembered, and a searchable
  transcript stays beside the live view, distinct from the
  recorded-media captions toggle.
- Source record for the live-caption guidance in
  resources/sources.json.
- Source records for the instalment, recurring-purchase,
  and pickup guidance in resources/sources.json.


- Primitives catalogue: Switch row extended in
  `catalog/primitives.md` — the label stays fixed when the
  state changes, any on/off wording is separate from the
  label, the state is shown by position and shape as well as
  colour, and a compact switch without on/off wording marks
  the on state with a visible tick.
- Source record for the switch accessibility guidance in
  resources/sources.json.

- Patterns catalogue: new Quote reply row in
  `catalog/patterns.md` — a reply shown in place with a short
  preview of the quoted message, a jump back to the original,
  and a preview that stays as sent when the original is edited
  or deleted, distinct from the threaded reply row.

- Patterns catalogue: new Offline download row in
  `catalog/patterns.md` — size and storage stated before the
  download starts, progress with pause and resume that keep
  what was already fetched, expiry stated before downloading
  and re-checked when the content is opened, and removal
  that frees storage at once.

- Patterns catalogue: new Sensitive-action re-confirmation
  row in `catalog/patterns.md` — a fresh confirmation tied
  to the consequential action itself, stating plainly what
  will change and whether it can be undone, never reusing an
  earlier sign-in as silent approval, and leaving everything
  unchanged when the re-confirmation is declined.

- Patterns catalogue: new Delivery instructions row in
  `catalog/patterns.md` — a short, actionable drop-off and
  access note at checkout, carried into the delivery record
  and shown back before payment, with a plain route to
  change it while the order can still be changed and a plain
  statement when an instruction cannot be honoured.

- Roadmap: coverage matrix refreshed to match the actual
  catalogue, and three new improvement actions added (106
  pickup point selection, 107 referral invitation, 108
  household member management).


- Patterns catalogue: new Live activity row in
  `catalog/patterns.md` — one ongoing task followed from
  outside the app, with its state stated in words beside any
  progress figure or countdown, a compact presentation kept
  to one state value, fuller detail only in an expanded view,
  stale data marked in words, finished or dismissed
  activities removed from every presentation at once, and a
  tap route that always lands on the matching in-app view.

- Patterns catalogue: new Address entry row in
  `catalog/patterns.md` — only the fields actually needed, in
  locale order with locale wording for the postal code, a
  single name field, a second address line hidden behind a
  reveal control, suggestions that fill editable fields with
  a manual entry route that never depends on a suggestion,
  and the full address stated in one place for checking
  before it is used.

- Patterns catalogue: new Character count row in
  `catalog/patterns.md` — the limit is stated in words beside
  the field before typing starts, the count is shown as
  characters used or remaining and announced to assistive
  technology on entry and at thresholds rather than on every
  keystroke, over-limit text states how many characters over
  the limit were entered, and text beyond the limit is never
  discarded silently.

- Primitives catalogue: extended Inline copy row in
  `catalog/primitives.md` — the copy button is labelled with
  the payload where the context does not name it, a shortened
  display still copies the full value, confirmation is given in
  words and through a status announcement and the control
  returns to its copy state, a failed copy keeps the value
  selectable for manual copying with the failure stated
  plainly, and a copy confirmation is never presented as proof
  of a later step such as installation or verification.

- Patterns catalogue: new Follow row in
  `catalog/patterns.md` — follow a topic, source, or person
  from beside the subject itself, followed state stated in
  words as well as shape, new activity added to the update
  stream with its subject named, a single followed list with
  one-action unfollow, a per-subject notification control
  separate from following, and unavailable subjects stated
  plainly rather than dropped silently.

- Patterns catalogue: extended Wizard row in
  `catalog/patterns.md` — the current step is marked for
  assistive technology as well as in sight, its position
  stated as step two of five, the new step announced on
  moving to it, and completed steps named in text rather
  than by a check mark alone.

- Patterns catalogue: new Suggestion review row in
  `catalog/patterns.md` — a proposing mode distinct from
  direct editing, proposed additions and removals marked in
  the text, per-proposal accept and reject with a linked
  discussion thread, accept-all and reject-all previews, and
  rejected proposals kept reachable in a resolved list.

- Patterns catalogue: new Home control map row in
  `catalog/patterns.md` — device markers placed where the
  device sits and grouped by room, state shown in words or
  shape as well as colour with unreachable devices stated
  plainly, a list alternative to the map, floor and room
  switching, device-type filtering, and named scenes that
  state what they will change before running.

- Patterns catalogue: new Selecting an option from a list row in
  `catalog/patterns.md` — match the control to the length of the
  list, showing a short set as a visible checkbox or radio group
  and a long set as a select menu or searchable combobox, with a
  custom option that reveals a text field and an add-another
  control for further custom values.

- Patterns catalogue: new Seat selection row in
  `catalog/patterns.md` — a seating map labelled by row
  and number with availability, selection, and
  unavailability stated in shape or text as well as
  colour, keyboard-focusable seats, a list alternative
  to the map, a selection summary with per-seat prices
  and a running total, and a stated hold length with a
  re-check at confirmation.

- Patterns catalogue: new Setup checklist row in
  `catalog/patterns.md` — an ordered list of setup tasks
  with done, current, and remaining states stated in text
  as well as in shape, each item linking directly to the
  task it names, a resume control returning to the first
  unfinished task, and a skip path that keeps skipped
  tasks reachable. Completes roadmap action 64.

- Patterns catalogue: new Return and exchange request row in
  `catalog/patterns.md` — a request started from the order
  itself naming the item, quantity, and reason in plain
  words, only the outcomes that apply offered per item, a
  stated label cost and drop-off or pickup route with a
  send-by date, and a request status kept visible on the
  order until the outcome is settled.

- Patterns catalogue: new Back-in-stock alert request row in
  `catalog/patterns.md` — an alert offered in place of the
  buy action naming exactly the item and variant it covers,
  a single alert per restock without added promotions,
  availability re-checked at the moment the alert is opened
  rather than promised in the message, and a stop route
  from the request and from the alert.

- Patterns catalogue: new Contact picker row in
  `catalog/patterns.md` — the system picker preferred where
  one is available so only the chosen contact reaches the
  task, a named searchable list with a choice of number or
  address where a contact holds several, a plainly stated
  scope for what the contact is used for, an add-contact
  route without leaving the task, and a manual entry
  fallback.

- Patterns catalogue: new Text-selection action menu row in
  `catalog/patterns.md` — a floating menu beside the selection
  that never covers the selected text, frequent actions of copy,
  share, and define first with further actions behind one
  secondary step, handles at each end of the selection on touch
  surfaces, stepwise expansion from word to passage to all,
  dismissal by tapping elsewhere or pressing escape, and cut and
  paste offered only where the text is editable.

- Patterns catalogue: new Split payment row in
  `catalog/patterns.md` — equal, by-item, or custom shares, a
  running total that must match the order total before
  confirmation, per-share status while the order stays pending
  until every share is paid, each payer receiving only their own
  share and receipt, and separate confirmation per method where
  one person pays with several methods.

- Patterns catalogue: new Notification preferences row in
  `catalog/patterns.md` — settings grouped by topic with an
  independent switch per group, a category-by-channel matrix, a
  per-category cadence of at once, scheduled summary, or off,
  quiet hours stating their end and what still breaks through, a
  per-source mute, quiet defaults for promotional updates, a
  single reset, and a plain statement where a system-level
  permission governs a choice rather than this screen.

- Patterns catalogue: new Reorder past order row in
  `catalog/patterns.md` — a reorder control on each past order
  and its detail view plus a per-item control, a cart review
  step showing current prices before payment, unavailable items
  stated with the rest of the order still repeatable, items
  already in the cart kept, and any discount or stored value
  from the past order stated rather than assumed.

### Changed

- Patterns catalogue: Draft autosave and recovery row in
  `catalog/patterns.md` extended — where several drafts exist
  they are listed newest first with a title or opening lines,
  destination or context, and last-saved time, a draft preview
  inside a parent list is labelled as a draft, opening a draft
  returns to editing rather than sending it, and discarding one
  draft never removes the others.

- Patterns catalogue: Notification list row in
  `catalog/patterns.md` extended — a snooze on an individual
  item returns it at the stated time as unread rather than
  dropping it, a whole-list pause states its end and what
  still breaks through, held items return as a grouped
  summary when the pause ends, and clearing a snoozed item
  cancels its return.

- Patterns catalogue: Search row in
  `catalog/patterns.md` extended — recent queries sit in their own
  labelled group separate from completions and suggestions, each
  recent entry offers its own removal alongside a clear-all
  control, only queries that were actually run are shown newest
  first, and the scope is stated plainly, with recents clearing
  on sign-out on shared devices unless the person chose otherwise.

- States catalogue: Theme preference states section in
  `catalog/states.md` extended — a quick header or toolbar control
  offers only the opposite of the current appearance, the three-way
  follow-system, light, or dark choice belongs in a dedicated settings
  view, nothing is stored until the person chooses, toggling back to
  the appearance that matches the system clears the stored value, and
  a stored choice is never cleared on its own when the system
  preference later changes to match it.

- Patterns catalogue: Form flow row in
  `catalog/patterns.md` extended — a field is checked once on
  leaving it rather than while typing, then re-checked on each
  change after an invalid mark so the error clears on
  correction; inline messages stay beside their fields in text
  with an icon or label, and a submit-time summary moves focus
  to the top, states the count, and links to each field while
  the inline messages stay in place.

- Patterns catalogue: Location selection row in
  `catalog/patterns.md` extended — grouped nearby markers state
  their count and look distinct from a single place, expand to
  the individual places on zoom or on activation, and every
  grouped place stays reachable through the list.

- Patterns catalogue: Product variant selection row in
  `catalog/patterns.md` extended — each option group is a named
  single-choice group, every option is a real named control rather
  than a styled shape alone, the chosen value and selected state
  are stated in words as well as in shape, keyboard focus stays
  visible, and pale swatches keep a visible border.

### Added

- Patterns catalogue: new Reading progress indicator row in
  `catalog/patterns.md` — a slim bar or ring that tracks only
  the main reading content, is omitted on pages short enough
  to read without scrolling, stays decorative for assistive
  technology with no repeated percentage announcements,
  honours reduced-motion settings, and pairs with the section
  outline for jumping rather than replacing navigation, kept
  distinct from the long-document navigation row.

- Patterns catalogue: new Usage allowance row in
  `catalog/patterns.md` — used, allowance, and remaining shown
  together as numbers in words with unit, period, and reset
  date per meter, threshold warnings with a top-up or upgrade
  route before the limit, a plain statement of what happens at
  the limit, and freshness stated where the figure may be
  stale, kept distinct from the Billing overview row.

- Patterns catalogue: new Emoji picker row in
  `catalog/patterns.md` — a picker beside the compose input
  with search by name or keyword, word-labelled categories, a
  limited clearable recents group, a persistent skin-tone
  choice for symbols that carry variants, insertion at the
  cursor, and keyboard-operable, word-labelled symbols, kept
  distinct from the Message reaction row.

- Patterns catalogue: new Restore purchases row in
  `catalog/patterns.md` — a plainly labelled restore control in
  the paywall and the account or billing area, restoring never
  charges again, progress shown while the purchase record is
  checked, restored items stated in words on success, a plain
  nothing-found statement with a sign-in and help route on
  failure, and spent consumable items excluded from restore.

- Patterns catalogue: new Sticky section headers row in
  `catalog/patterns.md` — only the current section header is
  pinned, the next header pushes it away, the pinned header
  stays compact with an opaque background, section headers
  are labelled headings in matching visual and underlying
  order, and pinning is omitted where it would leave too
  little room for content at high zoom.

- Patterns catalogue: Second-factor sign-in row in
  `catalog/patterns.md` extended — at enrolment every method
  is offered plainly with a chosen default where several are
  enrolled, and an authenticator-app setup pairs the QR code
  with a typed secret alternative and a text description, so
  enrolment never depends on scanning alone.

- Patterns catalogue: Activity feed row in
  `catalog/patterns.md` extended — new entries arriving while
  the feed is being read are held behind a count control
  instead of shifting content under the reader, activating
  the control adds them at the top with an announcement of
  how many were added, timestamps are relative with the
  exact time available on demand, and a connecting line is
  used only where order and elapsed time carry meaning.

- Patterns catalogue: new Rating distribution summary row in
  `catalog/patterns.md` — the average shown with its scale and the
  total number of reviews, the share of reviews at each rating
  level as labelled bars with counts in words, each level usable
  as a filter for the review list, and no merging of unrelated
  scores into one unexplained number.

- Patterns catalogue: new Password strength meter row in
  `catalog/patterns.md` — strength shown as guidance while typing,
  length judged first with a check against commonly used or
  compromised values, one actionable improvement at a time, a
  text label beside any colour indicator, and stable feedback
  that does not flash on every keystroke.

- Patterns catalogue: new Billing overview row in
  `catalog/patterns.md` — the current plan, next charge amount
  and date, and payment method stated before any upgrade offer,
  past invoices listed with period, amount, status in words,
  and a document route, amounts that may still change labelled
  as estimates distinct from finalised invoices, and a plain
  route to fix a missing or failed payment method.

- Patterns catalogue: new Home-screen widget row in
  `catalog/patterns.md` — one glanceable summary per size tier
  with a tap route to the matching view, a stated refresh
  cadence and last-updated time, loading and error states that
  keep the tap route working, and personal values cleared on
  sign-out or account switch.

- Patterns catalogue: new Deep-link landing row in
  `catalog/patterns.md` — an outside link landing on the exact
  content with its owning navigation selected, a reconstructed
  back stack so back leads to the parent view and section root,
  a plain fallback surface where the content is gone, and link
  context preserved where it still applies.

- Patterns catalogue: new Progressive disclosure row in
  `catalog/patterns.md` — supporting detail behind a labelled
  expand control, the expanded state stated in text as well as
  in shape, content kept in reading order when expanded, the
  expanded state retained where returning matters, and the core
  task never hidden inside a collapsed block.


- Patterns catalogue: new Link preview row in
  `catalog/patterns.md` — a pasted link expands to one card
  showing title, short description, thumbnail where available,
  and source in words, with a plain-link fallback where no
  destination details are available, one preview per message,
  and a sender control to remove the preview without removing
  the link.

- Patterns catalogue: new Loyalty rewards row in
  `catalog/patterns.md` — an available balance shown beside its
  plain currency value, pending points kept separate from
  available points, the nearest attainable reward and the gap
  to it paired with the balance, earning rules and expiry
  stated plainly, unavailable rewards kept out of the
  redeemable list, and a history covering earned, spent,
  expired, and reversed points.

- Patterns catalogue: new Waitlist row in
  `catalog/patterns.md` — joining a queue when capacity is full, a
  confirmed place with an honest position statement, an offer
  with a stated deadline that is never treated as an enrolment
  without acceptance, expiry that releases the offer onward,
  and a leave action that removes the entry at once.

- Patterns catalogue: new Media chapters row in
  `catalog/patterns.md` — chapter markers on the seek bar and a
  named chapter list with titles, start times, and durations, a
  current chapter stated in words, a transcript kept beside the
  player so it stays available in fullscreen, and announcements
  only for confirmed playback and seek changes.

- Patterns catalogue: new Saved payment method selection row in
  `catalog/patterns.md` — a named list of saved methods identified
  by type and last few digits only, a marked default preselected
  at checkout, a plain statement of which method will be charged
  before payment, unusable methods kept out of preselection, and
  edit and removal routes that never expose full details.

- Patterns catalogue: new Gift card and stored-credit redemption row in
  `catalog/patterns.md` — a code entry at checkout kept separate
  from any discount-code entry, the applied amount shown at once
  as a payment line beside the recalculated total, the remaining
  balance stated after a partial redemption, the remainder
  charged to another payment method in the same checkout where
  the stored value covers only part of the total, a balance
  check outside checkout, and the expiry rule stated before
  the code is applied.

- Patterns catalogue: new In-product feedback and problem report row in
  `catalog/patterns.md` — a report entry reachable from every screen
  without leaving the task, a plain choice of what went wrong, an
  optional screenshot or screen capture attached with consent, the
  current screen and task carried into the report so nothing is
  retyped, and a stated follow-up route rather than a silent
  submission.

- Patterns catalogue: new Order cancellation row in
  `catalog/patterns.md` — cancellation offered from the
  order itself while it can still be stopped, a plain
  statement of whether cancellation is still possible and
  until when, partial cancellation of the unfulfilled part
  where part of the order has shipped, a confirmation
  stating what is cancelled and what refund follows and
  when, and a cancelled order kept visible with its items,
  total, and refund state rather than deleted.

- Roadmap: three new improvement actions (97–99) — order
  cancellation, in-product feedback and problem report, and
  gift card and stored-credit redemption — with action 97
  marked implemented; coverage matrix updated with the new
  row.

- Patterns catalogue: new Account recovery row in
  `catalog/patterns.md` — one plain request screen with the same
  public response whether or not an account matches, every
  reachable verification route offered instead of a dead end, a
  failed verification falling back to another route, single-use
  expiring reset links or codes with a dedicated expired-link
  screen, stated password rules before submission, a success state
  with a sign-in route and a separate account notification, and
  saved work or sessions restored with a plain statement of what
  recovery does and does not restore.

- Source record for password reset guidance in
  resources/sources.json (1 new record, 355 total).

- States catalogue: new Status announcements section in
  `catalog/states.md` — announcement regions present from first
  load, polite announcements by default with interrupting
  announcements reserved for time-critical news, whole versus
  changed-part announcements, no announcement for every progress
  tick, focus never moved to deliver an announcement, and regions
  marked busy while an update is in progress.

- Source record for screen reader live region guidance in
  resources/sources.json (1 new record, 354 total).

- Patterns catalogue: new Appointment management row in
  `catalog/patterns.md` — reschedule and cancel actions beside the
  booked time on the confirmation, the original booking kept until
  a rescheduled slot is confirmed, the cancellation policy stated
  at booking, change routes carried in every reminder, and a freed
  slot offered onward rather than left unfilled.

- Source record for booking and appointment-management guidance
  in resources/sources.json (1 new record, 353 total).

- Patterns catalogue: new Delivery slot picker row in
  `catalog/patterns.md` — a date-first choice of delivery window
  at checkout, unavailable windows marked with a reason in words,
  cut-off times stated in the person's own zone, availability
  re-checked at confirmation, and the chosen window carried into
  the order confirmation.

- Patterns catalogue: new Product variant selection row in
  `catalog/patterns.md` — one control per option group, price,
  image, and availability updated together on a complete choice,
  unavailable combinations marked in place rather than removed,
  the add action held until every group has a choice, and the
  nearest available combination offered where a choice cannot be
  supplied.

- Source records for delivery scheduling and product variation
  guidance in resources/sources.json (3 new records, 351 total).

- Patterns catalogue: new Saved address selection row in
  `catalog/patterns.md` — a named list of saved addresses with a
  clear default, a one-action choice at checkout, an edit route
  that never overwrites another saved address, and a plain
  statement of which address receives the order before payment.

- Patterns catalogue: new Master-detail row in
  `catalog/patterns.md` — a list beside its detail on wide screens,
  the selected item stated in words as well as in shape, the detail
  updating without losing the list position, a stacked
  list-then-detail route with a clear back step on narrow screens,
  and a stated empty detail placeholder before anything is selected.

- Patterns catalogue: new Threaded message reply row in
  `catalog/patterns.md` — a reply anchored to the message it
  answers, a thread view keeping the original message visible,
  reply and unread counts stated in text, replies staying in the
  thread unless explicitly shared to the main conversation, a clear
  return route to the main conversation, and shallow nesting.

- Patterns catalogue: new Gift option row in
  `catalog/patterns.md` — a gift choice offered before payment, a
  per-item choice where only some items are gifts, prices hidden
  from the recipient while the buyer still sees full totals, an
  optional gift message with a stated length limit, and a separate
  recipient address that never overwrites the buyer's own address.

- Patterns catalogue: extended Chat and messaging row in
  `catalog/patterns.md` — group mentions notifying only the members
  of that group, a mute marker suppressing a message's
  notifications, no new mention notification when a message is
  edited, and mentions distinct in shape and text as well as
  colour.

- Patterns catalogue: new Automated-to-human support handoff row
  in `catalog/patterns.md` — handoff triggers for an explicit
  request, repeated unhelpful answers, and steps needing authority
  automated help does not hold, a saved case carrying the stated
  issue, steps already tried, and details already given so nothing
  is re-asked, a plain statement of queue position and waiting
  route, and a stated next step where no person is available
  instead of a pretended transfer.

- Patterns catalogue: new Subscription plan change row in
  `catalog/patterns.md` — a before-and-after comparison of price,
  entitlements, billing period, and effective date shown before
  confirmation, upgrades taking effect at once with the prorated
  charge stated, downgrades taking effect at the next renewal with
  the higher tier kept until then, a named loss where a downgrade
  removes an entitlement in use, and a cancellable pending
  downgrade.

- Patterns catalogue: new Promo-code entry row in
  `catalog/patterns.md` — a collapsed entry keeping checkout
  uncluttered, the discount shown at once as a line item beside the
  recalculated total, a named failure reason (expired, already
  used, below the qualifying spend, not matching the items, or
  unable to combine) instead of a bare rejection, a stated
  one-code limit, and a one-action removal restoring the total.

- Patterns catalogue: new Kanban board row in
  `catalog/patterns.md` — stage columns mirroring the real stages
  of the work, a visible work-in-progress limit with a plain
  warning when passed, drag plus keyboard or menu move controls
  with undo, lane grouping for blocked or urgent work, scannable
  cards with detail one step away, and collapsed columns that
  keep their counts visible on narrow screens.

- Patterns catalogue: new Age verification gate row in
  `catalog/patterns.md` — a gate stating the age requirement and
  why it applies before asking anything, asking only for the
  threshold where that suffices rather than fuller details by
  default, a neutral gate with nothing pre-selected, a plain
  decline route leading somewhere useful, plain statements of
  each outcome, and a remembered answer only where appropriate.

- Patterns catalogue: new Limited-time offer countdown row in
  `catalog/patterns.md` — a countdown shown beside the exact end
  date, time, and zone, tied to one real deadline that never resets
  on revisit, a plain statement of what happens when the time runs
  out, offer terms reachable from the countdown itself, and live
  updates announced at most once a minute, with a static end
  statement preferred for assistive technology.

- Patterns catalogue: new Swipe-to-reveal actions row in
  `catalog/patterns.md` — a partial swipe revealing at most two or
  three named actions beside a list row, a full swipe committing
  only a non-destructive primary action, every action also
  reachable without a gesture, an undo offer after a destructive
  action, and direction locking so scrolling never reveals actions
  by accident.

- Patterns catalogue: new Poll row in
  `catalog/patterns.md` — a stated single- or multiple-choice rule with a
  pick limit, an immediate confirmation marked in words, results held
  until voting or closing where early results would bias later votes,
  live results shown in text as well as bar length, a stated anonymous
  or named vote with change-before-close replacing the earlier vote,
  a stated close time, and closed polls kept readable but no longer
  votable.

- Patterns catalogue: new Message edit and delete row in
  `catalog/patterns.md` — editing from the message itself with a
  visible editing state and an edited marker in words, a plain
  statement where a correction changes the meaning, confirmation
  before deleting with a stated scope for one person or for
  everyone, a deletion placeholder so the thread still reads
  coherently, and attachments following the same scope as the
  text.

- Patterns catalogue: new Live broadcast chat overlay row in
  `catalog/patterns.md` — a small number of recent messages with a
  short display time over a moving picture, high-contrast text with
  a backing tested on light and dark scenes, sender names
  distinguishable in text or shape as well as colour, clearance
  from captions and other on-screen controls, a one-action hide
  control, never showing private messages, moderator notes, or
  messages held for review, and a highlighted message shown one at
  a time for a few seconds.

- Patterns catalogue: new Pinned message row in
  `catalog/patterns.md` — pinning from the message itself, a stated
  shared or personal scope, a banner at the top of the conversation
  with sender, time, and preview that jumps to the original message,
  confirmation before replacing a shared pin, one-action unpinning,
  a stated limit where several pins are allowed, and a distinction
  from saved items.

- Patterns catalogue: new Message reaction row in
  `catalog/patterns.md` — a reaction bar opened from the message
  itself, a small fixed quick set with a full picker behind an add
  control, tap-to-remove and tap-to-replace with at most one
  reaction per person per message, a grouped reaction cluster that
  opens a reactors list, and keyboard operation with reactions
  labelled in words.

- Patterns catalogue: new Voice message row in
  `catalog/patterns.md` — a stated send gesture for held versus
  locked recording, pause and resume while recording, listen
  before sending with discard beside send, the waveform as the
  scrub control with played and unplayed portions distinct in
  shape or text as well as colour, speed choices, resume from
  the last listened position, and a transcript offered as a text
  alternative beside the player.

- Patterns catalogue: new Code scanner row in
  `catalog/patterns.md` — a viewfinder frame guide with a dimmed
  surround, in-place highlight of the detected code, immediate
  visual plus sound or vibration confirmation, a result preview
  with a confirm control before any action is taken, a
  scan-again control, failure guidance naming distance, angle,
  light, or flash, and an image-from-library route where camera
  access is refused or unavailable.

- Patterns catalogue: new Time picker, Verification-code entry,
  and Background-task progress rows in `catalog/patterns.md`,
  completing roadmap actions 78, 79, and 80 — typed entry beside a
  visual picker with a stated format and zone context; a single code
  field accepting paste and autofill with a stated expiry and resend
  route; and a task list with named states, pause and cancel where
  safe, and completion or failure reported in place.

- Roadmap: three new improvement actions (85–87) — poll and voting,
  age verification gate, and limited-time offer countdown — with
  actions 78, 79, and 80 marked implemented; coverage matrix updated
  with the three new rows.

- Resources: 3 new source records (331 total): time picker
  component guidance, verification-code input guidance, and
  background-task progress guidance.

- Patterns catalogue: new Order tracking row in
  `catalog/patterns.md`, completing roadmap action 81 — named
  stages from placement to delivery, a stated delivery window
  with a revised window and reason where delayed, updates at
  every stage that changes expectations, separately labelled
  stages for split shipments, and a support route attached to
  delays and failed deliveries with order details carried over.

- Roadmap: four new improvement actions (81–84) — order
  tracking, automated-to-human support handoff, subscription
  plan change, and promo-code entry — with action 81 marked
  implemented; coverage matrix updated with the new row.

- Resources: 4 new source records (328 total): order tracking
  page guidance, automated-to-human support handoff, promo-code
  entry, and subscription plan change proration.

- Patterns catalogue: new Colour picker, Guest-to-account
  conversion, and Sensitive-content preview rows in
  `catalog/patterns.md`, completing roadmap actions 75, 76, and
  77 — named swatches with a stated text value, a
  keyboard-operable picker with typed entry, and a contrast check
  against the target surface; a single optional post-purchase step
  that carries a guest order into a new account without re-asking
  for details; and a plain preview stating content kind and reason
  with an explicit reveal control and a per-type remembered choice.

- Roadmap: three new improvement actions (78–80) — time picker,
  verification-code entry, and background-task progress — with
  actions 75, 76, and 77 marked implemented; coverage matrix updated
  with the three new rows.

- Resources: 3 new source records (324 total): accessibility colour
  tools, guest checkout conversion, and sensitive content warnings.

- Patterns catalogue: new Print-friendly view row in `catalog/patterns.md` — a reading view that removes navigation, banners, and interactive controls before printing, states the page count before printing, keeps headings with their content, repeats table headers on each printed page, wraps wide tables, prints link destinations in text, and keeps charts readable without colour alone.

- Resources: 1 new source record (321 total): printable websites checklist.

- Patterns catalogue: new Picture-in-picture row in `catalog/patterns.md` — a floating video window that keeps playing while the person does another task, with tap-to-reveal play/pause, restore, and close controls, drag-to-move, edge stash, pinch resize, and dismissal that stops playback, keeping playback state identical across sizes.

- Resources: 1 new source record (320 total): picture-in-picture interaction guidance.

- Patterns catalogue: new External-link departure, Described media,
  and Saved-cart recovery rows in `catalog/patterns.md`, completing
  roadmap actions 69, 70, and 71 — departure notices that state the
  destination, that it opens elsewhere, and what happens to
  unfinished work, with a return route; a description track offered
  as a named choice beside captions, kept separate from dialogue,
  with a plain statement where none exists; and saved-cart recovery
  that states availability, price, and expiry changes before
  checkout, with one-action removal and no silent drops or swaps.

- Roadmap: three new improvement actions (75–77) — colour picker,
  guest-to-account conversion, and sensitive-content preview — with
  actions 69, 70, and 71 marked implemented; coverage matrix updated
  with all three new pattern rows.

- Resources: 2 new source records (319 total): accessible video
  player practices including description tracks, and external-link
  departure guidance.

- Primitives catalogue: new Image crop editor row in `catalog/primitives.md` — ratio presets with a locked ratio while resizing, a keyboard path with nudge controls, a live preview before commit, the original kept unchanged until commit, and a reset to the original frame.

- Resources: 1 new source record (317 total): accessible image crop editor controls.

- Patterns catalogue: Search results row in `catalog/patterns.md`
  deepened with applied-filter chip overflow rules — a horizontally
  scrollable chip row or a single expandable chip for the excess, a
  visible reset control, and stable chip order on selection.

- Resources: 1 new source record (316 total): filter chip overflow
  handling.

- Patterns catalogue: new What's-new announcement and Version
  history and restore rows in `catalog/patterns.md`, completing
  roadmap actions 37 and 14 — announcement visibility graded by
  impact with a persistent entry point and a seen state so a dismissed
  announcement is never shown again, and version history with
  session-folded entries, milestone entries, a compare preview, and a
  restore that saves the current version first. The announcement row
  also resolves the cross-reference already present in the in-app
  update prompt row.

- Layouts: mobile navigation deepened in `layouts/mobile-nav.md` —
  badge semantics (count only where the number matters, capped
  counts, cleared on opening), per-tab back stacks with tap-to-root,
  and deep-entry landing with the owning tab selected and a plain
  fallback where linked content is unavailable.

- Roadmap: three new improvement actions (72–74) — home-screen
  widget, deep-link landing, and progressive disclosure — with
  actions 14 and 37 marked implemented; coverage matrix updated with
  both new pattern rows.

- Resources: 3 new source records (315 total): announcement
  visibility guidance, in-app update announcement channels, and
  version history management.

- Trends: new System-initiated surfaces section in
  `trends/2026/agentic-ux.md` — the system proposes, prepares,
  and reports back while the person confirms, redirects, or
  dismisses; interruption only when worth it, queued proposals
  during work in progress, dismissal that quiets a proposal
  class, and a visible history of proposals and outcomes.

- Resources: 1 new source record (312 total): interface
  architectures replacing the single conversational surface.

- Patterns catalogue: new Carousel, Passkey sign-in, and
  Low-bandwidth mode rows in `catalog/patterns.md`, completing
  roadmap actions 66, 67, and 68 — carousel with named
  slide-picker controls, a stated position, a visible pause
  control that stops on focus or hover and never restarts after
  a deliberate pause, and a stopped start where reduced motion
  is preferred; passkey sign-in with a visible fallback route, a
  plain explanation before the device prompt, cross-device
  context stated before any code is shown, and a recovery path
  for a lost device; low-bandwidth mode as a person-controlled
  choice with a plain statement of what changes, visible content
  first, and a one-action return to the full view.

- Roadmap: three new improvement actions (69–71) — external-link
  departure, described media, and saved-cart recovery — with
  actions 66, 67, and 68 marked implemented.

- Resources: 1 new source record (311 total): carousel pattern
  with previous and next controls.

- Patterns catalogue: new Accordion disclosure row in
  `catalog/patterns.md` — one heading button per section with
  the expanded or collapsed state stated in text as well as in
  shape, focus kept on the header when toggling, sections
  opening independently unless a one-open rule is stated up
  front, a single reveal kept as a simple disclosure and peer
  sections kept as tabs, and never the only route to a task
  hidden inside a collapsed panel. Completes roadmap action 65.

- Roadmap: four new improvement actions (65–68) — accordion
  disclosure, carousel, passkey sign-in, and low-bandwidth
  mode — ordered by coverage impact, with action 60 marked
  implemented to match its existing List reorder row.

- Resources: 3 new source records (310 total): accessible
  accordion and disclosure sections, accessible auto-rotating
  carousels and sliders, and designing for limited data plans
  and slow connections.

- Patterns catalogue: faceted-filter accessibility rules added to
  the Filtering and sorting row in `catalog/patterns.md` — group
  each facet's options under a named group, name each chip's remove
  control for the filter it removes, and announce the new result
  count as a status message without moving focus.

- Resources: 1 new source record (307 total): accessible faceted
  search and filter chips.

- Patterns catalogue: new Toast feedback row in
  `catalog/patterns.md` — one short line naming what completed,
  one consistent placement, duration scaled to message length, a
  manual dismiss control with the timer paused on focus or hover, a
  polite announcement without moving focus, one toast at a time,
  and never for errors, failures, decisions, or promotion.
  Completes roadmap action 59.

- Patterns catalogue: new List reorder row in
  `catalog/patterns.md` — drag with a visible drop preview plus
  move-up and move-down controls and a keyboard path for every
  item, an announced new position, a cancel path restoring the
  original order, and manual reordering disabled while the list is
  sorted by another attribute. Completes roadmap action 60.

- Patterns catalogue: new Date-range picker row in
  `catalog/patterns.md` — one linked span with a hover preview as
  the span forms, presets setting both ends in one action, two
  months side by side on wide screens, end-before-start prevented
  or swapped with a plain statement, a stated inclusion rule for
  both ends, and the chosen span stated in plain words before it
  applies. Completes roadmap action 61.

- Resources: 3 new source records (306 total): toast feedback
  guidance, accessible drag-and-drop without dragging, and date
  picker design for enterprise use.

- Conversational interfaces trend: answer-shape menu rules in the
  Rendered interface answers section — fix one shape per intent
  (comparison, diagram, map, calculator, plain text) and keep every
  answer inside that menu, so answers stay consistent instead of each
  inventing its own shape, plus a control to show fewer visuals.

- Resources: 1 new source record (303 total): answer-shape menu
  guidance for composed conversational answers.

- Patterns catalogue: new Image gallery viewer row in
  `catalog/patterns.md` — thumbnails that name what each selects
  with the active thumbnail marked as current in text as well as
  in shape, focus returned to the opening thumbnail on close,
  viewer controls reachable without horizontal scrolling at high
  magnification, and an inline magnifier offered as an alternative
  to a separate viewer layer. Cross-checks the modal dialog row.

- Resources: 1 new source record (302 total): product image
  gallery zoom accessibility guidance.


- Patterns catalogue: new Collaborative editing presence row in
  `catalog/patterns.md` — a presence list naming each person in
  text as well as in colour, a visible hold on the field being
  edited, a warning rather than a silent overwrite on collision,
  and presence kept separate from read and approval signals.
  Completes roadmap action 10.

- Patterns catalogue: new Draft autosave and recovery row in
  `catalog/patterns.md` — continuous saving with a visible
  last-saved indicator, restore after interruption with a clear
  review step, draft and delivery states kept separate, an
  explicit discard path, and a stated scope and retention period.
  Completes roadmap action 11.

- Patterns catalogue: new Saved-filter view row in
  `catalog/patterns.md` — a named view storing a filter
  combination as a definition that stays current, rename and
  delete controls, a stated private or shared scope, a visible
  marker with a repair step when the view no longer matches the
  data, and a stated rule keeping query text out unless chosen.
  Completes roadmap action 13.

- Resources: 3 new source records (301 total): presence as a
  short-lived session claim rather than proof of attention,
  form drafts that survive navigation without implying delivery,
  and saved views as reusable filter combinations.

- Patterns catalogue: File upload row in `catalog/patterns.md` —
  accepted formats, size limit, and file-count limit stated beside
  the control before anyone chooses a file, checked before the
  upload starts with the exact limit named on failure, and
  drag-and-drop kept as an enhancement beside a visible,
  keyboard-operable browse control that always offers the same upload.

- Resources: 1 new source record (298 total): accessible file
  upload field guidance on stating limits up front, keeping
  drag-and-drop as a bonus, and announcing attachment and failure.

- Conversational interfaces trend: live in-conversation visuals in
  `trends/2026/conversational-interfaces.md` — a visual inside a
  conversation stays manipulable in place, changing a control updates
  its linked values and explanations, selecting a part of a diagram
  swaps in that part's explanation, and a visual that cannot update
  says so and offers the same result as text or a form.

- Resources: 1 new source record (297 total): in-conversation
  interactive visuals guidance on manipulable visuals rather than
  flat pictures.

- Patterns catalogue: Wizard row in `catalog/patterns.md` — validation
  scoped to the visible step, so a required field on a hidden step
  never blocks submission silently; check each step on its own
  transition, or give each step its own form.

- Resources: 1 new source record (296 total): multi-step form
  validation guidance on hidden-step fields blocking submission.

- Commerce layout: delivery-date labelling and aided address entry in
  `layouts/ecommerce.md` — each delivery option states the date it
  arrives rather than speed alone, and address entry offers suggestions
  as the person types with validation before payment.

- Resources: 1 new source record (295 total): mass merchant checkout
  benchmark guidance on delivery-date labelling and aided address
  entry.

- Patterns catalogue: new System share sheet row in
  `catalog/patterns.md` — a preview of exactly what will be
  shared, recent targets first with a stable order, a cancel
  path that shares nothing and returns to the same place, and a
  fallback route where no share sheet exists. Completes roadmap
  action 54.

- Patterns catalogue: new Find-in-page row in
  `catalog/patterns.md` — a persistent query, a match count,
  next and previous controls, highlighted matches with the
  current match distinct in shape as well as colour, focus moved
  to the matched text, a plain no-match statement, and a
  dismiss step that returns to the previous place. Completes
  roadmap action 55.

- Resources: 3 new source records (294 total): web share
  fallback and cancellation guidance, find-in-document match
  count and navigation guidance, and find pattern guidance for
  list, table, and card views.

### Changed

- Calendar and scheduling row in `catalog/patterns.md`:
  drag-to-move and edge-resize rules — preview of the new time
  with conflicts shown before committing, undo for a move,
  keyboard or menu routes for every drag, month-view drags
  keeping the clock time, and timed resizing in day or week
  views with the dragged edge naming which end it changes.

- Search row in `catalog/patterns.md`: suggestion-panel rules —
  a small scannable set of suggestions, grouped and labelled
  where more than one content type returns, Escape closing the
  panel before it clears the query, and Enter committing the
  query as typed.

- Mobile navigation layout: a More destination rule for more
  than five top-level sections — the five most-used stay in the
  bar, the rest list under one More destination, and no
  destination is dropped silently.

- Coverage summaries in `README.md` and the roadmap matrix now
  list every layout page and the three newest pattern rows, so
  the matrix matches the actual files.

- Roadmap: actions 53–55 marked complete; actions 56–58 added
  (text-selection action menu, no-results recovery rule, and
  print-friendly view).

- Patterns catalogue: new Scrolling tab bar row in
  `catalog/patterns.md` — a single scrolling row that never
  wraps, an overflow hint and snap so no tab rests half-cut,
  the current tab marked in text as well as in shape, arrow-key
  movement with the selected tab brought fully into view, and a
  stated rule for collapsing a large set into a menu instead.
  Completes roadmap action 53.

- Resources: 1 new source record (291 total): tab design
  guidance for scrollable tab strips.

- Patterns catalogue: new Long-document navigation row in
  `catalog/patterns.md` — a heading-built section outline
  labelled as the page outline, the current section marked in
  text as well as in shape, a sticky outline on wide screens
  with a single collapsed control on narrow screens,
  focus-moving jump links, and a form-safe return to the top.
  Completes roadmap action 51.

- Patterns catalogue: new In-app update prompt row in
  `catalog/patterns.md` — a flexible prompt that downloads in
  the background and lets the person keep working, a blocking
  prompt reserved for versions that can no longer work safely,
  a stated deferral limit and deadline, no prompt during a
  task or a payment, and a chosen-moment restart with resume
  after an interrupted update. Completes roadmap action 52.

- Patterns catalogue: new Pull-to-refresh row in
  `catalog/patterns.md` — a pull gesture paired with a visible
  refresh control, a threshold cancel, the existing list kept
  visible during refresh, and a stated result (new items, no
  change, or failure with retry) with the person's place kept.
  Completes roadmap action 47.

- Roadmap: three new improvement actions (scrolling tab bar,
  system share sheet, find-in-page) and a refreshed coverage
  matrix (long-document navigation, in-app update prompt, and
  pull-to-refresh promoted to full).

- Resources: 3 new source records (290 total): pull-to-refresh
  pattern guidance, in-app update prompt design guidance, and
  table of contents and jump link guidance.

- Patterns catalogue: new Location selection row in
  `catalog/patterns.md` — choosing a place from a paired map
  and list, with detail cards carrying hours and availability,
  area refresh on request rather than on every pan, and
  location-access failures that keep area search open.
- Source record for map interface design guidance in
  resources/sources.json (287 total).

- Patterns catalogue: new Accessibility preferences row in
  `catalog/patterns.md` — text size, bold text, increased
  contrast, reduced motion, reduced transparency, and captions
  gathered in one reachable place, each applied at once to a
  live preview with no entered input lost, a stated rule for
  where a choice follows the system and where it overrides it,
  a single reset to the starting values, and a preference saved
  across visits. Completes roadmap action 50.

- Roadmap: three new improvement actions (accessibility
  preferences, long-document navigation, in-app update prompt)
  and a refreshed coverage matrix (accessibility preferences
  promoted to full).

- Resources: 3 new source records (286 total): in-app updates
  guidance, accessibility settings guidance, and table of
  contents design guidance.

- Patterns catalogue: new Guided tour row in
  `catalog/patterns.md` — one highlighted element at a time with a
  dimmed surround, a short anchored bubble, step position, back,
  next, and an always-visible skip path, shown once per feature,
  at most three steps in sequence, with the content findable
  afterwards.
- Source record for coach mark guidance in
  resources/sources.json.

- Patterns catalogue: new Modal dialog row in
  `catalog/patterns.md` — one decision per dialog, focus taken
  on opening and returned on closing, focus trapped while open,
  a visible dismiss path besides the decision actions, never a
  nested dialog, and a full-width sheet on narrow screens.
  Completes roadmap action 44.

- Patterns catalogue: new Guest checkout row in
  `catalog/patterns.md` — guest path beside sign-in, fulfilment
  details only before payment, the difference from signed-in
  checkout stated before payment, a post-purchase account offer
  carrying the order into the new account, and no forced account
  step mid-checkout. Completes roadmap action 45.

- Patterns catalogue: new Time-zone picker row in
  `catalog/patterns.md` — zones by place name with current local
  time and offset, search by place, zone name, or offset, the
  detected zone suggested at the top, clock-change behaviour
  stated plainly, and an example time shown beside the person's
  own time for confirmation. Completes roadmap action 46.

- Patterns catalogue: new Code scanning row in
  `catalog/patterns.md` — framing guide, multi-sense capture
  confirmation, result preview before acting, actionable
  failure guidance with a manual-entry route, camera stop
  rules, and large high-contrast codes with a plain-text note
  for codes shown to others.

- Patterns catalogue: Map comparison row in
  `catalog/patterns.md` strengthened — dragging is never the
  only way to pan, place a stop, or reorder a route, with
  directional pan controls, tap-to-place, address entry, and
  reorder controls, arrow-key panning, a documented focus
  exit, and accessible names on zoom, locate, and close
  controls.

- Patterns catalogue: new Profile and account menu row in
  `catalog/patterns.md` — the account's own actions only, the
  active account named in text, sign-out kept separate from
  destructive account actions, and a return to the same place
  after menu actions that do not leave the task. Completes
  roadmap action 41.

- Patterns catalogue: new Recently viewed row in
  `catalog/patterns.md` — a newest-first list with last-opened
  labels, a stated scope for what is remembered, clear-all and
  single-entry removal, an in-place notice for items that no
  longer exist, and recents kept distinct from saved items.
  Completes roadmap action 42.

- Patterns catalogue: new Invitation response row in
  `catalog/patterns.md` — accept, decline, and tentative
  replies with a stated effect for each, reply changes that
  update organiser and attendees without a duplicate item,
  proposed times kept unconfirmed until accepted, and
  withdrawn or expired invitations stated plainly with no
  reply actions. Completes roadmap action 43.

- Roadmap: three new improvement actions (modal dialog, guest
  checkout, time-zone picker) and a refreshed coverage matrix
  (profile and account menu, recently viewed, and invitation
  response promoted to full).

- Resources: 3 new source records (276 total): profile menu
  guidance, recently viewed pattern guidance, and meeting
  invitation response guidance.

- Patterns catalogue: filtering and sorting rule in
  `catalog/patterns.md` — within one facet, selecting several
  options widens the result, while selections across facets
  narrow it, with that combination stated plainly where it
  is not obvious; long facet lists offer a search field
  inside the facet instead of a full scroll.

- Patterns catalogue: new Activity feed row in
  `catalog/patterns.md` — a chronological history presented
  as a list with item count and position for assistive
  technology, grouping carried in structure or text rather
  than spacing or a connecting line alone, plain timestamps
  and type cues for scanning, load-more announcements that
  state how many entries were added while keeping the
  person's place, and in-place expansion for detail.

- Patterns catalogue: new Breadcrumb navigation row in
  `catalog/patterns.md` — a trail from the home view to the
  current page, each step a working link except the current
  page marked as current in text, middle steps collapsed
  into an overflow control on narrow screens that keeps the
  home view and the parent step reachable, and an omission
  rule for single-level pages and task flows. Completes
  roadmap action 38.

- Patterns catalogue: new Annotation and comment thread row
  in `catalog/patterns.md` — threads anchored to the specific
  section, sentence, or element they discuss, nested replies,
  thread visibility following the visibility of the content,
  resolve hiding a thread without deleting it, reopen
  restoring it with its history, an overview of open and
  resolved threads, and an outdated-anchor rule that keeps
  the quoted original text rather than silently deleting the
  discussion. Completes roadmap action 36.

- Patterns catalogue: new Theme selection row in
  `catalog/patterns.md` — light, dark, and system-following
  choices with an immediate undoable preview that loses no
  entered input, a saved preference that survives visits and
  keeps overriding the system theme, a system-following
  choice that applies system changes at once, and contrast
  checked in every theme. Completes roadmap action 40.

- Roadmap: three new improvement actions (profile and
  account menu, recently viewed, invitation response) and a
  refreshed coverage matrix (breadcrumb navigation,
  annotation and comment thread, and theme selection
  promoted to full).

- Resources: 4 new source records (271 total): breadcrumb
  navigation guidance (two records), discussion comments
  guidance, and dark-mode toggle guidance.

- Patterns catalogue: expanded Filtering and sorting row in
  `catalog/patterns.md` — compact-screen faceted search rules:
  sticky filter control with an active count and sort kept
  separate, bottom sheet for a few facets and a full-screen
  panel for long facet lists, deferred apply with a live result
  count, facet counts recalculated after each selection and
  built only from currently obtainable items, applied filters
  kept visible as removable chips, whole labels tappable at
  the standard target size, typed or preset range inputs
  beside sliders, and swatches for colour choices.

- Resources: 2 new source records (267 total): mobile
  faceted search guidance and faceted search best practices.

- Patterns catalogue: new Content reporting and blocking row in
  `catalog/patterns.md` — report from the item itself with a
  plain reason choice, immediate hide for the reporter, a stated
  outcome and check-back place, blocking that hides the blocked
  party everywhere at once without revealing the reporter, a
  blocked list with unblock, and a review path for a decision in
  error. Completes roadmap action 32.

- Patterns catalogue: new Language and locale selection row in
  `catalog/patterns.md` — language names in their own language,
  no flag standing for a language, stated current-session or
  saved-preference scope, same-page switch with entered input
  and drafts kept, immediate undoable preview, and item-by-item
  fallback that never strands the person on an unreadable page.
  Completes roadmap action 33.

- Patterns catalogue: new Scheduled action row in
  `catalog/patterns.md` — plain-words scheduled time with zone
  where it matters, a returnable scheduled list, edit and cancel
  until the run with content and time edits kept independent, a
  single confirmation once the action runs, and missed or failed
  runs reported with cause and a retry path rather than silently
  dropped. Completes roadmap action 34.

- Roadmap: three new improvement actions (breadcrumb
  navigation, account recovery, theme selection) and a refreshed
  coverage matrix (content reporting and blocking, language and
  locale selection, and scheduled action promoted to full).

- Resources: 3 new source records (265 total): content
  reporting and blocking guidance, language selector design
  guidance, and scheduled message editing guidance.

- Patterns catalogue: new Account switcher row in
  `catalog/patterns.md` — the trigger always names the active
  account in text, the list marks the active account in text
  as well as in shape, a switch keeps the person in the same
  place where that place exists for the new account, data,
  drafts, and settings never carry across a switch unless
  moved explicitly, signed-in accounts stay signed in after a
  switch, and signing out of one account never signs out of
  the others unless chosen explicitly.

- Resources: 1 new source record (262 total): account and
  app switcher guidance.

- Patterns catalogue: new Payment failure recovery row in
  `catalog/patterns.md` — a failed payment keeps the person in
  the same checkout with the order intact, states the failure
  in plain words with an actionable cause where known, offers
  a retry only where it can succeed plus another eligible
  method on the same screen, checks the real status before
  any second attempt so one order is never charged twice,
  and holds a pending payment with a stated status check
  rather than showing failure prematurely. Completes roadmap
  action 35.

- Roadmap: three new improvement actions (payment failure
  recovery, annotation and comment threads, what's-new
  announcement) and a refreshed coverage matrix (payment
  failure recovery promoted to full).

- Resources: 3 new source records (261 total): payment
  failure recovery guidance, anchored comment thread
  guidance, and in-product update announcement guidance.

- Primitives catalogue: Switch row in `catalog/primitives.md` —
  keep the switch beside its label, never at the far edge of a wide
  row, with the switch immediately beside the label on wide desktop
  columns so label and control stay visible together under
  magnification, and label on the left with the switch on the right
  on narrow columns; never use a switch for an action that needs
  confirmation or cannot be undone.

- Resources: 1 new source record (258 total): switch placement and
  use guidance.

- Patterns catalogue: new Saved-item collection row in
  `catalog/patterns.md` — save with one action, saved state shown
  wherever the item appears, named collections with rename and
  delete controls, stated private or shared scope, and a plain
  statement when the original item changed or was removed, with
  a nearest available alternative rather than a silent drop or
  swap. Completes roadmap action 26.

- Patterns catalogue: new Bulk action row in
  `catalog/patterns.md` — stated scope (page, filtered set, or
  all matching items) before acting, confirmation summarising
  action, count, and scope with skipped items named, per-item
  failures reported separately with cause and retry path, failed
  items kept selected for retry, whole-batch undo where the
  action is reversible, and a partial success never reported as
  a full success. Completes roadmap action 27.

- Patterns catalogue: new Rating and review submission row in
  `catalog/patterns.md` — structured rating with an optional
  written review, keyboard-operable steps labelled in words,
  public and moderated parts stated before submitting, a stated
  edit window with moderation on edit, reasoned moderation
  decisions with a revise path, and no gating of core features
  behind a rating or reward for one. Completes roadmap action 28.

- Resources: 3 new source records (257 total): favourites
  pattern guidance, bulk-action scope and partial-failure
  guidance, and content review and rating guidance.

- Roadmap: three new improvement actions (content reporting and
  blocking, language and locale selection, scheduled action) and
  a refreshed coverage matrix (saved-item collection, bulk
  action, and rating and review submission promoted to full).

- Patterns catalogue: new Bypass link row in
  `catalog/patterns.md` — first-focusable link, visible on
  focus, that moves focus (not just the view) to the main
  content or to a task-specific target such as a checkout
  form, with a visible focus indicator landing on the target.

- Patterns catalogue: new Review prompt row in
  `catalog/patterns.md` — ask only after a clear success moment
  and repeated value, never on first launch, during a task, during
  payment, or after an error; use the system review prompt where
  one exists, never gate a feature behind a rating or reward one,
  suppress the prompt while a support issue is open, treat a
  suppressed prompt as a declined opportunity, and keep a quiet
  manual review route in settings or about.

- Patterns catalogue: new Inline editing row in
  `catalog/patterns.md` — single-value low-risk changes inline,
  multi-field or high-stakes edits in a dedicated surface,
  keyboard contract for entering, committing, and cancelling
  edits, validation that keeps the editor open with a named
  problem, and announced edit-mode transitions with a visible
  focus indicator on the live cell.

- Patterns catalogue: new In-product help row in
  `catalog/patterns.md` — one help entry reachable from every
  screen, suggestions following the current screen and task,
  in-place search that preserves entered input, answer-first
  single-task articles, escalation carrying task context when
  search finds nothing, and per-article feedback marking weak
  articles for rewrite.

- Patterns catalogue: new Share link row in
  `catalog/patterns.md` — access scope and expiry stated before
  sharing, named access as the default for sensitive items,
  confirmed copy state with a manual fallback on failure,
  expired or revoked links explained with a request-access path,
  and one-step revocation where access is named.

- Patterns catalogue: new Second-factor sign-in row in
  `catalog/patterns.md` — strongest method first with all methods
  listed plainly, full paste support for codes, resend timer
  stating the destination, attempt count without revealing
  failures, an always-visible single-use backup-code path,
  opt-in trusted-device choice, and enabled only after a code
  verifies successfully.

- Patterns catalogue: Offline-first sync row in
  `catalog/patterns.md` extended with two rules — derive
  the shown sync status from queue progress and real
  request outcomes rather than from a connectivity signal
  alone, and restrict optimistic display to reversible
  edits, keeping actions with lasting consequences marked
  unconfirmed until the server confirms them and never
  clearing entered input until the local copy is durable.

- Patterns catalogue: File upload row in
  `catalog/patterns.md` extended with a reuse-first rule —
  where a suitable file is already held, offer it as a
  one-step reuse choice naming the file and its source,
  with a plain decline-and-upload-different-file path and
  no silent reuse; a held file that no longer meets the
  format or recency requirements is flagged before any
  upload is requested.

- Patterns catalogue: Data table row in
  `catalog/patterns.md` extended with column customisation —
  show, hide, and reorder columns to fit the task, the choice
  persisting across sessions where repeated use is likely,
  hiding and reordering never relying on drag alone, and
  resizable columns that expose a value in full rather than
  leaving it truncated.

- Patterns catalogue: new Session-expiry warning row in
  `catalog/patterns.md` — plain time-remaining warning that stays
  visible, never blocks continued work, and is announced to
  assistive technology; a simple keep-working action that preserves
  entered input; an idle limit stated separately from an absolute
  limit that activity cannot extend; entered input saved before
  expiry and restored on return to the same place or to a saved
  draft with a clear restore step. Completes roadmap action 23.

- Patterns catalogue: new Data export row in
  `catalog/patterns.md` — common formats the person can actually
  open elsewhere, includes and excludes stated before starting,
  real progress with named stages and a stated download-link
  lifetime, background running with a status check where leaving
  does not cancel the export, and a partial failure that names
  what exported and what did not with a retry for the missing part
  only, never a silent short file. Completes roadmap action 24.

- Patterns catalogue: new Account deletion row in
  `catalog/patterns.md` — deletion from the same channel used to
  sign up, effect stated before confirmation including what is
  kept and why, an export offered before deletion starts,
  sign-out everywhere on request, a stated grace period with a
  plain undo path that restores the account whole, and written
  confirmation once removal completes. Completes roadmap action 25.

- Resources: 4 new source records (245 total): session-timeout
  data-loss guidance, session-timeout warning guidance, transfer
  progress and partial-result guidance, and account-deletion
  grace-period guidance.

- Patterns catalogue: expanded Paywall and upgrade prompt row in
  `catalog/patterns.md` — explicit trial offer statement (whether a
  trial is included, its length, the price that follows, and the
  first charge date), trial choice kept separate from purchase
  confirmation so changing a trial cannot silently commit the person
  to an auto-renewing charge, a visible trial timeline with a
  reminder before the first charge, and a side-by-side plan
  comparison in the same price units with the total for the billing
  period. New source record (241 total): paywall trial-offer
  guidance.

- Patterns catalogue: expanded Data visualisation row in
  `catalog/patterns.md` — point-by-point chart explorer mode entered
  from the plot area, with arrow-key movement between neighbouring
  data points, keyboard-reachable legend selection, zoom, and search,
  the focused region kept visible when zoomed, and movement geometry
  following the chart type (free for scatter plots and maps, along
  one axis and within series for line, area, and stacked charts,
  along the horizontal axis only for waterfall, small-multiple, and
  grouped-column charts). New source record (240 total): keyboard
  chart-explorer guidance.

- Patterns catalogue: new Conversation branching row in
  `catalog/patterns.md` — branching from any message with the
  original thread preserved, intent labels and a branch list or tree,
  editing or re-requesting creates a branch instead of overwriting
  history, one-at-a-time walking with side-by-side comparison before
  carrying content across, and archiving for stalled branches. New
  source record (239 total): conversation branching guidance.

- Patterns catalogue: new Install prompt row in
  `catalog/patterns.md` — offer installation of a web app only after
  engagement (a completed task or a return visit), never on first
  load, on exit, or repeatedly after a dismissal; a dismissal stays
  dismissed with a quiet persistent route kept instead, the concrete
  benefit stated beside a single primary action, manual steps where
  the platform offers no prompt event, and success confirmed with the
  prompt hidden once installed. New source record (238 total):
  progressive web app install-prompt guidance.

- Patterns catalogue: new Undo and trash recovery row in
  `catalog/patterns.md` — an immediate undo offer after every
  destructive action restoring the item to its original place, undo
  alone for easily repeated actions, confirmation plus the trash
  safety net for wider effects, a stated retention period that is
  never silently shortened, parent-child restore rules, and a
  separate permanent-delete step stating exactly what is lost.
  Completes roadmap action 16. Cross-zone scheduling rules added to
  the Calendar and scheduling row — organiser and attendee zones
  stated where they differ, ambiguous or repeated times around zone
  transitions flagged before booking, recurring events pinned to a
  named zone with a preview of local-time changes across transitions,
  and edit scope stated as series zone or local zone. Completes
  roadmap action 17. Tablet layout: multitasking and split-window
  rules in `layouts/tablet.md` — a stated primary pane, lossless
  drag between panes, resize as a continuity event, saved app pairs,
  and an upfront statement when an app cannot run in a pane.
  Completes roadmap action 18. Roadmap actions 23-25 added for the
  next cycles: session-expiry warning, data export, and account
  deletion. New source records (237 total): reversible-action
  recovery guidance, cross-timezone scheduling guidance, and tablet
  split-screen guidance.

- Patterns catalogue: data-table sort-state rules in
  `catalog/patterns.md` — an unsorted column shows a neutral
  indicator distinct from ascending and descending, the current
  direction is visible in the header and announced to assistive
  technology, multi-column sort states its column order and uses a
  unique field as the final tie-breaker so paging stays stable,
  sorting moves to the server once the set exceeds what the client
  can sort without lag, and the sort survives paging and filtering.
  Completes roadmap action 19. New source records (234 total):
  data-table design guidance, accessible form validation and error
  recovery, contextual onboarding guidance, and empty-state design.
  Roadmap actions 20-22 added for the next cycles: form validation
  timing, contextual guidance, and an empty-state static fallback.

- Conversational interfaces trend: voice correction and reconnect
  rules in `trends/2026/conversational-interfaces.md` — a genuine
  correction cancels any pending action and is kept as the current
  instruction with the old answer never resumed, playback after a
  dropped connection is treated as unknown unless a receipt proves
  it, and a reconnected request is reconciled before retrying so it
  never takes effect twice. New source record (230 total): voice
  turn-taking and recovery guidance.

- Authentication layout: biometric sign-in rules in `layouts/auth.md` —
  offer biometric sign-in only after a first successful sign-in rather
  than during registration, treat the operating-system prompt as owned
  by the system, show the option only where the device can use it,
  always keep a password or PIN fallback visible, treat dismissal as a
  return rather than an error, and state the plain cause with a retry
  on genuine failure. New source record (229 total): biometric
  authentication sign-in guidance.

- Patterns catalogue: new Keyboard shortcut reference row in
  `catalog/patterns.md` — a searchable, context-grouped reference
  reachable from help, searchable by action name and by key, with
  single-character shortcuts limited to the focused component and
  always turn-off or remappable, remapping with a conflict warning
  naming the displaced action and confirmation before replacement, a
  per-group or full reset, changes that apply at once and persist,
  and no shortcut ever being the only route to an action.
  Completes roadmap action 15. New source record
  (228 total): keyboard shortcut guidance.

- Patterns catalogue: new Multi-device handoff row in
  `catalog/patterns.md` — continue a task on another device from an
  explicit resume point offered as a one-tap suggestion, never an
  automatic takeover, resuming at the exact screen and state, stating
  plainly what transferred and what did not, falling back to a
  browser view where the receiving device lacks the app, and
  resolving both-devices-edited conflicts with the sync-conflict
  rules. Completes roadmap action 9. New source record
  (227 total): cross-device task handoff research.

- Patterns catalogue: new Subscription cancellation row in
  `catalog/patterns.md` — cancel in the same channel used to sign up
  with a plain label reachable from billing or account settings, the
  effect stated before confirmation (what ends, when access ends, what
  happens to saved content, next billing date), pause or a cheaper
  plan offered beside cancellation rather than as a gate, plain
  parallel confirmation wording, written confirmation with a resume
  path kept visible until access ends, and no slower-channel
  requirement when sign-up was self-serve. New source record
  (226 total): cancellation-flow research on transparent versus
  obstructive exit paths.

- Settings layout: scope and save-lifecycle rule in
  `layouts/settings.md` — each setting states whether it applies to
  the account everywhere, the current device, the current workspace,
  or a single project, scopes are never mixed inside one group
  without a label, a change affecting other people is stated before
  it is applied, and the change lifecycle is shown plainly as
  pending, confirmed, or failed with a retry that keeps entered
  values. New source record (225 total): settings page design
  guidance.

- Patterns catalogue: new Notification digest row in
  `catalog/patterns.md` — low-urgency updates grouped by thread, type,
  or time window into a scheduled summary with a period label, every
  item individually openable with per-item read state, a person-
  controlled daily, weekly, or no-digest schedule, and a rule never to
  digest a critical or time-sensitive item. Completes roadmap action 12.
  New source record (224 total): notification batching and digest
  strategies.

- Patterns catalogue: new Personalized-content disclosure row in
  `catalog/patterns.md` — when order, content, or recommendations adapt
  to the person, the driving signal is stated in plain words at the
  point of adaptation, the unadapted view is offered beside the adapted
  one, and the adaptation is reversible by changing the signal or
  turning it off, with what cannot be changed stated plainly. Completes
  roadmap action 6. New source record (224 total): transparency and
  control in adapted content.

- Patterns catalogue: new Calendar and scheduling row in
  `catalog/patterns.md` — time scale chosen by planning question with
  context preserved across switches, calendar kept distinct from a date
  picker, predictable day-click effect, distinct available, pending,
  booked, and unavailable slot states, context kept with a nearest
  alternative when a slot becomes unavailable, inspectable recurrence
  rule with stated edit scope, and per-event timezone labels. New source
  record (224 total): user-centred scheduling interface guidance.

- Roadmap: three new improvement actions (saved-filter view, version
  history and restore, keyboard shortcut reference) and a refreshed
  coverage matrix (notification digest, personalized-content
  disclosure, and calendar and scheduling promoted to full).

- Television layout: dual-input focus rule in `layouts/tv.md` — when
  pointer and directional input coexist, pointer movement highlights
  the element under the pointer without erasing the stored directional
  focus, scroll containers and overlays respond to both input modes,
  and returning to directional buttons resumes from the stored focus.
  New source record (221 total).

- Watch layout: staged disclosure for sensitive notifications in
  `layouts/watch.md` — a generic alert first, with the detail revealed
  only after a deliberate action such as a tap; a wrist raise alone
  never reveals sensitive detail, and the ambient, always-on variant
  never shows it either. New source record (220 total).

- Patterns catalogue: new Sync-conflict resolution row in
  `catalog/patterns.md` — side-by-side versions with differing fields
  highlighted, field-by-field merge with a merged preview as the exact
  result to be saved, sensitive fields always asking, deletion-versus-
  edit treated as a conflict, and the local copy kept safe until
  resolved. Completes roadmap action 7. New source record
  (219 total): offline-first conflict resolution guidance.

- Primitives catalogue: new Multimodal input-bar row in
  `catalog/primitives.md` — one bar for text, voice, and media entry,
  a hint naming all three modes, waveform while listening, editable
  transcript before sending, thumbnails with remove and zoom, named
  processing steps, and keyboard and screen-reader parity for every
  mode. Completes roadmap action 5. New source record (219 total):
  multimodal input user-experience guidance.

- "Voice command discovery" section in
  `trends/2026/conversational-interfaces.md` — suggested prompts on
  first use as editable chips, screen-specific example utterances, a
  browsable and searchable capability list, teaching inside replies,
  progressive introduction, and recovery suggestions after a failed
  understanding. Completes roadmap action 8. New source record
  (219 total): voice interface discoverability guidance.

- Roadmap: three new improvement actions (collaborative editing
  presence, draft autosave and recovery, notification digest) and a
  refreshed coverage matrix (sync-conflict resolution promoted to
  full).

- Watch layout: composable glance tiles and a persistent
  live-activity anchor in `layouts/watch.md` — small fixed-size tiles
  (for example 2×1 or 2×2) instead of one full-screen card per datum,
  each tile keeping one datum and one action at full touch-target
  size, and one ongoing-activity tracker anchored at the bottom of
  the face layer and the top of the notification list. New source
  record (216 total).

- Patterns catalogue: new Agent checkpoint row in
  `catalog/patterns.md` — the delegate–monitor–approve–interrupt–
  refine loop, checkpoints that pause execution before irreversible
  actions, approval cards showing the exact payload (recipient,
  change, amount, tool) with approve, edit, or reject decisions, a
  stated autonomy budget for low-stakes reversible actions, recovery
  from a plausible but wrong route, and a decision record.
  Completes roadmap action 1. New source records (215 total):
  human-in-the-loop approval patterns and checkpoint placements.

- "Voice hybrid flows" section in
  `trends/2026/conversational-interfaces.md` — voice-to-initiate
  with physical (tap or biometric) confirmation for sensitive
  actions, visual mishearing repair showing what was heard with
  tappable correction of low-confidence words, confirmation graded
  by stakes, and screen fallback after repeated failures.
  Completes roadmap action 2.

- Container-query responsiveness guidance in `layouts/desktop.md` —
  components adapt to their container's size rather than only the
  viewport, with named containers, verification in full-page,
  sidebar, modal, and dense-dashboard grid contexts, and the size-
  containment caveat. Completes roadmap action 3.

- Primitives catalogue: new "Kinetic type" row in `catalog/primitives.md`
  — text animated through variable-font axes or motion driven by scroll,
  interaction, or state; motion as punctuation for headlines and moments
  only, static-first design with reduced-motion fallback, whole-word
  screen-reader announcements, transform-and-opacity-only animation, and
  a pause or stop control on any looping motion. New source record
  (210 total).

- Patterns catalogue: new machine-composed content disclosure pattern row
  in `catalog/patterns.md` — every system-composed block labelled as
  composed, uncertainty and grounding stated plainly, a visible correction
  path and override control, and an explicit approval step for composed
  decisions with effects outside the screen; cross-checked against the
  trust patterns in `trends/2026/agentic-ux.md` and the disclosure rules
  in `trends/2026/conversational-interfaces.md`. Completes roadmap
  action 4 (added this run). 6 new source records (209 total): agent
  checkpoint design, agentic human-in-the-loop controls, multimodal input
  feedback, voice surface modes, and two late-October 2026 trend roundups.

- "Step trace and tool output" section in `trends/2026/agentic-ux.md`:
  a structured step list for agent runs — one line per step with icon,
  title, optional description, and status; running/error/pending statuses
  with a shimmer while a step runs; expandable and nested lines; links or
  dialog/sheet/drawer/popover detail on demand; keyboard and screen-reader
  support on every expandable line — plus a dedicated code block for
  technical output with a titled action header, line numbers, wrapping,
  diff styling, highlighted lines, and a small size inside traces. No new
  source record (source already recorded 2026-10-21).

- "Accessibility gate for generated interfaces" section in
  `trends/2026/agentic-ux.md`: a release-day accessibility pass for
  agent-rendered markup — freeze before measuring, automated scan first
  then keyboard-only and screen-reader manual checks, explicit WCAG 2.2
  checks (focus never hidden by sticky layers, single-pointer drag
  alternatives, 24 px targets, consistent help, no redundant entry,
  memory-free authentication), native elements over patched-up roles,
  recorded residual risk with an owner, and re-run on every regeneration.
  New source record (203 total).

- Media controls and Haptic feedback primitive rows in
  `catalog/primitives.md`: the transport control set in one reading
  order with 100 ms response confirmation, full keyboard operation,
  captions always available, no auto-playing sound, volume memory that
  never reopens at full; confirm/alert/error haptic intensities always
  paired with a visual or spoken signal, a clear user disable, reduced-
  motion honouring, no loops. Completes roadmap actions 1 and 5. New source
  records.

- Group-conversation rules in the chat and messaging pattern row of
  `catalog/patterns.md`: per-participant read indicators marking each
  person's latest read message in place, collapsible reply threading,
  honest presence states, mentions that notify only the named people
  with name suggestion after the trigger — cross-checked against
  `trends/2026/conversational-interfaces.md`. Completes roadmap
  action 2.

- Granular consent pattern row in `catalog/patterns.md`: per-category
  toggles never pre-checked with one-sentence consequences,
  just-in-time disclosure naming the specific purpose, frictionless
  revocation with immediate effect, an audit trail of decisions —
  cross-checked against the consent signals in
  `trends/2026/machine-experience.md`. Completes roadmap action 3.
  New source records.

- Contrast-verification routine in `trends/2026/dark-mode.md`: test
  every text/background pair against both token sets, verify muted and
  disabled text at its used size, define forced-colours-mode behaviour
  with opaque fallbacks for elevation steps, place text over
  photography on scrims tested against worst-case brightness, and
  re-check whenever a new surface or accent is added. Completes
  roadmap action 4.

- Research-driven additions from the deep review: Ask/Infer/Defer/
  Confirm form-collection rules and the low-risk-only boundary for
  smart defaults in the Form flow row of `catalog/patterns.md`;
  unknown-outcome error group, restricted-message and failure-copy
  rules in `catalog/states.md` (verify-before-retry, never reuse the
  zero-item message for a load failure, restricted messages never
  imply a workaround); September 2026 WCAG 3.0 draft structure in
  `trends/2026/standards-outlook.md` (one conformance level, six
  reporting tiers, four impact tags); spatial interaction ergonomics
  in `trends/2026/spatial-interfaces.md` (gaze targeting with
  intent-confirming hover, lap-level micro-gestures, positional audio
  anchors). 8 new source records (202 total).

- Material-meaning rule in `catalog/primitives.md`: material qualities must
  carry meaning rather than decorate — a reflective surface suggests
  importance, a soft surface approachability, a firm high-contrast control
  stability or authority; affordances stay legible so users can tell what
  they can tap, drag, open, or change. Reflects an October 2026
  design-direction review. New source record.

- Payment-method selection rule in `layouts/ecommerce.md`: a tiled grid for
  four or fewer methods (each tile shows the method's mark and label at a
  glance), a vertical list once the count exceeds four — reflecting an
  October 2026 platform-level rollout that switched payment layouts
  automatically by method count. New source record.

- Runtime-assembly decision rule in `trends/2026/machine-experience.md`:
  when an interface is composed at runtime, design decisions must be
  recorded as explicit machine-readable constraints (allowed
  components, order, density, what may not change), because decisions
  that are only implied collapse to the median default. New source
  record.

- Horizon note in `trends/2026/standards-outlook.md`: the W3C Design
  Tokens Format Module (v2025.10) formalises token architecture into a
  platform-agnostic JSON format; multi-year design-system foundations
  should author tokens in that machine-readable form so automated
  assembly and restyling tooling consumes one deterministic source and
  cannot drift from the documented semantics, including accessibility
  constraints. Source already recorded in `resources/sources.json`.

- `resources/libraries.md`: GOV.UK Frontend listing — public-service
  design system; new components ship under lifecycle statuses such as
  "Trial" while usage guidance is gathered; current line v6.6.0
  (October 2026) refines the character count component. New source
  record.

- Internationalization section in `catalog/primitives.md`: right-to-left
  mirroring rules with a never-mirror list, directional-icon rules,
  logical properties, text-expansion budgets, locale-aware
  date/number/currency formatting and sorting, mixed-direction text,
  and direction testing. Completes roadmap action 1. New source
  records.

- Third worked example `examples/onboarding/`: stated step total,
  one task per step with a prefilled smart default, always-available
  skip with a resume panel for skipped steps, sticky thumb-reach action
  bar for compact screens, and all seven states demonstrated.
  Completes roadmap action 2.

- Machine-experience deepening in `trends/2026/machine-experience.md`:
  structured-data summaries for agent readers, explicit task
  affordances, typed errors carrying retryable/hint/partial-result
  fields, consent signals with human confirmation for high-risk
  actions, human-first ordering guarantees, idempotent operations, and
  a machine-legibility release checklist. Completes roadmap action 3.
  New source records.

- Maz-UI listing in `resources/libraries.md`: a component set shipping logical
  direction by default (`start`/`end` instead of `left`/`right` for props,
  slots, and style hooks) so layouts mirror correctly under right-to-left
  settings, plus a theming overhaul on a perceptually uniform colour scale
  with per-component token overrides. Source already recorded.

- Worked-example rule for the pre-populated empty-state variant in
  `catalog/states.md`: a pre-filled sample, clearly marked as an example
  with one action to adopt it, teaches the shape of the result before
  commitment; where a sample is impossible, show a faded preview of the
  populated state behind the call to action. New source record.

- Pre-populated empty-state variant in `catalog/states.md`: a fourth
  variant alongside first-use, naturally empty, and restricted-or-failed
  — when available context suggests what the user is likely to want, the
  area offers suggestions instead of a blank screen; suggestions stay
  visually distinct from real items, are easy to dismiss, and are never
  stored as user data. Two new source records.

- Machine-experience trend: machine-readable intent metadata in
  `trends/2026/machine-experience.md` — components marked as required
  safety controls or removable convenience, so automated screen assembly
  cannot strip confirmations, dependent-selection steps, or disclosure
  checks; accessibility constraints travel with the component. New
  source record.

- Translucency content-layer rule in `trends/2026/spatial-interfaces.md`:
  keep translucent materials on navigation and controls, not the content
  layer — contrast shifts as content scrolls beneath translucent
  surfaces, so text- and number-dense screens stay opaque, with opaque
  variants under the reduce-transparency preference. New source record.

- Deep editorial review: new `layouts/automotive.md` — glance-budget
  layout for driving interfaces (two-second glance and twelve-second
  task budgets, one question per glance, stable information positions,
  0.25 s input response, 76x76 dp targets, 32/24 dp text, physical
  controls for essential functions, day/night modes, distraction
  suppression while moving, one-handed gestures), with all seven
  states. New source records (findings 1–2).
- Patterns catalogue: three new pattern rows in `catalog/patterns.md` —
  map comparison (hover notes, visited markers, small multiples,
  peel-back swipe, pop-up versus panel, rich markers), chat and
  messaging (capabilities stated up front, quick actions, progressive
  streaming with stop control, inline error on the failed bubble,
  offline queue with visible banner, live regions, 44 px targets),
  and list navigation (infinite scroll for exploration, pagination
  for goal-oriented tasks, load-more as the safe default,
  place-restoring URL handling, paginated crawler fallback); the
  Wizard row strengthened with total step count up front,
  non-interactive future steps, contextual forward labels,
  data-preserving back, vertical steppers on narrow screens, and
  save-and-resume. New source records (findings 5–8).
- Primitives catalogue: new `Date picker` row in
  `catalog/primitives.md` — lightest control per intent, seven
  day-cell states distinguishable without colour alone, typed entry
  as a first-class path, ranges as their own pattern with explicit
  commit, timezone-explicit times, presets, and a full keyboard
  contract. New source records (findings 10–11).
- Layout deepening: dashboard KPI rules in `layouts/dashboard.md`
  (three-slot tiles, grayscale readability, 3:1 density ratio,
  always-visible filter chips, cadence matched to the decision cycle,
  stated last-updated time); kiosk accessibility rules in
  `layouts/kiosk.md` (assistive entry point usable without vision,
  multi-sense time alerts with extension, 800–1600 mm reach bounds,
  one-tap session reset, offline fallback, speech-available
  receipts). New source records (findings 3–4, 9).
- Trends: new `trends/2026/dark-mode.md` — dark greys over pure black,
  type adjustments, elevation over shadows, redesigned accents,
  semantic token contract, system default with user override,
  200–300 ms switch honouring reduced motion; APCA
  perceptual-contrast note in `trends/2026/standards-outlook.md`
  (0–120 lightness score, polarity-aware, 90/75/60/45 thresholds,
  test new palettes against both systems) plus the assistive
  entry-point principle. New source records (findings 12–13).
- Roadmap: exactly three new improvement actions (deepen the
  machine-experience trend file, add a media-controls primitive row,
  extend the chat pattern with group-conversation rules); coverage
  matrix refreshed (chat and messaging, map comparison, list
  navigation, stepper promoted to full); completed actions 3–6 moved
  here: search-health evaluation checklist in the Search pattern row,
  focused/selected/expanded/warning supporting-state rows in
  `catalog/states.md`, the WCAG 3.0 standards-outlook horizon note,
  and the modular-card-grids deepening (fixed size tiers by
  importance, density as a grid property, reorder feedback with
  plain-text announcements).
- Primitives catalogue: new `Shape` row in `catalog/primitives.md` —
  native geometric shape control (path coordinates, border geometry,
  corner presets such as bevel, notch, scoop, and squircle) as a
  first-class primitive, with rules that keep shape decorative
  (hit target, reading order, and focus order unchanged), prefer
  system corner presets, and require a rectangular fallback on
  platforms without native shape support. New source record
  (164 total).
- Component libraries: new `Accessible Components Library` listing in
  `resources/libraries.md` — a small v1.0.0 accessibility-documented
  component set whose per-component requirements are mapped to WCAG 2.2
  success criteria and grouped into ten themes, with test scenarios and
  assistive-technology compatibility notes. New source record (163 total).
- Patterns catalogue: three new pattern rows in `catalog/patterns.md` —
  notification escalation (urgency-to-pattern-and-channel scale: badge,
  toast, banner, notification centre, modal, full-screen dialog;
  nothing critical lives only in a toast; notification-debt rule
  against high-urgency patterns on low-urgency events), offline-first
  sync (durable mutation queue with identifiers and attempt counts,
  granular syncing / local-changes-pending / stale states,
  optimistic updates marked pending until reconciled or rolled back,
  visible sync-status area with retry and freshness indicators), and
  file upload (5–10 MB chunking with per-chunk retry, per-file queue
  items with pause/retry/remove, progress accurate after resume, full
  keyboard operability with state announcements). Search row extended
  with typeahead rules (instant results, per-row context, scope filters).
- Patterns catalogue: new command-palette pattern in
  `catalog/patterns.md` — one standard summon shortcut, autofocus on
  open, verb-led commands with forgiving subsequence matching and
  synonyms, grouped typed results with unscathed scope information,
  recents in the blank state, stable selection while results stream,
  safe execution ordering, full keyboard operation with focus returned
  to the trigger. Cross-linked from the shortcut rules in
  `layouts/desktop.md`. Completes roadmap action 5.
- Interface catalogue: new automotive HMI entry in
  `catalog/interfaces.md` — two-second glance and twelve-second task
  budgets as hard rules, essential functions on tactile physical
  controls, contextual minimalism by driving conditions, voice for
  secondary tasks, and adaptive narrowing as attention demands rise.
- Functional motion: informational-versus-decorative motion rules in
  `trends/2026/functional-motion.md` — informational motion (progress,
  focus) keeps moving without large transforms; decorative motion is
  gated behind a no-preference check so it fails closed; auto-playing
  content over five seconds always gets a visible pause control.
- States catalogue: focus-indicator strengthening in
  `catalog/states.md` — 3:1 contrast minimum against adjacent colours,
  outline in system colours for forced-colours mode, and root scroll
  padding matched to fixed chrome so focused controls are never fully
  hidden behind sticky elements.
- Spatial trend: glass-layer constraints in
  `trends/2026/spatial-interfaces.md` — no layered translucent
  surfaces, translucency disabled under high-contrast settings with an
  opaque default, and default opacities treated as
  accessibility-tested values.
- Libraries: web-components refresh in `resources/libraries.md` — a
  successor web-components library entry (component count, palettes,
  cascade layers, SSR, commercial additions) and the unstyled-primitives
  direction with token-based theming, cross-linked to the headless
  behaviour primitive.
- Fifteen new source records in `resources/sources.json` (162 total):
  command-palette and search UX, notification urgency mapping,
  offline-first stores and sync, resumable uploads, automotive HMI,
  web-component library succession, unstyled primitives, reduced-motion
  nuance, focus indicators, and glass theming.

### Fixed

- Primitives: merged the two identical Media effect rows in
  `catalog/primitives.md` into one canonical row. Completes roadmap
  action 6.

- Patterns catalogue: new data-visualisation pattern in
  `catalog/patterns.md` — match the chart type to the story, takeaway
  titles, direct data labelling, colour never alone, a text alternative
  stating the key insight, the underlying data offered as a table,
  keyboard-operable interactive charts, and charts not mirrored in
  right-to-left layouts. Completes roadmap action 4 (added this run).
- Roadmap: three new improvement actions ordered by coverage impact —
  the data-visualisation pattern (implemented this run), a
  command-palette pattern for `catalog/patterns.md` with a cross-link
  from `layouts/desktop.md`, and a merge of the two identical Media
  effect rows in `catalog/primitives.md`; both left to the deep cycle.
- Five new source records in `resources/sources.json` (147 total):
  interface internationalization guide, bidirectionality mirroring
  guidance, card grid density guidance, CSS grid layout reference, and
  accessible data-visualisation guidance.

- States catalogue: new theme-preference state rules in
  `catalog/states.md` — automatic mode re-reads the live system
  preference on every load instead of freezing a resolved value; the
  configured theme is authoritative over stale or foreign stored values;
  label, stored value, and applied theme agree before first paint.

- Primitives: new button-group entry in `catalog/primitives.md` —
  shared container for related buttons with a single connected shape,
  grouped and segmented variants, rules for related actions only, visible
  and announced selection state, subtle shape changes, and a reduced-motion
  cross-fade instead of spring or morph motion.

- Layouts: responsive data-table strategies in `layouts/dashboard.md` —
  horizontal scroll with a frozen leading column, column dropping by
  priority, priority-plus disclosure, and card transformation, with
  shared rules for state stability, focus order, labelled card values,
  and truncation. Completes roadmap action 1.
- Layouts: new `layouts/onboarding.md` — success action first, welcome
  modal removed, one question per step, deferred sign-in, skip-and-return
  with persisted progress, smart-default and prefill rules consolidated
  from `catalog/patterns.md`, sample data over blank slates, progressive
  disclosure with intent, mechanism-agnostic guidance, measurable
  activation, and compact-screen rules. Completes roadmap action 2.
- Layouts: new `layouts/desktop.md` — menu bars with keyboard patterns,
  mnemonics, shortcut rules, context-menu rules, drag and drop as a
  progressive enhancement with a required non-drag path, multi-window
  management, density rules, and narrow-window bands. Promotes Desktop
  from partial to full in the coverage matrix. Completes roadmap action
  3.
- Interface catalogue: desktop application row now cross-links
  `layouts/desktop.md`.
- Seven new source records in `resources/sources.json` (141 total).

- States catalogue: focus-obscurity rule — keyboard focus must stay
  visible above fixed overlays such as sticky headers, consent controls,
  chat launchers, and banners; scrolling a control into focus lands it
  fully clear of any fixed chrome.
- Source record for the October 2026 web design trends roundup in
  resources/sources.json.
- Functional motion: expressive shape-morph reduced-motion rule — variants
  must disable spring and bounce physics intensity and component shape
  morphing themselves, since zeroing the duration leaves the physics alive;
  the reduced state ships the static resting shape.
- Layouts: new `layouts/watch.md` — glance-first rule (one datum or
  decision per screen, 2–5 second tasks), two-tap rule with phone
  companion overflow, percentage-based round-display margins, finger-size
  targets with crown or bezel as the primary scroll mechanism, explicit
  overflow button, haptic-first confirmation, and an independent ambient
  always-on variant. Completes roadmap action 4.
- Spatial trend: spatial page patterns — multi-window contract with
  per-window fallback modes (inline versus drop), priority ordering when
  panel slots run out, tiered viewing modes, proxemic rings
  (intimate 0–0.5 m, personal 0.5–1.2 m, social 1.2–3.7 m), and the
  1.25–5 m comfort band. Completes roadmap action 2.
- Interface catalogue: remote-control input section — directional-pad
  first as the common denominator, pointer remotes without pad-exclusive
  actions, touch-surface remotes on the focus behaviour, scroll-wheel mapping,
  low-fatigue focus order; display-side television rules stay in
  `layouts/tv.md`. Completes roadmap action 3.
- States catalogue: error-state groups — presentations grouped by the
  next action (input rejected, session or permission lost, conflict or
  gone, rate-limited, server error, offline or timeout with visible
  queuing); permission-denied now names who can grant the access.
- Dashboard layout: data-table rules — grouped loading (headers
  immediate, body skeleton rows, 50–100 ms stagger) and row actions under
  a single overflow menu with destructive actions guarded and separate.
- Conversational trend: mandatory automation disclosure — identity,
  purpose, recording notice, opt-out, and path to a person stated up
  front in the caller's language, repeated after transfer, never claiming
  to be human; false-interruption recovery from the last confirmed-played
  boundary with stale results discarded.
- Patterns catalogue: permission-request row — never nag within the same
  session after a denial; a single in-app screen listing all permissions
  with one-tap revocation. Comparison row — cards when few real
  differences, tabs, accordions, or a collapsible matrix when the feature
  list is long. Onboarding row — smart defaults from location, common
  choice, or past behaviour; editable, validation deferred, standard
  autocomplete tokens, no defaults for decisions needing deliberation.
- Roadmap: actions 1–4 completed and three new actions added (responsive
  data-table strategies, onboarding layout file, desktop application
  layout file); coverage matrix promotes remote input and spatial to
  full.

### Changed

- Consolidated the duplicated seven-state tables and pre-publish
  checklists across 27 files: each file now points to
  `catalog/states.md` for canonical state definitions and keeps
  file-specific state notes; the canonical publishing checklist lives in
  `CONTRIBUTING.md` with per-file checks tailored to each file's subject.
  Completes roadmap action 1; `check_quality.py` reports zero duplicate
  paragraphs.

- Layouts: barely-there restraint direction for dashboards — on data-and-trust surfaces, extreme restraint signals seriousness: one typeface doing most of the work, hairline low-opacity borders, structure from white space and typographic weight instead of boxes and shadows; a two-to-three-tone palette; treated as a fit decision that suits operational overviews and fits poorly where warmth or character must come through.

- Patterns catalogue: simplified-view pattern — an on-demand simplified
  version that hides non-essential features and shortens text, easy to
  enter and easy to leave; content on critical paths is marked for
  simplification (data-simplification attribute) so personalization tools
  can reduce it; extra features stay discoverable, never permanently
  removed.
- Trends: anchored-popup sizing rule — popups default to the trigger's
  width; widen only when the content needs the room; re-anchor after
  resize so the overlay stays aligned with its trigger.
- Patterns catalogue: comparison pattern — fixed criterion order, three to
  four option columns, plain audience labels, "everything in the previous
  tier, plus" summaries, differences-only toggle, gentle winner marking
  with shading plus a text cue (never colour alone), computed deltas,
  explicit metric direction, sticky labels and decision row, annual saving
  spelled out. Completes roadmap action 2.
- Patterns catalogue: permission-request flow pattern — two-stage flow
  (custom pre-permission rationale stating the concrete value, system
  dialog only after a positive response), asked in context and never on
  first launch, one permission at a time, graceful denial into a
  feature-limited experience, plain explanation and settings route on
  permanent denial; cross-linked from the permission-denied row in the
  states catalogue. Completes roadmap action 3.
- Patterns catalogue: search-results pattern — search narrows by intent and
  filters by attribute; ordered no-results recovery (spelling suggestion,
  scope broadening, removable carried filters, create action); exact
  query-and-filter echo with no silent clearing; mirrored filter chips;
  reset clears filters but keeps the query; facet placement with live
  result counts.
- Patterns catalogue: data-table grouped-loading and cell-action rules —
  loading state per section rather than whole-table only, expanded rows
  aligned to the visible viewport, cell-level actions combining one link
  with one or two adjacent actions.
- Layouts: new tablet layout file (`layouts/tablet.md`) — window size
  bands (compact under ~600dp, medium 600–840dp, expanded 840–1200dp),
  navigation switching with width (bottom bar, rail around 600dp,
  permanent drawer around 840dp), two-pane list-detail threshold,
  supporting-pane splits, orientation-change continuity, and
  posture-aware foldable rules (tabletop, book, no interactive elements
  across the fold, in-progress state preserved). Completes roadmap
  action 4.
- Television layout: deepened 10-foot rules — type minimums (~12sp minimum,
  18sp default, ~24pt practical floor at 3 m), no thin typefaces, light
  text on dark backgrounds, ~5% safe-area margin (27 px top/bottom,
  48 px left/right on 1080p), centre-weighted content, real-distance
  testing from ~3 m, near-white #f1f1f1 to reduce flicker, per-variant
  remote input planning.
- Landing layout: outcome-first hero rules — named audience and measurable
  outcome headline, one primary action with a risk reducer, proof before
  first scroll, product shown in motion, decision-mirroring section order,
  three-field form discipline with multi-step forms for longer asks.
- Authentication layout: passkey-first flow — passkeys in the username
  autofill dropdown via conditional mediation, visible fallback chain
  (passkey, app push, email magic link, email code, SMS last), one-time
  enrollment timing, labelled QR cross-device context, credential
  management page with rename and revoke.
- Settings layout: sidebar-over-icon-grid navigation, edit chrome matched
  to stakes, settings-search design rules (20+ field heuristic, synonym
  matching, section and current-value results, zero-result logging), and
  a danger-zone pattern with effort-graded confirmation.
- Interfaces catalogue: wearable interfaces section — 2–5 second task
  window, one primary item per screen, two-tap overflow to the phone app,
  non-scrollable glanceable tiles, 38–48dp targets, swipe and crown
  navigation, haptic-first confirmation, round-first margins, ambient
  always-on state.
- Conversational interfaces trend: interruption-budget section — the
  interruption budget is separate from the response-latency budget;
  200–300 ms stop pipeline with an explicit interrupted state; learned
  turn-taking over bare silence thresholds; chunked turn-taking rhythm;
  voice-plus-screen channel fusion; spoken fallbacks in voice-only
  contexts.
- Functional motion trend: reduced-motion swap rules — ship a deliberate
  final static state per effect, swap movement for calm (keep the fade,
  drop the travel), slower essential spinners (~1.5 s), visible
  pause-animations control.
- Agentic interfaces trend: six trust patterns across the action lifecycle
  (intent preview, autonomy dial, explainable rationale, confidence
  signal, action audit and undo, escalation pathway) and the
  orchestration surface with post-action receipts.
- Trends: new spatial interfaces file (`trends/2026/spatial-interfaces.md`)
  — comfort zones by gaze angle, distance placement tiers, flat versus
  curved panel choice, per-component capability tiers with 2D fallbacks,
  translucent-panel contrast testing and battery discipline; cross-linked
  from `catalog/interfaces.md`.
- Primitives catalogue: headless behaviour primitive — behavioural
  guarantees listed separately from visual styling; and form-builder
  confirmation rule — per-part keyboard coverage with an explicit
  confirmation step for high-stakes popovers.
- States catalogue: loading-state rules — skeletons reserved for waits of
  roughly 1 to 10 seconds, layout-matched placeholders with a spinner
  fallback when layout is unknown, per-placeholder replacement as content
  arrives, empty states never shown during fetch, static reduced-motion
  variants, and assistive-technology announcements for loading status.

- Functional motion trend: native platform capability convergence section —
  anchor positioning for tethering tooltips, menus, and popovers to their
  trigger with a static-placement fallback; scroll-driven animation
  timelines animating transform and opacity only so motion stays off the
  main thread; view transitions for document-to-document navigation;
  native dialog and popover semantics for overlays.
- Primitives catalogue: target-size audit rules — audits separate the 44 px
  aspiration from the 24 px requirement; a finding records page, viewport,
  target, clickable dimensions, nearby controls, exception analysis, and user
  consequence; remediation enlarges the hit area, increases spacing, or
  changes the shared component; retesting happens after the change ships,
  including responsive states.
- States catalogue: grouped action-state rule — one component owns an
  action's idle, loading, and success presentations and the transitions
  between them, instead of scattering state logic across icons, labels,
  and handlers; transitions announce to assistive technology, dimensions
  stay fixed while loading, and focus returns when the success
  presentation clears.
- Conversational interfaces trend: author-side validation gate for rendered
  interface answers — validate each interface tree against the registered
  component set before shipping; unknown components are caught when the
  tree is produced, not at render time; forms may submit only to approved
  destinations; the check stays cheap enough to run on every tree.
- Interfaces catalogue: new extension interfaces section — the inline
  overlay replaces the classic click-icon dropdown flow: anchor the
  floating panel to the cursor or the target element, show results next
  to their source, dismiss cheaply returning focus to the anchor, build
  with a web component and closed shadow root (not iframes), defend
  against host pages on shadow DOM/z-index/scroll, size to content, full
  keyboard access.
- Functional motion trend: scroll-triggered animation rule — content
  revealed by scroll position stays available to screen-reader and keyboard
  users; scroll position never gates content alone.
- Primitives catalogue: citation card primitive — source label, excerpt,
  open-source link, optional page or timestamp reference; one card per
  source, evidence placed beside the claim it supports, excerpts never
  invented, long excerpts collapsed behind an expand control.
- Layouts: new embedded display layout file (`layouts/embedded.md`) —
  fixed-size canvases, bright-light contrast rules (800-1500+ nit panels
  paired with anti-reflection treatment, readability starting at the glass
  layer), offline-first operation, single-touch and button-based navigation
  rules, resistive-versus-capacitive matching, and e-paper refresh
  constraints; referenced from `catalog/interfaces.md`. Completes roadmap
  action 1.
- Interfaces catalogue: gesture-only worked example (swipe-to-archive) —
  discoverability cues, progressive teaching, tap/drag thresholds,
  continuous tracking feedback, lift-off commit with cancel, and an
  inline undo; plus a spatial interfaces note (flat/layered/deep depth
  arrangements, 1.25-5 m comfort zone, home zone, flat-view exit), each with
  all seven states defined. Completes roadmap actions 3 and 5.
- Conversational interfaces trend: voice state matrix extended with
  per-state timeouts (re-prompt once, then alternative input, then polite
  end), ~300 ms barge-in target, backchannel-word handling, and mandatory
  disclosure protection; new voice-plus-screen pairing section with
  channel-assignment rules, synchronised transcript, and third-turn exit;
  cross-linked from `catalog/interfaces.md`. Completes roadmap actions 4
  and 8.
- Agentic interfaces trend: trust gradient and partial-work rules —
  preview to supervised to autonomous graduation, first-class rollback,
  honest per-step status, and inline overrides.
- Patterns catalogue: new inline assistant-action pattern (commands as
  verbs on the existing surface, inline-beats-chat rule,
  reversibility-graded scope) cross-linked from
  `trends/2026/agentic-ux.md`; onboarding extended with language and
  region prefill, one-tap correction, no pre-selected sensitive fields,
  and one question at a time. Completes roadmap actions 7 and 9.
- roadmap.md: coverage matrix refreshed (embedded, voice, gesture-only,
  conversational, and onboarding promoted; spatial partially defined);
  exactly three new improvement actions (comparison pattern,
  permission-request flow pattern, tablet middle-zone layout guidance);
  state-table consolidation remains open.
- 10 new source records in resources/sources.json (embedded displays,
  gesture thresholds, spatial design, voice states, multimodal pairing,
  agentic patterns).

### Added

- trends/2026: "Machine Experience Design" — designing pages so automated
  agents can read, compare, and complete tasks accurately: source order
  matching visual order at every breakpoint, key facts as real text, native
  structures for headings/lists/tables/forms, critical content never
  hidden in scripts, canvas, gesture-only controls, or hover-only reveals.
- 1 new source record in resources/sources.json (machine-readable page
  structure for automated agents).
- States catalogue: "Empty-state variants" section — first-use, naturally
  empty, and restricted-or-failed variants with copy rules, one clear next
  action each, and an explicit status value that never infers state from an
  item count. Completes roadmap action 6.
- roadmap.md: four new improvement actions (empty-state taxonomy done;
  inline assistant-action pattern; multimodal voice-plus-screen pairing;
  onboarding prefill and default rules), ordered by coverage impact.
- 4 new source records in resources/sources.json (empty-state design,
  assistant surface patterns, onboarding defaults).

### Added

- Layouts: new television layout file (`layouts/tv.md`) — focus-based
  navigation as the whole scheme, 10-foot legibility rules (large
  high-contrast type, short lines, safe margins), shelf-and-hero content
  structure, spoken-query text entry, second-device handoff for complex
  flows, dedicated playback screen, and light-motion rules for slower
  hardware. Completes roadmap action 1.
- Interfaces catalogue: gesture-only input section — small consistent
  gesture set, teach-without-manual hints, variation tolerance thresholds,
  immediate recognition feedback, cheap reversible errors, and a
  non-gesture alternative for every essential task.
- Conversational interfaces trend: voice dialogue state rules — consistent
  interruption handling with resume from the last confirmed step, short
  interruptible utterances, generous adjustable timeouts with tapered
  reprompts, noisy-environment fallbacks, and loop limits with safe
  handoff.
- roadmap.md: television completed; exactly three new improvement actions
  (gesture-only worked example, full voice state matrix, spatial page
  patterns); coverage matrix refreshed — television and checkout variants
  promoted to full, gesture-only promoted to partial.
- 7 new source records in resources/sources.json.

### Added

- Primitives catalogue: new "Media effect" primitive — cursor-reactive
  layered effects (ripple, pixel blocks, lens dispersion) over media on one
  shared full-page canvas; the DOM element stays the source of truth, each
  element opts out of global effects explicitly, effects are disabled under
  a reduced-motion preference, and position sync rules cover scroll, resize,
  and transformed elements.
- Layouts: new kiosk layout file (`layouts/kiosk.md`) — fixed-size screens,
  one task per screen, idle countdown with session reset, no personal data
  carried between sessions, accessibility controls on the first screen.
  Completes roadmap action 1.
- Patterns catalogue: onboarding pattern (step indicator, skip action,
  progress persistence) and data-table density and bulk-selection variants
  (user-chosen density, selection surviving sort and paging, stated action
  scope). Completes roadmap actions 2 and 4.
- States catalogue: offline, read-only, and permission-denied supporting
  states with appearance, behaviour, and recovery rules; loading rules for
  named steps and optimistic updates with quiet revert. Completes roadmap
  action 5.
- Interfaces catalogue: wearable glanceable rules (one glance per screen,
  ambient versus active display states, voice fallback), foldable posture
  rules (fold as a seam, warm transitions with exact scroll and focus
  restoration), and multi-surface continuity rules (task handoff across
  surfaces, navigation migration, morphing components). Cross-linked from
  `trends/2026/adaptive-interfaces.md`. Completes roadmap action 3.
- Functional motion trend: production motion values — 115/165/250 ms
  durations with matching easing curves, scale for incoming items and slide
  for structural moves, three-flashes-per-second ceiling, motion tokens.
  Based on an October 2026 design-system motion specification.
- Conversational interfaces trend: "When chat is the wrong surface" decision
  rules, conversational-layer handoff rules, and voice interaction states
  (one step at a time, per-step confirmation, repair asks only for the
  missing piece, barge-in support).
- Confirmation pattern: reversibility-tiered approval grades — free, confirm,
  and gate — plus standing permissions.
- Commerce layout: checkout variant rules — one-page versus multi-step by
  purchase type, always-shown step count, running total, instalment options,
  guest and wallet-accelerated checkout, explicit payment-retry states.
- Dashboard layout: synthesis-over-widgets rule for narrative summaries and
  what-changed reports.
- 14 new source records in resources/sources.json.

### Changed

- roadmap.md: coverage matrix updated to match reality (kiosk, onboarding,
  wearable, data-table variants, and offline/permission states promoted;
  television and embedded remain the least covered); completed items moved
  here; exactly three new improvement actions recorded.

### Added

- Modular card grids trend: layout rule for rearranged tiles — tile markup
  is written in priority order and named placement areas rearrange tiles at
  each breakpoint without changing source order, keeping assistive
  technology and keyboard focus in the same sequence at every size. Based
  on an October 2026 web design trends roundup on modular tile layouts and
  their reading-order failure modes.
- Source record for the October 2026 modular tile layout trend roundup in
  resources/sources.json.

- Adaptive interfaces trend: "Style variants" section — guidance for kits
  that ship every block in two complete visual styles (compact precise
  monochrome and roomy warm tactile) sharing layout, data, states, keyboard
  handling, and motion; rules on full coverage, theme-panel switching,
  per-style installation, and choosing by product context. Based on October
  2026 release notes for a component library's dual-style App UI update.
- Source record for the October 2026 dual-style component library changelog
  in resources/sources.json.

- Primitives catalogue: Markdown block entry with anatomy (headings,
  paragraphs, lists, tables, images, links, code blocks), read-only and
  editable-source variants, and rules (standard specification, sanitised
  input, responsive images, readable tables on narrow widths). Based on
  October 2026 release notes for a new Markdown content component.
- Source record for the October 2026 Markdown component release notes in
  resources/sources.json.

- States catalogue: focus retention rule for scrollable composite controls —
  after a scroll button is activated, focus returns to that button, and
  paging keeps keyboard focus inside the control (October 2026 UI kit
  release notes: carousel focus fixes).
- Source record for the October 2026 UI kit changelog in
  resources/sources.json.

- Primitives catalogue: form builder entry with anatomy (field palette,
  drag canvas, settings panel, live preview), builder variants, and rules
  (palette matches runtime fields; preview before saving; keyboard path for
  arranging fields). Based on October 2026 release notes for a drag-and-drop
  form-designing component with more than 20 built-in field types.
- Source record for the October 2026 form builder release notes in
  resources/sources.json.

- Primitives catalogue: leaderboard entry with anatomy, start/middle/end
  slot composition, and rules for ranked lists (October 2026 release notes:
  bar-list component retired in favour of composed leaderboard entries).

- Conversational interfaces trend: rendered interface answers section —
  compact interface programs from registered components, streamed rendering,
  version-matched syntax instructions, and blank-on-cut-off behaviour.
- Source record for the October 2026 streaming interface rendering release
  analysis in resources/sources.json.

- Primitives catalogue: sheet entry with anatomy, edge variants, and overlay
  composition rules (trigger wrapper, opening edge, composed parts).
- Source record for the October 2026 overlay composition release notes in
  resources/sources.json.
- Primitives catalogue: step trace and code block entries with anatomy,
  variants, and rules for interfaces that show the steps of an automated
  task and its code, terminal output, logs, or diffs.
- Source record for the October 2026 component release notes in
  resources/sources.json.

### Changed

- Patterns catalogue: Passkey sign-in row in `catalog/patterns.md`
  extended — where the platform supports it, the passkey is offered in
  the username field's autofill suggestions, beside saved passwords,
  rather than only as a separate control, so a returning person signs in
  from the field itself; where autofill is not supported, the separate
  control is kept, and the password route keeps working either way. One
  new source record: the passkey authentication guidance in
  resources/sources.json.

### Fixed

- Patterns catalogue: Visa application row cross-check corrected —
  it named a passport renewal row that does not exist; the
  reference is removed.

## [0.1.0] - 2026-10-21

### Added

- Initial structure: catalog, layouts, trends, examples, and resources.
- Interface taxonomy covering web, mobile, tablet, desktop, kiosk, wearable,
  television, conversational, spatial, and embedded interfaces.
- Primitive and pattern catalogues with a shared seven-state scheme.
- Page layouts for landing, dashboard, authentication, commerce, settings,
  and mobile navigation.
- Trend notes for 2026: adaptive interfaces, functional motion, modular card
  grids, and conversational interfaces.
- Two framework-free examples: dashboard and mobile navigation.
- Roadmap with a coverage matrix and concrete improvement actions.
