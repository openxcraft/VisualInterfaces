# Volunteer Shift Signup Layout

A page that lists open volunteer shifts with their roles, times, and places left, and carries one shift through signup, reminder, check-in, and an approved hours record without hiding a requirement or a deadline.

## Classification

- Category: layouts / volunteer shift signup

When to use:

- A page where people give their time in named shifts — a role, a meeting point, and a start and end time — and claim a place before the shift fills.

When to avoid:

- Using this layout for finding one time that suits a whole group, for booking a paid service slot, for reserving a room or equipment, or for finding a substitute for a shift already claimed.

## Elements and components

Open shifts browsed by time or by role; a shift card naming the role, the meeting point, the start and end time, and the places left; a sign-up sheet with one line per spot, so a full shift is visibly full; role requirements stated on the card, with shifts a person is not cleared for marked as such rather than hidden without explanation; a signup step that repeats the role, time, and meeting point before it is confirmed; a commitments view listing every claimed shift; reminders before each shift and an urgent call-out when someone drops out close to the day; a waitlist that opens when the last place goes; day-of check-in; an hours log counted per volunteer and approved after the shift; and a coordinator view with a live roster and day-of attendance.

## Layout and responsive rules

- Order open shifts by start time first, so the shift that needs people soonest is easiest to reach; browsing by role keeps the same time order inside each role.
- Places left is a plain number beside every shift, never a bare label: a shift with one place left says so, and a full shift says it is full and offers the waitlist instead of a dead control.
- The role, meeting point, start and end time, and any preparation — what to bring, what to wear, who to ask for on arrival — appear on the shift card or one tap from it, never only after signup.
- A role that needs clearance, training, or a check states that requirement before signup, and a person who is not cleared sees why the shift cannot be claimed and how clearance is gained, rather than a silently missing shift.
- Signup is one decision with one confirmation: choose the shift, check the role, time, and meeting point, then confirm. Where a request needs coordinator approval, it stays labelled as a request until it is confirmed, and the page states when an answer is expected.
- Signing up without an account through one shared link is an equal route where the programme allows it: the link leads to the same shift list, and confirmation and reminders carry the shift, time, place, and coordinator contact.
- The commitments view lists claimed shifts in time order with the meeting point and preparation repeated, so nobody must search old messages on the day.
- Cancelling shows its effect before it is done — the place reopens at once for someone else — and cancellation is never harder to find than signup was.
- A swap between two volunteers keeps capacity enforced throughout: the place is never double-counted and never briefly open to a third person.
- Recurring shifts are built once as a series with holidays and one-off changes removable, and claiming one date in a series never silently claims the whole series.
- Reminders name the role, time, and meeting point rather than sending a bare prompt to open the page, and an urgent call-out states plainly that a place has opened close to the day.
- Keep the page usable on a slow connection: shift text and places left load first, and a failed refresh keeps the last known list on screen with its age stated.
- Touch targets are at least 44 px in the smallest dimension, and the signup action stays reachable without scrolling on compact screens once a shift is open.
- Places-left changes and countdowns are announced as text and honour the reduced-motion preference; no shift depends on animation or colour alone to be understood.

## Signup, attendance, and hours

- Confirmation names the role, the date, the start and end time, the meeting point, the preparation, and who to ask for, and states what to do when plans change.
- Check-in on the day happens in the same view that held the commitment, so attendance is recorded where the person already is; a coordinator can also mark attendance from the live roster.
- Hours are counted from check-in and check-out where those exist, shown to the volunteer before approval, and corrected through a stated route when the count is wrong.
- The approved hours log is the volunteer's own record: it can be viewed and exported without asking a coordinator, and it never exposes other volunteers' details.
- A no-show is recorded plainly and privately, with the consequence, if any, stated in advance rather than discovered afterwards.

## States

Every element and page in this group defines all seven states. Missing states are treated as incomplete work.

| State | Appearance | Behaviour |
| --- | --- | --- |
| Default | The volunteer shift signup layout at rest, with open shifts in time order, full contrast, and a clear label on every action. | Ready for input or selection. |
| Hover | Pointer-only highlight on a shift card or signup control: subtle background or border change. | No change on touch devices; hover never carries essential information alone. |
| Active | Pressed or selected appearance on the chosen shift and the signup control while the action is in progress. | Feedback appears within 100 ms of input. |
| Disabled | A full shift or a role without clearance shown with reduced contrast, no pointer response, still readable, with the reason stated beside it. | Explain why it is unavailable nearby when the reason is not obvious. |
| Loading | Skeleton blocks for shift cards or a progress indicator replace live content while shifts refresh. | Keep layout dimensions stable so content does not shift. |
| Empty | No open shifts shows the layout structure with an explanation, the period searched in plain words, and one action to widen the period or follow a role. | Offer one clear next action and, where relevant, a reset for filters. |
| Error | A failed refresh or a failed signup keeps the shift list and the entered details in place, shows the failure in the content area, and offers retry. | Keep entered data, place the message next to the problem, and offer a retry. |

## Pre-publish checklist

The canonical publishing checklist lives in `../CONTRIBUTING.md`; the checks below are specific to this file.

- [ ] Role, meeting point, start and end time, and places left appear on every shift card.
- [ ] Clearance requirements, request-versus-confirmed status, and cancellation effect are stated before signup.
- [ ] Waitlist, reminders, urgent call-out, check-in, and approved hours are covered.
- [ ] Capacity stays enforced through signup, cancellation, and swaps.
- [ ] All seven states appear by name: default, hover, active, disabled, loading, empty, error.
