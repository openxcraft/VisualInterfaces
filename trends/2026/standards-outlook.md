# Standards Outlook

Where accessibility standards are heading, so today's work stays compatible with tomorrow's conformance approach. A horizon note, not a rule set.

## Classification

- Category: trends / 2026 / standards-outlook

When to use:

- Planning new work that will live for several years: design-system foundations, design tokens, component libraries, and conformance reporting.

When to avoid:

- Treating the draft as a conformance target today; it is not final and has no testable criteria yet.

## Elements and components

The current stable guidelines (2.x) as the build target; the draft 3.0 direction as the planning horizon; a conformance report that records both.

## Layout and responsive rules

- Keep building and testing to the current 2.x success criteria at AA: nothing in the draft deprecates 2.x, and 2.x remains the testable standard.
- Plan for the European harmonised standard for ICT accessibility moving its baseline: version 4.1.1, adopted 24 August 2026 and published 2 September 2026, points the web and software clauses at WCAG 2.2 Level AA instead of 2.1. Until it is cited in the Official Journal — trackers disagree on the date, one expecting 16 December 2026 and another 22 January 2027, after the date already moved once from late November 2026 — the earlier version stays the legal reference, so treat 2.2 as good practice today rather than an obligation. The move adds six criteria: help that stays in the same place across pages, no repeated entry of the same information, focus never fully hidden behind sticky headers or banners, a single-pointer alternative for any dragging interaction, a 24-pixel minimum target size, and sign-in that does not depend on remembering or retyping a puzzle; one old parsing criterion is removed. Two further changes reach interface work directly: documents must not block presentation according to the person's preference settings or override platform accessibility settings, and the information-about-products clause now applies to whichever digital form the information takes rather than exempting a single format. Real-time communication requirements widen from two-way voice towards total conversation, with voice, real-time text, and video operating together in one session. Practical stance: build to 2.2 AA now, since it covers the 2.1 requirements too.
- Plan for the United States Section 504 web and mobile accessibility deadlines: the rule under Section 504 of the Rehabilitation Act sets WCAG 2.1 Level AA as the technical standard for the web content and mobile applications of recipients of federal health funding, including patient portals, telehealth platforms, online scheduling and payment systems, and kiosks, whether built in-house or supplied by a vendor. An interim final rule effective 7 May 2026 moved the compliance dates by one year, to 11 May 2027 for recipients with 15 or more employees and 10 May 2028 for smaller recipients, while the underlying non-discrimination duty and the 2.1 AA standard itself did not change. Practical stance: building to 2.2 AA already covers the 2.1 criteria, so treat the dates as a conformance-reporting deadline for affected services rather than a new design target, and confirm the current dates against the regulation itself (45 CFR 84.84) before relying on them, since the comment period closed 6 July 2026 and the extension faces a court challenge.
- Plan for the United States Title II web and mobile accessibility deadlines: the rule sets WCAG 2.1 Level AA as the technical standard for the web content and mobile applications of state and local government entities, including service portals, payment systems, and published documents. An interim final rule effective 20 April 2026 moved the compliance dates by one year, to 26 April 2027 for entities serving a population of 50,000 or more and 26 April 2028 for smaller entities and special district governments, while the 2.1 AA standard itself did not change. Practical stance: building to 2.2 AA already covers the 2.1 criteria, so treat the dates as a conformance-reporting deadline for affected services rather than a new design target, and confirm the current dates against the regulation itself (28 CFR 35.200) before relying on them, since the extension is subject to a pending court challenge.
- A companion standard for accessible emergency communications, EN 303 919, was published 17 November 2026 and announced together with the fourth edition of the ICT accessibility standard (EN 301 549 V4.1.1, published 2 September 2026). It sets accessibility and interoperability requirements for emergency communications services — voice, real-time text, and video operating together in one session — covering user equipment, communication networks, relay services, and public safety answering points. Where an interface touches emergency contact, treat it as the reference: the total-conversation direction above now has testable requirements behind it for the emergency case.
- Plan for the app store's adaptive-quality enforcement on foldable and large-screen devices: from April 2027, new apps and updates must meet the Tier 3 adaptive-ready baseline — fill the display without letterboxing or compatibility modes, preserve state across rotation, folding, unfolding, and resizing, and support multi-window use — and must include three foldable screenshots with the listing, in addition to the standard phone screenshots. From August 2027, new and updated apps must target the next platform release (API level 37), which removes developer opt-outs for orientation and resizability limits on large screens. Games follow a separate calendar, with foldable screenshots from April 2027 and the Tier 3 large-screen baseline from August 2027. Practical stance: run the Tier 3 checks — scroll, play, enter text, then rotate, fold, and resize and confirm nothing is lost — on every app that ships to the store, and treat the baseline as the floor, since the framework rises through two higher tiers that add multi-pane layouts, external input support, and posture-aware features.
- The 3.0 draft is at Working Draft status, with a final recommendation not expected before 2028; treat its details as direction, not requirements.
- The September 2026 draft restructures conformance: one conformance level — meeting every core requirement — with six numbered reporting tiers around it: Avoid physical harm, Foundational access, Conformance, Bronze, Silver, and Gold. Each core requirement carries one of four impact tags — physical harm, risk, barrier, or friction — so a report can show which failures stop people and which only slow them down; the first two tiers are progress markers below conformance, and the last three measure practice above it through supplemental requirements and assertions. Treat this as direction, not requirements: the draft warns its details will change substantially, and it explicitly advises meeting 2.2 success criteria today as the best preparation. Design and test for outcomes — can people complete the task — rather than for checkbox compliance alone.
- Structure work so outcomes are measurable: instrument task completion, error recovery, and assistive-technology use now, so a future scoring scheme has data to score.
- Watch the perceptual-contrast direction: the proposed lightness-contrast
  score (roughly 0–120) factors in text size, weight, and polarity, where
  the old fixed ratios treat light-on-dark the same as dark-on-light and
  thin type the same as bold. Proposed thresholds sit near 90 for body
  text, 75 for large or bold text, 60 as a floor, and 45 for non-text
  components. Practical stance today: keep meeting the current 2.x AA
  baseline, and test new palettes against both systems — a pair that
  passes both is robust, while one that passes the old ratios but fails
  the perceptual score is a future risk.
