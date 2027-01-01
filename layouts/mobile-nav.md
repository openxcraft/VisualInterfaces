# Mobile Navigation Layout

Navigation for handheld screens: a bottom tab bar for top-level sections, a top app bar for context and actions, and a drawer only where a tab bar cannot fit the structure.

## Classification

- Category: layouts / mobile-nav

When to use:

- Handheld applications with three to five top-level sections.

When to avoid:

- Using this layout for a task it does not serve, such as a long reading page or a focused single-step form.

## Elements and components

Bottom tab bar with three to five destinations, each with a short label and an abstract mark; top app bar with title, back action where relevant, and at most two actions; optional drawer for secondary sections; badge for counts that need attention.

## Layout and responsive rules

- Tab bar stays fixed; content scrolls beneath it with bottom padding equal to bar height plus safe area.
- Labels are always visible; marks alone are not sufficient.
- The thumb zone holds primary navigation and primary actions; destructive actions stay out of it.
- Back behaviour is consistent: back returns to the previous view, the tab returns to the section root.
- On tablets, the tab bar may become a side rail; destinations and order do not change.
- When top-level sections exceed five, keep the five most-used destinations in the bar and move the rest behind a single More destination that lists every remaining section with its label; never scroll the bottom bar itself, and never drop a destination silently. The More list keeps the current section marked in text as well as in shape, and returning from a More destination keeps the bar state unchanged.
- Let the person pin the destinations they use most to the tab bar, within the fixed capacity: pinning replaces a slot rather than adding one, so the bar never grows past five, and the pinned choice persists across sessions. Pinned destinations keep their label and their place until the person changes them, and unpinning returns the slot to the most-used destination.
- Keep a destination where people learned to find it: never move a top-level destination into a nested menu or onto a different navigation layer to make room, since the extra step hides it and people assume it is gone. If a destination must move, keep the old route working and state the new location in plain words where the old one was, until people have had time to learn the change.
- Badges state attention, not decoration: show a count only where the number itself matters, otherwise a dot; cap large counts in plain form (for example "99+"); clear a badge when its section is opened, and never badge a destination the person cannot act on. Announce badge changes as a status update, never as an interruption.
- Each tab keeps its own back stack: switching tabs preserves the stack left behind, back within a tab walks that tab's stack, and tapping the active tab returns to the section root. Back at a tab root leaves the section by the platform convention, never into another tab's stack.
- Where gesture navigation offers a back preview, an edge swipe shows the destination before it commits: the current surface moves with the gesture, releasing before the commit threshold returns it unchanged with no state change, and releasing past the threshold completes the move to the previewed destination. Keep touch targets and drag handles out of the system gesture areas at the screen edges, so a back gesture is never mistaken for a control, and never let a preview suggest that completing it dismisses an item in the direction of the swipe.
- A link from outside lands with its owning tab selected and the back route to the section root intact, so the person always knows where they are and how to return; never land on a bare view with no tab context, and show a plain fallback surface where the linked content is no longer available.
- A floating bottom bar may sit inset from the screen edges over a continuous stream, with content scrolling beneath it; reserve bottom padding for its height plus the inset and safe area, and keep its labels readable over busy content, with a solid surface where reduced transparency is set. On sustained downward scrolling it may shrink to the home destination and the primary create action alone, so the stream gains room without losing those two controls; the first upward movement, a tap on the shrunk bar, or reaching the top restores the full labelled bar, and no destination is removed, moved, or left without a spoken label in either state. Never shrink the bar while a sheet, keyboard, or form is open, while a badge needs action, or where the current section would stop being identifiable, and keep touch targets at full size in the shrunk state.
- On long reading pages, let the top app bar step aside while the person scrolls down, so the reading area gains the space the bar occupied, and bring it back on the first upward movement, since scrolling up signals the person is looking for navigation; the returning bar is slimmer — title, menu control, and main action only — with any second row left out until the person returns to the top.

## States

Every element and page in this group defines all seven states. Missing states are treated as incomplete work.

| State | Appearance | Behaviour |
| --- | --- | --- |
| Default | The mobile-nav layout at rest, with full contrast and a clear label. | Ready for input or selection. |
| Hover | Pointer-only highlight: subtle background or border change. | No change on touch devices; hover never carries essential information alone. |
| Active | Pressed or selected appearance while interaction is in progress. | Feedback appears within 100 ms of input. |
| Disabled | Reduced contrast, no pointer response, still readable. | Explain why it is unavailable nearby when the reason is not obvious. |
| Loading | Skeleton blocks or a progress indicator replace live content. | Keep layout dimensions stable so content does not shift. |
| Empty | Show the layout structure with an explanation and one action that adds or finds content. | Offer one clear next action and, where relevant, a reset for filters. |
| Error | Keep navigation in place, show the failure in the content area, and offer retry. | Keep entered data, place the message next to the problem, and offer a retry. |

## Pre-publish checklist

The canonical publishing checklist lives in `../CONTRIBUTING.md`; the checks below are specific to this file.

- [ ] Compact navigation patterns and reach rules are complete.
- [ ] All seven states appear by name: default, hover, active, disabled, loading, empty, error.