- Treat entry points to assistive features as regulated surface, not
  decoration: a speech mode or help path that itself requires the
  ability it replaces fails conformance in spirit and, on regulated
  terminals, in letter. Test the assistive path with the people who
  need it, not only the software layer.
- Avoid locking designs to criterion numbers that may be renumbered or replaced; name the underlying user need in the design record instead.
- Treat design tokens as machine-readable infrastructure: the W3C Design Tokens Format Module (v2025.10) formalises token architecture — names, colour mathematics, and alias mapping — into a single platform-agnostic JSON format. Author the token set in that standard form so tooling consumes one deterministic source instead of CSS variables exported once per sprint; automated assembly and restyling then read the same aliases and values the design record documents, and cannot silently drift away from the accessibility constraints that travel with the tokens.
- Use the November 2026 cross-browser additions where they remove scripting from interface state: media pseudo-classes (`:playing`, `:paused`, `:seeking`, `:buffering`, `:stalled`, `:muted`, `:volume-locked`) let a media player restyle its controls from the element's own playback state; `:state()` lets a custom element expose its own states to the stylesheet the same way built-in elements do; `light-dark()` carries both colour schemes in one declaration, so a token set needs no duplicated rule per scheme; `text-wrap: balance` evens headline line lengths; `zoom` scales an element and its layout together, where a transform would only paint it larger. Eleven further features completed the cross-browser set during 2026: `text-box` trims the space above and below text so a label sits evenly inside a button or chip without manual padding; `field-sizing: content` sizes a text field to its content, so a composer or comment box grows as the person types and shrinks as text is deleted, without a resize script — keep a minimum and maximum height so growth stays bounded, and keep the script only as a fallback behind a feature query; `sibling-index()` and `sibling-count()` let an item style itself by its position among its siblings, so first, last, and only-item states need no extra classes; container style queries let children restyle from a custom property value on their container, so one variant set on a wrapper reaches every part inside it without script; `shape()` draws responsive clip paths with percentages and calculated lengths, so a decorative cut-out scales with its element; and the CSS Custom Highlight API paints search matches and annotations from ranges registered in script, styled with `::highlight()`, without inserting wrapper elements into the document — presentation only, never the sole carrier of meaning; and `:open` matches any element with an open semantic state — a dialog, a disclosure, a select, or an open picker — so an open state can restyle its trigger, its label, or the page itself without a script toggling classes; and `contrast-color()` picks a text colour with guaranteed contrast against any background, so a badge or chip keeps readable text without a hand-picked pair for each background; and `random()` picks a value inside a range directly in the stylesheet, so scattered cards, varied sizes, or jittered rotation need no script and no precomputed values — each element keeps its own value, and a shared key keeps one value across elements; declare a fixed value first and the `random()` declaration after it, so older engines keep the fixed value. and `progress()` returns a ratio for one value's position between two others, clamped between 0 and 1, so a fill, a colour, or a size can follow a slider, a scroll position, or a meter value without a script reading the value and writing a style; and `alpha()` adjusts the opacity of an origin colour, so a translucent variant of a token colour needs no hand-computed copy. Practical stance: treat these as newly available across engines in 2026, keep a fallback where an older engine still needs one, and keep state visible in the markup — a style that exists only in the stylesheet is invisible to anything that reads state from the document.
- Note the November 2026 cross-browser completion: the CSS Typed OM lets scripts read and write style values as typed objects instead of strings — `Element.computedStyleMap()` and `HTMLElement.attributeStyleMap` return a value with its number and unit, so animation and geometry code works with numbers directly instead of parsing strings. It completed in Firefox 161 (24 November 2026), after Chrome 66 and Safari 16.4. The colour value interfaces (`CSSColorValue`, `CSSRGB`) are not supported in any engine yet, so colours still go through string styles. Practical stance: use it for numeric style work behind a feature check, and keep string styles for colours.
- Note the December 2026 cross-browser completion: cross-document view transitions now run in every major engine — Firefox 162 (8 December 2026) enables them by default with the `@view-transition` at-rule, after Chrome 126 and Safari 18.2. Both pages opt in by declaring `@view-transition { navigation: auto; }`, and the navigation then animates instead of cutting straight to the new page; the transition can be shaped with named elements and with the `pageswap` and `pagereveal` events. Practical stance: use the rule for multi-page navigation where a shared element should carry across the page change, and keep the navigation working identically without it, since older engines ignore the rule and load the page normally. The same release makes Declarative Web Push a two-engine feature: it shipped first in Safari 18.4 for home-screen web apps and Safari 18.5 on desktop, and Firefox 162 (8 December 2026) is the second engine, while Chromium-based browsers do not ship it yet. The notification title, text, icon, and destination travel inside the push message itself, so the browser can display it without running site script — a missing or stale service worker no longer blocks subscribing or display in supporting engines. Practical stance: send the declarative form as the reliable baseline where supported, but keep the service-worker route in place — it is still the only route in Chromium-based browsers, and richer notifications (large images, buttons beyond the declarative limit, persistent or auto-hiding display) still need it; permission, subscription choice, and quiet hours stay under the person’s control exactly as with ordinary push.
- Note the December 2026 cross-browser completions for anchored overlays and gradient borders: anchor positioning now runs in every major engine — Firefox 162 (8 December 2026) completes the set after Chrome 157 and Safari 27 — so a tooltip, popover, or menu can be placed against the element it references, and flipped or shifted when space runs out, without a positioning script. The same release completes `background-clip: border-area`, after Chrome 150 and Safari 18.2, so a gradient or patterned border paints under the border only, with no extra element or image. Practical stance: prefer the declarative placement for overlays, keep a sensible static position as the fallback for older engines, and confirm the overlay still opens, closes, and returns focus correctly — placement alone does not manage focus or dismissal.
- Note the December 2026 cross-browser completion for first-paint control: `blocking="render"` now runs in every major engine — Firefox 162 (8 December 2026) completes the set after Chrome 105 and Safari 18.2 — so a `<link>`, `<script>`, or `<style>` element can hold rendering until that resource has loaded, and `<link rel="expect">` (Chrome 124, Safari 18.2, completed by the same release) holds rendering until the referenced element is parsed. Practical stance: reserve render-blocking for the small critical set that decides first paint — theme tokens, base layout, the shell above the fold — so the page never flashes unstyled or in the wrong colour scheme; never block on non-critical styles, scripts, or below-the-fold content, since every blocked resource trades a blank page for correctness on a slow connection; keep the blocked set measurable and test the slow-network case, not only the fast one; older engines ignore the attribute and render earlier, so the unblocked rendering must still be usable, merely less polished.
- Note the December 2026 cross-browser completion for dialog dismissal: `closedby` now runs in every major engine — Safari 27.3 (14 December 2026) completes the set after Chrome 134 and Firefox 141 — so a dialog declares how it may close instead of relying on a backdrop-click script: `any` allows a click outside the dialog, the Escape key, and its own controls; `closerequest` allows Escape and its own controls; `none` allows its own controls only. Practical stance: use `any` only where closing loses nothing in progress, `closerequest` where Escape should close but a stray outside click should not, and `none` where an explicit choice is required; keep a visible close control and focus return in every case, and keep the script fallback for older engines, which ignore the attribute.
- Note the December 2026 cross-browser completion for close requests: `CloseWatcher` now runs in every major engine — Safari 27.3 (14 December 2026) completes the set after Chrome 126 and Firefox 149 — so an in-page component such as a modal, a popover, or a sidebar can listen for and respond to the platform's own close request instead of wiring separate handling for each way a person asks to close it. Practical stance: use it for custom overlays that are not native dialogs or popovers, which already handle dismissal; keep a visible close control and focus return to the trigger in every case, close only the topmost layer for one request so stacked overlays unwind one step at a time, and keep the existing key and backdrop handling as the fallback for older engines. Where closing would lose work in progress, answer the request with the same confirmation an explicit close control would show, never a silent discard.
- Note the December 2026 cross-browser completions for text fitting: font metric overrides (`ascent-override`, `descent-override`, and `line-gap-override` in `@font-face`) adjust a fallback font so it occupies close to the same line box as the font that replaces it, and `hyphenate-limit-chars` sets the shortest word that may be hyphenated and the fewest characters left on either side of the break. Practical stance: tune the overrides for each fallback pairing and test the swap on a slow connection, so headings, buttons, and table rows do not jump when the preferred font arrives; keep a system fallback that is already close in width, since overrides correct height more than advance width. Set hyphenation limits where narrow columns would otherwise break short words or leave a single character stranded, declare the content language so breaks follow the right rules, and never let a hyphenated break be the only place a long identifier or code can wrap.
- Note the December 2026 additions for tooltips and the on-screen keyboard: Safari 27.3 (14 December 2026) adds `popover="hint"` and the `interactive-widget` viewport key. A hint popover is the subordinate layer for a tooltip: opening it closes other hints only, so a tooltip explaining an open menu no longer dismisses that menu, unlike an `auto` popover, which closes other `auto` popovers. It does not open on hover by itself — show and hide it from the trigger's hover and focus handlers, keep the same text reachable without hover, and never put interactive content inside a hint. The viewport key declares what the on-screen keyboard does to the page: `resizes-visual` (the default) shrinks only the visual viewport, `resizes-content` shrinks the layout viewport and viewport units so a bottom-pinned composer or submit bar moves above the keyboard, and `overlays-content` leaves both viewports unchanged with the keyboard covering the page. Practical stance: choose `resizes-content` for chat, comment, and form shells with pinned bottom bars, test on a real device because layout jumps and a focused field left behind the keyboard have been reported, and keep the visual-viewport fallback for older engines, which ignore the key.
- Note the December 2026 single-engine additions for stylesheet logic and corner shapes: Safari 27.3 (14 December 2026) adds `@function`, `if()`, typed `attr()` in any property, `random-item()`, and `corner-shape`. A custom function names a repeated value formula once — a tint derived from an accent colour, with a default amount — so every badge, border, and hover state follows one definition instead of pasted copies. `if()` puts the condition inside the declaration, testing media, support, or the element's own custom properties, so one variant property can drive every value that depends on it. Typed `attr()` reads a data attribute as a colour, length, or other typed value in any property, with a stated fallback when the attribute is missing or invalid, so per-item values travel in markup instead of inline styles. `random-item()` picks one value from a list in the stylesheet; give related uses the same name when they must pick the same position, and leave them unnamed when each element should pick on its own. `corner-shape` gives corners shapes beyond round — square, squircle, bevel, scoop, notch, or a point between through `superellipse()` — with borders, outlines, shadows, and backgrounds following the shape. Practical stance: treat these as one-engine features until other engines ship them — declare a plain fallback value first, guard the enhancement with a feature query (feature queries can now test at-rules, as in `@supports at-rule(@function)`), and never let meaning depend on a corner shape or a random pick, since older engines keep the round corner and the fallback value.
- Note the December 2026 single-engine addition for image framing: `object-view-box` crops and zooms to an inset area of an image in the stylesheet, so one source image can show a chosen detail in a card, thumbnail, or header without a separately cropped file for each placement. Practical stance: treat it as an enhancement until other engines ship it — declare the ordinary full-image framing first so unsupported engines show the complete picture, never crop away detail the caption or alternative text promises, keep the focal detail inside the inset at every container shape, and check that faces, labels, and other meaningful edges are not cut by the inset on narrow screens. Where the cropped detail carries information the full image does not make obvious, say so in the caption rather than relying on the crop alone.
- Note the December 2026 single-engine additions, shipped in one browser only so far: `headingoffset` and `headingreset` let a reusable component declare its headings at a fixed level and have the surrounding page shift them to fit the document outline, instead of every call site passing a heading-level property; `headingreset` stops the shift at a boundary such as an embedded document or a self-contained card. The companion `:heading` and `:heading()` pseudo-classes match headings by level — `:heading(1, 2)` matches the top two levels — so heading styles need no long selector list naming every level. Practical stance: treat these as one-engine features until other engines ship them — keep authoring the correct heading level for each placement today, use the offset only as an enhancement where a component is genuinely reused at several depths, and never let the visual size of a heading drift from its outline level, since the outline is what assistive technology navigates by.
- Note the December 2026 single-engine addition for a browser-sent privacy signal: the `Sec-GPC` request header now ships in one engine family, telling a site that the person does not consent to their personal information being sold or shared with third parties. Practical stance: treat the signal as a choice already made, not as a prompt to argue with — honour it before any consent banner is shown, do not re-ask the same question in a banner, and reflect the honoured state where privacy choices are reviewed, so the person can confirm it took effect without hunting through settings. Keep the ordinary opt-out route for engines that do not send the signal, and never treat its absence as consent.
- Note the December 2026 single-engine addition for live controls inside drawn scenes: HTML-in-Canvas reached stable release in Chrome 157 (reported 17 December 2026) after an origin trial, so a real button, field, or panel can sit inside a canvas-drawn surface — a control panel in a three-dimensional scene, a curved display, a chart annotation — and stay a live element rather than a painted picture of one. The canvas carries `content="drawable"` and the element to draw carries `drawable`; in a two-dimensional canvas `drawElementImage()` keeps the element position current, while in WebGL and WebGPU the panel is uploaded as a texture snapshot and the page must report its on-screen geometry with `canvas.updateElementGeometry()` whenever the view changes, so clicks, focus, and the focus ring land where the control is drawn. Practical stance: treat this as a one-engine feature until other engines ship it — feature-detect first and keep an ordinary HTML overlay as the fallback, never let the only route to a control depend on the drawn copy, and test by keyboard as well as pointer: tab to the control while the view moves and confirm the focus ring tracks it, text stays selectable, and assistive technology still reads the control in a sensible order.
- Note the December 2026 single-engine change for animation smoothness: Safari 27.3 (announced 17 December 2026) introduces threaded animations, moving accelerated animations onto a dedicated thread, so more motion keeps running smoothly while the page is busy, with no code change needed. Animations that previously fell back to the main thread and could stutter — motion paths using `offset`, a `playbackRate` other than 1, `add` or `accumulate` composition, and `cubic-bezier()` easing with values outside the 0 to 1 range — are now accelerated alongside the familiar non-layout properties such as `transform` and `opacity`. Practical stance: keep favouring non-layout properties for motion, add this release to visual checks for animation-heavy pages since the underlying system changed, and do not assume the preview-only acceleration of `linear()` and `steps()` easing is present in the stable release. Smoothness is an enhancement only — meaning, state, and the reduced-motion experience must stay identical where an animation runs on the main thread or not at all.
- Note the December 2026 single-engine corrections for reading styles back: Chrome 159 (8 December 2026) stops repeating missing values for list-based properties such as the `background-*` group in `getComputedStyle()`, returning only the values actually written, and `CSSImportRule.styleSheet` now returns `null` when an `@import` rule's `supports(...)` condition fails instead of handing back a sheet that never applied. Practical stance: audit any interface code that splits a computed list value and assumes one entry per layer, or that walks imported sheets without a null check — a theme switcher, a contrast checker, or a style inspector can break on exactly the conditional import it was meant to skip; treat a shorter list and a null sheet as normal outcomes, not errors, and keep the visual result identical whether or not the conditional sheet applied.
- Note the September 2026 cross-browser completion for text entry: the `autocorrect` attribute now runs in every major engine, so a field can declare whether spelling and punctuation correction applies to what the person types, instead of leaving the choice to each device. Practical stance: leave correction on for prose fields such as messages, notes, and descriptions, where it repairs ordinary typing slips; set `autocorrect="off"` where the exact characters are the value — reference codes, usernames, email addresses, search terms for names, and other identifiers — since a silent correction there changes the value rather than the wording. Pair it with the matching keyboard hints for the field, never treat correction as validation, and show the value exactly as entered before anything consequential is submitted, so a correction the person did not notice stays visible and editable.
- Note the October 2026 cross-browser completion for embedded components: scoped custom element registries now run in every major engine — Firefox 159 (27 October 2026) completes the set after Chrome 146 and Safari 26 — so a page can create a separate registry instead of using the one global registry, and two component sets that use the same tag name can coexist in different parts of the page. Practical stance: use a scoped registry where independently versioned component sets are embedded together — a host page and an embedded widget, or two releases of one library during a migration — so a tag-name clash no longer forces a rename or a single shared version; keep one registry per embedded set, document which set owns each subtree, and keep the fallback for older engines, which ignore the separate registry and fall back to the global one, so the embedded set must still degrade to readable content when its tags are never upgraded.
- Note the November 2026 single-engine addition, shipped in one browser only so far: sanitising insertion methods (`beforeHTML()`, `afterHTML()`, `appendHTML()`, `prependHTML()`, and `replaceWithHTML()`) parse a markup string and remove unsafe elements and attributes by default before inserting it, instead of inserting the string exactly as given. Practical stance: prefer a sanitising variant wherever inserted markup is not fully authored in the codebase — comments, imported fragments, pasted rich text, and other content that arrives from elsewhere — and reserve any unsafe variant for markup whose every part is already trusted. Feature-detect before use and keep the existing sanitiser as the fallback for other engines; treat the built-in sanitising as one layer alongside a content security policy, not a replacement for it. Test both directions before relying on it: allowed formatting and links survive insertion, while scripts, event-handler attributes, and unsafe link targets are stripped — and where removal would change the meaning of the content, say so in the interface rather than dropping it silently.
- Note the December 2026 single-engine addition, shipped in one browser only so far: Chrome 159 (8 December 2026) makes AccentColor and AccentColorText follow the page's own accent-color declaration instead of only the operating system's default accent, aligning with the CSS Color Module Level 4 pairing of a fill colour with a text colour guaranteed to stay legible against it. Practical stance: set accent-color once in the token set and read it back through AccentColor where a custom control needs the same accent, but feature-detect first — compare the computed AccentColor value against the accent-color set and fall back to a custom property where they diverge — and treat the alignment as a Chromium-only guarantee until other engines confirm matching behaviour.
- Note the single-engine scroll-state container queries, complete in one engine family since January 2026: `container-type: scroll-state` on an element lets its descendants restyle from scroll state the browser already tracks, through `@container scroll-state(...)` — `stuck` for a sticky element pinned to an edge, `snapped` for the current snap target in a carousel, `scrollable` for whether an area can still scroll further in a direction, and `scrolled` for the direction of the most recent scroll. Practical stance: use it as an enhancement only — a sticky header gains its background and edge once stuck, a snapped card reads at full strength while its neighbours recede, and an edge fade or back-to-top control appears only while more content lies that way — because the query styles descendants, never the container itself, so the reacting surface must be an inner element. Keep the base version fully readable without the query (background and edge from the start, removed only inside the query where support exists), guard the enhancement with `@supports (container-type: scroll-state)`, and never hide a header on scroll direction while it contains keyboard focus or where reduced motion is preferred; other engines ignore the container type and the query, so nothing essential may depend on it.
- Note the December 2026 single-engine addition, shipped in one engine family only so far: the `:navigation-source` pseudo-class matches the element that started a cross-document navigation — the clicked card in a catalogue grid — so that one card can carry the shared `view-transition-name` pairing it with its counterpart on the destination page, without a script recording which card was chosen. Practical stance: treat it as an enhancement only — where it is unsupported the navigation still runs, with a standard crossfade instead of the shared-element motion, so nothing essential may depend on the match. It matches only in the document where the navigation began, so the return trip needs its own logic to pick the right card again; test forward and back, keep focus and heading arrival on the destination page independent of the animation, and drop the shared-element motion where reduced motion is preferred.
- Note the March 2026 cross-browser completion: `@scope` limits a block of rules to part of the document, with an optional lower boundary where the scope stops, so a component's styles stay inside its own subtree instead of leaking into nested components. It completed in Safari 26.4 (24 March 2026), after Chrome 118 and Firefox 146. Practical stance: use it to scope component styles instead of long prefixed class chains, and keep a fallback for older engines, which ignore the at-rule entirely.
- Note the June 2026 single-engine additions, shipped in one browser only so far: `focusgroup` gives composite widgets — toolbars, tablists, menus — declarative arrow-key navigation, a guaranteed tab stop, and last-focused memory, replacing hand-coded roving tabindex scripts; `text-fit` scales a text node's font size to fit the width of its containing box, so a headline fills its space without script-based resizing; `background-clip: border-area` clips a background to the border area, so a gradient border needs no extra element or image. Practical stance: treat these as one-engine features until other engines ship them — keep the script fallback for keyboard navigation, keep a readable minimum size for fitted text, and verify screen-reader behaviour for grouped controls before relying on the attribute.
- Note the October 2026 single-engine addition, shipped in one browser only so far: `display: grid-lanes` gives masonry-style layouts in pure CSS — define the columns with `grid-template-columns` and the browser places each item in the shortest column, so a staggered wall of cards of different heights needs no script library and no multi-column workaround. It shipped in Safari 26.4 (24 March 2026); Chrome, Edge, and Firefox keep it behind a flag, so it is not cross-browser yet. `fit-tolerance` controls how strictly items stay in source order: a higher value keeps consecutive items in neighbouring columns, so keyboard focus moves more predictably. Safari 27.2 (October 2026) renamed the property from `flow-tolerance`, keeping the old name as a deprecated alias — write the new name. Practical stance: treat this as a one-engine feature until other engines ship it — offer it as a progressive enhancement behind `@supports (display: grid-lanes)` with a CSS-columns fallback, and verify keyboard order where the order of items matters.

- Note the December 2026 cross-browser completion for date and time handling: `Temporal` now runs in every major engine — the final engine shipped it on 14 December 2026, after earlier releases in the other engines — so calendar dates, exact moments, and wall-clock times no longer share one mutable type. `Temporal.PlainDate` holds a calendar day with no time or time zone, so a picked day, a due date, or a birthday stays that day everywhere instead of shifting when it is read west or east of UTC; `Temporal.Instant` holds an exact moment; `Temporal.ZonedDateTime` ties a date and clock time to a place and follows daylight-saving changes there; `PlainTime` and `Duration` cover a time of day and an interval. Values are immutable, months run from 1 to 12, and adding a month clamps to the end of a shorter month instead of spilling into the next. Practical stance: choose the type by what the interface means — a plain date for anything the person picks from a calendar, a zoned value for an appointment shown in its own place, an instant only where the exact moment matters — and state the difference where rescheduling crosses a clock change, since tomorrow at the same wall-clock time and exactly 24 hours later are different offers. Format for display with the locale-aware formatter, keep the stored value in its typed string form so the distinction survives a round trip, and feature-detect with the existing date handling as the fallback for older engines.

- Note the 2026 single-engine addition for layout dividers: gap
  decorations style the space between grid, flex, and multi-column items
  directly — `column-rule` now applies beyond multi-column layout,
  `row-rule` covers horizontal gaps, and the `rule` shorthand sets both
  axes. Width, style, and colour can vary by gap, including repeating
  patterns for calendar-style hour and half-hour boundaries; break and
  inset controls decide how lines meet at intersections and how far
  they extend, and visibility controls can show a line only between
  adjacent items, so an incomplete final row gains no stray divider.
  Practical stance: treat the decoration as purely visual and never the
  sole carrier of grouping or meaning, since engines without support
  render the same gaps with no line and the layout must stay readable;
  prefer it over per-item borders or extra separator elements where
  support exists, because it follows wrapping and reordering without
  selectors tied to item position, and check contrast and forced-colour
  behaviour so a faint divider does not become the only cue.

- Note the 2026 single-engine addition for scoped transitions:
  element-scoped view transitions let `startViewTransition()` be
  called on an element rather than only on the whole document, so
  the animation covers that element's subtree — a card expanding
  inside a list, a panel swapping its contents, a gallery frame
  changing its picture — while the rest of the page stays still
  and usable. Transitions in separate subtrees can run at the same
  time, and one can nest inside another, instead of every change
  queueing behind a single page-wide transition. Practical stance:
  scope the transition to the smallest region that actually
  changes, so unrelated controls never freeze or fade for a local
  update; keep the state change itself instant and complete
  without the animation, since engines without support apply it
  with no motion; never let the transition delay focus moving to
  the new content or hide a loading or error state behind it; and
  drop the motion where reduced motion is preferred, keeping the
  same end state.

- Note the December 2026 single-engine additions for text details,
  shipped in one engine family only so far: `wrap-inside: avoid`
  keeps a short phrase — a name, a date, a price with its unit —
  together when another break point exists on the line, yet still
  breaks cleanly on a narrow screen instead of overflowing the way
  a no-wrap rule can; `white-space-trim` with `discard-before` or
  `discard-after` removes formatting whitespace next to an inline
  element, so a footnote marker stays attached to its word without
  forcing the markup onto one line; `::marker` now accepts
  `content`, so a checklist tick or a numbered step label replaces
  the default bullet on the real marker, keeping list semantics
  and alignment instead of removing the marker and faking one with
  a pseudo-element; and `justify-self: center` centres an ordinary
  block in normal flow, leaving its inline margins free for edge
  spacing instead of consuming them for centring. Practical
  stance: treat all four as enhancements — older engines ignore
  them, so text must stay readable when the phrase does break, the
  extra space does appear, the default marker shows, or the block
  sits at the start edge; never use the soft no-break hint for a
  long phrase, since forcing it together only moves the overflow
  elsewhere, and keep marker content decorative or duplicated in
  the item text, never the sole carrier of completion state.
- Note the 2026 cross-browser completion for baseline alignment:
  `alignment-baseline` now runs in every major engine — Firefox
  153 (21 July 2026) completes the set after long-standing support
  elsewhere — so an inline element declares which of its baselines
  aligns with its parent's: `alphabetic` for ordinary text,
  `middle` or `central` for a symbol or icon sitting beside a
  label, `hanging` or `ideographic` where the script's own
  baseline differs, and `text-top` or `text-bottom` for a marker
  tied to the text box edge. Practical stance: use it where mixed
  scripts, symbols, or drawn-text labels currently need manual
  offsets or wrapper elements to sit level, keep the offset as
  the fallback for older engines, which ignore the property, and
  check the result at large text sizes, since a baseline that
  looks right at one size can drift when the label wraps or the
  font changes.

- Note the 2026 single-engine addition for single-axis scroll
  containers: a box can now scroll on one axis only, where making
  it scroll sideways previously made it a scroll container
  vertically as well, so a wide table in a scrolling wrapper can
  keep its header row stuck to the page while the first column
  stays stuck inside the wrapper — each sticky axis finds its own
  scroller. Practical stance: keep the fallback as the base
  (`overflow: auto` with a bounded height, so both axes stick
  inside the box) and put the upgrade (`overflow: scroll clip`
  with no height bound) inside a behaviour check,
  `@supports named-feature(single-axis-scroll-container)`, since
  engines without the behaviour still parse the declaration and
  compute it to `scroll hidden`, leaving the header unable to
  stick to the page; never rely on a syntax-only support check
  for this, and confirm keyboard scrolling still reaches every
  cell in both versions.
- Note the 2026 additions for cascade fallback and wrapped rows:
  `revert-rule` now runs in every current engine and makes a
  property behave as if the current rule had never matched, so
  the next declaration in the cascade wins. Pair it with a
  conditional value: a variant rule overrides the base value
  only where its condition matches, and falls back to the base
  rule elsewhere instead of repeating the base value in an
  else branch; an engine without the conditional drops the
  declaration and keeps the base value anyway, so both paths
  end in the same place. `flex-wrap: balance` evens wrapped
  flex rows the way balanced text wrapping evens headline
  lines: it finds the fewest lines that fit, then distributes
  the items across them, so a tag or filter list stops leaving
  one orphan on its own row. Practical stance: keep the plain
  `flex-wrap: wrap` declaration first and the balanced value
  after it — engines without the balanced value ignore the
  second declaration and keep wrapping, while deleting the
  first line as a duplicate leaves the no-wrap default, which
  is a very different fallback. Neither feature may carry
  meaning on its own: row balance is presentation only, and
  the base rule must stay correct wherever the variant never
  applies.

- Note the 2026 cross-browser additions for scheme-aware
  images and animation events: `light-dark()` now accepts
  images as well as colours, so a background, gradient, or
  illustration swaps with the element's own colour scheme
  in one declaration instead of a separate scheme query;
  both arguments must be images, so a gradient can pair
  with an image reference but not with a plain colour.
  `event.animation` on an animation or transition end
  event hands over the exact animation that finished, so
  cleanup after a closing panel or a completed reveal
  acts on that animation directly instead of searching
  the running list by name and guessing which match
  fired. Practical stance: treat both as newly available
  across current engines, keep a single-scheme image and
  a name-based lookup as the fallback for older engines,
  and never let the swapped image carry meaning that the
  fallback image does not, since the two must say the
  same thing in either scheme.

- Note the 2026 single-engine additions for text scaling,
  edge spacing, and dialog scrolling, shipped in one engine
  family only so far: a `text-scale` page declaration lets a
  page follow the reader's system text-size preference
  instead of holding a fixed size, so enlarged text arrives
  as the reader set it rather than after a pinch or a
  settings detour; `margin-trim` on a container trims the
  margins of its first and last children at the container
  edges, so padding stays even without special rules for
  the first and last element and without the doubled gap
  where a child margin meets container padding; and
  `overscroll-behavior` now applies on a dialog even where
  the dialog itself does not overflow, so scrolling inside
  an open dialog stops at its edge instead of chaining
  into the page behind it. Practical stance: treat all
  three as progressive enhancement — keep layouts correct
  at fixed text size, keep first- and last-child spacing
  rules as the fallback where trimming is unsupported, and
  keep the page behind a dialog inert while it is open so
  chained scrolling has nothing to move; never let the
  trimmed or scaled result carry meaning the fallback
  lacks, and check enlarged text at the largest system
  setting for clipped labels and overlapping controls.

- Note the 2026 single-engine addition for out-of-order
  streaming, shipped in one engine family only so far: the
  server sends a named placeholder where slow content will
  land, then sends that content later in the same response
  inside a template aimed at the placeholder, so the page
  shell arrives and reads in order while a slow section
  fills in without any script moving nodes into place. A
  template patches only markers inside its own parent,
  unless it sits directly in the page body, where it can
  reach the whole document. Practical stance: treat it as
  progressive enhancement with a real fallback, never as
  the only route to the content — where support is missing
  the template stays inert and the placeholder would read
  as loading for ever, so ship a small script fallback or
  render the section in order, keep the placeholder the
  same size as the arriving content so nothing shifts,
  label the placeholder as loading for assistive
  technology, and announce the arrived content once
  instead of leaving a silent swap. Test the unsupported
  path first: the section must still arrive, readable and
  in the right place, with the enhancement switched off.

- Note the December 2026 preview additions in a widely used
  unstyled primitive set: a filterable select, an always-visible
  listbox, and a password field with a show-and-hide toggle, all
  marked preview so their interfaces may still change. The
  filterable select puts a filter input, a clear control, and an
  empty message inside the popup, and typing works as soon as it
  opens; the listbox stays on screen with a roving highlight, but
  it does not submit its value with a form or join field labelling
  and error handling, so a select remains the form choice and a
  listbox suits a visible picking surface; the password toggle
  re-hides on submit and returns to its starting visibility on
  reset. Practical stance: treat preview primitives as trials
  behind a local wrapper, keep the empty, clear, and keyboard
  routes tested, and never let a revealed password stay revealed
  past submission.

- Note the December 2026 addition in a large open styled set: a
  read-only code-diff view with unified and split layouts, syntax
  highlighting, review annotations, optional line-number buttons,
  folds for unchanged runs, and collapsible file headers, plus a
  helper that splits a combined diff text into per-file sources.
  Practical stance: offer split only where width keeps both sides
  readable and fall back to unified on narrow screens; mark added
  and removed lines with a sign or label as well as colour; keep
  annotations anchored to the line they discuss when folds open or
  close; and keep line-number actions reachable by keyboard
  without turning every line into a tab stop.

- Note the December 2026 experimental addition for swipe-opened
  panels, available behind a flag and in trial in one engine family
  only so far: a container marked `overscrollcontainer` and a panel
  marked `overscrollarea` let a pull-out drawer, side menu, bottom
  sheet, or pull-down shade open and close by swipe in markup and
  styles alone, with the panel parked off-screen by logical
  positioning and snapping fully open or fully closed rather than
  resting halfway. The panel does not activate at all without a
  paired trigger button carrying a toggle, show, or hide command,
  so a swipe is never the only route in; open and closed states are
  exposed for styling, a backdrop takes the click that dismisses,
  the closed panel is inert so keyboard focus cannot fall into it,
  and opening it makes the page behind inert instead. Practical
  stance: treat this as a trial, not a shipped baseline — keep the
  scripted or plain-button drawer as the working route, reserve
  edge swipes for installed web apps where the gesture does not
  fight the system back and forward gestures, and on ordinary pages
  keep the visible trigger primary, since intercepting an edge
  swipe there takes a gesture the person expects the system to own.

- Track the accessible-name computation drafts published 16 December
  2026: updated drafts cover how a control's spoken name and description
  are calculated and how page semantics map into platform accessibility
  interfaces, with one mapping at candidate-recommendation stage and the
  rest still working drafts, one of them explicitly not ready to build
  from. They change no conformance target and replace nothing in the
  current guidelines. Practical stance: treat the computed name as the
  test result, not the presence of a naming attribute — a hidden label
  can override the visible wording, so the spoken name contains the
  visible label, ideally starting with it, speech input can activate a
  control by its visible words, repeated generic names such as a bare
  close or menu are distinguished by purpose, longer help sits in the
  description rather than the name, and names are rechecked after state
  changes such as loading, error, and expansion, since a fix in one
  browser and assistive-technology pairing can expose a mismatch in
  another.

- Track the native menu elements proposed for early 2027: an intent
  to ship dated 8 December 2026 covers six elements for command menus
  alone — a menu bar as one tab stop, a dropped list of items that
  behaves as an automatic popover anchored to its invoker, a plain
  command item, a submenu wrapper pairing one item with one list, and
  tickable and single-choice items whose expanded and checked states
  the browser maintains. Arrow keys move between items, Escape closes
  the current list and returns focus to its invoker, Tab leaves the
  whole set and closes what is open, and moving focus alone selects
  or ticks nothing — only Enter or Space acts. Practical stance:
  treat this as one-engine horizon work until other engines ship it,
  since the specification is still moving and detail changes are
  expected, so keep the scripted menu as the working route and
  feature-detect before use. Keep these elements for commands only,
  never for site navigation, which keeps its own landmark and links;
  the first version allows no links and no other interactive content
  inside a menu, so a menu needing a search field stays a panel, and
  items take no part in form submission, so a ticked choice that must
  be sent is mirrored into a real field.

- Track the platform design principles note published 21 December
  2026: a group note gathering principles from specification review
  for people designing platform technologies, issued as a stable
  reference rather than a formal standard, not endorsed as one, and
  not a checklist that certifies an ordinary site or a new
  accessibility requirement. Its stated direction puts user needs
  first, designs for user intent, makes content accessible and
  widely usable by default, and minimises user data. Practical
  stance: use it to make hidden defaults discussable in an
  interface review, not to mark headings satisfied — name the task
  a flow supports and the evidence it matters, compare each
  control's label with the change it actually makes, test the
  simplest path before adding special settings, and list what
  data the task requires against what is collected merely because
  a component makes it convenient. Trace the ordinary route first,
  recording the visible action, the system response, and any
  information requested at each step, then repeat it by keyboard,
  on a narrow viewport, with enlarged text, and under a setting
  that differs from the designer's own. Keep observation separate
  from inference in review notes — what the screen does, what
  consequence may follow, and what revision to test — and finish
  by naming the tradeoff, who carries the extra effort, and what
  evidence would change the recommendation.

## States

Every element and page in this group defines all seven states. Missing states are treated as incomplete work.

| State | Appearance | Behaviour |
| --- | --- | --- |
| Default | The standards note at rest, with full contrast and a clear label. | Ready for input or selection. |
| Hover | Pointer-only highlight: subtle background or border change. | No change on touch devices; hover never carries essential information alone. |
| Active | Pressed or selected appearance while interaction is in progress. | Feedback appears within 100 ms of input. |
| Disabled | Reduced contrast, no pointer response, still readable. | Explain why it is unavailable nearby when the reason is not obvious. |
| Loading | Skeleton blocks or a progress indicator replace live content. | Keep layout dimensions stable so content does not shift. |
| Empty | Show the layout structure with an explanation and one action that adds or finds content. | Offer one clear next action and, where relevant, a reset for filters. |
| Error | Keep navigation in place, show the failure in the content area, and offer retry. | Keep entered data, place the message next to the problem, and offer a retry. |

## Pre-publish checklist

The canonical publishing checklist lives in `../../CONTRIBUTING.md`; the checks below are specific to this file.

- [ ] The draft status and the no-deprecation statement are accurate as written.
- [ ] All seven states appear by name: default, hover, active, disabled, loading, empty, error.
