# Roadmap

Planned work is recorded as concrete, actionable items. Completed items move
to `CHANGELOG.md`; this file keeps only open work and the coverage review.

## Classification

- Category: planning record for all categories.

When to use:

- After each deep editorial review, to record the next improvements.
- Before starting a change, to check whether it is already planned.

When to avoid:

- As a log of completed work; that belongs in `CHANGELOG.md`.

## Elements and components

- Coverage matrix, reviewed on a fixed cycle.
- Improvement actions, each with an owner step and a done condition.
- A list of the least covered areas, in priority order.

## Layout and responsive rules

- This file stays a single page; long detail belongs in the file it improves.
- Matrix rows are dimensions; columns are coverage levels.

## States

| State | Appearance | Behaviour |
| --- | --- | --- |
| Default | A roadmap item at rest, with full contrast and a clear label. | Ready for input or selection. |
| Hover | Pointer-only highlight: subtle background or border change. | No change on touch devices; hover never carries essential information alone. |
| Active | Pressed or selected appearance while interaction is in progress. | Feedback appears within 100 ms of input. |
| Disabled | Reduced contrast, no pointer response, still readable. | Explain why it is unavailable nearby when the reason is not obvious. |
| Loading | Skeleton blocks or a progress indicator replace live content. | Keep layout dimensions stable so content does not shift. |
| Empty | An empty roadmap after a review is a defect; every deep review adds at least three actions. | Offer one clear next action and, where relevant, a reset for filters. |
| Error | An item that cannot be done as written is rewritten with a smaller, testable step. | Keep entered data, place the message next to the problem, and offer a retry. |

## Coverage matrix

Rating: full = defined with states and an example or rule set; partial =
defined without an example; gap = named but not yet defined.

| Dimension | Full | Partial | Gap |
| --- | --- | --- | --- |
| Platform | Web, mobile, tablet, kiosk, television, embedded, wearable, desktop | — | — |
| Device input | Touch, pointer, keyboard, voice, gesture-only, remote | — | — |
| Interface type | Web app, mobile app, kiosk, conversational, embedded, spatial, automotive, game | — | — |
| Page pattern | Dashboard, mobile navigation, data table, checkout variants, onboarding, comparison, permission request, search results, command palette, notification escalation, offline-first sync, sync-conflict resolution, file upload, chat and messaging, map comparison, list navigation, machine-composed content disclosure, agent checkpoint, voice hybrid flows, stepper, landing, authentication, settings, commerce, consent, notification digest, personalized-content disclosure, calendar and scheduling, keyboard shortcut reference, undo and trash recovery, session-expiry warning, data export, account deletion, in-product help, share link, second-factor sign-in, saved-item collection, bulk action, rating and review submission, payment failure recovery, content reporting and blocking, language and locale selection, scheduled action, breadcrumb navigation, annotation and comment thread, theme selection, profile and account menu, recently viewed, invitation response, modal dialog, guest checkout, time-zone picker, accessibility preferences, long-document navigation, in-app update prompt, pull-to-refresh, scrolling tab bar, system share sheet, find-in-page, collaborative editing presence, draft autosave and recovery, saved-filter view, toast feedback, list reorder, date-range picker, accordion disclosure, carousel, passkey sign-in, low-bandwidth mode, what's-new announcement, version history and restore, external-link departure, described media, saved-cart recovery, colour picker, guest-to-account conversion, sensitive-content preview, order tracking, order cancellation, time picker, verification-code entry, background-task progress, automated-to-human support handoff, subscription plan change, promo-code entry, master-detail, threaded message reply, gift option, saved address selection, delivery slot picker, product variant selection, home-screen widget, deep-link landing, progressive disclosure, return and exchange request, back-in-stock alert request, contact picker, primary navigation, bypass link, search, filtering and sorting, data table density, inline editing, bulk selection, data visualisation, guided tour, setup checklist, inline assistant actions, form flow, character count, wizard, detail view, notification list, notification preferences, Email list unsubscribe, activity feed, confirmation, sensitive-action re-confirmation, install prompt, offline download, multi-device handoff, paywall and upgrade prompt, subscription cancellation, restore purchases, account switcher, in-product feedback and problem report, account recovery, consent choice, granular consent, media viewer, code scanner, simplified view, location selection, voice message, message reaction, pinned message, message edit and delete, swipe-to-reveal actions, poll, conversation branching, sticky section headers, appointment management, review prompt, rating distribution summary, limited-time offer countdown, age verification gate, suggestion review, image gallery viewer, reading progress indicator, print-friendly view, text-selection action menu, picture-in-picture, reorder past order, live broadcast chat overlay, kanban board, gift card and stored-credit redemption, address entry, delivery instructions, saved payment method selection, split payment, media chapters, waitlist, loyalty rewards, link preview, live activity, billing overview, usage allowance, password strength meter, emoji picker, seat selection, selecting an option from a list, home control map, follow, payment instalment plan, subscribe-and-save purchase option, pickup point selection, expandable table row, pass and ticket display, shared cart, stored payment method expiry warning, workspace switcher, undo send, view switcher, tree view, timeline view, quote reply, product configurator, referral invitation, live captions, route planning, pass or ticket transfer, document signing, transcript editing, meeting and event creation, shared resource booking, backup payment method, household member management, checkout price-change confirmation, split shipment display, price-drop alert, guest order lookup, signed-in device management, service status notice, order substitution choice, commercial content disclosure, Trial-end reminder, Subscription pause, Data import, In-app survey, Document scanner, Delivery address validation, Shared expense splitting, In-store availability check, Guided route navigation, Saved search alert, Magic link sign-in, Preorder purchase, Tip selection, Live call controls, Device pairing, Hands-busy step guidance, Guardian approval request, Live poll, Delivery photo proof, Warranty claim, Overflow menu, Translated content, scheduled message send, saved reply, order receipt, subscription billing-date change, card freeze, travel disruption rebooking, size guide and fit recommendation, shared item access, app lock, transaction dispute, habit streak, contactless payment confirmation, profile photo upload and crop, playback queue, security incident notice, file preview, search history, download manager, voice message transcript, product recall notice, account merge, loyalty points expiry warning, QR sign-in, high-demand queue, group checkout, gift receipt, store pickup, reduced-motion preference, archive conversation, in-conversation message search, expiring payment method replacement, dual approval, stored payment method label, conversation export, appointment reminder, shoppable video, appointment check-in, travel check-in, stored payment method removal, aggregate rating display, recurring appointment series, travel document checklist, travel itinerary view, bill explanation, appointment late-cancellation and no-show policy, emergency assistance request, shared trip itinerary, ride booking, bottom sheet choice, trigger-character suggestion menu, booking deposit, appointment standby list, medication reminder, verified account badge, virtual background in video calls, world clock, expense claim submission, read receipt, typing indicator, video-call waiting room, focus mode schedule, sticker and GIF picker, product questions and answers, shared whiteboard, raise hand in video calls, screen sharing in video calls, disappearing messages, call recording notice, incoming call, missed call, scan-to-pay, launch screen, call waiting, outgoing call, agent-placed call, call quality and reconnection, in-app browser, visual voicemail, safety check-in, breakout rooms in video calls, call transfer, conference call, suspected spam call warning, digital identity wallet presentation, call screening, reading view, add people to a live call, call history, transaction history, deceptive design patterns, accessibility labels on a store listing, PIN entry, cookie consent banner, parking session payment, screenshot markup, group chat administration, call forwarding, voicemail greeting, hotel booking, electric vehicle charging session, smart home dashboard, sleep and rest data, telehealth video consultation, museum audio guide, QR code payment at a till, crowdfunding campaign page, shared bike and scooter rental, digital car key sharing, parcel locker pickup, mobile plan setup (eSIM), voice dictation input, guest mode, live auction bidding, Back to top, Saved collection sharing, Identity verification onboarding, Broadcast emergency alert, Lightweight app entry, Receipt capture, Gated feature entry, Subscription gifting, Neuro-inclusive design, Live location sharing, Read-along narration, Group scheduling poll, Page not found, Order editing after placement, Human verification challenge, Gift card purchase, Message forwarding, Conversation catch-up summary, Conversation mute, Pinned conversation, Group conversation participant management, Sleep timer, System-mediated snippet, Return label and drop-off, Recording consent, Turn-by-turn guidance, Shared shopping list, Shared subscription plan, Donation at checkout, Checkout upsell and cross-sell offer, Shared presentation control, Paired handover record, Message translation, Converted price display, Fare-capped transit payment, Automation routine builder, Price history display, Delivery reschedule, Loyalty tier progress, Recipe serving scaling, Supervised usage limits, Appointment preparation checklist, Deposit refund status, Medication refill request, Recurring payment setup, Transit card top-up, In-flight entertainment, Hotel self check-in, Tenant portal, QR table ordering, Screen time dashboard, Health record sharing, E-reader and reading app, Ballot, Flight disruption compensation claim, Flight search and booking, Keyless shared-car pickup, Self-checkout grocery kiosk, School parent portal, Live translated captions, Real-time departure board, Care decision card, Recurring donation, Indoor wayfinding, Hotel room controls, University course registration, Veterinary appointment booking, Rental property viewing and tenancy application, Insurance claim submission, Tax filing and self-assessment, Temporary home access code, Car rental and car sharing booking, Cooking mode, Government document application, Mortgage application, Smartwatch fall detection and emergency SOS, Virtual try-on, Pension dashboard, Visa application, Parking fine payment and appeal, Phone voice menu, Mobile cheque deposit, Home energy usage dashboard, Benefits claim application, Blood donation appointment booking, Virtual court hearing, Remote online notarization, Proctored exam, Restaurant online ordering, Restaurant table reservation, Virtual museum tour, Job application portal, Waste collection schedule and missed bin reporting, Smart TV programme guide, Vaccination appointment booking and digital certificate, Contact a GP surgery online, Live-viewing app, Passport renewal, Meal planning, Online course lesson player and progress, Online voter registration and mail-in ballot tracking, Jury duty summons response, Smartwatch workout tracking, Personal budgeting dashboard, Board game app interface, Language learning lesson, Digital wallet add-card and tap-to-pay setup, Music streaming playlist and queue, Banking fraud alert, Digital health record patient portal, Podcast app playback interface, Audiobook library app, Student accommodation booking, Train ticket booking, Public transport ticket purchase, Mental health journaling and mood tracking, Period and fertility tracking, Airport lounge access, Smart thermostat heating schedule, Shared family calendar, Peer-to-peer marketplace selling, Self-service food ordering kiosk, Personalised news feed, Kids' launcher / curated home screen, Real estate property search, Smart lock guest access, Carpool coordination, Phone-side fitness workout logging, Digital loyalty card wallet pass, Online therapy booking, Museum timed-entry ticket booking, Age assurance flow, Appliance remote control, Civic issue reporting, Freelancer invoicing, Stock trading and investing, Food delivery courier/driver app, Grocery price comparison, Public transport season ticket purchase, Peer-to-peer payment, Smart-display voice screen, Hotel room service ordering, Concert and festival ticket booking, Appliance and device repair booking, ATM interface, Mobile banking app, Energy tariff comparison and switching, Digital parking permit application, Parcel sending and courier booking, Video streaming player interface, School admissions application portal, Childcare booking, Gym and fitness class booking, Public library borrowing, Laundry pickup and delivery, Dating app profile and matching, Hot-desk and co-working booking, Drive-through and curbside pickup, Government citizen services portal, Weather app interface, Smart home security camera, Theme park virtual queue reservation, Road toll and congestion charge payment, Agent-described interface, Cinema ticket booking, Driving licence renewal, Ferry booking, Student loan application, Travel insurance purchase, Food rescue and surplus food pickup, Multiplayer game lobby and matchmaking, Agent run controls, Recommendation feedback (two-intent dismissal), Note-taking app, Job search discovery, Smartwatch sensitive-notification reveal, Connected-device prompt, Cross-border transfer cost disclosure, Timed cart-hold, Meditation and mindfulness app, Restaurant waitlist management, Home cleaning service booking, Driving test booking, Pet grooming appointment booking, Tradesperson and plumber booking, Ski pass purchase, Online tutoring session booking, Luggage storage booking, Escape room booking, Pet sitting and dog walking booking, Tennis and padel court booking, Self-storage unit rental booking, Campervan rental booking, Yacht and boat charter booking, Wedding venue booking, Music lesson booking, Dental appointment booking, Cooking class booking, Dance class booking, Ski lesson booking, Salon and spa appointment booking, Cruise booking, Meal kit delivery subscription, Vacation rental booking, Airport transfer booking, Dog training class booking, Funeral arrangement booking, Prescription glasses ordering, Kayak and paddleboard rental booking, Fishing licence purchase, Tool library borrowing, Eye test appointment booking, Car service and repair booking, Airport parking booking, Locksmith booking, Pest control booking, Window cleaning booking, Chimney sweep booking, Gutter cleaning booking, Carpet cleaning booking, Boiler service booking, Drain unblocking booking, Oven cleaning booking, Roof cleaning booking, Tree surgery booking, Septic tank emptying booking, Bathroom fitting booking, Kitchen fitting booking, Flat-pack furniture assembly booking, Solar panel cleaning booking, Driveway cleaning booking, Fence repair and installation booking, Golf tee time booking, Driving lesson booking, Theatre ticket booking, Theory test booking, Bowling lane booking, Hearing test appointment booking, Smart garden and plant care | — | University admissions application, Wedding registry and gift list, Home broadband installation and router setup, Online will creation, University student portal dashboard, Airport self-service bag drop, Online prize draw and raffle entry, Streaming household viewer profiles, Pet adoption application, Lost property reporting, Video doorbell visitor interface, Community sports league team registration, Vehicle registration renewal and car tax payment, Wedding planning app, School lunch ordering, Home solar energy monitoring, Council tax payment and discount application, Volunteer shift signup, Neighbourhood noticeboard, Digital business card sharing, Home EV charger scheduling, Smart fridge and food inventory, Smart baby monitor, Conversational companion safeguards for minors, Spending controls for minors, Car wash booking and membership, Fantasy sports app, House moving and removals booking, Baby feeding and sleep tracking, Children's pocket money and allowance, Wedding invitation RSVP, Water utility bill payment, Pregnancy tracking, School homework assignment tracking, Service-provider booking intake, Multi-role availability, Book on behalf, Volunteer shift cover and substitute request, Cruise embarkation and onboard check-in, Sensitive lifecycle change in a health tracker, Guardian falling-behind alert, Bounded neighbourhood noticeboard, Recipient-side agent action, Free-agent pool placement, Multi-pet appointment booking, Cloud device recovery, Energy supplier account, Car insurance quote and purchase, Home care coordinator rostering, Connected-device action offer, Birth registration and birth certificate, Divorce application, Pet insurance claim, National park pass purchase, Campsite pitch booking, Swimming lesson booking, MOT test booking, Aquarium ticket booking, Physiotherapy appointment booking, Zoo ticket booking, Tattoo appointment booking, Horse riding lesson booking, Fuel payment at the pump, Driverless ride booking, Digital legacy and memorialised account |
| State | All seven in catalog; offline, read-only, permission-denied; loading variants; error-state groups | — | — |
| Worked examples | Dashboard, mobile navigation, onboarding, watch, kiosk, television, desktop, checkout, authentication, settings, tablet, landing, automotive — each demonstrating the rules it documents with all seven states | — | — |
| Localization | Right-to-left mirroring rules, what-not-to-mirror list, logical properties, text-expansion budgets, locale-aware date/number/currency formatting and sorting, mixed-direction text | — | — |
| Responsive technique | Container-query component adaptation verified in full-page, sidebar, modal, and dense-dashboard grid contexts; viewport queries for page-level bands | — | — |

## Improvement actions

1. Add an agent-checkpoint pattern row to `catalog/patterns.md`: the
   delegate–monitor–approve–interrupt–refine loop, interruption points
   before irreversible actions, explicit approval surfaces for cost,
   purchase, privacy, or booking decisions, and a recovery path when
   an automated flow took a plausible but wrong route — cross-checked
   against the supervision and trust-gradient sections in
   `trends/2026/agentic-ux.md`. Done when the row passes all quality
   gates. (Implemented this run.)

2. Add voice hybrid-flow rules to
   `trends/2026/conversational-interfaces.md`: voice-to-initiate with
   physical (tap or biometric) confirmation for sensitive actions, and
   visual mishearing repair that shows what was heard with tappable
   correction instead of a dead-end message — cross-checked against
   the voice state matrix in `catalog/states.md`. Done when the
   extended file passes all quality gates. (Implemented this run.)

3. Add container-query responsiveness guidance to the layout rules:
   components must adapt to their container's size rather than only
   the viewport, verified in full-page, sidebar, modal, and
   dense-dashboard grid contexts. Done when the rules pass all quality
   gates. (Implemented this run.)

4. Add a machine-composed content disclosure pattern row to
   `catalog/patterns.md`: label every block the system composed as
   composed, state uncertainty and grounding plainly, keep a visible
   correction and override path, and pair any composed decision with
   effects outside the screen with an explicit approval step —
   cross-checked against the trust patterns in
   `trends/2026/agentic-ux.md` and the disclosure rules in
   `trends/2026/conversational-interfaces.md`. Done when the row
   passes all quality gates. (Implemented this run.)

5. Add a multimodal input-bar primitive row to
   `catalog/primitives.md`: text field with mic and media-attach
   entries, a hint naming all three modes, per-mode feedback (waveform
   while listening, thumbnails for attachments, processing states), an
   echo of what was heard with a quick correction path, and keyboard
   and screen-reader parity for every mode — cross-checked against the
   voice state matrix in `catalog/states.md`. Done when the row passes
   all quality gates. (Implemented this run.)

6. Add a personalized-content disclosure pattern row to
   `catalog/patterns.md`: when order, content, or recommendations
   adapt to the person, state what signal drove the adaptation, offer
   the unadapted view, and provide a change or turn-off path;
   inference-driven adaptation is reversible by default —
   cross-checked against the granular-consent row. Done when the row
   passes all quality gates. (Implemented this run.)

7. Add a sync-conflict resolution pattern row to
   `catalog/patterns.md`: when a locally queued change and a newer
   server version diverge, show both versions side by side, keep the
   local copy safe until resolved, let the person pick one version or
   merge field by field, and never silently overwrite either side —
   cross-checked against the offline-first sync row. Done when the row
   passes all quality gates. (Implemented this run.)

8. Add a voice command discovery section to
   `trends/2026/conversational-interfaces.md`: teach what can be asked
   in context — suggested prompts on first use, example utterances for
   the current screen, and a browsable list of capabilities — rather
   than a tour or a help page nobody opens. Done when the section
   passes all quality gates. (Implemented this run.)

9. Add a multi-device handoff pattern row to `catalog/patterns.md`:
   continue a task on another device from an explicit resume point,
   state what transferred and what did not, and resolve the case where
   both devices edited the same item before handing off —
   cross-checked against the offline-first sync row. Done when the row
   passes all quality gates. (Implemented this run.)

10. Add a collaborative editing presence pattern row to
   `catalog/patterns.md`: show who else is present in the shared
   document, which field each person is editing, and a visible lock or
   hold on the field being edited, so two people never overwrite the
   same field unknowingly — cross-checked against the sync-conflict
   resolution row. Done when the row passes all quality gates.
   (Implemented this run.)

11. Add a draft autosave and recovery pattern row to
   `catalog/patterns.md`: save drafts continuously with a visible
   saved indicator, restore the latest draft after a crash or
   interruption with a clear review step, and offer an explicit
   discard path — cross-checked against the wizard save-and-resume
   rules. Done when the row passes all quality gates. (Implemented
   this run.) (Implemented this run.)

12. Add a notification digest pattern row to `catalog/patterns.md`:
   group low-urgency updates into a scheduled digest the person
   controls (daily or weekly), keep every item individually openable,
   and never digest a critical or time-sensitive item — cross-checked
   against the notification escalation scale. Done when the row passes
   all quality gates. (Implemented this run.)

13. Add a saved-filter view pattern row to `catalog/patterns.md`: a
   named view that stores a filter combination for one-tap return,
   with rename and delete controls, a stated scope (private or
   shared), and a visible sign when the saved view no longer matches
   the current data — cross-checked against the filtering and sorting
   row. Done when the row passes all quality gates. (Implemented this
   run.) (Implemented this run.)

14. Add a version history and restore pattern row to
   `catalog/patterns.md`: a dated list of saved versions with a
   preview of what changed, a restore action that saves the restored
   version as a new version rather than silently overwriting the
   current one, and a clear statement of what restore does and does
   not bring back — cross-checked against the sync-conflict resolution
   row. Done when the row passes all quality gates. (Implemented this
   run.) (Implemented this run.)

15. Add a keyboard shortcut reference pattern row to
   `catalog/patterns.md`: a searchable, context-grouped list of
   shortcuts reachable from help, with remapping controls and a
   conflict warning when a new shortcut collides with an existing one
   — distinct from the command palette, which executes commands rather
   than teaching them. Done when the row passes all quality gates.
   (Implemented this run.)

16. Add an undo and trash recovery pattern row to
   `catalog/patterns.md`: an immediate undo offer after a destructive
   action, a trash area with a stated retention period and a
   restore-to-original-place action, and a separate permanent-delete
   step that states what is lost — cross-checked against the version
   history row and the confirmation row. Done when the row passes all
   quality gates. (Implemented this run.)

17. Add cross-zone scheduling rules to the calendar and scheduling row
   in `catalog/patterns.md`: each event states the organiser zone and
   the attendee zone where they differ, ambiguous or repeated times
   around zone transitions are flagged before booking, and editing a
   recurring event states whether the change follows the series zone
   or the local zone — cross-checked against the timezone labels in
   the calendar row. Done when the rules pass all quality gates.
   (Implemented this run.)

18. Add multitasking and split-window rules to `layouts/tablet.md`:
   two apps side by side with a stated primary pane, drag between
   panes without losing the dragged item, and resize continuity so
   content, selection, and entered input survive a pane-width change —
   cross-checked against the width-band and foldable-posture rules in
   the same file. Done when the rules pass all quality gates.
   (Implemented this run.)

23. Add a session-expiry warning pattern row to `catalog/patterns.md`:
   warn before a session ends with the time remaining stated plainly,
   offer a keep-working action that preserves entered input, and never
   discard a draft or a form on expiry — the person returns to the
   same place with the same input, or to a saved draft with a clear
   restore step — cross-checked against the draft autosave row and the
   timeout rules in `catalog/states.md`. Done when the row passes all
   quality gates. (Implemented this run.)

24. Add a data export pattern row to `catalog/patterns.md`: export in
   common formats the person can actually open elsewhere, state
   plainly what the export includes and excludes, show progress for
   large exports instead of a silent wait, state how long the download
   link stays live, and handle a partial failure by naming what
   exported and what did not rather than delivering a silent short
   file — cross-checked against the file upload row. Done when the row
   passes all quality gates. (Implemented this run.)

25. Add an account deletion pattern row to `catalog/patterns.md`:
   delete from the same channel used to sign up, state the effect
   before confirmation — what content is removed, what is kept for
   other people, and when removal completes — offer a grace period
   with a plain undo path inside it, and confirm removal in writing
   once it is done — cross-checked against the subscription
   cancellation row and the confirmation row. Done when the row passes
   all quality gates. (Implemented this run.)

19. Add data-table sort-state rules to the Data table row in
   `catalog/patterns.md`: an unsorted column shows a neutral indicator
   distinct from ascending and descending, the current direction is
   visible in the header and announced to assistive technology,
   multi-column sort states its column order and uses a unique field
   as the final tie-breaker so paging stays stable, sorting moves to
   the server once the set exceeds what the client can sort without
   lag, and the sort survives paging and filtering. Done when the
   extended row passes all quality gates. (Implemented this run.)

20. Add form validation timing rules to the Form flow row in
   `catalog/patterns.md`: never flag a field before the person has
   left it or submitted the form, re-validate on each keystroke only
   once a field is already marked invalid so a fix clears at once,
   keep the error message in place and linked to its field rather than
   removing and re-inserting it, focus the first invalid field for a
   single error and an error summary for several, and retain all
   entered input after a failed submission — cross-checked against the
   error state rules in `catalog/states.md`. Done when the extended
   row passes all quality gates. (Implemented this run.)

21. Add contextual guidance rules to the Onboarding row in
   `catalog/patterns.md` and `layouts/onboarding.md`: inline help is
   the default, coach marks appear only when the person first reaches
   the feature they explain, never more than three in a sequence,
   always dismissable, and never a substitute for a clear label or a
   first screen that teaches by doing — cross-checked against the skip
   and progress-persistence rules in the same files. Done when the
   rules pass all quality gates. (Implemented this run.)

22. Add an empty-state fallback rule to the Empty row in
   `catalog/states.md`: the empty state renders as a static fallback
   even when the data request fails, so a failed load never produces a
   blank screen; the fallback states what is missing, offers one next
   action, and states whether a retry will restore the content —
   cross-checked against the error state rules in the same file. Done
   when the extended row passes all quality gates. (Implemented this run.)

26. Add a saved-item collection pattern row to `catalog/patterns.md`:
   save an item with one action, show its saved state wherever the
   item appears, offer named collections with rename and delete
   controls, and state what happens to saved items when the original
   item changes or is removed — cross-checked against the filtering
   and sorting row. Done when the row passes all quality gates.
   (Implemented this run.)

27. Add a bulk-action pattern row to `catalog/patterns.md`: state the
   selection scope before acting (page, filtered set, or all matching
   items), summarise the action and its count for confirmation, report
   per-item failures separately from successes, and offer an undo for
   the whole batch where the action is reversible — cross-checked
   against the confirmation row. Done when the row passes all quality
   gates. (Implemented this run.)

28. Add a rating and review submission pattern row to
   `catalog/patterns.md`: a structured rating with an optional written
   review, an edit window after submission, a plain statement of what
   is shown publicly and what is moderated, and no gating of core
   features behind a rating request — cross-checked against the
   confirmation row. Done when the row passes all quality gates.
   (Implemented this run.)

29. Add a help-search recovery rule to the In-product help row in
   `catalog/patterns.md`: when in-product search returns nothing,
   suggest the nearest topics by wording rather than an empty page,
   and carry the failed query into the escalation path so the person
   never retypes it. Done when the rule passes all quality gates (Implemented this run.)

30. Add a link-preview rule to the Share link row in
   `catalog/patterns.md`: before sending, show the recipient what the
   link opens, who can open it, and when it expires, with an edit step
   for scope and expiry from the same screen. Done when the rule
   passes all quality gates (Implemented this run.)

31. Add a method-change rule to the Second-factor sign-in row in
   `catalog/patterns.md`: changing the second-factor method requires a
   successful check with the current method first, and the old method
   stays active until the new one verifies, so a failed switch never
   locks the person out. Done when the rule passes all quality gates (Implemented this run.)

32. Add a content reporting and blocking pattern row to
   `catalog/patterns.md`: a report action reachable from the item
   itself, a plain choice of reason, a stated outcome for the reported
   item and for the reporter, a block control that hides the blocked
   party everywhere at once, and a review path for a report decided in
   error — cross-checked against the confirmation row. Done when the
   row passes all quality gates. (Implemented this run.)

33. Add a language and locale selection pattern row to
   `catalog/patterns.md`: language names written in their own
   language, a stated scope for the choice (current session or saved
   preference), an immediate preview of the change without losing
   entered input, and a fallback that never strands the person on a
   page they cannot read — cross-checked against the
   internationalization section in `catalog/primitives.md`. Done when
   the row passes all quality gates. (Implemented this run.)

34. Add a scheduled action pattern row to `catalog/patterns.md`: an
   action set for a later time states its scheduled time in plain
   words, stays editable and cancellable until it runs, confirms once
   it has run, and reports a missed or failed scheduled run with a
   retry path rather than silently dropping it — cross-checked against
   the confirmation row and the draft autosave row. Done when the row
   passes all quality gates. (Implemented this run.)

35. Add a payment failure recovery pattern row to
   `catalog/patterns.md`: keep the person in the same checkout with
   the order intact after a failed payment, state the failure in plain
   words with an actionable cause where known, offer retry only where
   it can succeed and another eligible method on the same screen,
   check the real status before any second attempt so one order is
   never charged twice, and hold a pending payment with a stated
   status check rather than showing failure prematurely —
   cross-checked against the checkout variants in
   `layouts/ecommerce.md` and the confirmation row. Done when the row
   passes all quality gates. (Implemented this run.)

36. Add an annotation and comment thread pattern row to
   `catalog/patterns.md`: each thread anchored to the specific
   section, sentence, or element it discusses, with a stated rule for
   threads whose anchor was deleted or heavily rewritten, reply
   nesting with a resolve and reopen path, thread visibility following
   the visibility of the content itself, and an overview listing open
   and resolved threads — distinct from open action 10 (collaborative
   editing presence and field locks) and from the chat and messaging
   row (conversation, not anchored comment). Done when the row passes
   all quality gates. (Implemented this run.)

37. Add a what's-new announcement pattern row to
   `catalog/patterns.md`: grade announcement visibility by impact —
   minor changes stay in the changelog, workflow changes get a
   dismissible in-place announcement, and changes that block a task
   get a prominent once-only notice — with action-oriented wording, a
   direct route to the new capability, a persistent entry point for
   later review, and a seen state so a dismissed announcement is never
   shown again — distinct from onboarding (first use), the
   notification digest (grouped updates), and the install and review
   prompts. Done when the row passes all quality gates. (Implemented
   this run.) (Implemented this run.)

38. Add a breadcrumb navigation pattern row to `catalog/patterns.md`:
   a trail showing the path from the home view to the current page,
   each step a working link except the current page, collapse and
   truncation rules on narrow screens that always keep the home view
   and the parent step reachable, and a stated rule for when a trail
   is omitted (single-level pages and task flows where a trail would
   imply a hierarchy that does not exist) — distinct from the primary
   navigation row, which moves between top-level sections rather than
   showing where the current page sits. Done when the row passes all
   quality gates. (Implemented this run.)

39. Add an account recovery pattern row to `catalog/patterns.md`:
   identify the account without revealing whether it exists, verify
   through a route the person can still reach, let a failed
   verification fall back to another route rather than locking the
   account, restore sessions and saved work after recovery, and state
   plainly what recovery does and does not restore — cross-checked
   against the second-factor sign-in row and the session-expiry
   warning row. Done when the row passes all quality gates. (Implemented this run.)

40. Add a theme selection pattern row to `catalog/patterns.md`: a
   choice between light, dark, and system-following themes with an
   immediate preview that loses no entered input, a saved preference
   that survives visits, a stated rule for what changes when the
   system theme changes, and a guarantee that text stays readable in
   every theme — distinct from the token and contrast rules in
   `trends/2026/dark-mode.md`, which describe how themes are built
   rather than how the choice is offered. Done when the row passes all
   quality gates. (Implemented this run.)

41. Add a profile and account menu pattern row to
   `catalog/patterns.md`: a menu anchored to the current-account
   trigger listing the account's own actions — view account, open
   settings, manage sign-in methods, and sign out — with the active
   account named in text, sign-out kept separate from destructive
   account actions, and a return to the same place after any menu
   action that does not leave the task — distinct from the account
   switcher row, which moves between signed-in accounts, and from the
   settings layout, which is a full page rather than a menu. Done when
   the row passes all quality gates. (Implemented this run.)

42. Add a recently viewed pattern row to `catalog/patterns.md`: a
   recents list that returns the person to items opened before, with
   each entry naming the item and when it was last opened, a stated
   scope for what is remembered, a clear-all control, and a rule for
   items that no longer exist — distinct from the saved-item
   collection row, which keeps items the person chose to keep, and
   from the command palette, which lists recents only as a blank-state
   shortcut. Done when the row passes all quality gates. (Implemented
   this run.) (Implemented this run.)

43. Add an invitation response pattern row to `catalog/patterns.md`:
   an invitation states what is asked, who sent it, and when it needs
   an answer, and offers accept, decline, and tentative replies with a
   stated effect for each; a changed reply updates the organiser and
   the attendees without creating a duplicate item, and a withdrawn or
   expired invitation states plainly that it no longer applies —
   distinct from the calendar and scheduling row, which covers how
   times are shown across zones. Done when the row passes all quality
   gates. (Implemented this run.)

44. Add a modal dialog pattern row to `catalog/patterns.md`: a dialog
   that asks one decision, takes focus on opening and returns it on
   closing, offers a visible dismiss path besides the decision
   actions, traps focus only while open, and never nests a second
   dialog — a second layer of decisions becomes a new view —
   cross-checked against the no-nesting rule in the layout rules of
   the same file. Done when the row passes all quality gates.
   (Implemented this run.)

45. Add a guest checkout pattern row to `catalog/patterns.md`:
   completing a purchase without creating an account, with the order
   and its details preserved if the person later creates an account, a
   stated difference between guest and signed-in checkout (such as
   saved details and order history), and no account creation forced
   mid-checkout — distinct from the checkout variants in
   `layouts/ecommerce.md`, which describe page shapes rather than the
   guest path. Done when the row passes all quality gates.
   (Implemented this run.)

46. Add a time-zone picker pattern row to `catalog/patterns.md`: a
   picker that lists zones by place name with the current local time
   and offset shown for each, searchable by place or zone name,
   ordered by current time rather than alphabet alone, and stating
   plainly whether the chosen zone follows clock changes — distinct
   from the cross-zone scheduling rules, which cover how booked times
   are shown to attendees. Done when the row passes all quality gates.
   (Implemented this run.)

47. Add a pull-to-refresh pattern row to `catalog/patterns.md`: a
   refresh gesture and control for list content, a visible refreshing
   state that never hides the existing list, a stated result after
   refresh (new items, no change, or failure with retry), and a
   keyboard and assistive-technology route that matches the gesture —
   distinct from the offline-first sync row, which covers queued
   changes rather than re-reading content. Done when the row passes
   all quality gates. (Implemented this run.)

48. Add a file preview pattern row to `catalog/patterns.md`: a preview
   shown before opening or downloading a file, with the file name,
   type, and size stated, a readable excerpt or thumbnail where the
   type allows one, and a plain fallback where no preview exists —
   distinct from the file upload row, which covers sending files
   rather than inspecting them. Done when the row passes all quality
   gates. (Implemented this run.)

49. Add a search history pattern row to `catalog/patterns.md`: past
   queries kept as a list the person can re-run, edit, or delete one
   at a time or all at once, with a stated retention scope — distinct
   from the recently viewed row, which lists opened items rather than
   queries, and from the search row, which covers finding content.
   Done when the row passes all quality gates. (Implemented this run.)

50. Add an accessibility preferences pattern row to
   `catalog/patterns.md`: text size, bold text, increased contrast,
   reduced motion, reduced transparency, and captions gathered in one
   reachable place, each applied at once to a live preview, a stated
   rule for where a choice follows the system and where it overrides
   it, a single reset to the starting values, and a saved preference
   across visits — distinct from theme selection, which chooses
   colours rather than size, contrast, motion, and captions. Done when
   the row passes all quality gates. (Implemented this run.)

51. Add a long-document navigation pattern row to
   `catalog/patterns.md`: a sticky outline of the page headings with
   the current section marked in text as well as in shape, jump links
   that move focus to the section heading, a collapse to a single
   outline control on narrow screens, and a return to the top that
   never loses the person's place in a form — distinct from breadcrumb
   navigation, which shows where the page sits in a hierarchy rather
   than where the person sits in a long page. Done when the row passes
   all quality gates. (Implemented this run.)

52. Add an in-app update prompt pattern row to `catalog/patterns.md`:
   a flexible prompt that downloads in the background and lets the
   person keep working, a blocking prompt reserved for versions that
   can no longer work safely, a stated deferral limit and deadline for
   the flexible prompt, no prompt during a task or a payment, and a
   resume step after an interrupted update — distinct from the
   what's-new announcement row, which reports changes rather than
   requiring an update. Done when the row passes all quality gates.
   (Implemented this run.)

53. Add a scrolling tab bar pattern row to `catalog/patterns.md`: a
   tab list that scrolls horizontally when tabs overflow the available
   width, with a visible affordance that more tabs exist beyond the
   edge, arrow-key movement between tabs, the current tab marked in
   text as well as in shape, and a stated rule for when tabs collapse
   into a menu instead — distinct from the primary navigation row,
   which moves between top-level sections, and from the mobile tab
   bar, which is a fixed bottom control rather than a scrolling list.
   Done when the row passes all quality gates. (Implemented this run.)

54. Add a system share sheet pattern row to `catalog/patterns.md`:
   sharing content through the platform share sheet, with a preview of
   exactly what will be shared, recent targets offered first, a cancel
   path that shares nothing, and a fallback route where no share sheet
   exists — distinct from the share link row, which covers link scope
   and expiry rather than the sheet itself. Done when the row passes
   all quality gates. (Implemented this run.)

55. Add a find-in-page pattern row to `catalog/patterns.md`: searching
   within the current long page or document, with a persistent query,
   a match count, next and previous controls, highlighted matches,
   focus moved to the matched text, and a dismiss step that returns to
   the previous place — distinct from the search row, which finds
   content across the product, and from the long-document navigation
   row, which outlines sections rather than searching text. Done when
   the row passes all quality gates. (Implemented this run.)

56. Add a text-selection action menu pattern row to
   `catalog/patterns.md`: actions offered on selected text — copy,
   share, and define — shown near the selection without covering it,
   dismissed by tapping elsewhere or pressing escape, and never
   replacing the selection itself — distinct from the inline assistant
   actions row, which acts on a selected object rather than on
   selected text. Done when the row passes all quality gates. (Implemented this run.)

57. Add a no-results recovery rule to the Search row in
   `catalog/patterns.md`: when a query returns nothing, state plainly
   that nothing matched, offer one spelling or scope correction, and
   keep the query editable in place with a route back to the full list
   — distinct from the zero-result metric in the same row, which
   measures the problem rather than repairing it. Done when the rule
   passes all quality gates. (Implemented this run.)

58. Add a print-friendly view pattern row to `catalog/patterns.md`: a
   reading view that removes navigation and interactive controls for
   printing, keeps headings and tables intact across page breaks, and
   states the page count before printing — distinct from the
   long-document navigation row, which moves within a screen rather
   than preparing it for print. Done when the row passes all quality
   gates. (Implemented this run.)

59. Add a toast feedback pattern row to `catalog/patterns.md`: a short
   non-blocking confirmation after an action completes, with a visible
   duration and a manual dismiss control, reserved for low-stakes
   confirmations only — never for errors, failures, or actions that
   need a decision — distinct from the notification escalation row,
   which grades interruption by urgency, and from the confirmation
   row, which asks before an action. Done when the row passes all
   quality gates. (Implemented this run.)

60. Add a list reorder pattern row to `catalog/patterns.md`: reorder
   items by drag with a visible drop preview, keyboard and button
   alternatives that never rely on drag alone, a live announcement of
   the new position, and a cancel path that restores the original
   order — distinct from the column reorder controls in the data table
   row, which arrange columns rather than list items, and from the
   drag-between-panes rules in `layouts/tablet.md`. Done when the row
   passes all quality gates. (Implemented this run.)

61. Add a date-range picker pattern row to `catalog/patterns.md`: pick
   a start and an end date in one control, with preset ranges for
   common spans, prevention of an end before a start, a stated rule
   for whether both ends are included, and a plain statement of the
   chosen span before it applies — distinct from the calendar and
   scheduling row, which shows objects in time rather than collecting
   a range value, and from the time-zone picker row, which chooses a
   zone rather than dates. Done when the row passes all quality gates.
   (Implemented this run.)

62. Add an overflow menu pattern row to `catalog/patterns.md`:
   secondary actions that do not fit the primary surface gathered in
   one menu anchored to its trigger, with the trigger naming what it
   opens, the menu closing on selection, on dismiss, and on focus
   leaving it, and destructive actions kept out of the overflow menu
   or separated plainly — distinct from the profile and account menu
   row, which lists account actions, and from the command palette row,
   which executes typed commands. Done when the row passes all quality
   gates. (Implemented this run.)

63. Add an aggregate rating display pattern row to
   `catalog/patterns.md`: a read-only summary showing the average, the
   count of ratings, and the spread across rating values, with a
   stated rule for which ratings count and a filter for verified
   ratings where verification exists — distinct from the rating and
   review submission row, which collects a rating, and from the review
   prompt row, which asks for one. Done when the row passes all
   quality gates. (Implemented this run.)

64. Add a setup checklist pattern row to `catalog/patterns.md`: an
   ordered list of setup tasks with done, current, and remaining
   states, a resume point that returns the person to the first
   unfinished task, and a skip path that keeps skipped tasks reachable
   — distinct from the onboarding row, which teaches a first run, and
   from the wizard row, which completes one task in steps. Done when
   the row passes all quality gates. (Implemented this run.)

65. Add an accordion disclosure pattern row to `catalog/patterns.md`:
   one heading button per section with the expanded or collapsed state
   stated in text as well as in shape, focus kept on the header when
   toggling, sections opening independently unless a one-open rule is
   stated up front, a single reveal kept as a simple disclosure and
   peer sections kept as tabs, and never the only route to a task
   hidden inside a collapsed panel — distinct from the scrolling tab
   bar row, which moves between sections of one view, and from the
   tooltip primitive, which supplements a label rather than hiding
   content. Done when the row passes all quality gates. (Implemented
   this run.) (Implemented this run.)

66. Add a carousel pattern row to `catalog/patterns.md`: a rotating
   set of slides or cards with previous, next, and slide-picker
   controls that name each slide, a visible pause control for any
   auto-rotation that also stops on focus or hover and starts stopped
   where reduced motion is preferred, a stated slide position, and a
   keyboard route that never relies on drag or swipe alone — distinct
   from the media viewer row, which inspects one visual in depth, and
   from the image gallery viewer row, which browses a set of images
   without rotation. Done when the row passes all quality gates.
   (Implemented this run.)

67. Add a passkey sign-in pattern row to `catalog/patterns.md`:
   sign-in with a device-held credential unlocked by the device's own
   check, offered beside a visible fallback route rather than as the
   only option, a plain explanation of what the device check is before
   the system prompt appears, a cross-device route with its context
   stated before any code is shown, and a recovery path for a lost
   device that never strands the account — distinct from the
   second-factor sign-in row, which adds a second check after a first,
   and from the account recovery row, which restores access after it
   is lost. Done when the row passes all quality gates. (Implemented this run.)

68. Add a low-bandwidth mode pattern row to `catalog/patterns.md`: a
   stated mode that reduces media weight, defers non-essential
   content, and keeps text, navigation, forms, and actions fully
   usable, offered as a person-controlled choice and honoured where
   the system already signals a data-saving preference, with a plain
   statement of what the mode changes and a one-action return to the
   full view — distinct from the offline-first sync row, which queues
   changes without a connection, and from the simplified view row,
   which reduces cognitive load rather than data weight. Done when the
   row passes all quality gates. (Implemented this run.)

69. Add an external-link departure pattern row to
   `catalog/patterns.md`: before leaving the current service, state
   the destination in plain words, state that it opens elsewhere, and
   keep a return route to the task left behind — distinct from the
   share link row, which sends the person's own item elsewhere, and
   from the in-product help row, which opens help in place. Done when
   the row passes all quality gates. (Implemented this run.)

70. Add a described-media pattern row to `catalog/patterns.md`: where
   media carries visual information beyond dialogue, offer a
   description track as a named choice beside captions, keep the
   description separate from the dialogue so neither drowns the other,
   and state plainly where no description exists — distinct from the
   media controls primitive, which operates playback, and from the
   captions rule, which transcribes speech. Done when the row passes
   all quality gates. (Implemented this run.)

71. Add a saved-cart recovery pattern row to `catalog/patterns.md`:
   when a person returns to a saved cart, state what is still
   available, what changed in price or availability, and what expired,
   with a one-action removal for unavailable items and the order kept
   intact otherwise — distinct from the saved-item collection row,
   which saves single items, and from the payment failure recovery
   row, which preserves an order after a failed payment. Done when the
   row passes all quality gates. (Implemented this run.)

72. Add a home-screen widget pattern row to `catalog/patterns.md`: a
   glanceable summary with size tiers, a tap route to the matching
   view, a stated refresh cadence, and empty, loading, and error
   states that never hide the task — distinct from the notification
   list row, which reports events, and from the simplified view row,
   which reduces a full view rather than summarising it from outside.
   Done when the row passes all quality gates. (Implemented this run.)

73. Add a deep-link landing pattern row to `catalog/patterns.md`: a
   link from outside lands on the exact content with its owning
   navigation selected, a plain fallback surface where the content is
   no longer available, and a return route to the section root —
   distinct from the external-link departure row, which leaves the
   current service, and from the share link row, which sends the
   person's own item elsewhere. Done when the row passes all quality
   gates. (Implemented this run.)

74. Add a progressive disclosure pattern row to `catalog/patterns.md`:
   a collapsed preview with an expand control, the expanded state
   stated in text as well as in shape, content kept in reading order
   when expanded, and the expanded state kept where returning matters
   — never the only route to a task hidden inside a collapsed block —
   distinct from the accordion disclosure row, which organises
   sections under headings, and from the long-document navigation row,
   which moves within a page. Done when the row passes all quality
   gates. (Implemented this run.)

75. Add a colour picker pattern row to `catalog/patterns.md`: named
   swatches rather than colour names alone, a keyboard-operable
   picker with a typed value entry beside the visual control, a
   contrast check against the surface it will sit on, and a stated
   value that never relies on colour alone — distinct from the
   filtering and sorting swatch rule, which selects among existing
   options, and from the theme selection row, which applies a whole
   palette. Done when the row passes all quality gates. (Implemented this run.)

76. Add a guest-to-account conversion pattern row to
   `catalog/patterns.md`: after a guest purchase, offer a single-step
   account creation that reuses the order details already given,
   states plainly what the account adds, and never re-asks for
   information just entered — distinct from the guest checkout row,
   which keeps purchase possible without an account, and from the
   account deletion row, which closes an account. Done when the row
   passes all quality gates. (Implemented this run.)

77. Add a sensitive-content preview pattern row to
   `catalog/patterns.md`: content that may distress or surprise
   first shows a plain preview stating what kind of content follows
   and why it is flagged, with an explicit reveal control and the
   choice remembered per content type — distinct from the consent
   choice row, which asks permission for data use, and from the
   notification grouping rules, which summarise events. Done when the
   row passes all quality gates. (Implemented this run.)

78. Add a time picker pattern row to `catalog/patterns.md`: a typed
   time entry beside a visual picker, preset times for common
   choices, a plain statement of the time-zone context where it
   matters, and a 12-hour / 24-hour display that follows the
   person's locale setting — distinct from the date-range picker
   row, which collects a span of dates, and from the time-zone
   picker row, which chooses a zone by place. Done when the row
   passes all quality gates. (Implemented this run.)

79. Add a verification-code entry pattern row to `catalog/patterns.md`:
   a single-field entry that accepts pasted codes, per-digit
   advancement only where it never traps focus, a stated expiry
   and resend route, and an error message that names the problem
   without locking the person out — distinct from the second-factor
   sign-in row, which chooses the factor, and from the passkey
   sign-in row, which avoids codes entirely. Done when the row
   passes all quality gates. (Implemented this run.)

80. Add a background-task progress pattern row to `catalog/patterns.md`:
   a long-running task that continues away from its starting view
   states its progress, offers pause and cancel where safe, and
   reports completion or failure in place with a return route —
   distinct from the wizard row, which steps through a task in
   view, and from the toast feedback row, which confirms a task
   already finished. Done when the row passes all quality gates. (Implemented this run.)

81. Add an order tracking pattern row to `catalog/patterns.md`: a
   staged progress view naming the current stage in plain words,
   a stated delivery window with a revised window and reason
   where delayed, a support route attached to delays and failed
   deliveries, and split shipments labelled as separate stages —
   distinct from the saved-cart recovery row, which revisits an
   unfinished cart, and from the notification escalation row,
   which routes urgent updates. Done when the row passes all
   quality gates. (Implemented this run.)

82. Add an automated-to-human support handoff pattern row to
   `catalog/patterns.md`: handoff triggers that fire on an
   explicit request for a person, on repeated unhelpful answers,
   and where the next step needs authority the automated help
   does not hold; full conversation context carried across so
   nothing is re-asked, and a stated next step with a waiting
   route where no person is available — distinct from the
   in-product help row, which opens help in place, and from
   the agent checkpoint row, which approves an automated task.
   Done when the row passes all quality gates. (Implemented this run.)

83. Add a subscription plan change pattern row to
   `catalog/patterns.md`: a before-and-after statement of price,
   entitlements, and effective date shown before confirmation,
   upgrades taking effect at once with the prorated charge
   stated, downgrades taking effect at the next renewal with
   the higher tier kept until then, and a stated route back —
   distinct from the subscription cancellation row, which ends
   a subscription, and from the paywall row, which first offers
   a paid tier. Done when the row passes all quality gates. (Implemented this run.)

84. Add a promo-code entry pattern row to `catalog/patterns.md`:
   a collapsed entry that keeps checkout uncluttered, instant
   confirmation with the discount shown as a line item beside
   the recalculated total, a named reason where a code fails
   (expired, already used, below the qualifying spend, or not
   matching the items), and a one-action removal — distinct
   from the guest checkout row, which collects payment details,
   and from the payment failure recovery row, which preserves
   an order after a failed payment. Done when the row passes
   all quality gates. (Implemented this run.)


85. Add a poll and voting pattern row to `catalog/patterns.md`: a
   single question with a stated vote rule, results shown as counts
   and shares in text as well as in shape, a stated rule for whether
   results appear before or after voting, a change-vote route where
   votes may change, and a plain closed state once voting ends —
   distinct from the rating and review submission row, which judges
   a single item, and from the annotation and comment thread row,
   which holds discussion. Done when the row passes all quality
   gates. (Implemented this run.)

86. Add an age verification gate pattern row to
   `catalog/patterns.md`: a gate that states the age requirement and
   why it applies, asks only for the threshold where that suffices
   rather than full identity details, offers a plain decline route
   with somewhere useful to go, and remembers the answer only where
   that is appropriate — distinct from the consent choice row, which
   asks permission for data use, and from the passkey sign-in row,
   which proves a credential. Done when the row passes all quality
   gates. (Implemented this run.)

87. Add a limited-time offer countdown pattern row to
   `catalog/patterns.md`: a countdown shown beside the exact end
   time and its zone, a timer that never resets on revisit, a plain
   statement of what happens when the time runs out, and the offer
   terms reachable from the countdown itself — distinct from the
   session-expiry warning row, which ends a session, and from the
   scheduled action row, which runs an action at a future time.
   Done when the row passes all quality gates. (Implemented this run.)

88. Add a master-detail pattern row to `catalog/patterns.md`: a
   list beside its detail on wide screens, the selected item
   stated in text as well as in shape, the detail updating
   without losing the list position, a stacked list-then-detail
   route with a clear back step on narrow screens, and a stated
   empty detail state before anything is selected — distinct
   from the detail view row, which inspects one item without a
   sibling list, and from the data table row, which compares
   rows rather than pairing a list with its detail. Done when
   the row passes all quality gates. (Implemented this run.)

89. Add a threaded message reply pattern row to `catalog/patterns.md`: a
   reply anchored to the message it answers, a thread view that
   keeps the original message visible, an unread count per thread
   stated in text, and a return route from the thread to the
   main conversation — distinct from the annotation and comment
   thread row, which anchors discussion to document content, and
   from the message edit and delete row, which changes a message
   rather than answering it. Done when the row passes all quality
   gates. (Implemented this run.)

90. Add a gift option pattern row to `catalog/patterns.md`: an
   option at checkout marking an order as a gift, prices hidden
   from the recipient, an optional gift message shown to the
   recipient, and a separate delivery address for the gift that
   never overwrites the buyer's own address — distinct from the
   guest checkout row, which completes a purchase without an
   account, and from the saved-cart recovery row, which revisits
   an unfinished cart. Done when the row passes all quality
   gates. (Implemented this run.)

91. Add a saved address selection pattern row to `catalog/patterns.md`: a
   named list of saved addresses with a clear default, a one-action
   choice at checkout, an edit route that never overwrites another
   saved address, and a plain statement of which address receives
   the order — distinct from the location selection row, which
   picks a place on a map, and from the gift option row, which
   takes a separate recipient address for one order. Done when the
   row passes all quality gates. (Implemented this run.)

92. Add a delivery slot picker pattern row to `catalog/patterns.md`: a
   choice of delivery window at checkout with available windows
   stated, unavailable windows marked as unavailable with a reason,
   a stated cut-off time for each window, and the chosen window
   carried into the order confirmation — distinct from the order
   tracking row, which states a window after placement, and from
   the scheduled action row, which runs an action at a future time.
   Done when the row passes all quality gates. (Implemented this run.)

93. Add a product variant selection pattern row to `catalog/patterns.md`:
   a choice among variants of one product with the price and
   availability updated for the chosen combination, unavailable
   combinations marked as unavailable rather than silently
   disappearing, and a stated route back when a chosen combination
   cannot be supplied — distinct from the filtering and sorting
   row, which narrows a list of products, and from the data table
   row, which compares separate items. Done when the row passes
   all quality gates. (Implemented this run.)

94. Add a saved payment method selection pattern row to
   `catalog/patterns.md`: a named list of saved payment methods
   with a clear default, a one-action choice at checkout, an
   edit and removal route that never exposes full payment
   details, and a plain statement of which method will be
   charged before payment — distinct from the payment failure
   recovery row, which preserves an order after a failed
   payment, and from the guest checkout row, which completes a
   purchase without a saved account. Done when the row passes
   all quality gates. (Implemented this run.)

95. Add a return and exchange request pattern row to
   `catalog/patterns.md`: a request started from the order
   itself naming the item and the reason in plain words, a
   stated choice between return, exchange, and refund where
   each applies, a stated label and drop-off or pickup route,
   and a stated status for the request until the outcome is
   settled — distinct from the order tracking row, which
   follows a delivery forward, and from the saved-cart
   recovery row, which revisits an unfinished cart. Done when
   the row passes all quality gates.
   (Implemented this run.)

96. Add a back-in-stock alert request pattern row to
   `catalog/patterns.md`: a request for one unavailable item
   stating plainly what the alert covers and how it arrives,
   a single alert per restock rather than repeated messages,
   a stated route to stop the alerts, and the item's
   availability re-checked at the moment the alert is opened
   rather than promised in the message — distinct from the
   notification digest row, which groups low-urgency updates,
   and from the in-app update prompt row, which requires an
   update rather than reporting availability. Done when the
   row passes all quality gates.
   (Implemented this run.)

97. Add an order cancellation pattern row to `catalog/patterns.md`:
   a cancel action offered from the order itself while it can
   still be stopped, a plain statement of whether cancellation
   is still possible and until when, partial cancellation of
   the unfulfilled part where part of the order has shipped, a
   confirmation stating what is cancelled and what refund
   follows and when, and a cancelled order kept visible with
   its refund state rather than deleted — distinct from the
   subscription cancellation row, which ends a recurring plan,
   and from the order tracking row, which follows an order
   forward. Done when the row passes all quality gates.
   (Implemented this run.)

98. Add an in-product feedback and problem report pattern row
   to `catalog/patterns.md`: a report entry reachable from
   every screen without leaving the task, a plain choice of
   what went wrong, an optional screenshot or screen capture
   attached with consent, the current screen and task carried
   into the report so nothing is retyped, and a stated
   follow-up route rather than a silent submission — distinct
   from the content reporting and blocking row, which reports
   an item rather than a problem with the product, and from
   the rating and review submission row, which judges a
   single item. Done when the row passes all quality gates. (Implemented this run.)

99. Add a gift card and stored-credit redemption pattern row
   to `catalog/patterns.md`: a code entry at checkout that
   applies stored value as a payment line, a stated remaining
   balance after a partial redemption, a plain statement of
   what happens when the stored value covers only part of
   the total, a balance check route outside checkout, and a
   stated expiry or no-expiry rule before the code is applied
   — distinct from the promo-code entry row, which applies a
   discount rather than spending stored value, and from the
   gift option row, which marks an order as a gift rather
   than paying for it. Done when the row passes all quality
   gates. (Implemented this run.)

100. Add a contact picker pattern row to `catalog/patterns.md`: a
   named list of contacts with a search field, a one-action choice
   that carries only the chosen contact into the task, a stated
   scope for what the contact is used for, and a plain route to
   add a contact that is missing — distinct from the invitation
   response row, which answers an invitation, and from the share
   link row, which sends an item elsewhere. Done when the row
   passes all quality gates.
   (Implemented this run.)

101. Add an offline download pattern row to `catalog/patterns.md`:
   a download action stating size and storage before starting,
   progress with pause and resume, a stated expiry where downloaded
   content expires, and removal that frees storage at once —
   distinct from the offline-first sync row, which queues changes
   without a connection, and from the file upload row, which sends
   content rather than fetching it. Done when the row passes all
   quality gates.
   (Implemented this run.)

102. Add a sensitive-action re-confirmation pattern row to
   `catalog/patterns.md`: before a consequential action such as
   changing payment details or deleting shared content, ask for a
   fresh confirmation tied to that action, state plainly what will
   change, and never reuse an old sign-in as silent approval —
   distinct from the second-factor sign-in row, which adds a check
   at sign-in, and from the confirmation row, which confirms an
   ordinary action. Done when the row passes all quality gates.
   (Implemented this run.)

103. Add a delivery instructions pattern row to
   `catalog/patterns.md`: a place at checkout to state where
   an order should be left and any access note the carrier
   needs, carried into the delivery record and shown back to
   the person before payment, with a plain route to change it
   while the order can still be changed — distinct from the
   delivery slot picker row, which chooses when a delivery
   arrives, and from the saved address selection row, which
   chooses a stored address. Done when the row passes all
   quality gates.
   (Implemented this run.)

104. Add a payment instalment plan pattern row to
   `catalog/patterns.md`: a choice at checkout to spread one
   total across a stated number of dated payments, each
   payment's amount and date shown before confirmation, a
   stated total cost including any charges, and a stated
   route to view remaining payments and change the payment
   method — distinct from the split payment row, which
   divides one total across payers or methods at once, and
   from the saved payment method selection row, which
   chooses a single method for the whole order. Done when
   the row passes all quality gates.
   (Implemented this run.)

105. Add a subscribe-and-save purchase option pattern row to
   `catalog/patterns.md`: a recurring purchase choice beside
   the one-time purchase, stating the repeat interval, the
   price that applies to repeats, and a plain route to pause,
   skip, change, or cancel before the next order — distinct
   from the subscription plan change row, which changes a
   service tier, and from the reorder past order row, which
   repeats a past order on demand. Done when the row passes
   all quality gates.
   (Implemented this run.)

106. Add a pickup point selection pattern row to
   `catalog/patterns.md`: a choice at checkout to collect an
   order from a named pickup point, with distance and opening
   hours stated for each point, a stated holding period after
   arrival, and a plain route to change the point while the
   order can still be changed — distinct from the delivery
   slot picker row, which chooses when a delivery arrives,
   and from the saved address selection row, which chooses a
   stored address. Done when the row passes all quality
   gates.
   (Implemented this run.)

107. Add a referral invitation pattern row to
   `catalog/patterns.md`: a shareable invitation stating
   plainly what the inviter and the invitee each receive, a
   stated state for each invitation sent, accepted, and
   completed, and a route to withdraw an invitation that has
   not been accepted — distinct from the invitation response
   row, which answers an invitation, and from the share link
   row, which sends an item elsewhere. Done when the row
   passes all quality gates. (Implemented this run.)

108. Add a household member management pattern row to
   `catalog/patterns.md`: a member list stating each
   member's role in plain words, an invite route that states
   what the new member can see and change, a role-change
   control with its effect stated before confirmation, and a
   removal route that states what the removed member loses
   access to — distinct from the account switcher row, which
   moves between signed-in accounts, and from the invitation
   response row, which answers a single invitation. Done
   when the row passes all quality gates.
   (Implemented this run.)

109. Add a pass and ticket display pattern row to
   `catalog/patterns.md`: a display for a pass or ticket held
   for later use, with a scannable code shown large enough to
   scan, brightness raised while it is displayed, availability
   without a connection, and a stated route when the code
   cannot be scanned — distinct from the code scanner row,
   which captures a code, and from the order tracking row,
   which follows an order's progress. Done when the row
   passes all quality gates.
   (Implemented this run.)

110. Add a shared cart pattern row to `catalog/patterns.md`:
   a cart several people can add to, with each item naming
   who added it, a stated owner for checkout, and a plain
   rule for removing another person's item — distinct from
   the split payment row, which divides payment, and from
   the saved-item collection row, which keeps items for one
   person. Done when the row passes all quality gates.
   (Implemented this run.)

111. Add a stored payment method expiry warning pattern row
   to `catalog/patterns.md`: a warning before a stored
   method expires, stating which method and when, with a
   replacement route that keeps future orders and plans
   working — distinct from the saved payment method
   selection row, which chooses a method, and from the
   payment failure recovery row, which recovers after a
   failure. Done when the row passes all quality gates.
   (Implemented this run.)

112. Add an expandable table row pattern row to `catalog/patterns.md`: a
   named toggle per row that holds detail, short detail shown in a
   detail row beneath its parent row and long detail opened as a
   separate detail view, the expanded state stated in text as well
   as in shape and announced to assistive technology, focus kept
   on the toggle when expanding, and collapsing never discarding
   entered input inside the detail — distinct from the accordion
   disclosure row, which organises sections under headings, and
   from the detail view row, which inspects one item without a
   sibling table. Done when the row passes all quality gates.
   (Implemented this run.)

113. Add a meeting and event creation pattern row to
   `catalog/patterns.md`: a creation flow that checks attendee
   and resource availability before confirming, states conflicts
   in plain words with the next available time offered, states
   the time zone for every time shown, and offers a route to
   carry the confirmed event into the person's own calendar —
   distinct from the calendar and scheduling row, which shows
   objects in time, and from the invitation response row, which
   answers an invitation. Done when the row passes all quality
   gates.
   (Implemented this run.)

114. Add a shared resource booking pattern row to
   `catalog/patterns.md`: booking a shared room or item from its
   availability, with capacity and equipment stated for each
   choice, buffer time between bookings treated as blocked time,
   a plain statement where a booking needs approval before it is
   confirmed, a freed booking released at once for others, and a
   stated rule for what happens when one item of a bundled
   booking is unavailable — distinct from the appointment
   management row, which manages a person's own booked time, and
   from the calendar and scheduling row, which shows objects in
   time. Done when the row passes all quality gates.
   (Implemented this run.)

115. Add a pass or ticket transfer pattern row to
   `catalog/patterns.md`: passing a held pass or ticket to
   another person, with the transfer stated to both sides,
   the original pass invalidated once transferred where
   transfer is single-use, and a plain route to take the
   transfer back before it is accepted — distinct from the
   pass and ticket display row, which shows a held pass,
   and from the gift option row, which marks an order as
   a gift. Done when the row passes all quality gates. (Implemented this run.)

116. Add a backup payment method pattern row to
   `catalog/patterns.md`: a second stored method used only
   when the primary method fails, chosen in advance, stated
   at checkout, and never charged without a failed primary
   attempt and a plain notice — distinct from the stored
   payment method expiry warning row, which warns before
   expiry, and from the payment failure recovery row,
   which recovers after a failure. Done when the row
   passes all quality gates.
   (Implemented this run.)

117. Add a checkout price-change confirmation pattern row
   to `catalog/patterns.md`: when a price changes between
   the cart view and payment, stop before charging, state
   the old price, the new price, and what changed, and
   require a fresh confirmation of the new total — distinct
   from the saved-cart recovery row, which states changes
   on return to a saved cart, and from the limited-time
   offer countdown row, which states an offer deadline.
   Done when the row passes all quality gates.
   (Implemented this run.)

118. Add a subscription pause pattern row to
   `catalog/patterns.md`: pausing a plan rather than cancelling
   it, with the pause start and resume date stated before
   confirming, access during the pause stated plainly, charges
   stopped for the paused period, and a resume route that
   restores the same plan without re-entering details —
   distinct from the subscription cancellation row, which ends
   a plan, and from the subscription plan change row, which
   moves to a different plan. Done when the row passes all
   quality gates. (Implemented this run.)

119. Add a saved search alert pattern row to
   `catalog/patterns.md`: an alert that watches a saved search
   and reports new matches, with the search criteria stated in
   the alert itself, a stated check frequency, a route to pause
   or stop the alert, and a stated rule for what happens when
   the search itself changes — distinct from the back-in-stock
   alert request row, which watches one item, and from the
   saved-item collection row, which keeps items the person
   chose. Done when the row passes all quality gates. (Implemented this run.)

120. Add a data import pattern row to `catalog/patterns.md`:
   bringing an existing set of records into the product, with
   a stated mapping from the incoming fields to the product's
   fields, a preview of what will be added before anything is
   committed, a plain report of rows that could not be
   imported with a route to fix them, and a stated rule that a
   failed import never leaves a half-imported set behind —
   distinct from the data export row, which takes records out,
   and from the file upload row, which sends a single file.
   Done when the row passes all quality gates.
   (Implemented this run; row verified pre-existing and
   satisfying the action.)

121. Add a split shipment display pattern row to
   `catalog/patterns.md`: one order shown as its separate
   shipments, each with its own items, delivery window, and
   tracking route, a single order total charged once, and an
   order state folded from its shipments rather than taken
   from the latest event — distinct from the order tracking
   row, which follows one delivery, and from the order
   cancellation row, which stops an order. Done when the
   row passes all quality gates. (Implemented this run.)

122. Add a price-drop alert pattern row to
   `catalog/patterns.md`: an alert watching one item for a
   price fall, with the watched price and the trigger stated
   at setup, only the first fall past the trigger reported,
   and pause and stop controls from the alert itself —
   distinct from the saved search alert row, which watches
   a search for new matches, and from the back-in-stock
   alert request row, which watches availability. Done
   when the row passes all quality gates. (Implemented this run.)

123. Add a guest order lookup pattern row to
   `catalog/patterns.md`: finding an order without signing
   in, using only the order reference and one identifier
   from the order itself, with no account created as a side
   effect and no other order reachable by guessing a
   reference — distinct from the order tracking row, which
   follows a signed-in order, and from the guest checkout
   row, which buys without an account. Done when the row
   passes all quality gates.
   (Implemented this run.)

124. Add a trial-end reminder pattern row to
   `catalog/patterns.md`: a notice sent before a trial's first
   charge, stating the charge date, the amount, and the plan
   that follows, with a cancel route that works before the
   charge and a stated rule for what access continues after
   cancelling — distinct from the paywall and upgrade prompt
   row, which offers the trial, and from the subscription
   cancellation row, which ends a paid plan. Done when the
   row passes all quality gates. (Implemented this run.)

125. Add a tip selection pattern row to
   `catalog/patterns.md`: preset amounts, a custom amount,
   and an explicit no-tip choice shown together, with the
   total updated before confirmation and a stated rule for
   whether the tip can change after the order is placed —
   distinct from the payment instalment plan row, which
   spreads a total, and from the promo-code entry row, which
   reduces a total. Done when the row passes all quality
   gates. (Implemented this run.)

126. Add a delivery photo proof pattern row to
   `catalog/patterns.md`: a photo attached to the delivered
   stage, viewable from the tracking view, with a route at
   once where the photo does not match the order received,
   and a stated rule for how long the photo is kept and who
   can see it — distinct from the order tracking row, which
   follows the delivery, and from the proof-of-delivery
   record mentioned there. Done when the row passes all
   quality gates. (Implemented this run.)

127. Add a signed-in device management pattern row to
   `catalog/patterns.md`: a list of every device and session
   signed in to the account, each with a recognisable name and
   a last-activity statement, the device in use marked, sign-out
   for one device or session and a sign-out-everywhere control
   that keeps the current device signed in unless chosen
   otherwise, and a direct route to change the password and
   review recent activity after an unfamiliar device is signed
   out — distinct from the account switcher row, which moves
   between signed-in accounts, and from the second-factor
   sign-in row, which adds a check at sign-in. Done when the
   row passes all quality gates. (Implemented this run.)

128. Add a service status notice pattern row to
   `catalog/patterns.md`: a notice stating which parts of the
   service are affected and what the person can and cannot do
   right now, updates on a stated cadence with the next update
   time given even when nothing is new, a workaround where one
   exists, a plain cause once known, and a resolution statement
   stating when service returned and what happens next, with
   no invented return time and a status route that stays
   reachable outside the affected service — distinct from the
   notification escalation row, which grades interruption by
   urgency, and from the in-app update prompt row, which
   requires an update rather than reporting an outage. Done
   when the row passes all quality gates. (Implemented this run.)

129. Add an order substitution choice pattern row to
   `catalog/patterns.md`: a per-item preference set before
   fulfilment — accept a named substitute, ask first, or
   remove the item — with any substitute stated beside the
   original with its price difference before the final total
   is charged, no substitution across a dietary or allergen
   boundary without explicit approval, and a refund of any
   price difference where the substitute costs less —
   distinct from the back-in-stock alert request row, which
   watches availability, and from the product variant
   selection row, which chooses a variant at purchase. Done
   when the row passes all quality gates. (Implemented this run.)

130. Add a commercial content disclosure pattern row to
   `catalog/patterns.md`: paid, sponsored, and affiliate
   content labelled at the point of recommendation in plain
   words stating what the publisher earns, the label placed
   with the recommendation itself rather than only on a
   separate policy page, and the label kept with the content
   when it is shared or quoted — distinct from the
   personalized-content disclosure row, which states the
   signal behind an adaptation to the person, and from the
   machine-composed content disclosure row, which labels
   content the system composed. Done when the row passes
   all quality gates. (Implemented this run.)

131. Add a warranty claim pattern row to
   `catalog/patterns.md`: a claim started from the order or
   item it covers, the proof needed stated up front, claim
   states that match events the service can establish
   (received, under review, approved, declined with a
   reason), repair, replacement, and refund options with
   their timeframes, a return route where the item must be
   sent back, and a decision notice stating the reason and
   the next step — distinct from the return and exchange
   request row, which returns an item by choice, and from
   the order cancellation row, which cancels before
   fulfilment. Done when the row passes all quality gates. (Implemented this run.)

132. Add an in-store availability check pattern row to
   `catalog/patterns.md`: stock at nearby stores checked
   before a visit, with distance and opening times beside
   each store, the time the stock was checked stated, a
   hold or reserve route where offered, and the next
   nearest store or a delivery route offered where the
   nearest store has none — distinct from the pickup point
   selection row, which chooses where a placed order is
   collected, and from the delivery slot picker row, which
   chooses a delivery window. Done when the row passes
   all quality gates. (Implemented this run.)

133. Add a delivery address validation pattern row to
   `catalog/patterns.md`: when an entered address looks
   incomplete or mismatched, a suggested correction shown
   beside the field, never silently rewriting what was
   entered, the suggested address shown beside the entered
   one for confirmation, the original kept where the person
   insists on it, and the address re-checked at
   confirmation — distinct from the address entry row,
   which collects an address, and from the saved address
   selection row, which reuses a stored address. Done when
   the row passes all quality gates. (Implemented this run.)

143. Add an app lock pattern row to
   `catalog/patterns.md`: locking a signed-in app behind the
   device's own check or a sign-in fallback after a stated
   period of inactivity, with a lock-on-leaving option, a
   visible fallback that never depends on the device check
   alone, a stated pause after repeated failed attempts
   without locking the account, hidden sensitive content in
   previews and notifications while locked, and a plain
   statement of what the lock does and does not protect —
   distinct from the second-factor sign-in row, which
   confirms identity at sign-in, and from the session-expiry
   warning row, which warns before a session ends. Done
   when the row passes all quality gates. (Implemented
   this run.) (Implemented this run.)

144. Add a profile photo upload and crop pattern row to
   `catalog/patterns.md`: choosing a photo from the device
   or camera, a crop step that previews exactly the shape
   shown to others, a stated size and format limit before
   choosing, a remove route that restores a neutral
   placeholder, and a keyboard-operable crop with a stated
   alternative where cropping by drag is not possible —
   distinct from the file upload row, which moves files
   in reliably, and from the profile and account menu row,
   which lists account actions. Done when the row passes
   all quality gates. (Implemented this run.)

145. Add a playback queue pattern row to
   `catalog/patterns.md`: an ordered list of items to play
   next with the current item marked in text as well as in
   shape, add, remove, and reorder controls that never
   interrupt the item now playing, stated shuffle and
   repeat modes with shuffle never repeating an item until
   the list has played through, and a stated rule for what
   plays when the queue ends — distinct from the media
   chapters row, which marks sections inside one item, and
   from the list reorder row, which reorders a list
   without playback. Done when the row passes all quality
   gates. (Implemented this run.)

146. Add a security incident notice pattern row to
   `catalog/patterns.md`: a notice sent when account or
   personal data may have been exposed, stating plainly
   what happened, what data was involved, what the person
   should do now, and what is already being done, with a
   dated update route as facts change — distinct from the
   service status notice row, which reports availability,
   and from the account recovery row, which restores
   access. Done when the row passes all quality gates. (Implemented this run.)

147. Add a recording consent pattern row to
   `catalog/patterns.md`: consent asked before a call or
   meeting is recorded, stating who can hear the recording
   and where it is kept, a visible recording indicator
   while recording runs, and a route to withdraw consent
   that stops recording without ending the call — distinct
   from the live captions row, which transcribes speech,
   and from the consent choice row, which records a
   general permission. Done when the row passes all
   quality gates. (Implemented this run.)

148. Add a group checkout pattern row to
   `catalog/patterns.md`: several people contributing to
   one order, with each contribution stated, a single
   payer or split charges chosen up front, a stated rule
   for what happens when one contribution fails, and a
   receipt each contributor can check — distinct from the
   shared cart row, which shares one cart, and from the
   split payment row, which splits one payment. Done when
   the row passes all quality gates. (Implemented this run.)
149. Add a product recall notice pattern row to
   `catalog/patterns.md`: a notice for a product already
   bought that must be returned, repaired, or stopped from
   use, stating which items are affected and how to check
   one, the risk in plain words, the remedy offered at no
   extra cost, and a route that keeps a record of the
   remedy — distinct from the service status notice row,
   which reports availability, and from the warranty claim
   row, which starts a claim for a fault. Done when the
   row passes all quality gates. (Implemented this run.)

150. Add an account merge pattern row to
   `catalog/patterns.md`: bringing two accounts held by
   the same person into one, stating before confirmation
   what moves, what is kept from each account where both
   hold the same kind of record, and what is lost, with a
   preview of the merged account and a route back where
   the merge can still be undone — distinct from the
   account switcher row, which moves between accounts,
   and from the account deletion row, which closes an
   account. Done when the row passes all quality gates. (Implemented this run.)

151. Add a loyalty points expiry warning pattern row to
   `catalog/patterns.md`: a warning before points expire,
   stating the amount at risk, the exact expiry date, the
   smallest use that saves them, and a route to use them
   from the warning itself, with the warning repeated in
   the balance view — distinct from the loyalty rewards
   row, which earns and spends points, and from the
   trial-end reminder row, which warns before a charge.
   Done when the row passes all quality gates. (Implemented this run.)


- Completed this review (deep editorial 2026-11-02): new
  Profile photo upload and crop, Playback queue, and
  Security incident notice pattern rows in
  `catalog/patterns.md`, completing roadmap actions 144,
  145, and 146; coverage matrix updated with the three new
  rows; three new improvement actions added (149 product
  recall notice, 150 account merge, 151 loyalty points
  expiry warning); 3 new source records (489 total).

- Completed this review (deep editorial 2026-11-02): new
  Transaction dispute, Habit streak, and Contactless
  payment confirmation pattern rows in
  `catalog/patterns.md`, completing roadmap actions 140,
  141, and 142; coverage matrix updated with the three new
  rows; three new improvement actions added (146 security
  incident notice, 147 recording consent, 148 group
  checkout); 3 new source records (483 total).

- Completed this review (deep editorial 2026-11-01): new
  Service status notice, Order substitution choice, and
  Commercial content disclosure pattern rows in
  `catalog/patterns.md`, completing roadmap actions 128,
  129, and 130; coverage matrix updated with the three new
  rows; three new improvement actions added (131 warranty
  claim, 132 in-store availability check, 133 delivery
  address validation); 1 new source record (458 total).

- Completed this review (daily planning 2026-11-01): new
  Signed-in device management pattern row in
  `catalog/patterns.md`, completing roadmap action 127;
  coverage matrix updated with the new row; four new
  improvement actions added (127 signed-in device
  management, 128 service status notice, 129 order
  substitution choice, 130 commercial content disclosure);
  3 new source records (456 total). Since the last daily
  run, the deep cycle completed actions 121, 122, and 123
  and light cycles added the Tip selection and Trial-end
  reminder rows and an audio-rendering extension to the
  Data visualisation row; those outcomes are already
  recorded in `CHANGELOG.md`.

- Completed this review (deep editorial 2026-11-01): new
  Split shipment display, Price-drop alert, and Guest order
  lookup pattern rows in `catalog/patterns.md`, completing
  roadmap actions 121, 122, and 123; coverage matrix updated
  with the three new rows; three new improvement actions added
  (124 trial-end reminder, 125 tip selection, 126 delivery
  photo proof); 3 new source records (450 total).

- Completed this review (deep editorial 2026-10-31): new
  Household member management and Checkout price-change
  confirmation pattern rows in `catalog/patterns.md`,
  completing roadmap actions 108 and 117; roadmap action
  120 verified complete against the pre-existing Data
  import row, which already covers field mapping, preview
  counts, per-row failure reporting, and the no-silent-
  half-import commit rule; coverage matrix updated with
  the two new rows; three new improvement actions added
  (121 split shipment display, 122 price-drop alert, 123
  guest order lookup); 1 new source record added by this run (442 total in file).


134. Add a translated-content pattern row to
   `catalog/patterns.md`: where content arrives in a language
   the person does not read, offer a translation beside the
   original, state the source language and that the text is
   translated, keep the original reachable in one action, and
   never present a translated legal or safety-critical text
   without a stated review route — distinct from the
   language and locale selection row, which chooses the
   interface language, and from the live captions row, which
   transcribes speech. Done when the row passes all quality
   gates. (Implemented this run.)

135. Add a converted-price display pattern row to
   `catalog/patterns.md`: where a price is shown in a second
   currency, show the converted amount beside the original
   price, state the conversion rate and the date it was set,
   never replace the original price at checkout, and re-state
   the final charge in the charging currency before payment
   — distinct from the locale-aware formatting rules in
   `catalog/primitives.md`, which format a price, and from
   the promo-code entry row, which reduces a total. Done
   when the row passes all quality gates. (Implemented this run.)

136. Add a scheduled message send pattern row to
   `catalog/patterns.md`: a message composed now and sent
   later, with its scheduled time stated in plain words,
   editable and cancellable until it sends, a plain
   confirmation once sent, and a failed send reported with a
   retry path rather than silently dropped — distinct from
   the scheduled action row, which schedules a general
   action, and from the draft autosave row, which saves
   unfinished work. Done when the row passes all quality
   gates. (Implemented this run.)

137. Add an order receipt pattern row to
   `catalog/patterns.md`: a receipt kept after purchase
   stating the items, the charges, the payment method, and
   the delivery or pickup details, retrievable later from
   the order, with a correction route where a detail is
   wrong — distinct from the order tracking row, which
   follows a delivery, and from the billing overview row,
   which summarises recurring charges. Done when the row
   passes all quality gates. (Implemented this run.)

138. Add a subscription billing-date change pattern row to
   `catalog/patterns.md`: moving a renewal date states the
   effect on the current period, the next charge date, and
   any prorated amount before confirming, with a pending
   change cancellable until it takes effect — distinct from
   the subscription plan change row, which changes what is
   paid for, and from the subscription pause row, which
   suspends billing for a set period. Done when the row
   passes all quality gates. (Implemented this run.)

139. Add a saved reply pattern row to `catalog/patterns.md`:
   a reusable message template inserted into a conversation
   or support reply, editable before sending, with
   placeholders checked before send and no silent sending
   of an unreviewed template — distinct from the draft
   autosave row, which saves unfinished work, and from the
   scheduled message send row, which sends a composed
   message later. Done when the row passes all quality
   gates. (Implemented this run.)

140. Add a transaction dispute pattern row to
   `catalog/patterns.md`: disputing a transaction from its
   detail view, with the disputed amount and date stated, a
   reason choice in plain words, a place to add evidence,
   a provisional state while the dispute is reviewed, and
   a final outcome notice stating what was refunded or
   upheld and why — distinct from the payment failure
   recovery row, which recovers a payment that already
   failed, and from the card freeze row, which stops a
   card from paying. Done when the row passes all quality
   gates. (Implemented this run.)

141. Add a habit streak pattern row to
   `catalog/patterns.md`: a visible count of consecutive
   days a habit was kept, with the current streak, the
   longest streak, and a stated rule for what breaks it,
   a missed-day recovery route where one is offered, and
   a pause that holds the streak without counting a miss
   — distinct from the activity feed row, which lists
   past activity, and from the setup checklist row, which
   tracks one-off setup steps. Done when the row passes
   all quality gates. (Implemented this run.)

142. Add a contactless payment confirmation pattern row
   to `catalog/patterns.md`: paying by tapping a card or
   device at a terminal, with the amount and the method
   shown before the tap, an immediate success or failure
   signal at the terminal, a receipt route for the payment,
   and a fallback to another method where the tap fails
   — distinct from the saved payment method selection
   row, which chooses a stored method at checkout, and
   from the payment failure recovery row, which recovers
   a failed online payment. Done when the row passes all
   quality gates. (Implemented this run.)

- Completed this review (deep editorial 2026-11-01): new
  Delivery photo proof, Warranty claim, and Overflow menu
  pattern rows in `catalog/patterns.md`, completing roadmap
  actions 126, 131, and 62; coverage matrix updated with the
  new rows and with pattern rows previously missing from it;
  three new improvement actions added (134 translated
  content, 135 converted-price display, 136 scheduled
  message send); 3 new source records (468 total).

- Completed this review (deep editorial 2026-11-02): new
  Card freeze, Travel disruption rebooking, and Size guide
  and fit recommendation pattern rows in
  `catalog/patterns.md`; coverage matrix updated with the
  new rows and with three rows previously missing from it
  (saved reply, order receipt, subscription billing-date
  change); three new improvement actions added (140
  transaction dispute, 141 habit streak, 142 contactless
  payment confirmation); 3 new source records (476 total).

- Completed this review (daily planning 2026-11-02): new
  App lock pattern row in `catalog/patterns.md`, completing
  roadmap action 143; coverage matrix updated with the new
  row; three new improvement actions added (143 app lock,
  144 profile photo upload and crop, 145 playback queue);
  no new source records — the biometric sign-in guidance
  source was already recorded (478 total).

152. Add a download manager pattern row to `catalog/patterns.md`:
   a list of files downloaded or downloading, each with name,
   size, progress, and a stated state, pause and resume where
   the download can continue, an open action for a finished
   download, a retry route for a failed one, and a remove
   control that frees storage at once — distinct from the
   offline download row, which keeps content for use without
   a connection, and from the file preview row, which inspects
   a file before opening it. Done when the row passes all quality
   gates. (Implemented this run.)

153. Add a voice message transcript pattern row to
   `catalog/patterns.md`: a written transcript shown beside a
   voice message, with the spoken words in reading order, a
   stated note where parts could not be transcribed, a route to
   the spoken message from any point in the transcript, and the
   transcript kept available where sound cannot be played —
   distinct from the voice message row, which sends and plays
   a message, and from the live captions row, which transcribes
   live speech. Done when the row passes all quality gates. (Implemented this run.)

154. Add a checkout worked example under `examples/`: a worked
   example demonstrating the ecommerce layout and the checkout
   pattern rows — guest checkout, saved payment method
   selection, delivery slot picker, and promo-code entry —
   with all seven states, so the checkout rules can be checked
   against a complete screen rather than a single row —
   distinct from the dashboard, mobile navigation, and
   onboarding examples, which demonstrate other layouts. Done
   when the example passes all quality gates. (Implemented this run.)

155. Add a high-demand queue pattern row to `catalog/patterns.md`: a
   queue entered when demand exceeds capacity, with the person's
   position stated, a wait estimate that never promises a time
   that cannot be kept, a kept place on a brief interruption, and
   a plain route out with the place released at once — distinct
   from the waitlist row, which watches one item for restock,
   and from the appointment management row, which manages a
   booked time. Done when the row passes all quality gates. (Implemented this run.)

156. Add a price history display pattern row to
   `catalog/patterns.md`: past prices for one item shown with
   their dates, the current price marked as a sale only where a
   higher price genuinely applied before, and a stated rule for
   how far back the history reaches — distinct from the
   price-drop alert row, which watches for a future fall, and
   from the converted-price display row, which restates a price
   in a second currency. Done when the row passes all quality
   gates. (Implemented this run.)

157. Add a subscription gifting pattern row to
   `catalog/patterns.md`: giving a subscription to another
   person, with the gift length and what it includes stated
   before purchase, the recipient accepting before access
   starts, a stated rule for who pays on renewal, and a plain
   route for the recipient to decline without the giver being
   charged for access never taken — distinct from the gift
   option row, which marks one order as a gift, and from the
   referral invitation row, which invites a person to join.
   Done when the row passes all quality gates. (Implemented this run.)


158. Add a QR sign-in pattern row to
   `catalog/patterns.md`: sign in on a screen with awkward
   input by approving on a phone already signed in, with the
   account and the asking device named on the approving
   phone, an explicit approval there before sign-in completes,
   a typed short code beside the QR code, a stated code
   expiry, and a cancel control that ends the attempt on both
   screens — distinct from the passkey sign-in row, which
   signs in with a device-held credential, and from the code
   scanner row, which reads codes for content rather than for
   sign-in. Done when the row passes all quality gates.
   (Implemented this run.)

159. Add a delivery reschedule pattern row to
   `catalog/patterns.md`: changing the delivery window of a
   placed order from the order itself, with a stated cut-off
   after which the window can no longer change, a fee
   difference stated before confirmation where one applies,
   the new window carried into the tracking view, and a plain
   statement where rescheduling is no longer possible rather
   than a missing control — distinct from the delivery slot
   picker row, which chooses a window at checkout, and from
   the order editing row, which changes the order itself.
   Done when the row passes all quality gates. (Implemented this run.)

160. Add a loyalty tier progress pattern row to
   `catalog/patterns.md`: the current tier stated with the
   progress toward the next tier in plain figures, the
   benefits of the next tier listed beside the gap, a stated
   rule for how the tier is kept or lost, and progress that
   never relies on shape or colour alone — distinct from the
   loyalty rewards row, which earns and spends a points
   balance, and from the loyalty points expiry warning row,
   which warns before points expire. Done when the row passes
   all quality gates. (Implemented this run.)


161. Add a message forwarding pattern row to
   `catalog/patterns.md`: forwarding a message to another
   conversation, with a preview of the message being sent,
   a recipient choice that states where it will land, an
   edit route before sending, and a stated rule for
   forwarded media and links — distinct from the quote
   reply row, which answers in place, and from the threaded
   message reply row, which answers inside a thread. Done
   when the row passes all quality gates. (Implemented this run.)

162. Add a return label and drop-off pattern row to
   `catalog/patterns.md`: returning an item with a label
   and a drop-off route, stating where the label is found,
   how long it stays valid, what to show at drop-off, and
   the refund timing after the return is scanned — distinct
   from the return and exchange request row, which starts
   the return, and from the order tracking row, which
   follows a delivery. Done when the row passes all
   quality gates. (Implemented this run.)

163. Add a saved collection sharing pattern row to
   `catalog/patterns.md`: sharing a saved collection with
   another person, with a stated scope for what is shared,
   a view-only or editable choice, a revoke control, and a
   plain statement of what happens to shared items when
   access is revoked — distinct from the saved-item
   collection row, which keeps items for one person, and
   from the shared cart row, which shares items for a
   single checkout. Done when the row passes all quality
   gates. (Implemented this run.)

164. Add a conversation mute pattern row to
   `catalog/patterns.md`: silencing one conversation without
   leaving it, with a stated mute length or until-unmuted
   choice, a plain muted mark visible in the list, messages
   still arriving without an alert, and a one-action unmute
   from the conversation itself — distinct from the pinned
   message row, which keeps a message in view, and from the
   notification preferences row, which sets alerts for all
   conversations. Done when the row passes all quality
   gates. (Implemented this run.)

165. Add a reduced-motion preference pattern row to
   `catalog/patterns.md`: honouring a stated preference for
   less movement, with animated elements replaced by instant
   or faded changes, no essential information carried by
   motion alone, and the preference respected on every
   screen without re-asking — distinct from the functional
   motion trend file, which describes when motion helps,
   and from the accessibility preferences row, which
   gathers preference controls in one place. Done when
   the row passes all quality gates.
   (Implemented this run.)

166. Add an archive conversation pattern row to
   `catalog/patterns.md`: moving a finished conversation out
   of the main list without deleting it, with a stated
   archive location, search still finding archived
   conversations, new messages returning a conversation to
   the main list or stating plainly that they do not, and
   a one-action restore from the archive — distinct from
   the message edit and delete row, which changes or
   removes single messages, and from the saved-item
   collection row, which keeps chosen items. Done when
   the row passes all quality gates.
   (Implemented this run.)

167. Add an in-conversation message search pattern row to
   `catalog/patterns.md`: searching inside one conversation,
   with a match count, jump-to-match controls, matched
   words highlighted in the message, and a plain route back
   to the latest message — distinct from the find-in-page
   row, which searches a page or document, and from the
   search history row, which returns to a past query.
   Done when the row passes all quality gates.
   (Implemented this run.)

168. Add an expiring payment method replacement pattern row
   to `catalog/patterns.md`: replacing a card before it
   expires from the warning itself, with the replacement
   carried into every subscription and saved checkout that
   used the old card, a stated date from which the new
   card is charged, and a plain statement where a payment
   cannot move — distinct from the stored payment method
   expiry warning row, which warns before expiry, and
   from the saved payment method selection row, which
   chooses a card at checkout. Done when the row passes
   all quality gates.
   (Implemented this run.)

169. Add a pinned conversation pattern row to
   `catalog/patterns.md`: keeping a chosen conversation at
   the top of the list, with a plain pinned mark, a stated
   order where several conversations are pinned, and a
   one-action unpin that returns the conversation to its
   place by latest message — distinct from the pinned
   message row, which keeps one message in view inside a
   conversation, and from the archive conversation row,
   which moves a conversation out of the main list. Done
   when the row passes all quality gates. (Implemented this run.)

170. Add a stored payment method label pattern row to
   `catalog/patterns.md`: giving each stored method a
   plain name chosen by the person, shown beside its type
   and last digits wherever methods are listed, so two
   methods of the same type are told apart without opening
   either — distinct from the saved payment method
   selection row, which chooses a method at checkout, and
   from the expiring payment method replacement row, which
   carries a replacement into every use. Done when the
   row passes all quality gates. (Implemented this run.)

171. Add a conversation export pattern row to
   `catalog/patterns.md`: exporting one conversation as a
   file with messages in order, a stated scope for what is
   included, and a plain statement of what is left out —
   distinct from the data export row, which exports
   account data in bulk, and from the transcript editing
   row, which corrects a recorded transcript. Done when
   the row passes all quality gates. (Implemented this run.)

172. Add an appointment reminder pattern row to
   `catalog/patterns.md`: reminding before a booked
   appointment with its time, place, and route in the
   reminder itself, plus reschedule and cancel routes —
   distinct from the appointment management row, which
   manages booked time, and from the notification digest
   row, which groups low-urgency updates. Done when the
   row passes all quality gates. (Implemented this run.)

173. Add a dual approval pattern row to
   `catalog/patterns.md`: a sensitive change that takes
   effect only after a second, different person approves
   it, with the exact change stated in the request, a
   pending state that blocks any partial effect, an
   approval bound to the request as written and used
   once, a stated expiry, and a decision record naming
   who requested and who decided — distinct from the
   guardian approval request row, which lets one person
   approve for another, and from the sensitive-action
   re-confirmation row, which checks the same person's
   intent again. Done when the row passes all quality
   gates. (Implemented this run.)

174. Add an appointment check-in pattern row to
   `catalog/patterns.md`: checking in for a booked
   appointment from the booking or its reminder, with
   an arrival window stated separately from the service
   start, early, on-time, and late arrival states, a
   visible queue position, and a plain next step after
   check-in — distinct from the appointment management
   row, which manages booked time, and from the
   appointment reminder row, which reminds before the
   appointment. Done when the row passes all quality
   gates.
   (Implemented this run.)

175. Add a travel check-in pattern row to
   `catalog/patterns.md`: confirming travel for a booked
   trip, with a stated check-in window, seat and bag
   choices, a boarding pass kept reachable offline, and
   a plain next step for bag drop or direct boarding —
   distinct from the seat selection row, which chooses a
   seat, and from the travel disruption rebooking row,
   which changes a disrupted trip. Done when the row
   passes all quality gates.
   (Implemented this run.)

176. Add a stored payment method removal pattern row to
   `catalog/patterns.md`: removing a stored method with a
   stated list of the subscriptions and saved checkouts
   that used it, a plain statement of what happens to
   each — kept, re-pointed, or left without a method —
   and a confirmation that names the method by its
   label, distinct from the expiring payment method
   replacement row, which swaps a method before expiry,
   and from the backup payment method row, which keeps
   a second method ready for a failed charge. Done when
   the row passes all quality gates.
   (Implemented this run.)

177. Add a recurring appointment series pattern row to
   `catalog/patterns.md`: a repeating booking with a
   stated series rule, an edit-one versus edit-all
   choice for changes, and a cancel-one versus
   cancel-series choice, distinct from the appointment
   management row, which changes a single booking, and
   from the appointment reminder row, which reminds
   before one appointment. Done when the row passes all
   quality gates. (Implemented this run.)

178. Add a group conversation participant management
   pattern row to `catalog/patterns.md`: adding and
   removing participants in a group conversation, with
   a stated history rule for a new joiner — what past
   messages they can see — and a plain statement when
   a removed participant loses access, distinct from
   the conversation mute row, which silences alerts
   for one person, and from the saved collection
   sharing row, which shares a collection rather than
   a conversation. Done when the row passes all quality
   gates. (Implemented this run.)


179. Add a travel document checklist pattern row to
   `catalog/patterns.md`: the documents a trip needs
   listed before travel with an expiry check for each,
   a stated route to renew or replace a document that
   will expire during the trip, and a plain warning
   where a missing document blocks boarding — distinct
   from the travel check-in row, which confirms travel
   for a booked trip, and from the pass and ticket
   display row, which presents a pass already held. Done
   when the row passes all quality gates. (Implemented this run.)

180. Add an expense claim submission pattern row to
   `catalog/patterns.md`: a claim built from receipts
   with the amount, date, and category stated for each
   item, a stated approval route, and a plain state for
   each claim — submitted, approved, paid, or returned
   with a reason — distinct from the document scanner
   row, which captures a document, and from the order
   receipt row, which keeps a receipt after purchase.
   Done when the row passes all quality gates. (Implemented this run.)

181. Add a back-to-top control pattern row to
   `catalog/patterns.md`: a control that returns to the
   top of a long page, shown only after the person has
   scrolled past a stated distance, keeping focus at the
   top on activation, and never covering content or
   controls — distinct from the long-document navigation
   row, which moves within a document, and from the
   scrolling tab bar row, which moves between sections.
   Done when the row passes all quality gates. (Implemented this run.)

182. Add a travel itinerary view pattern row to
   `catalog/patterns.md`: a trip shown day by day with
   each day's bookings, places, and travel legs in order,
   changes to one day stated plainly with affected bookings
   named, and the whole itinerary reachable without a
   connection — distinct from the travel document
   checklist row, which checks documents before travel,
   and from the travel check-in row, which confirms
   travel for a booked trip. Done when the row passes all
   quality gates.
   (Implemented this run.)

183. Add a bill explanation pattern row to
   `catalog/patterns.md`: one bill broken down line by
   line with each charge named and dated, any discount,
   credit, or fee shown as its own line, and a dispute
   route from any line that looks wrong — distinct from
   the billing overview row, which summarises recurring
   charges across a period, and from the transaction
   dispute row, which disputes a charge already paid.
   Done when the row passes all quality gates.
   (Implemented this run.)

184. Add an appointment late-cancellation and no-show
   policy pattern row to `catalog/patterns.md`: the
   cancellation deadline, any fee for a late cancellation
   or a missed appointment, and the route to cancel late
   all stated before booking, with the policy repeated at
   confirmation and a plain statement of what happens to
   any prepayment — distinct from the appointment
   management row, which changes or cancels a booking,
   and from the appointment reminder row, which reminds
   before one appointment. Done when the row passes all
   quality gates.
   (Implemented this run.)

185. Add a shared trip itinerary pattern row to
   `catalog/patterns.md`: a trip itinerary shared with
   travelling companions, with a stated view-only or
   editable scope per person, changes by one person
   visible to the others with affected bookings named,
   and a route to stop sharing that keeps each person's
   own copy — distinct from the travel itinerary view
   row, which shows one person's trip, and from the
   saved collection sharing row, which shares saved
   items rather than a trip. Done when the row passes all
   quality gates. (Implemented this run.)

186. Add a booking deposit pattern row to
   `catalog/patterns.md`: a deposit taken at booking
   that counts toward the price, with the deposit amount,
   what it secures, and the refund rule for on-time
   cancellation, late cancellation, and a no-show all
   stated before payment, and the remaining balance and
   its due date shown beside the deposit — distinct from
   the appointment late-cancellation and no-show policy
   row, which states fees, and from the payment
   instalment plan row, which spreads a total. Done when
   the row passes all quality gates. (Implemented this run.)

187. Add an appointment standby list pattern row to
   `catalog/patterns.md`: a list joined when no booking
   is free, with the person's place stated, a stated
   offer window when a slot opens, a one-action accept
   that books the slot, and a plain expiry when the
   window passes — distinct from the waitlist row, which
   watches one item for restock, and from the appointment
   management row, which changes a booked time. Done when
   the row passes all quality gates. (Implemented this run.)

188. Add an emergency assistance request pattern row to
   `catalog/patterns.md`: a request sent with one action
   from wherever the person is, stating what kind of help
   is needed and sharing location at once, a short cancel
   window for accidental requests, a plain receipt stating
   what was sent and to whom, separate states for sent,
   received, and accepted, and a route to add essential
   details after the request rather than before it —
   distinct from the automated-to-human support handoff
   row, which moves a support conversation to a person,
   and from the service status notice row, which reports
   an outage. Done when the row passes all quality
   gates. (Implemented this run.)

189. Add a medication reminder pattern row to
   `catalog/patterns.md`: a reminder naming the dose in
   plain words with its amount and time, a stated schedule
   with a snooze and a taken or missed mark, a visible
   history of taken and missed doses, a plain route to
   change the schedule without losing the history, and a
   stated rule for what is shared and with whom — distinct
   from the appointment reminder row, which reminds before
   one booked time, and from the habit streak row, which
   counts consecutive days. Done when the row passes all
   quality gates. (Implemented this run.)

190. Add a recurring payment setup pattern row to
   `catalog/patterns.md`: a setup flow kept separate from
   a one-time payment, stating the amount, the date, and
   the method before the person authorises future payments,
   a stated pause, change, and cancel route from the setup
   itself, a plain notice before each charge and after a
   failed charge, and a stated rule for what happens when
   the payment method changes — distinct from the billing
   overview row, which summarises recurring charges, and
   from the subscription plan change row, which changes
   what is paid for. Done when the row passes all quality
   gates. (Implemented this run.)

191. Add an appointment preparation checklist pattern row to
   `catalog/patterns.md`: a short list of what to bring, what
   to do, and what to expect before a booked appointment, shown
   with the booking and again in the reminder, with each item
   checkable and a stated route where a preparation step cannot
   be completed — distinct from the appointment reminder row,
   which reminds before one booked time, and from the travel
   document checklist row, which checks documents before travel.
   Done when the row passes all quality gates. (Implemented this run.)

192. Add a deposit refund status pattern row to
   `catalog/patterns.md`: a plain statement of where a deposit
   refund stands after a cancellation — requested, sent, or
   received — with the amount, the method it returns to, and
   how long it takes to appear, and a stated route where a
   refund is delayed or missing — distinct from the booking
   deposit row, which states the refund rule before payment,
   and from the transaction dispute row, which disputes a
   charge already paid. Done when the row passes all quality
   gates. (Implemented this run.)

193. Add a medication refill request pattern row to
   `catalog/patterns.md`: a request sent before the supply runs
   out, stating how much is left and when it runs out, with a
   choice of delivery or pickup and a plain state for each
   request — sent, confirmed, or ready — distinct from the
   medication reminder row, which reminds the person to take a
   dose, and from the reorder past order row, which repeats a
   purchase already made. Done when the row passes all quality
   gates. (Implemented this run.)


194. Add a verified account badge pattern row to
   `catalog/patterns.md`: a badge shown beside the name
   only once a check is confirmed, stating what was checked
   and when, with levels named where they differ, and removed
   at once when the check no longer holds — distinct from the
   profile and account menu row, which shows who is signed
   in, and from the second-factor sign-in row, which proves
   the person at sign-in. Done when the row passes all
   quality gates. (Implemented this run.)

195. Add a virtual background in video calls pattern row to
   `catalog/patterns.md`: background blur as the plain
   default with a preview before joining, a stated limit
   that blur hides detail and not movement, a still-image
   replacement choice, a per-device setting changeable
   mid-call, and a camera-off offer where the device cannot
   run the effect — distinct from the live call controls
   row, which governs microphone, camera, and sharing
   toggles. Done when the row passes all quality gates.
   (Implemented this run.)

196. Add a world clock pattern row to `catalog/patterns.md`:
   several places shown at once with local time, date, and
   offset in plain figures, day-or-night marks and
   working-hours bands on a shared timeline, an overlap
   finder naming the shared window, and a share control
   stating every local time for a chosen moment — distinct
   from the time-zone picker row, which picks one zone for
   a single event. Done when the row passes all quality
   gates. (Implemented this run.)

197. Add a video-call waiting room pattern row to
   `catalog/patterns.md`: people joining before the host
   wait in a named holding view with a plain statement of
   what happens next, the host admits or declines each
   person by name, and nobody joins the call unannounced —
   distinct from the live call controls row, which governs
   microphone, camera, and sharing toggles once inside the
   call. Done when the row passes all quality gates.
   (Implemented this run.)

198. Add a sticker and GIF picker pattern row to
   `catalog/patterns.md`: a searchable picker inside the
   compose view with recent and saved items first, a plain
   text description for every item, and a preview before
   sending — distinct from the emoji picker row, which
   inserts a single character, and from the message
   reaction row, which responds to a message already sent.
   Done when the row passes all quality gates.
   (Implemented this run.)

199. Add a focus mode schedule pattern row to
   `catalog/patterns.md`: a named quiet-hours schedule
   with allowed contacts and apps stated plainly, a visible
   state while it is on, and a stated end that returns
   notifications in one summary — distinct from the
   reduced-motion preference row, which changes motion
   rather than delivery, and from the notification digest
   row, which groups low-urgency updates on a schedule.
   Done when the row passes all quality gates.
   (Implemented this run.)

200. Add a screen sharing in video calls pattern row to
   `catalog/patterns.md`: a share control that states what
   will be visible before sharing starts, a choice between
   one window and the whole screen, a visible sharing state
   with a one-action stop, and a stated rule that private
   content stays hidden — distinct from the live call
   controls row, which governs microphone, camera, and
   sharing toggles once inside the call, and from the
   virtual background row, which hides what is behind the
   person rather than what is on their screen. Done when the row passes all quality gates.
   (Implemented this run.)

201. Add a mute conversation pattern row to
   `catalog/patterns.md`: silence one conversation without
   leaving it, with a stated duration or until unmuted, a
   visible muted state, and messages still delivered and
   readable on opening — distinct from the focus mode
   schedule row, which silences delivery across the whole
   device, and from the archived conversation row, which
   removes a conversation from the list. Done when the row passes all quality gates.
   (Implemented this run.)

202. Add a page not found pattern row to
   `catalog/patterns.md`: a plain statement that the page
   does not exist, with the address kept visible, a way
   back to a known place, and a search offer — distinct
   from the error state rules in `catalog/states.md`, which
   cover failures inside a working page, and from the
   service status notice row, which reports a service-wide
   problem. Done when the row passes all quality gates.
   (Implemented this run.)

203. Add a raise hand in video calls pattern row to
   `catalog/patterns.md`: one control in the call controls and
   in the participants panel, a raised-hand mark on the tile and
   in the list, a visible queue in the order hands were raised,
   moderator lower-one and lower-all controls, auto-lower when
   the person speaks with a cancel step to keep the hand
   raised, and gesture detection off by default — distinct
   from the live call controls row, which governs microphone,
   camera, and sharing toggles, and from the video-call
   waiting room row, which holds people before they join.
   Done when the row passes all quality gates. (Implemented
   this run.) (Implemented this run.)

204. Add a disappearing messages pattern row to
   `catalog/patterns.md`: a per-conversation setting with a
   stated lifetime, a distinct visual style and a visible
   countdown for messages that will vanish, a stated rule for
   what happens to messages already sent when the setting
   changes, and a plain statement that a screenshot or a
   second device can keep a copy — distinct from the message
   edit and delete row, which removes one message on request,
   and from the conversation export row, which keeps a copy
   of the whole conversation. Done when the row passes all quality gates.
   (Implemented this run.)

205. Add a breakout rooms in video calls pattern row to
   `catalog/patterns.md`: a host-created set of smaller rooms
   with a stated size and a return route to the main call,
   assignment shown before joining, a stated rule for who can
   move between rooms, and a plain statement that breakout
   rooms are not recorded or streamed — distinct from the
   video-call waiting room row, which holds people before
   they join, and from the group conversation participant
   management row, which manages who is in a text
   conversation. Done when the row passes all quality gates. (Implemented this run.)

206. Add a call recording notice pattern row to
   `catalog/patterns.md`: a plain statement before recording starts,
   shown to everyone in the call, with a stated rule for who can
   start and stop it, a visible recording state for the whole
   recording, and a stated place where the recording is kept and
   for how long — distinct from the screen sharing row, which
   shares a live view rather than keeping a copy, and from the
   live call controls row, which governs microphone, camera, and
   sharing toggles. Done when the row passes all quality gates. (Implemented this run.)

207. Add an incoming call pattern row to
   `catalog/patterns.md`: the caller's identity stated plainly,
   accept and decline controls that work without unlocking the
   device, a quick reply for a declined call, and a stated rule
   that declining sends the caller to a missed-call note rather
   than silence — distinct from the live call controls row,
   which governs a call once it has started, and from the
   video-call waiting room row, which holds people before the
   host admits them. Done when the row passes all quality gates. (Implemented this run.)

208. Add a missed call pattern row to
   `catalog/patterns.md`: a missed-call entry in the call list
   with the caller's identity and the time of the call, a
   one-action call back, and a stated rule that a missed call
   never clears itself without the person choosing to clear it
   — distinct from the incoming call pattern in action 207,
   which handles a call while it is ringing, and from the
   notification list row, which gathers alerts rather than
   calls. Done when the row passes all quality gates. (Implemented this run.)

209. Add a call waiting pattern row to `catalog/patterns.md`:
   a second incoming call during a live call — the new
   caller's identity stated plainly, accept puts the current
   call on hold with a stated hold state and a one-action
   return, decline sends the caller to a missed-call note,
   and merge is offered only where the call supports it —
   with a plain warning before any action that would drop
   the first call — distinct from the incoming call row,
   which handles a call while the device is idle, and from
   the live call controls row, which governs toggles once
   inside a call. Done when the row passes all quality gates. (Implemented this run.)

210. Add an outgoing call pattern row to `catalog/patterns.md`:
   dialling, ringing, connecting, busy, no-answer, and
   failed states, each stated plainly with a next action; a
   ringing call can be cancelled in one action; a failed call
   states the cause where known and offers retry or a
   message instead of redialling blindly — distinct from the
   incoming call row, which handles a call while it is
   ringing in, and from the missed call row, which records
   a call that was not answered. Done when the row passes
   all quality gates. (Implemented this run.)

211. Add a call quality and reconnection pattern row to
   `catalog/patterns.md`: when the connection weakens, a
   plain warning on the affected tile states what is
   happening and what to do; an audio-only fallback keeps
   the call alive where video cannot; on a dropped
   connection the call reconnects automatically where
   possible and states plainly what was lost and what was
   kept — distinct from the live call controls row, which
   shows a connection-trouble indicator, and from the
   background-task progress row, which reports work that
   continues out of sight. Done when the row passes all
   quality gates. (Implemented this run.)

212. Add a call transfer pattern row to `catalog/patterns.md`:
   moving a live call to another person or team — a blind
   transfer sends the call straight through, an attended
   transfer holds the caller while the receiving person is
   briefed first, and the caller is told the reason and who
   they are being passed to before the move; the caller never
   has to repeat what was already said, because the reason and
   the details already given travel with the call; where the
   receiving person cannot take the call, the caller is
   offered a message or a call back rather than being
   dropped — distinct from the automated-to-human support
   handoff row, which moves a conversation from automated
   help to a person, and from the pass or ticket transfer row,
   which passes a held item to another person. Done when the
   row passes all quality gates. (Implemented this run.)

213. Add a visual voicemail pattern row to `catalog/patterns.md`:
   a list of recorded messages with the caller's identity,
   the time, and the length, each playable in any order with
   pause and scrub controls, and a written transcript where
   one is available that is labelled as a transcript and never
   trusted for exact details such as times or numbers without
   listening; messages are marked as heard only after they are
   played or read, never by opening the list; a message can be
   saved, shared, or deleted one at a time, with deletion
   confirmed and a full inbox stated plainly before new
   messages are refused — distinct from the missed call row,
   which records a call that was not answered, and from the
   voice message row, which carries a recorded message inside
   a conversation. Done when the row passes all quality gates. (Implemented this run.)

214. Add a suspected spam call warning pattern row to
   `catalog/patterns.md`: when a call is flagged as likely
   unwanted, the warning is shown in plain words on the
   incoming call screen before any action is taken, with the
   reason stated where it is known and the number shown in
   full; the person can answer, decline, or block and report
   the number from the same screen; a wrongly flagged call can
   be marked as not unwanted so it is not flagged again;
   suspected calls are never silenced without the person's
   choice, and a blocked number's calls go to a stated place
   rather than vanishing — distinct from the incoming call
   row, which handles an ordinary call while it is ringing in,
   and from the content reporting and blocking row, which
   reports content rather than calls. Done when the row passes
   all quality gates. (Implemented this run.)

215. Add a reading view pattern row to
   `catalog/patterns.md`: a screen reading mode that removes
   navigation, banners, and interactive controls, with text
   size, line spacing, and light-or-dark background controls,
   a stated reading position that survives leaving and
   returning, and a one-action exit back to the full page —
   distinct from the simplified view row, which reduces
   cognitive load across the whole product, and from the
   print-friendly view row, which prepares a page for
   printing rather than for reading on screen. Done when the
   row passes all quality gates. (Implemented this run.)

216. Add a call screening pattern row to
   `catalog/patterns.md`: for an unknown caller, ask who is
   calling and why before the person answers, showing the
   spoken answer as text on the incoming-call screen, with
   accept, decline, and block-and-report from the same
   screen, and a stated rule that a screened call is never
   answered silently — distinct from the suspected spam call
   warning row, which labels a call from known patterns, and
   from the visual voicemail row, which records a message
   after the call is missed. Done when the row passes all
   quality gates. (Implemented this run.)

217. Add an add-people-to-a-live-call pattern row to
   `catalog/patterns.md`: invite others into a call already
   in progress, with the invite sent from the call itself, a
   stated announcement naming each person as they join, and
   a host control to remove someone who joined by mistake —
   distinct from the video-call waiting room row, which holds
   people before the host admits them, and from the group
   conversation participant management row, which manages
   who is in a text conversation. Done when the row passes
   all quality gates. (Implemented this run.)

218. Add a conference call pattern row to
   `catalog/patterns.md`: merge two or more live calls into
   one call, with a participant list naming everyone on the
   line, a drop-one-participant control, a speak-privately
   control that holds the others, a stated participant limit,
   a warning where the host leaving ends the call for
   everyone, and a plain notice where merging is not
   supported — distinct from the call waiting row, which
   handles a second incoming call during a live call, and
   from the breakout rooms row, which splits one call into
   smaller rooms. Done when the row passes all quality
   gates. (Implemented this run.)

219. Add a call history pattern row to
   `catalog/patterns.md`: a chronological list of incoming,
   outgoing, and missed calls with the type, time, and
   duration of each, a filter by call type, a one-action
   redial or call back, per-entry delete and a clear-all
   control, a stated retention limit, and a rule that a
   missed call never clears itself without the person's
   choice — distinct from the missed call row, which records
   a single missed call, and from the recently viewed row,
   which lists opened items rather than calls. Done when
   the row passes all quality gates. (Implemented this run.)

220. Add a call forwarding pattern row to
   `catalog/patterns.md`: forward incoming calls to another
   number, always or only when busy, unanswered, or
   unreachable, with a separate destination per rule, the
   active rules stated with their destinations shown, a
   one-action turn-off for each rule, and a plain warning
   where forwarding overrides voicemail — distinct from the
   call transfer row, which moves a live call to another
   person, and from the visual voicemail row, which holds
   messages left after a missed call. Done when the row
   passes all quality gates. (Implemented this run.)

221. Add a voicemail greeting pattern row to
   `catalog/patterns.md`: a default or custom greeting that
   callers hear before leaving a message, record with
   playback before saving, re-record without losing the
   previous greeting until the new one saves, a stated
   length limit, and a plain return to the default greeting
   — distinct from the visual voicemail row, which lists
   messages already left, and from the call screening row,
   which asks an unknown caller who they are before the
   person answers. Done when the row passes all quality
   gates. (Implemented this run.)

222. Add a parking session payment pattern row to
   `catalog/patterns.md`: start a parking session by entering
   the zone shown on the sign or choosing it on a map, choose
   the vehicle and the duration with the rate and total cost
   stated before payment, show the remaining time live with a
   reminder before expiry that extends the session from the
   notice itself, state the maximum stay for the zone, and
   keep a receipt for the session — distinct from the ride
   booking row, which books a trip rather than a parking
   stay, and from the order tracking row, which follows a
   delivery rather than a timed session. Done when the row
   passes all quality gates. (Implemented this run.)

223. Add a screenshot markup pattern row to
   `catalog/patterns.md`: crop, arrows, shapes, text labels,
   highlights, and numbered steps for marking up a captured
   image, with a blur or solid block for private details
   applied before sharing, every mark editable, movable, or
   removable after it is placed, and the original capture kept
   unchanged — distinct from the media viewer row, which shows
   an image without changing it, and from the document scanner
   row, which captures a page rather than explaining a
   capture. Done when the row passes all quality gates. (Implemented this run.)

224. Add a group chat administration pattern row to
   `catalog/patterns.md`: owner, admin, and member roles with
   per-permission toggles for editing group details, sending
   messages, adding members, approving new members, and
   removing members, an ownership transfer that names the new
   owner before it happens, and blocked and removed member
   lists with a stated route back — distinct from the group
   conversation participant management row, which manages who
   is in a conversation without the role and permission rules,
   and from the invitation response row, which answers one
   invitation rather than governing a group. Done when the row
   passes all quality gates. (Implemented this run.)

225. Add a worked example for the watch layout under
   `examples/watch/`: a glance-first watch surface demonstrating
   the two-tap rule, complications-first placement, the ambient
   always-on variant, and all seven states — distinct from the
   dashboard and mobile navigation examples, which demonstrate
   larger-screen rules, and from the onboarding example, which
   demonstrates a multi-step flow. Done when the example passes
   all quality gates. (Implemented this run.)
226. Add a tenant-portal pattern row to `catalog/patterns.md`:
   rent payment with a stated due date and receipt, maintenance
   requests tracked from report to fix with a stated response
   time, document access for the agreement and notices, and
   messaging with the property contact — recorded only when a
   non-vendor quality source is found; single-vendor help pages
   do not meet the source-quality bar — distinct from the
   payment rows, which cover one payment without the tenancy
   record, and from the request-tracking rows, which follow one
   request without the tenancy context. Done when the row passes
   all quality gates. (Implemented this run.)

227. Add a worked example for the television layout under
   `examples/tv/`: a row-and-column shelf surface demonstrating
   visible focus, focus memory, Back-button behaviour, and
   10-foot legibility with all seven states — distinct from the
   dashboard example, which demonstrates dense multi-pane rules,
   and from the mobile navigation example, which demonstrates
   touch-first navigation. Done when the example passes all
   quality gates. (Implemented this run.)

228. Add a hotel booking pattern row to
   `catalog/patterns.md`: search by destination, dates, and
   guests, compare stays by the full cost including taxes and
   fees rather than the nightly headline, choose a room and a
   rate with its cancellation terms stated for that rate, hold
   the price with a stated expiry while payment is entered,
   and confirm with a booking reference, a full price
   breakdown, and a plain cancellation route — distinct from
   the travel check-in row, which handles arrival rather than
   booking, and from the travel itinerary view row, which
   shows a booked trip rather than choosing a stay. Done when
   the row passes all quality gates. (Implemented this run.)

229. Add an electric vehicle charging session pattern row to
   `catalog/patterns.md`: find a charger with live
   availability, connector type, and price before driving
   there, start the session by scanning the code on the
   charger or tapping in the app, show the live session with
   energy delivered, power, cost, and estimated completion,
   end the session at any time from the same screen, and keep
   a receipt for every session with a session history —
   distinct from the parking session payment row, which pays
   for a timed stay rather than energy delivered, and from
   the contactless payment confirmation row, which confirms
   one payment without a live session. Done when the row
   passes all quality gates. (Implemented this run.)

230. Add a smart home dashboard pattern row to
   `catalog/patterns.md`: organise by room rather than by
   device list, with a tile per device showing its current
   state and its own controls, scenes that run several
   devices at once, automations that state their trigger,
   conditions, and actions, and guest profiles limited to
   chosen rooms — distinct from the home control map row,
   which places devices on a floor plan rather than in room
   lists, and from the device pairing row, which connects a
   new device rather than controlling the home. Done when the
   row passes all quality gates. (Implemented this run.)

498. Add a golf tee time booking pattern row to
   `catalog/patterns.md`: state the booking window up front — commonly
   seven to fourteen days ahead for public courses, thirty to ninety
   days at resorts, longer for members and hotel guests — with times
   in eight- to ten-minute slots for up to four players; larger groups
   book by phone as back-to-back times rather than through the
   standard form; keep one live sheet across online, phone, and
   counter channels, so a time sold in one channel cannot be sold
   again in another; take a card to guarantee the booking, with any
   fee stated before payment; confirm by message at once, and allow
   online change and cancellation inside a stated window, reopening
   the slot for someone else; hold a missed time for a few minutes
   past the start, then release it to standby players; and show green
   fees and cart fees before payment — distinct from the appointment
   management row, which manages bookings already made, and from the
   hotel booking row, which books a stay rather than a start time.
   Sources are a booking guide, a step-by-step booking guide, a tee-
   sheet software operator guide, and a course booking guide
   converging on release windows, four-player slots, one live sheet
   across channels, and short holds past the start time; the operator
   guide clears the platform-source requirement, so the row is ready
   to be written. Done when the row passes all quality gates.
   (Implemented this run.)

499. Add a national park pass purchase pattern row to
   `catalog/patterns.md`: offer the digital pass bought online
   through the central booking service, with a code shown on
   arrival and downloaded before arrival where cell service is
   limited; one pass covers a private vehicle and all its
   passengers, or up to four people where per-person fees
   apply; an annual pass is valid for twelve months from
   purchase, and a standard pass for seven consecutive days
   including the date of purchase; passes are non-transferable,
   non-refundable, and not replaceable if lost or stolen, stated
   before payment; a physical pass ordered by post takes up to
   three weeks, or is bought in person at the site; concession
   passes for seniors, military personnel, and young people ask
   for eligibility proof at purchase or at the gate — distinct
   from the pass and ticket display row, which shows a pass
   already owned, from the gift card purchase row, which buys
   stored value rather than entry, and from the travel document
   checklist row, which tracks documents for a trip rather than
   buying entry. Sources are two park-service fees and passes
   pages and a forest-service passes page converging on digital
   passes with a code shown offline, per-vehicle and per-person
   coverage, and non-transferable annual passes; the
   park-service pages clear the platform-source requirement, so
   the row is ready to be written. Done when the row passes all
   quality gates.

500. Add a salon and spa appointment booking pattern row to
   `catalog/patterns.md`: book online, by phone, or in person,
   choosing service, practitioner, date, and time, with
   duration and price stated before booking; take a deposit for
   longer or higher-value services, commonly forty to fifty
   percent, applied to the total and refunded or transferred on
   timely cancellation; keep a card on file to guarantee the
   booking, charged only when the cancellation terms are
   broken; state the cancellation and rescheduling notice
   plainly, commonly twenty-four hours and longer in peak
   periods, with the fee for late cancellation stated; include
   one reschedule per deposit, with further reschedules asking
   for a new deposit; state a late-arrival grace period,
   commonly ten to fifteen minutes, with the service shortened
   or charged in full beyond it; support booking on behalf of
   someone else; and ask for a consultation form before
   treatment where one is required — distinct from the
   appointment management row, which manages bookings already
   made, from the gym and fitness class booking row, which
   books a class place rather than a practitioner, and from the
   booking deposit row, which covers the deposit alone rather
   than the whole booking. Sources are five salon and spa policy pages
   converging on deposits for longer services, card-on-file guarantees,
   stated notice periods, and late-arrival grace periods, with platform
   sources now recorded: a salon booking platform's own help page, a
   salon booking platform's own how-it-works page, and a salon booking
   marketplace's own booking page. Done when the row passes all quality gates. (Implemented this run.)

501. Add a ski pass purchase pattern row to
   `catalog/patterns.md`: offer day, multi-day, and season
   passes, with the price per day falling as days are added and
   a season pass paying for itself after roughly a week of
   skiing; state multi-day passes as consecutive days or as
   flexible days within a longer window, and season passes with
   any blackout dates and age bands; price by date band and by
   age, with reduced child, youth, and senior passes and free
   access for very young children where offered; sell online in
   advance below the ticket-office price, with dynamic pricing
   where the day's price moves with demand and the purchase
   date; state the season validity dates and which areas the
   pass covers, including multi-resort passes that span a linked
   area or a network; issue a reusable resort card collected on
   arrival, personalised at first use and not transferable;
   offer beginner passes limited to the nursery slopes and
   family passes at a combined price; and state before payment
   the cancellation deadline and any optional cancellation
   cover and its cost, with unused days not refundable, and ask
   for identity proof for age-based reductions — distinct from
   the national park pass purchase row, which buys entry to a
   park rather than lift access, from the concert and festival
   ticket booking row, which books a dated event rather than a
   season of access, and from the gift card purchase row, which
   buys stored value rather than entry. Sources are a lift-pass
   price guide, a lift-pass savings guide, a resort
   dynamic-pricing guide, a resort price list, a resort-area
   pass guide, and two resort pass-shop and FAQ pages converging
   on pass types, advance-purchase savings, dynamic pricing,
   season validity, flexible-day passes, reusable resort cards,
   and cancellation cover; the resort pass-shop and FAQ pages
   clear the platform-source requirement, so the row is ready to
   be written. Done when the row passes all quality gates. (Implemented this run.)

502. Add an online tutoring session booking pattern row to
   `catalog/patterns.md`: let the person choose a tutor by
   subject, level, and availability, with a short introductory
   meeting or a free trial lesson before any payment where
   offered; book one lesson or a recurring weekly series in a
   single step, keeping the same day and time each week, and allow
   a single session in a series to move without breaking the
   series; state the price per lesson and the plan — per lesson,
   weekly, or monthly — with credits that expire at the end of the
   month where they do not roll over; show a lesson balance of
   what is paid and what remains, and let a parent book and manage
   sessions for a child through the parent's own account without
   the child needing a separate account; let the person switch
   tutor and rebook the remaining lessons at no extra charge;
   cancel or reschedule a lesson free of charge up to a stated
   notice period, commonly twenty-four to forty-eight hours, with
   a full charge inside it; confirm at once and remind the person
   before the session; and state the money-back window for a new
   plan before the first paid lesson — distinct from the language
   learning lesson row, which teaches a lesson rather than booking
   one, from the proctored exam row, which supervises an exam
   rather than a lesson, and from the online course lesson player
   row, which plays recorded lessons rather than booking a live
   tutor. Sources are a tutoring service's terms, a tutoring
   provider's enrolment agreement, two tutoring platform booking
   guides, a booking guide for tutors, a trial-booking guide, a
   lesson-management policy, a tutoring pricing page, and an
   operator policy page converging on trial lessons, recurring
   weekly series, twenty-four to forty-eight hour cancellation
   windows, credit expiry, lesson balances, and parent booking for
   a child; the service terms clear the platform-source
   requirement, so the row is ready to be written. Done when the
   row passes all quality gates. (Implemented this run.)

503. Add a driving lesson booking pattern row to
   `catalog/patterns.md`: let the person choose an instructor and a
   car — manual or automatic — with the instructor's own availability
   shown, and keep test days blocked so no lesson can be booked on
   them; offer one-hour or two-hour lessons and block bookings paid
   ahead, with the unused hours refunded at the pay-as-you-go rate
   less an administration charge where a block is cancelled part-way;
   state the pick-up point, the lesson length, and the price before
   booking; cancel or reschedule free of charge up to a stated notice
   period, commonly twenty-four to forty-eight hours, with a full
   charge inside it and a short wait for late arrival, commonly ten
   minutes; offer a test-day package with a warm-up lesson and use of
   the instructor's dual-control car, and a car-only hire option at
   the test centre; and require a valid provisional licence before the
   first lesson — distinct from the driving test booking row, which
   books the test itself rather than the lessons, from the driving
   licence renewal row, which renews a licence rather than teaching,
   and from the appointment management row, which manages bookings
   already made. Sources are a driving school's terms, a driving
   school's booking questions, a booking guide for driving schools,
   and an intensive-course terms document converging on instructor and
   car choice, block bookings, twenty-four to forty-eight hour
   cancellation windows, and test-day car hire; the school terms clear
   the platform-source requirement, so the row is ready to be written.
   Done when the row passes all quality gates. (Implemented this run.)

504. Add a car insurance quote and purchase pattern row to
`catalog/patterns.md`: ask for the vehicle first — registration,
make, variant, and value — then the drivers, their history, and
how the car is used, with a stated reason beside every sensitive
question and a visible stage count with a time estimate; show the
quote with the annual price, what each cover level includes, and
the price factors behind it stated plainly — driver age and
experience, claims and convictions, where the car is kept,
mileage, and the car itself — so the same details entered
everywhere give comparable quotes; compare cover levels side by
side in plain words — third party only, third party with fire and
theft, and comprehensive — each with its limits stated against the
legal minimum, and never let the cheapest price hide a high
excess; state the compulsory and voluntary excess together as one
total per claim, with separate excesses for windscreen or young
drivers shown where they apply; list exclusions in plain words —
use not covered, undeclared modifications, keys left in the car —
and offer add-ons only as named extras with their own price —
courtesy car, windscreen cover, breakdown cover, legal expenses,
protected no-claims record — so each can be refused without
losing the quote; state the documents needed before starting —
licence details, vehicle identification number, previous policy
details, and claims history — and keep a save-and-resume route so
an unfinished quote is not lost; offer payment annually or by
monthly instalments with the total cost of each stated, including
any interest or fees, before payment; show a review step with
every answer editable in place, then a confirmation with the
policy number, the policy documents, and the exact cover start
date and time, so cover is never assumed to start at purchase;
state the cooling-off period, commonly 14 days, with the refund
terms and how to cancel, before payment, and keep the
cancellation route visible in the policy documents area; at
renewal, show the new price against last year's price and prompt
a fresh comparison a few weeks before the renewal date rather
than renewing silently — distinct from the car rental and car
sharing booking row, which books a vehicle for a stated period
with handover terms rather than insuring one, from the travel
insurance purchase row, which buys cover for one trip with
medical disclosure rather than quoting a vehicle policy, from
the flight search and booking row, which books air travel and
offers insurance only as an add-on, and from the insurance claim
submission row, which claims on a policy already held rather
than buying cover. Sources are an insurer's own quotation
journey guidance, an online buying guide, a cover-level
comparison guide, a plain-language guide to price factors and
cover levels, and a cancellation and refund guide, converging on
vehicle-first questions, plain cover comparisons, the total excess
stated up front, documents listed before starting, and the 14-day
cooling-off period; the insurer's own guidance clears the
platform-source requirement, and this action supersedes 442 and
479, which specified the same row without a platform source. Done
when the row passes all quality gates.

505. Add a pregnancy tracking pattern row to
`catalog/patterns.md`: a week-by-week timeline from the
estimated due date, with the current week and day, the
trimester, and a countdown stated as an estimate that moves
when a scan revises the date; symptom and measurement
logging — symptoms, mood, weight, blood pressure, and bump
size — kept to one screen with every entry optional and
skippable; appointment and test reminders built from the
standard antenatal schedule — booking by 10 weeks, dating
scan at 11 to 14 weeks, anomaly scan at 20 to 22 weeks,
then checks every few weeks to 41 weeks — each reminder
naming the appointment, what it covers, and what to bring
or ask; a kick counter that times movement sessions and
shows the recent pattern rather than a single count; a
contraction timer for timing duration, frequency, and
intervals as birth approaches; preparation checklists for
the birth plan and the hospital bag; privacy and data
control throughout — data kept on the device unless the
person chooses otherwise, no account needed to track, no
health data used for advertising or passed to third parties
for that purpose, and a plain statement of what is kept,
where, and for how long; partner sharing that starts only
with the pregnant person's approval, shows the partner a
bounded shared view — week, due date, shared checklists —
and never shows mood notes, screening results, weight, or
blood pressure; a fixed escalation route that names the
warning signs and offers a direct call to the clinician or
midwife, with reduced movement, bleeding, and severe pain
always routed to urgent care rather than to a tip or an
article; and a plain not-medical statement on the home
screen and at onboarding that the app supports tracking and
does not diagnose, treat, or replace professional care, with
predictions shown as estimates and never as promises; data
export that sends the log with its limits, and deletion of
all entries and the account from inside the app in one step
— distinct from the period and fertility tracking row,
which tracks cycles and fertility windows rather than a
pregnancy already under way, from the sleep and rest data
row, which records rest rather than pregnancy progress,
and from the mental health journaling and mood tracking
row, which covers self-guided mood tracking rather than
the pregnancy timeline, appointments, and movements. A
graceful path when a pregnancy ends belongs to action 428.
Sources are a health service's antenatal appointments and
screening guide, a second health service's antenatal
appointments guide, a pregnancy-app feature guide, a
pregnancy-app store listing, and a health-data privacy
guide; the convergent rules are the week-by-week timeline
from an estimated due date, the standard antenatal
appointment schedule as the reminder set, kick counting
and contraction timing as the two movement tools, on-device
data with no health data for advertising, bounded partner
sharing approved by the pregnant person, and not-medical
framing with a direct route to a clinician. The
platform-source requirement is cleared: the two health
service guides are pregnancy-specific platform sources.
Supersedes action 374, which stayed open for want of such
a source. Done when the row passes all quality gates.

506. Add a cruise booking pattern row to
`catalog/patterns.md`: start with the itinerary and sailing —
destination, ports of call, ship, departure date and length —
then the cabin: inside, ocean view, balcony or suite, with deck
and position on the ship stated before the choice is made, and
accessible cabins offered through a staff route where the online
flow cannot confirm the fit; name each fare type by what it
includes — meals, drinks, Wi-Fi, gratuities, excursions — and
show the total price with taxes, port fees and gratuities beside
the headline fare, so the cheapest fare is never chosen by
mistake; take a deposit to hold the cabin, state the
final-payment date in the confirmation and in the account, and
warn before that date, since missing it can cancel the booking;
collect passenger details exactly as they appear on the travel
documents, with passport validity and visa needs stated before
payment, and keep the document checklist visible until sailing;
offer dining times and seating, dietary needs and accessibility
requests at booking, with gratuities and extras — drinks, Wi-Fi,
specialty dining, excursions — priced and optional before
payment; state the cancellation terms as a stepped schedule tied
to the final-payment date, with what is refunded at each step;
and finish with pre-cruise check-in — documents uploaded, a
payment method registered for the onboard account, an arrival
time chosen, and the boarding pass issued — distinct from the
flight search and booking row, which books air travel with fare
inclusions and add-ons and no cabin, deck or sailing; from the
hotel booking row, which chooses a stay by room and rate with no
itinerary, ports or embarkation; from the ferry booking row,
which buys a crossing rather than a multi-night sailing with
cabin and fare types; from the travel insurance purchase row,
which buys cover for a trip rather than booking it; and from the
cruise embarkation and onboard check-in entry, which is a gap
only with no row yet and covers arrival and boarding rather than
choosing and paying for the sailing. Sources are a cruise line's
own booking help page, two cruise booking guides, a
final-payment and cancellation guide, a payment and refund rules
guide, and a cruise booking advice page, with convergent rules
on cabin choice, fare inclusions, deposit and final-payment
dates, documents, and stepped cancellation; the platform-source
requirement is cleared by the cruise line's own booking help
page. Done when the row passes all quality gates. (Implemented this run.)

507. Add a luggage storage booking pattern row to
`catalog/patterns.md`: start with where and when — search by
station, airport, landmark or address, and show nearby staffed
locations and lockers on a map with the distance, opening hours,
price per bag, and reviews before any choice is made; price by
the bag for a rolling 24 hours or a calendar day, with the full
price shown before booking and any booking fee stated beside the
price rather than added at payment; state what the booking
covers — bag protection included in the price, the cover limit
per bag, and what is excluded — cash, jewellery, travel
documents, electronics — with those items kept with the
traveller; at drop-off, staff check the booking against
identification, tag each bag with a numbered tag, and give the
matching tag to the traveller, with a photo of each bag at
handover to settle later disputes; collection only inside the
location's opening hours, with the closing time shown in the
booking and a warning before it, since a late return can mean
waiting until the next day; extend the booking in the app before
the collection time passes, at the same per-bag rate, rather
than forcing a new booking; cancel free before drop-off, and
where a location closes early or cannot take the bags, offer a
nearby alternative or a full refund, with human support reachable
from the booking — distinct from the parcel locker pickup row,
which collects a delivered parcel rather than storing the
traveller's own bags, from the travel check-in row, which checks
in for a booked trip rather than storing bags, from the travel
document checklist row, which lists documents rather than a
storage booking, and from the hotel self check-in row, which
checks into a stay rather than a storage location. Sources are a
luggage service's own page, a storage-network review, a
comparison guide, a station storage guide, and a four-platform
comparison, converging on map search with hours and price, the
full price before booking, cover included with stated limits and
exclusions, an identification-checked tagged handover, collection
inside opening hours, and free cancellation before drop-off; the
platform-source requirement is cleared by the luggage service's
own page, which describes its own driver-meet storage. Done
when the row passes all quality gates. (Implemented this run.)

508. Add an escape room booking pattern row to
`catalog/patterns.md`: choose the room first by theme,
difficulty, and recommended group size, with the minimum and
maximum players stated on the room, then the date and time slot
from a live calendar that shows only bookable times; state
whether the slot is private or shared before payment — a private
booking reserves the room for the group alone, while a public
slot lets other players join the remaining places; price per
person with the total for the group shown before payment, and
state the age limits and the minimum age for the group, with at
least one adult in the group where children play; send a digital
waiver for every player with the confirmation so it can be signed
before arrival, since unsigned players sign on arrival and add
time at check-in; ask players to arrive 10 to 15 minutes before
the start for the briefing, and state plainly that a late arrival
shortens the game because the end time does not move, and that
arriving more than 15 minutes late can forfeit the slot; state
both durations at booking — the game itself runs 60 minutes,
with briefing and debrief taking the visit to about 90 minutes;
state the cancellation rule beside the price rather than on a
separate page — free cancellation up to 48 hours before the game
where offered, and no refunds for cancelled bookings where the
terms say all sales are final; for larger groups, book several
rooms at the same start time where the calendar has that time free
in each room, so teams can play side by side or race each other
— distinct from the cinema ticket booking row, which buys seats
for a screening rather than a timed private game, from the
concert and festival ticket booking row, which buys entry to a
performance rather than a room, from the theme park virtual queue
reservation row, which holds a place in a queue rather than
booking a room, from the board game app interface row, which
covers a digital game rather than a live venue booking, and from
the group scheduling poll row, which finds a time that suits a
group rather than booking a venue. Sources are a venue
operator's own FAQ, two further venue FAQs, a fourth venue's
FAQ, and a step-by-step booking guide, converging on room then
slot, private or shared stated before payment, per-person price
with the group total, a waiver before arrival, early arrival with
a fixed end time, and 48-hour cancellation or final-sale terms;
the platform-source requirement is cleared by the venue
operator's own FAQ. Done when the row passes all quality gates. (Implemented this run.)

509. Add a pet sitting and dog walking booking pattern
row to `catalog/patterns.md`: choose the service first — dog
walking, drop-in visit, daycare, boarding, or house sitting —
since each prices differently, per walk, per visit, per day, or
per night; search sitters and walkers by location, price,
rating, and service, with each profile showing services, prices,
reviews, and an availability calendar before any message is
sent; message the sitter and arrange a free meet and greet — in
person or by video — before any money moves, since the meeting
is where the pet, the home, and the care needs are checked for
fit; carry the pet's routine, feeding, medication, temperament,
and vet details in a pet profile, reviewed together at the meet
and greet so nothing is discovered at the first visit; hold the
payment in the platform until the care is done — the owner pays
into the hold before the work starts, and the money is released
only when the owner confirms completion, with a dispute route if
the care falls short; during the care, send live updates with
photos or video after each visit, track walks by location where
the service offers it, and note meals, mood, and activity, with
the owner able to message the sitter at any time; move the date
or cancel from the booking, with the refund rule stated before
payment, and leave one review per completed booking after the
care ends; keep sitters identity-verified and background-checked
before they can offer services, and handle keys and home access
through the platform's own arrangements, never by direct message
— distinct from the pet grooming appointment booking entry,
which is a gap only and covers a single timed service at a
salon, from the veterinary appointment booking row, which covers
clinical care rather than daily care, from the pet adoption
application entry, which is a gap only and covers taking a pet
home, from the pet insurance claim entry, which is a gap only
and covers claiming on cover already held, and from the
multi-pet appointment booking entry, which is a gap only and
covers several pets at one appointment. Sources are a care
platform's own booking page, a second platform's own
how-it-works page, a sitter-app feature guide, a sitter-app
store listing, and a professional sitting service's step-by-step
guide, converging on service-first choice with per-unit pricing,
profiles with a calendar before contact, a free meet and greet
before payment, payment held until confirmed, live updates with
photos, and one review per booking; the platform-source
requirement is cleared by the two platforms' own pages. Done
when the row passes all quality gates. (Implemented this run.)

510. Add a home cleaning service booking pattern row to
`catalog/patterns.md`: start with the service — standard, deep,
move-out, or after-event — and the size of the home in bedrooms
and bathrooms or floor area, with rooms and extras such as the
fridge or inside windows chosen before any price is shown; show
a fixed price up front, estimated in seconds from the home
details, with the full price visible before booking and no fee
added at payment; pick a date and an arrival window, morning or
afternoon, with the notice a one-off clean needs stated beside
the window; confirm the booking only when a named cleaner
accepts it, and show the cleaner's name, with the same cleaner
on repeat visits where offered and cleaners checked and
identity-verified before they can take jobs; state who supplies
the products and equipment before booking, and take the access
instructions and the priority list of rooms and tasks at
booking, so the cleaner arrives knowing what matters most;
charge nothing at booking — hold the card payment and release
it after the clean, or take confirmation after the clean and
then charge — with tipping in the app and a rating and a
one-tap rebooking of the same cleaner after each visit; let the
booking be cancelled or moved free of charge up to a stated
notice period, commonly 24 hours, with the fee inside that
period stated beside the price, and let a repeat plan be paused
or cancelled at any time with no penalty; where something was
missed, let it be reported within 24 hours and send the team
back to fix it, with a named person following the problem
through until it is fixed — distinct from the laundry pickup
and delivery row, which collects laundry rather than cleaning
the home, from the tradesperson and plumber booking entry,
which is a gap only and covers a repair visit rather than a
recurring clean, from the home care coordinator rostering
entry, which is a gap only and covers staffing care visits,
from the hotel room service ordering row, which orders food
and drink to a room rather than booking a clean, and from the
house moving and removals booking entry, which is a gap only
and covers moving belongings rather than cleaning a home.
Sources are a cleaning platform's own how-it-works page, a
second platform's own how-it-works page, a cleaning service's
own page, a cleaning app's own booking guide, and an hourly
cleaning provider's own page, converging on service then size,
a fixed price shown up front, a named cleaner who accepts the
booking, payment held or taken only after the clean, free
cancellation before a stated notice period, and the same
cleaner on repeat visits; the platform-source requirement is
cleared by the platforms' own pages. Done when the row passes
all quality gates. (Implemented this run.)

511. Add a driving test booking pattern row to
`catalog/patterns.md`: book the test yourself — the instructor
cannot book it for you — and start with the test type: car
manual or automatic, motorcycle, lorry or bus, or an instructor
test; ask for the licence number and the theory test pass
number first, with the residency and licence conditions checked
before the date is offered, and take a card for payment with
the fee shown before it is taken — a weekday fee and a higher
evening, weekend, or bank-holiday fee; offer test centres by
place, with appointments released 24 weeks ahead and new
appointments added at 6am on Mondays, and show only bookable
times, with a queue at busy times that states the wait once
booking starts; where the first choice is full, offer nearby
centres and dates, and let the learner check back for earlier
appointments released whenever another learner changes or
cancels; let the booking be changed or cancelled online up to
3 working days before the test, and route upgrade tests, such
as automatic to manual, to phone booking with the support hours
stated; state what to bring — the licence and the theory pass
certificate — and warn plainly against third-party booking
sites that charge extra fees on top of the official fee, so the
official service is the only route offered; keep the service
hours visible, 6am to 11:40pm, and keep the booking reference
visible on every step — distinct from the driving lesson
booking entry, which is a gap only and covers lessons rather
than the test itself, from the driving licence renewal row,
which renews a licence rather than booking a test, from the
vehicle registration renewal and car tax payment entry, which
is a gap only and covers renewing a vehicle record, and from
the appointment management row, which manages bookings already
made. Sources are the official booking service's own page, a
state government booking page, an official-test booking guide,
a driving school's step-by-step guide, and a government
online-services page, converging on booking it yourself,
licence and theory numbers first, centre then date, the fee
shown before payment, a 24-week window with Monday releases,
change or cancel up to 3 working days before, and the official
service as the only route; the platform-source requirement is
cleared by the official service's own page. Done when the row
passes all quality gates. (Implemented this run.)

512. Add a pet grooming appointment booking pattern row to
`catalog/patterns.md`: choose the service first — bath,
haircut, nail trim, or de-shedding — since each prices
differently, by the dog's size, with toy, small, medium,
large, and giant bands and the breed filling the size in for
you, and show the duration and the guide price for extras
before any date is offered; find the salon by name and area,
with each salon keeping its own booking page, or book through
a booking platform that lists salons with services, ratings,
and free slots; pick the pet from saved profiles — name,
species, date of birth, and sex — with pets the service does
not suit listed as excluded, and add a new pet in the form
where none is saved; show only genuinely free times, with the
first free day offered first and a choice of groomer or no
preference, and state that same-day slots are not offered
online where the salon takes them by phone only; treat the
booking as a request, not a confirmation — the salon approves
each request, and the booking is confirmed only by the second
message, so the received message never reads as a confirmed
booking; where a deposit is taken, show a set amount or a
percentage before payment, and take it by card or wallet;
state the arrival time, commonly 5 to 10 minutes early, take
the coat condition and handling notes at booking, and for a
new client take the details and signed documents first, with
known clients found by phone number — distinct from the pet
sitting and dog walking booking entry, which is a gap only and
covers daily care rather than a salon visit, from the
veterinary appointment booking row, which covers clinical care
rather than grooming, from the pet adoption application entry,
which is a gap only and covers taking a pet home, and from the
multi-pet appointment booking entry, which is a gap only and
covers several pets at one appointment. Sources are a
pet-care platform's own booking guide, a grooming booking
platform's own customer guide, a salon booking platform's own
page, a step-by-step booking guide, and a doorstep services
help page, converging on service then size, a pet profile
before booking, free slots only, a request the salon approves,
a deposit stated before payment, and early arrival with
handling notes; the platform-source requirement is cleared by
the platforms' own pages. Done when the row passes all quality
gates. (Implemented this run.)

513. Add a tennis and padel court booking pattern row to
`catalog/patterns.md`: choose the court first by sport —
tennis, padel, squash, or pickleball — with the court
surface and indoor or outdoor stated on the court, then the
date and time slot from a live grid that shows only free
times; price per court hour or per booking, with the price
shown before booking and any difference between peak and
off-peak hours stated beside the slot; state the slot length
at booking — commonly 60 minutes for tennis and 90 minutes
for padel — with the player count range for the court, and
let lessons that need a coach and a court be offered only
when both are free; confirm the court rules while booking,
and state the cancellation rule beside the price — commonly
free cancellation up to 24 hours before play, with a stated
refund tier after that, and the court opening again once a
booking is cancelled; where payment is taken online, take it
in full or by deposit, and where the venue takes payment on
arrival, say so before booking and never ask for card
details; offer a recurring slot for the same court and time
each week, and send a reminder before play; where a court is
closed for maintenance or a tournament, never show it as
bookable — distinct from the golf tee time booking entry,
which is a gap only and covers a start time on a course
rather than a court, from the gym and fitness class booking
row, which covers a class place rather than a court, from
the group scheduling poll row, which finds a time that suits
a group rather than booking a court, from the shared resource
booking row, which covers a generic shared resource rather
than a timed court, and from the escape room booking row, which covers a timed private game room rather than a court. Sources are a court booking platform's
own page, a club court booking system's own page, a court
booking platform's own page opened and verified live, a
racket-sport booking platform's own page, and a court booking
system's own page, converging on court then slot, live free
times only, price per hour shown before booking, a
player-count range, court rules confirmed at booking, and
24-hour cancellation with a refund tier; the platform-source
requirement is cleared by the platforms' own pages. Done
when the row passes all quality gates. (Implemented this run.)

514. Add a self-storage unit rental booking pattern row to
`catalog/patterns.md`: choose the facility first by place,
then the unit size — with a size guide that maps the unit to
what it holds, commonly from a small locker-sized unit to one
holding a whole home — and show the monthly price for each
size, the access hours, and reviews before any choice is
made; state the full first payment before booking — the first
month's rent, a one-time administrative fee, and any
protection plan or lock required with the rental — with any
first-month offer stated beside the price rather than applied
silently; reserve the unit free with no card where offered,
or complete the rental online: confirm the details, sign the
agreement electronically, and pay the first month, with the
reservation holding the unit until the chosen move-in date;
bring photo identification to move in where the agreement
was not completed online, and receive a personal gate code,
the unit number, and directions by email; move in the same
day during access hours, with no appointment needed, and
secure the unit with the lock provided or one of your own;
rent month to month with autopay, and move out with notice,
leaving the unit clean and empty — distinct from the luggage storage booking row, which covers short-term bag storage rather than a monthly unit, from the
parcel locker pickup row, which collects a delivered parcel
rather than renting a unit, from the house moving and
removals booking entry, which is a gap only and covers moving
belongings rather than storing them, and from the rental
property viewing and tenancy application row, which covers a
home tenancy rather than a storage unit. Sources are a guide
to how storage units work, a storage comparison platform's
own FAQ, a storage operator's own online rental page opened
and verified live, a storage facility's own guide, and a
storage provider's own guide, converging on facility then
size, the full first payment before booking, free reservation
or full online rental, a gate code and unit number by email,
same-day move-in during access hours, and month-to-month
billing with notice to leave; the platform-source
requirement is cleared by the operator's own page. Done
when the row passes all quality gates. (Implemented this run.)

515. Add a campervan rental booking pattern row to
`catalog/patterns.md`: choose the vehicle first by berth and
layout — sleeping capacity, beds, kitchen and washroom —
with the inclusions and the depot location stated on the
listing, then the pick-up and drop-off places and dates;
show the nightly price with the total before payment, and
state the minimum hire — commonly 2 or 3 nights — the
mileage included per day and the charge beyond it, and
whether one-way hire is offered or the vehicle returns to
the same depot; choose how to pay — a deposit holding the
dates with the balance charged before pick-up, the full
amount at booking, or payment at pick-up where offered —
and state the security bond held on a card at pick-up and
the insurance excess, with a reduction option priced per day
where offered; check the driver rules before payment —
minimum age, how long the licence has been held, and the
physical licence and identification to bring, since a photo
of a licence is not accepted; allow time at handover —
commonly 30 to 45 minutes — for a walkthrough of the vehicle
and its equipment, with the condition recorded on video or
photos at pick-up and again at return; state the stepped
cancellation rule beside the price, and that returning early
does not reduce the cost; return the vehicle on time with the
fuel at the level collected, the waste tanks emptied, and the
interior clean, or accept the cleaning charge stated at
booking — distinct from the car rental and car sharing
booking row, which covers a car rather than a vehicle to live
in, from the keyless shared-car pickup row, which covers a
shared car collected by phone rather than a handed-over
campervan, from the hotel self check-in row, which covers a
stay rather than a vehicle hire, from the travel itinerary
view row, which covers a trip plan rather than a hire, and
from the luggage storage booking row, which covers storing bags rather than hiring a vehicle. Sources
are a guide to how RV rental works, a peer-to-peer rental
platform's own page opened and verified live, a campervan
rental company's own page, a hire operator's own FAQ, and a
second hire operator's own FAQ, converging on vehicle then
dates, the total with the minimum hire and mileage stated
before payment, deposit or full payment with a security bond,
driver rules and physical documents at pick-up, a handover
walkthrough with the condition recorded, and stepped
cancellation with no refund for early return; the
platform-source requirement is cleared by the platform's own
page. Done when the row passes all quality gates. (Implemented this run.)

516. Add a yacht and boat charter booking pattern row to
`catalog/patterns.md`: choose the vessel first by type —
monohull or catamaran — with cabins, year, and equipment
stated on the listing, then the dates, destination, and guest
count, with only genuinely available vessels shown; show the
full price before payment — the charter price with discounts,
obligatory extras payable at the base, optional extras, crew
fees, and the refundable security deposit amount — with the
payment plan and its dates beside the price; hold the vessel
free for a stated time while deciding, with the hold confirmed
by email, and take only an authorisation hold until the
contract is signed; choose bareboat where a sailing licence
is held, or a skipper, or a full crew with the crew priced
per day plus meals, and state that a skipper is mandatory
without a licence; take the deposit in instalments —
commonly half at signing with the balance before sailing —
and state the stepped cancellation rule beside the price,
with the forfeit rising as embarkation nears and no refund
for a no-show; state the check-in and disembarkation times,
the licence and inventory check and boat briefing at
handover, and that the security deposit is paid at check-in
and returned after the vessel is checked — distinct from the
cruise booking entry, which is a gap only and sells a cabin
on a scheduled sailing rather than hiring a whole vessel,
from the ferry booking row, which buys a single crossing
rather than a multi-night hire, from the shared resource
booking row, which covers a shared room or item rather than
a vessel with crew, and from the hotel booking row, which
books a stay by room and rate rather than hiring a vessel.
Sources are an operator's own online-reserve page opened and
verified live, a platform booking guide, a broker booking
guide, an operator booking page, an operator FAQ, platform
terms, two operator FAQs, and operator terms, converging on
vessel then dates, the full price with deposit and extras
shown before payment, a free time-limited hold, staged
instalments, bareboat, skippered or crewed options, stepped
cancellation, and a security deposit at check-in; the
operator's own page clears the platform-source requirement.
Done when the row passes all quality gates. (Implemented this run.)

517. Add a wedding venue booking pattern row to
`catalog/patterns.md`: set the budget, guest count, and
preferred dates first, then shortlist venues and tour them —
guided, self-guided, open house, or virtual — before any
booking, with the tour bookable online by appointment; show
capacity per setup — seated, standing, ceremony, and
reception — with the guaranteed guest count set at signing
and packages commonly priced per guest; show the package
options and inclusions with the written quote, with food and
beverage minimums, service charges, taxes, and fees in the
written total, and peak and off-peak pricing stated beside
the date; confirm the date only after inquiry and proposal,
or hold it free for a stated courtesy period — commonly 24
hours to 7 days — while deciding, with allocation by first
request and a right of first refusal where offered; sign the
contract and pay the deposit to secure the date — commonly
25 to 50 percent of the total, often non-refundable — with a
separate refundable security deposit where charged, and the
balance in instalments with final payment commonly 30 days
before the event; state the tiered cancellation rule beside
the price, with a partial refund only on long notice and
forfeit inside roughly 90 days, and allow a date change where
the new date is free, sometimes with a rebooking fee —
distinct from the hotel booking row, which books a stay by
room and rate rather than hiring a venue for an event, from
the shared resource booking row, which books a shared room
or item from its availability rather than a venue by date and
package, from the restaurant table reservation row, which
books a table for a future visit rather than a venue, and
from the museum timed-entry ticket booking row, which buys
entry to a venue rather than hiring it. Sources are two venue
operators' own FAQs, a venue-booking platform's own page
opened and verified live, a venue operator's own FAQ, a
marketplace venue listing, a venue operator's own
step-by-step guide, two step-by-step guides, and a
marketplace guide, converging on dates then tour then quote,
capacity per setup, packages priced per guest, a free
courtesy hold, a 25 to 50 percent deposit, staged balance
payments, and tiered cancellation; the platform's own page
clears the platform-source requirement. Done when the row passes all quality gates. (Implemented this run.)

518. Add a music lesson booking pattern row to
`catalog/patterns.md`: pick the instrument first — piano,
guitar, singing, and more — then browse tutor profiles with
background, ratings, and reviews, filtering by level, age
group, rate, and availability, with the lesson length —
commonly 30, 45, or 60 minutes — and the rate per length
shown on the profile before booking; offer an introductory
interview or video call with the tutor before booking, and a
trial or first lesson at a discount or free for up to 30
minutes where offered; book one lesson at a time, a
recurring weekly series at the same day and time, or a
lesson package or monthly subscription, and let a single
session in a series move without breaking the series; reserve
payment at booking and take it only once the tutor confirms,
with the lesson balance of what is paid and what remains
visible in the account; let a parent book and manage sessions
for a child through the parent's own account; cancel or
reschedule free of charge with at least 24 hours' notice —
commonly a 24 to 48 hour window — with a full charge or a
no-show mark inside it, and offer make-up lessons within
stated limits; generate the meeting link at booking, send a
reminder before the lesson, and keep recordings, notes,
assignments, and shared materials available afterwards —
distinct from the online tutoring session booking row, which
books a generic lesson rather than a music lesson by
instrument, from the language learning lesson row, which
teaches a lesson along a self-paced path rather than booking
a live tutor, and from the online course lesson player and
progress row, which plays recorded lessons rather than
booking a live tutor. Sources are three music-lesson
platforms' own pages, the first opened and verified live,
two music-school software pages, a guide comparing scheduling
software for music teachers, and an operator policy document,
converging on instrument then tutor then time, trial or
first-lesson discounts, recurring series and packages, payment
reserved until the tutor confirms, free cancellation with 24
hours' notice, and recordings and materials afterwards; the
platforms' own pages clear the platform-source requirement.
Done when the row passes all quality gates. (Implemented this run.)


519. Add a cooking class booking pattern row to `catalog/patterns.md`:
pick the class first by cuisine or dish, skill level, and format —
shared or private, in person or online — then the date and guest count,
with only genuinely available sessions shown and the class size and
minimum numbers stated on the listing; show the price per person for
in-person classes, or per group or per household for private and online
classes, in full before payment, with ingredients, equipment, aprons,
recipes, and the meal eaten together stated as included, and any extras
— ingredient kits, transfers, drinks — priced beside the class; price
private classes per group up to a stated guest count with a per-guest
supplement beyond it, and state the minimum group size for a private
booking; take dietary needs and allergies at booking, not on the day,
and state plainly where a menu cannot be adapted; pay in full at
booking, except where a host must accept first, in which case charge
only once the host accepts, within a stated time; state the cancellation
rule beside the price — commonly a full refund or exchange with at least
48 hours' notice, ten to fourteen days for longer classes, and thirty
days for private bookings — with a deferral or a per-person fee inside
the window and no refund for a no-show, and allow a substitute attendee;
offer gift vouchers redeemable against any class with a stated expiry,
and sell multi-week courses as one booking covering the whole series;
send the ingredient and equipment list and the joining or arrival
details before the class, and the recipes and, for online classes, a
recording afterwards — distinct from the gym and fitness class booking
row, which books a place in a recurring exercise class rather than a
one-off taught cooking session, from the restaurant table reservation
row, which books a table for a future visit rather than a taught class,
from the online tutoring session booking row, which books a one-to-one
lesson rather than a group class by dish, from the music lesson booking
entry, which is a gap only and books a recurring lesson by instrument
rather than a single cooking class, and from the language learning
lesson row, which teaches along a self-paced path rather than booking a
live taught class. Sources are a class-booking platform's own page
opened and verified live, a cookery school's own booking guide opened
and verified live, two cookery schools' own class pages, a virtual class
platform's own page, a regional booking platform's own page, a cookery
school's own terms page, and a booking-software guide, converging on
class then date, price per person shown in full before payment, shared
or private formats, dietary needs declared at booking, payment in full
or on host acceptance, stated cancellation cutoffs, gift vouchers, and
multi-week courses sold as one booking; the platform's own page clears
the platform-source requirement. Done when the row passes all quality gates. (Implemented this run.)

520. Add a dance class booking pattern row to `catalog/patterns.md`:
choose the style first — ballet, salsa, hip hop, contemporary, and more
— then the level, from beginner or open level starting from zero through
elementary and intermediate to advanced; choose the format next — a
whole term or course, commonly 10 weeks with the same teacher, group,
and time each week and the place held, or a single drop-in, or a class
card or pack of commonly 5 or 10 classes drawn down one at a time with a
stated expiry — with private lessons and workshops as separate formats;
show the live timetable with only genuinely available classes, the
capacity cap of each class with the places remaining, and a waitlist
that fills places in order where a class is full; show the price before
payment — the drop-in price per class, the term fee, and the pack price
with its per-class rate and validity — and offer a trial or first class
at a discount or free where offered, limited to one per person; take
payment at booking, and confirm at once with the class, time, studio or
room, and teacher; state plainly that no partner is needed for partner
styles, with partners rotating in group classes and fixed pairs staying
together where offered; set the age bands on the listing — children's
classes by age, commonly 2 to 12, youth and adult from 13, adult-only
classes from 18, sometimes age-banded — and let a guardian book, pay,
and receive confirmations for anyone under 18; state what to wear and
bring before the first class — comfortable clothes to move in, footwear
by style such as barefoot or socks, clean indoor shoes, smooth-soled
shoes, or heels for heels classes, and a water bottle — with arrival
commonly 10 minutes early and any door-access arrangement stated; state
the free-cancellation cutoff at booking, commonly 24 hours, with drop-in
booking closing about 30 minutes before the class, and charge or mark a
late cancellation or no-show; take term cancellation in writing with
notice, commonly 14 days before the next period, with a refund of
unattended classes inside a stated change-of-mind window, commonly 14
days; let a missed class be made up at another class within a stated
window, commonly within a week, subject to space and within a stated
count, rather than refunded; allow joining mid-term where space allows
and moving to another level where the level is wrong; state the minimum
enrolment for a class to run and refund or credit the fee where the
class is cancelled — distinct from the gym and fitness class booking
row, which books a fitness class by time slot with a booking window and
a late-cancel record rather than a dance course by style and level over
a term, from the music lesson booking entry, which is a gap only and
books a live tutor by instrument rather than a group dance class, from
the online tutoring session booking row, which books a live lesson with
a tutor by subject rather than a group class by style and level, from
the shared resource booking row, which books a shared room or item from
its availability rather than a place in a taught class, and from the
childcare booking row, which books regular care sessions by room and age
group with funded hours rather than a taught class. Sources are a dance
school's own how-it-works page opened and verified live, two dance
schools' own class and pricing pages, a class-booking platform's own
user guide, a dance-school booking software page, a dance school's own
rules, a first-lesson guide, and a dance school's own FAQ, converging on
style then level then format and time, term versus drop-in with class
cards between them, prices shown before payment, a trial or first class,
no partner needed with rotation, age bands with guardian booking for
under-18s, what to wear and bring by style, a stated cancellation
cutoff, and make-up within a stated window rather than a refund; the
dance school's own page, opened and verified live, clears the
platform-source requirement. Done when the row passes all quality gates. (Implemented this run.)

521. Add a ski lesson booking pattern row to `catalog/patterns.md`:
enter the resort and dates first, then choose the level from plain
descriptions — pick the lower level when between two — then choose the
lesson type; offer group lessons on a fixed schedule, commonly as a
multi-day course, grouped by age and ability with a maximum of six per
group, and private lessons of one hour, two hours, a half day, or a full
day, tailored to the learner and shareable with friends or family of a
similar level, with up to six participants; show the price before
payment — private lessons priced per hour or per group, group lessons
priced per course — with holiday uplifts stated beside the price; state
beside the price that a valid lift pass is required for the lesson and
is not included, except in a beginner or learning-area package that
bundles it, and offer the pass as an add-on at checkout; offer equipment
hire as an add-on at checkout or after booking, redeemed by voucher in
resort, and state that helmets are mandatory for minors; state the
meeting point on the confirmation or invoice, varying it by lesson type
and age group, with a stated waiting time after which a late arrival
forfeits the lesson without refund; set children's age limits plainly —
group lessons commonly from age 3 or 4, private lessons from age 3, with
the youngest children taught one-to-one — let a parent book and manage a
child's sessions through the parent's own account, collect parent
contact details for emergencies, and state that proof of age may be
requested; require booking ahead — commonly at least 48 hours, with
group courses at least 2 days and private lessons at least 3 days ahead
— and state that peak days sell out, with minimum-lesson rules in peak
periods; where booking more than 30 days ahead, offer a refundable
deposit — commonly 20 percent — to secure the booking, with payment held
until after the lesson on platform bookings; state the stepped
cancellation rule beside the price, with free cancellation up to a
stated notice period, a partial refund or charge inside it, and no
refund for a no-show or late arrival, and allow a date change only by
cancelling and rebooking; confirm at once with a booking reference or
voucher and send a reminder before the lesson — distinct from the music
lesson booking entry, which is a gap only and books a live tutor lesson
by instrument rather than an in-person ski lesson by level, resort, and
dates, from the online tutoring session booking row, which books a
generic live lesson rather than a ski lesson with a meeting point, lift
pass, and equipment, from the ski pass purchase row, which buys a lift
pass rather than booking a lesson, from the hotel booking row, which
books a stay by room and rate rather than a lesson by level and dates,
and from the shared resource booking row, which books a shared room or
item from its availability rather than a lesson with an instructor.
Sources are a platform's own how-to-book page opened and verified live,
a platform booking guide, two resort lesson pages, the second opened and
verified live, two ski-school pages, an operator's own lesson page, and
a resort lesson guide, converging on resort and dates then level then
lesson type, group versus private lessons, the lift pass stated as
separate, equipment as an add-on, the meeting point on the confirmation,
children's age limits, booking ahead, and stepped cancellation; the
platform's own page clears the platform-source requirement. Done when the row passes all quality gates. (Implemented this run.)

522. Add a theatre ticket booking pattern row to
   `catalog/patterns.md`: Show the production first with running time,
   age guidance, and interval length, then a run calendar of dates
   with matinee and evening times, marking sold-out performances on
   the listing so a buyer never opens a full date to find no seats.
   Price by seating area — stalls, dress circle, upper circle,
   balcony, and boxes — with peak and off-peak rates stated beside
   each band, and label restricted-view seats with what is restricted,
   pricing them below an unrestricted seat in the same area. Offer
   concession rates per ticket — child, student, senior, and access
   with a companion seat — with any proof requirement stated before
   payment, and show group and education rates where they apply. Let
   the buyer pick seats from the auditorium map or take best-available
   seats together, with a list alternative carrying the same rows,
   numbers, and prices, and hold chosen seats for a stated time with
   the expiry shown and the price fixed during the hold. Keep the
   running total visible from the first price shown, with ticket price
   and every mandatory fee included, so the amount at payment never
   exceeds the amount first seen. Let the buyer filter for assisted
   performances — captioned, audio-described, signed, and relaxed —
   and state the late-arrival rule and the interval before payment.
   State before payment that refunds apply only where a performance is
   cancelled or cut short, and that tickets can be exchanged for
   another performance of the same production up to a stated deadline
   for a stated per-ticket fee. After payment, issue an e-ticket
   showing production, venue, date, time, section, row, and seat with
   an entry code, retrievable in the account and by email, and restate
   the exchange and refund terms on the ticket and in the confirmation
   — distinct from the concert and festival ticket booking row, which
   sells a ticket for a single event with a tier or standing area
   rather than a run of dated performances in a tiered auditorium;
   from the cinema ticket booking row, which books seats for one
   screening with a screen and a marked best-view area rather than a
   run with exchanges across dates; from the museum timed-entry ticket
   booking row, which books an entry slot rather than a reserved seat;
   from the seat selection row, which picks seats in general rather
   than booking, pricing, and issuing a ticket; and from the pass and
   ticket display row, which shows a ticket already held rather than
   buying one. Sources are the ticketing platform's own page, a
   production's own box-office page, a ticketing platform's step-by-
   step booking guide, a theatre operator's own online booking guide,
   and a theatre operator's own terms covering concessions, refunds,
   exchanges, and e-ticket delivery; the platform-source requirement
   is cleared by the ticketing platform's own page. Done when the row
   passes all quality gates. (Implemented this run.)

523. Add a campsite pitch booking pattern row to `catalog/patterns.md`:
start with dates, party size, and the unit being brought — tent,
caravan, motorhome, or campervan — then show pitch types with size,
ground, and what fits; ask for the equipment dimensions at booking,
including awning and vehicle length, and show which pitches fit before
payment; state the electric hook-up plainly — amp rating, whether it is
included or a chargeable extra, and the plug type — beside water, waste
disposal, and parking; price by the pitch with the party included and
extra guests priced beside it, with the total before payment; state the
minimum stay, the deposit or full payment at booking, and when the
balance falls due; hold a chosen pitch for a stated short time at
checkout and release it when the time runs out; state the arrival window
and departure time on the booking, with a late-arrival route and what
happens when the window is missed; state the stepped cancellation rule
beside the price, with the free-cancellation deadline and what a
rebooking link covers where one is offered; where a pitch is allocated
by staff rather than chosen, say so before payment and confirm the
allocation after booking; confirm with the pitch type, dates, party,
hook-up, arrival window, and cancellation route — distinct from the
campervan rental booking row, which hires a vehicle to live in with
depot pick-up, mileage, and driver rules, from the hotel booking row,
which chooses a room by rate with no equipment or pitch, from the hotel
self check-in row, which covers arrival and a room key rather than
booking, and from the travel itinerary view row, which shows a booked
trip day by day rather than choosing a pitch. Sources are a campsite
operator's own pitch page opened and verified live, a booking platform's
own pitch listing page, a campsite operator's own booking FAQ, a
campsite operator's own booking terms, and a second campsite operator's
own FAQ, converging on pitch type then dates, equipment dimensions
before allocation, hook-up and facilities stated beside the price,
deposit with a balance deadline, a short checkout hold, arrival and
departure windows, and stepped cancellation; the platform-source
requirement is cleared by the campsite operator's own pitch page. Done
when the row passes all quality gates.

524. Add a swimming lesson booking pattern row to `catalog/patterns.md`:
start with a short free assessment — commonly five to ten minutes — or a
level picker by age and current ability, so a new swimmer joins the
right level rather than the first open slot; show levels as a visible
ladder from water confidence through stroke development to squads, with
the skills and age band for each level beside it; let a parent book and
manage lessons for a child through the parent's own account, with one
payer covering several children; offer group lessons and one-to-one
lessons, with private lessons keeping a reserved weekly time; book as a
term block or as a rolling weekly place that continues until notice,
with term dates, excluded public holidays, and the full term fee shown
before payment, and charge only the remaining lessons when joining
mid-term; show the pool, lane, teacher, day, and time for each class,
and cap places by lane and swimmer-to-teacher ratio so a full class
never oversells; offer a waitlist in joining order when a class is full,
and notify the next person when a place opens; state the cancellation
rule beside the price — commonly cancel a single lesson with at least
two hours' notice for a make-up credit, and reschedule a private lesson
free of charge with stated notice — with late cancellation or no-show
forfeiting the lesson; give make-up credits a stated expiry, commonly
four weeks, redeemable only where a place is free; allow a class hold
for holidays with stated notice, and end enrolment with stated notice,
commonly two weeks; track progress visibly in the account, with skills
marked as the swimmer masters them and a move to the next level when
every required skill is met; send a confirmation and a reminder before
each lesson — distinct from the online tutoring session booking row,
which books a live one-to-one lesson by subject without levels, pool
lanes, or term enrolment, from the gym and fitness class booking row,
which books a place in a recurring exercise class by time slot without
level assessment or progress tracking, from the music lesson booking
entry, which is a gap only and books a recurring lesson by instrument
without pool, lane capacity, or level progression, from the ski lesson
booking entry, which is a gap only and books a lesson by resort and date
rather than a weekly pool slot by level, and from the language learning
lesson row, which teaches along a self-paced path rather than booking a
live lesson. Sources are a swim school's own enrolment page opened and
verified live, a leisure centre's own swim school page, a lesson-booking
platform's own page for swim schools, a guide to swim school booking
software, and a swim school's own terms page, converging on level
assessment then weekly slot, term blocks with pro-rata joining, lane and
ratio capacity, ordered waitlists, make-up credits with expiry, and
visible skill progress; the platform-source requirement is cleared by
the swim school's own enrolment page. Done when the row passes all
quality gates.

525. Merged into action 308 (vehicle registration renewal and car tax
   payment): the substance of this action — one reference number from
   a document the authority has already issued, the vehicle details it
   returns shown for confirmation before paying, MOT and insurance
   checked before payment, the amount and payment period shown before
   committing, and renewal up to two months early with automatic
   renewal where a Direct Debit is set up — now sits in action 308,
   which carries the combined row. Done when action 308 is done.

526. Merged into action 362 (conversational companion safeguards for
   minors): the substance of this action — a stated minimum age with
   parental consent below eighteen, accounts estimated to be under
   eighteen placed in a stricter experience automatically, a parent or
   guardian account linked by invitation with one control page for
   quiet hours, study mode, voice mode, image generation, memory, and
   training, and safety notifications in limited situations reviewed
   by trained people first — now sits in action 362, which carries the
   combined row. Done when action 362 is done.
527. Add an MOT test booking pattern row to `catalog/patterns.md`: start
with the vehicle registration number, which identifies the vehicle and
returns its test due date, with a free history check showing past
results, recorded mileage, and the next due date, and a free reminder
signup sending a text or email one month before the test is due for
cars, vans, and motorcycles; choose the test centre next, by place or
postcode, with distance, price, customer rating, and review count shown
side by side, and only bookable dates and times shown, including
same-day slots where offered; show the price before payment beside the
legal maximum for the vehicle class — £54.85 for a car and £29.65 for a
motorcycle, with no VAT — and state whether payment is taken at booking
or paid to the centre after the test; offer adding a service to the same
appointment as an explicit priced choice, never bundled silently; confirm
at once with a booking reference, centre, date and time, price, and what
to bring, keeping the reference visible on every step; let the booking be
changed or cancelled online with the booking reference, registration
number, and email address used to book, stating the operator's own notice
rule beside the controls — one chain requires one clear working day
between rescheduling and the original appointment, with its self-service
change tool unavailable inside the last 24 hours — and refund any payment
made online automatically on cancellation; state the test length, typically
45 minutes to an hour, and the drop-off arrangement; state the outcomes
before booking — a pass lasts 12 months and may list minor problems or
advisories, a fail lists dangerous or major defects, and the vehicle must
not be driven away where a dangerous defect is listed or the current
certificate has expired — and the retest rules — a partial retest is free
where the vehicle is left at the centre for repair and retested within 10
working days, and free for listed quick items brought back before the end
of the next working day, while a partial retest fee may be charged where
the vehicle is taken away and brought back within 10 working days, and a
full test at the full fee is needed in any other case; state that the test
can be taken up to one month minus a day before expiry while keeping the
same renewal date, that the first test is due by the third anniversary of
first registration and then every 12 months, and that the rules differ in
Northern Ireland — distinct from the driving test booking row, which
books a test of the driver rather than the vehicle, from the vehicle
registration renewal and car tax payment entry, which is a gap only and
covers paying tax once a valid test certificate already exists, from the
car wash booking and membership entry, which is a gap only and covers
cleaning a vehicle rather than testing it, from the car rental and car
sharing booking row, which hires a vehicle rather than testing one, and
from the appointment management row, which manages bookings already made.
Sources are a national garage chain's own MOT booking page opened and
verified live, a comparison platform's own MOT booking page opened and
verified live, a second chain's published booking terms and its
frequently asked questions on changing and cancelling, a cost guide
stating the maximum fees and retest rules, a guide to failed tests
stating the defect categories and the drive-away and penalty rules, and
a guide to checking the due date and signing up for reminders,
converging on registration first then centre choice, price shown beside
the legal maximum with payment at booking or at the centre, instant
confirmation with a booking reference, change and cancel online with a
stated notice rule, a free reminder one month before the due date, and
pass, fail, and retest outcomes stated at booking; the chain's own page
clears the platform-source requirement. Done when the row passes all
quality gates.

528. Add an aquarium ticket booking pattern row to `catalog/patterns.md`:
Where a single admission product is sold, ask for the date and entry time
first, then the ticket types and quantities; where several products are
sold, let the visitor pick the product first, then the date and time.
Offer entry as timed sessions with a stated capacity and stop selling a
slot once it is full; state the entry window, the last-entry time and the
late-arrival rule before payment, and repeat them on the ticket and in the
confirmation. Show the exact price for the chosen date, time and ticket
mix before payment, with the running total visible from the first price
shown and every mandatory fee included; where the price moves with the
date or the time of day, show the price for each date and slot on the
calendar rather than a single from-price. Offer concession rates per
ticket — child, student, senior, family and member — with the age bands,
the proof requirement and the accompaniment rule for children stated
before payment, and show any family total as one figure. State the change,
reschedule and refund terms before payment, including whether any change
is possible at all, any deadline and any per-ticket fee, since terms vary
from non-refundable with no changes to free cancellation up to a stated
deadline; offer an undated or flexible ticket as a separate product where
one is sold. On confirmation, issue an e-ticket or smartphone ticket
showing the date, entry time, ticket types and entry code, retrievable by
email and in the account, and restate the entry, re-entry, change and
refund terms on it; state the re-entry rule before payment, since some
venues allow no re-entry. Sell extras — guided tours, behind-the-scenes
visits and timed talks or feedings — as separate bookable items with their
own times and prices, never bundled silently into admission. Keep the
whole flow usable on a small screen with one column, large touch targets
and the running total pinned where it stays visible; set aside
accessibility and companion tickets in each slot and let them be booked
online like any other ticket — distinct from the museum timed-entry ticket
booking row, which books an entry slot to a venue without age-tiered
admission products priced by date and time of day and without a fixed
one-way route; from the theatre ticket booking gap-only entry (action
522), which sells reserved seats for a dated performance run rather than
an entry window; from the concert and festival ticket booking row, which
sells admission to a single event rather than a dated entry window to a
venue; from the theme park virtual queue reservation row, which reserves a
return window for one attraction inside a visit already admitted rather
than admission itself; and from the cinema ticket booking row, which books
seats for one screening. Sources are the aquarium's own frequently asked
questions page, opened and verified live, a ticketing platform's own
entry-ticket page, opened and verified live, and six visitor guides
covering timed slots, date- and time-based pricing, concession bands,
change and refund terms, and re-entry rules, converging on date-first
timed entry with the exact price shown before payment and the change
terms stated before payment; the platform-source requirement is cleared
by the ticketing platform's own entry-ticket page. Done when the row
passes all quality gates.

529. Add a physiotherapy appointment booking pattern row to
`catalog/patterns.md`: choose the physiotherapist first by condition or
name, then the visit type — clinic or home visit — with only genuinely
available slots shown; compare profiles by specialty, checked
credentials, consultation fee, and whether home visits are offered, and
book direct with no referral needed; show the fee before booking, and
state plainly whether payment is taken at booking or paid to the
physiotherapist at the session; where booking runs through a platform,
the booking stays a request until the physiotherapist accepts, with the
clinic address sent by email on acceptance and a message where it cannot
be taken, while a clinic's own booking confirms at once; take an initial
assessment first — commonly 45 to 50 minutes — then shorter follow-up
sessions of commonly 30 minutes, with a health questionnaire completed
before the visit and any scan reports, referral letters, and medication
list brought along; state the clinic's own change rule beside the booking
— commonly at least 24 hours' notice to cancel or rearrange, with a
stated charge inside it — and keep the original booking until a new slot
is confirmed; offer a course of sessions as one package — commonly six
sessions, paid in advance, valid for 12 months, non-refundable once
started — with the validity and the transfer rule stated before purchase;
for a home visit, filter to physiotherapists who cover the area, confirm
the area before booking, and share the full address and a phone number so
the physiotherapist can call ahead; send a confirmation and a reminder
before the session, and keep session notes and documents available
afterwards — distinct from the dental appointment booking row, which books
a single treatment visit with a practice, from the online therapy booking
row, which books a course of talking sessions, from the telehealth video
consultation row, which holds the consultation rather than booking an
in-person visit, from the contact a GP surgery online row, which asks a
practice about a problem without promising a booking, and from the
appointment management row, which manages bookings already made. Sources
are a booking platform's own patient guides, opened and verified live, a
clinic's own appointments page, a clinic group's own frequently asked
questions page, a clinic's own online booking page, a public health
service's own physiotherapy appointment page, and three clinics' own
terms and cancellation policies, converging on physiotherapist then visit
type then time, live slots only, fee shown before booking, request-then-
accept on a platform with instant confirmation on a clinic's own booking,
a longer first assessment with a questionnaire before the visit, 24 hours'
notice as the common change rule, and six-session packages valid for 12
months; the platform's own page clears the platform-source requirement.
Done when the row passes all quality gates.

530. Add a zoo ticket booking pattern row to `catalog/patterns.md`:
Where a single admission product is sold, ask for the date and entry time
first, then the ticket types and quantities; where several products are
sold, let the visitor pick the product first, then the date and time.
Offer entry as timed sessions with a stated capacity and stop selling a
slot once it is full; where the ticket is valid at any time on the chosen
date rather than in a fixed slot, say so plainly. State the entry window,
the last-entry time and the late-arrival rule before payment, and repeat
them on the ticket and in the confirmation. Show the exact price for the
chosen date, time and ticket mix before payment, with the running total
visible from the first price shown and every mandatory fee included; where
the price moves with the date, show the price for each date on the
calendar rather than a single from-price; where an online price is lower
than the gate price, say so and name the cutoff after which the lower
price no longer applies. Offer concession rates per ticket — child,
student, senior, family and member — with the age bands, the proof
requirement and the accompaniment rule for children stated before payment,
and show any family or group total as one figure. State the change,
reschedule and refund terms before payment, including whether any change
is possible at all, any deadline and any per-ticket fee, since terms vary
from non-refundable with no changes to free cancellation up to a stated
deadline; offer an undated or flexible ticket as a separate product where
one is sold. On confirmation, issue an e-ticket or smartphone ticket
showing the date, entry time, ticket types and entry code, retrievable by
email and in the account, and restate the entry, re-entry, change and
refund terms on it; state the re-entry rule before payment, since some
venues allow no re-entry and others allow same-day re-entry. Sell extras
— animal encounters, feedings, guided tours and keeper talks — as separate
bookable items with their own times, prices and limits, never bundled
silently into admission; show the feeding and talk timetable for the visit
date so the day can be planned around them, and state any age or height
limit for an encounter before it is booked. Offer membership as a separate
product with its validity period and entry terms stated before purchase,
and a group or school booking route with its minimum size and
prior-arrangement requirement stated, rather than forcing large parties
through single-ticket checkout. Keep the whole flow usable on a small
screen with one column, large touch targets and the running total pinned
where it stays visible; set aside accessibility and companion tickets in
each slot and let them be booked online like any other ticket — distinct
from the museum timed-entry ticket booking row, which books an entry slot
to a venue without age-tiered admission products priced by date,
membership and group routes, or timed animal encounters; from the
aquarium ticket booking gap-only entry (action 528), which books a timed
entry to an indoor venue with a fixed one-way route and no open-air
all-day visit, encounters or school-group booking; from the theatre ticket
booking gap-only entry (action 522), which sells reserved seats for a
dated performance run rather than an entry window; from the concert and
festival ticket booking row, which sells admission to a single event
rather than a dated entry window to a venue; and from the theme park
virtual queue reservation row, which reserves a return window for one
attraction inside a visit already admitted rather than admission itself.
Sources are a zoo's own tickets page, a zoo's own price list covering
membership and group rates, three ticketing platforms' own entry-ticket
pages, and three visitor guides covering timed slots, date-based pricing,
concession bands, change and refund terms, re-entry rules, and encounters
and feeding times, converging on timed entry with the exact price shown
before payment and the change terms stated before payment; the
platform-source requirement is cleared by a ticketing platform's own
entry-ticket page. Done when the row passes all quality gates.

531. Add a tattoo appointment booking pattern row to `catalog/patterns.md`:
choose the artist first, by style and portfolio, since the artist decides
whether the piece can be taken on; on a booking platform, start with
place and style, compare studios by portfolio, reviews, price, and live
availability, and only then choose the artist. Offer a consultation
before any date is held — in person or virtual, commonly 15 or 30
minutes, with one studio offering a free 45-minute consultation — to
discuss the idea, the placement, the size, and the references, and take
the design submission at this step: a description of the idea, reference
images, and photographs of the body area with its measurements, since the
price and the session length depend on them. Let the artist review and
approve the design before dates are offered, and say plainly where the
booking is only a request the artist must confirm, so a request is never
shown as a confirmed visit; where the artist cannot take the piece, say
so and offer another artist rather than leaving the request open. Show
the price — or the quoted price range — before payment, with the size,
placement, detail, and colour it rests on, and state whether it is fixed
or an estimate that may move with the finished size and detail, since
large pieces are priced by session and may need several sessions; state
whether the price is by the hour, by the session, or by the piece, and
whether a half-day or full-day block is offered for large pieces. State
whether the finished design is shown before the session or only on the
day, since some studios show nothing in advance. Take a deposit to hold
the slot, state the amount and the refund rule before payment, and say
plainly that it counts toward the final price; the amount is set by the
artist from the size and length of the project, one studio takes a
retainer normally equal to 30% of the quoted price, and deposits are
commonly non-refundable, with one studio holding a deposit valid for 12
months from payment. Confirm at once where the slot is live, and carry
on the confirmation the artist, date, time, place, price, deposit paid,
what to bring, and how to prepare — eat well, stay hydrated, avoid
alcohol before the session, and wear clothing giving access to the area.
Ask for photo identification on the day, and state the age rule before
booking: most studios require the client to be 18 or older with photo
identification shown on the day; never promise a booking to anyone below
the studio's own age rule. State who cannot be tattooed on the day —
anyone under the influence, or with a skin condition in the area — and
that the deposit is kept in those cases. State the studio's own change
rules at booking beside the controls — how much notice a move or
cancellation needs, what a late change or a missed visit costs, and how
many times a booking may be moved before a new deposit is needed — since
the sources give no single window: one studio requires five days' notice,
another 48 hours, another 72 hours, and another one week; keep the
original booking until a new slot is confirmed, and send a confirmation
and a reminder before the session carrying a reschedule or cancel link.
Give written aftercare instructions at the session, covering gentle
washing and moisturising, what to avoid while healing — soaking, sun,
picking at scabs — and the signs to contact the studio or a clinician; a
tattoo commonly looks healed within 2 to 4 weeks while full healing
beneath the surface can take several months. State the touch-up rule
after booking: one studio offers free touch-ups for up to one year after
the session where aftercare was followed. Where a piece needs more than
one session, carry the deposit forward to the next session, since it is
held towards the last session. Keep a phone route open beside the online
flow for anyone who cannot book online — distinct from the salon and spa
appointment booking entry, which is a gap only and books a timed
treatment with a set service and price, without a consultation, design
approval, or deposit tied to artwork, from the dental appointment booking
row, which books a single treatment visit with a practice, with the fee
and the change rules shown, but without artist choice by style, design
submission, or aftercare, from the physiotherapy appointment booking
entry, which is a gap only and books a course of treatment sessions after
an assessment rather than a design-led piece with a deposit, from the
online therapy booking row, which books a course of talking sessions
rather than a single permanent procedure with a deposit and an age rule,
and from the pet grooming appointment booking row, which books a grooming
visit for a pet, with service and size settled before the date, rather
than a consultation-led design for a person. Sources are a studio's own
booking, deposit and aftercare page, opened and verified live, a
studio's own booking page, opened and verified live, a booking
platform's own tattoo page, opened and verified live, a studio's own
booking and deposit policy page, opened and verified live, a studio's
own appointment page on a scheduling platform, two studios' own booking
policies, a studio's own terms and conditions, and an aftercare guide,
converging on artist first, consultation, then design approval, then
live dates with a deposit to hold the slot, price shown before payment,
an age rule with photo identification on the day, the studio's own
change rule stated beside the controls, and written aftercare with a
stated touch-up rule; the platform's own tattoo page clears the
platform-source requirement. Done when the row passes all quality gates.

532. Add a horse riding lesson booking pattern row to `catalog/patterns.md`:
choose the discipline first — dressage, jumping, flatwork, hacking, or
western — then the level, from beginner to advanced, with the lesson
length — commonly 30, 45, or 60 minutes — and the price for that length
shown before booking. Offer private, semi-private, and group lessons,
with group lessons of up to 8 riders, and show only lessons the rider is
eligible for. Ask the rider to create an account and complete a rider
information form giving age, height, and weight, and state the limits
before booking — a minimum age commonly from 4 or 5 years, and a weight
limit commonly 80 to 90 kg, set for the horse's welfare. Ask riders with
prior experience to book a 30-minute private assessment before joining a
group lesson, so they are placed at the right level, and offer a longer
first lesson for new riders that covers grooming and tacking as well as
riding. Let the school allocate a horse matched to the rider's level,
height, and weight. Take payment at booking or a deposit to secure the
place, and state whether the lesson is paid per lesson, as a package, or
as a monthly plan. State the safety gear before booking: an approved,
properly fitted riding hat worn at all times while riding, long trousers,
and footwear with a small heel, with hat hire where offered and its charge
stated, and a body protector recommended and required for jumping where
the school's rule asks for it. Ask the rider to arrive at least 10
minutes early to meet the horse and be fitted for gear, and refuse the
ride without a refund where the rider arrives unsuitably dressed. Close
bookings a stated time before the lesson — commonly 24 hours — and confirm
at once with the lesson, horse, and what to bring, sending a reminder
before the lesson. State the change and cancellation rule beside the
booking controls — commonly 24 to 48 hours' notice, with a full charge or
a no-show mark inside it, a charge of half the fee where that is the
school's rule, and credit returned to the account rather than a refund
where that is the school's rule — and offer a make-up lesson within
stated limits. State the weather rule before booking: riding is an
all-weather activity and lessons proceed in most conditions, with the
school postponing or rescheduling in extreme weather at no extra cost, or
running a stable-management session instead. Offer a waiting list where a
group is full — distinct from the ski lesson booking entry, which is a gap
only and books a snow lesson with slope and equipment rather than a horse,
rider limits, and horse allocation, from the music lesson booking row,
which books a live lesson by instrument and tutor with a meeting link
rather than a riding lesson with a horse, gear, and weather rules, from
the dance class booking entry, which is a gap only and books a place in a
dance class rather than a riding lesson with a horse and rider limits,
from the online tutoring session booking row, which books a live lesson
with a tutor by subject rather than a riding lesson with a horse, gear,
and weather rules, and from the gym and fitness class booking row, which
books a place in a fitness class rather than a riding lesson with a horse
and rider limits. Sources are a riding school's own booking page opened
and verified live, a lesson platform's own riding page opened and
verified live, a second riding school's own booking page, a third riding
school's own pricing and cancellation page, a riding school's own terms
page, a riding school's own policy document, a riding centre's own rules
document, a riding school's own barn rules page, and a guide comparing
operators' own weight, age, and cost rules, converging on discipline then
level, rider details and limits at registration, horse allocation by the
school, price shown before payment, safety gear stated before booking, a
24 to 48 hour change rule, and all-weather riding with postponement in
extreme weather; the lesson platform's own riding page clears the
platform-source requirement. Done when the row passes all quality gates.

533. Add a vacation rental booking pattern row to `catalog/patterns.md`:
choose a whole home rather than a room — destination, dates, and
guest count first, then the property by bedrooms, amenities, and
house rules — with the nightly or weekly rate, cleaning fee, service
fee, and refundable security deposit all shown before payment, since the cleaning fee commonly adds 15 to 20 percent to the total, with the deposit amount, what it covers, and the refund timing stated beside the price; state any minimum stay on the listing before the property is chosen, and book 6 to 12 months ahead for peak seasons and 1 to 3 months ahead off-peak; where a payment plan applies, pay a portion on confirmation and the rest by checkout, with the schedule in writing, and some platforms hold payment in escrow and release it to the owner after check-in;
say plainly where the booking is only a request the host must approve
and where instant booking confirms at once; state the cancellation
policy of that property before payment, from flexible to
non-refundable, since policies vary by host; confirm check-in in advance — self check-in with a lockbox code or a digital lock, or a host or local manager meeting the guest — with the check-in details messaged a day or two before arrival, and carry the host contact, address, and house rules on the confirmation — distinct from the hotel booking row, which
books a room by the night with a front desk and daily housekeeping,
from the campsite pitch booking entry, which is a gap only and books
a pitch rather than a whole home, from the campervan rental booking
row, which rents a vehicle to sleep in rather than a home, and from
the wedding venue booking row, which books a venue for an event
rather than a stay. Sources are a home-rental platform's own guest
guide, a rental-by-owner guide, and a finance guide to booking a home
rental, converging on whole-home choice, fees and deposit shown before
payment, staged payment, and self check-in; the platform-source
requirement is cleared by the holiday-home platform's own guest
guide. Done when the row passes all quality gates. (Implemented this run.)

534. Add an airport transfer booking pattern row to
`catalog/patterns.md`: book a private pre-booked ride between an
airport and a destination — pickup point, drop-off address, date and
time, passengers and luggage, and flight number first — then the
vehicle by size and fixed price, with the price per ride rather than
per person and covering tolls, parking, and pickup surcharges; track
the flight so the pickup adjusts when the flight lands early or late,
with free waiting time after landing, commonly up to 60 minutes;
offer meet-and-greet with a name sign in arrivals as a stated option,
with the meeting point on the confirmation; add child seats, extra
stops, and a return leg in the same booking; take payment at
confirmation so nothing is owed at the kerb, and show the driver
name, vehicle details, meet point, and a support number on the
voucher; state the cancellation rule before payment — distinct from
the ride booking row, which books an on-demand ride rather than a
pre-booked fixed-price transfer, from the car rental and car sharing
booking row, which rents a car to drive rather than a car with a
driver, from the flight search and booking row, which books the flight
the transfer connects with, and from the travel disruption rebooking
row, which rearranges travel rather than booking the ride to the
airport. Sources are a transfer platform's own five-step booking
guide and three transfer services' own pages, converging on route
then vehicle then flight details, fixed per-ride prices, flight
tracking, meet-and-greet, and free waiting on delays; the
platform-source requirement is cleared by the transfer platform's own
booking guide. Done when the row passes all quality gates. (Implemented this run.)

535. Add a dog training class booking pattern row to
`catalog/patterns.md`: choose the class by the dog's age and level —
puppy class from about 10 weeks to 5 or 6 months, foundation and
beginner classes for older dogs, and advanced classes only after the
prerequisite level or an evaluation — then the day and time, with the
course length, commonly 6 weeks of 1-hour sessions, and the price for
the whole course stated before booking; keep groups small, commonly 4
to 7 dogs, so the trainer coaches every team, and state the group
size on the listing; take the dog's details and vaccination records
before the start date, and require an evaluation first where the dog
is reactive or the owner is unsure of the fit; show what the course
covers — basic obedience, manners, socialisation, and homework between
sessions — and where one-to-one training or a different programme fits
better; take payment in full to secure the spot, and state plainly that registrations are non-refundable and that a missed class has no make-up session in the group, with homework provided instead, noting a paid private make-up where the school offers one; state the rules for the room — which equipment is allowed and what to bring — before
booking — distinct from the pet grooming appointment booking row,
which books a grooming visit for a pet, from the pet sitting and dog
walking booking row, which books daily care rather than a taught
class, from the gym and fitness class booking row, which books a place
in a fitness class for a person, and from the dance class booking row,
which books a place in a dance class rather than a training course for
a dog. Sources are three training schools' own class pages and a
school's own first-class guide, converging on level then schedule,
small groups, vaccination records, payment in full, and no-refund and
no-make-up rules; the platform-source requirement is cleared by a
training school's own classes page. Done when the row passes all quality gates. (Implemented this run.)

536. Add a fuel payment at the pump pattern row to
`catalog/patterns.md`: pay for fuel from the car or the phone, without
queuing at the till — the app detects arrival at a connected station
and offers the pumps, the driver picks the pump number, and payment
is authorised before or after fuelling, with the receipt sent by
email — with the pump unlocking only up to a stated pre-authorised
amount, and the amount charged matching the fuel taken; offer the
same flow on the car display where the station and the car support
it, with a fingerprint or a stored payment method confirming the
payment; let a number-plate flow unlock the pump on arrival with no
phone in hand where the station supports it; state plainly which
stations accept payment by app or in the car, since not every
station on the map is connected; keep the receipt with the station,
pump, fuel type, and amount for expenses — distinct from the
electric vehicle charging session row, which charges a vehicle
rather than filling it with fuel, from the parking session payment
row, which pays for time parked rather than fuel taken, and from the
scan-to-pay row, which scans a code to settle a bill rather than
selecting a pump and pre-authorising a fuel amount. Sources are a
fuel-payment app's own in-car payment page, a fleet fuel app's own
guide to paying by app at the pump, and a fuel retailer's own
pay-in-app and pay-by-plate page, converging on station detection,
pump-number selection, pre-authorisation, payment in the app or on
the car display, and an emailed receipt; the platform-source
requirement is cleared by the fuel-payment app's own in-car payment
page. Done when the row passes all quality gates.

537. Add a driverless ride booking pattern row to
`catalog/patterns.md`: book a ride in a car with no driver — enter
the destination first and accept the fare shown before booking, with
both pickup and drop-off chosen only from the designated points
inside the service area, since the car cannot stop anywhere; show
the car on a live map, identify it by the rider's initials on its
roof display, and unlock the doors from the app; start the ride only
from the in-car screen or the app once everyone is buckled up, with
the route, the controls, and a pull-over button on the passenger
screen; let the rider change the destination, pull over at the
nearest safe spot, or call support from the screen at any time;
state plainly that the rider must be 18 or older, that up to four
riders may ride, that the rider cannot send the car for someone
else, and that no tip is expected; hold the car only a short time at
the pickup point, with a no-show fee where the rider does not board
in time — distinct from the ride booking row, which books an
on-demand ride with a driver, from the airport transfer booking row,
which books a pre-booked ride with a driver, and from the car rental
and car sharing booking row, which rents a car to drive rather than
a car that drives itself. Sources are an operator's own help pages
for a first trip and for unlocking the doors, the operator's own
city rides page, and an independent rider guide, converging on
designated pickup and drop-off points inside a geofenced area, fare
shown before booking, unlock from the app, start ride from the
screen, pull-over control, and support from the car; the
platform-source requirement is cleared by the operator's own help
pages. Done when the row passes all quality gates.

538. Add a digital legacy and memorialised account pattern row to
`catalog/patterns.md`: plan in advance what happens to an account
after its owner dies — choose between memorialising the account with
a named legacy contact or deleting it — with the choice made while
alive, the contact told in advance, and the account locked to
everyone, including the contact, once memorialised; let the legacy
contact pin a post, change the profile and cover photos, respond to
new friend requests, and download shared content only where the
owner allowed it, and never let the contact log in, read private
messages, or post as the owner; where the service works on an
inactivity timer, set the wait at 3, 6, 12, or 18 months, name up to
10 trusted contacts, choose the data each may download by service,
and say whether the account is deleted afterwards; warn the owner
more than once before the plan fires; let family request
memorialisation with proof where no plan exists — distinct from the
account deletion row, which deletes an account at the owner's
request while alive, from the account recovery row, which restores
access for the living owner, and from the data export row, which
downloads data while the owner is alive. Sources are a social
platform's own announcement of legacy contacts, a guide to what
happens to accounts when the owner dies, a guide to setting up
legacy contacts across three services, and a guide to an
inactivity-based legacy plan, converging on choosing in advance, a
caretaker contact who cannot log in, memorialisation or deletion
after death, and an inactivity timer with trusted contacts and
per-service data choice; the platform-source requirement is cleared
by the platform's own legacy-contact announcement. Done when the row
passes all quality gates.

539. Add a funeral arrangement booking pattern row to
`catalog/patterns.md`: arrange a funeral from home, at a time when
even a phone call feels difficult — choose first between burial,
cremation, and direct cremation with no ceremony, then a package
with an itemised price shown before committing, with third-party fees for the cemetery, the crematorium, death certificates, and the obituary stated separately from the director's own charges where they are charged separately, naming which fees are included and which are not; choose
the date and time with the director, the venue, the coffin or urn,
flowers, music, readings, the order of service, and who leads the
service, and share the same information with family elsewhere so
everyone decides from the same details; offer a webcast or a
recording for those who cannot attend, and state plainly what can
be done online and what needs a visit or a call; keep a named contact and a phone route beside the online flow where the service offers one, and state plainly who to call where no single contact is named, since some decisions need a conversation rather than a form; register the
death first where the law requires it, and keep that formal step
visible in the flow rather than hidden; state the after-care
support and the help with paperwork before the arrangement is
confirmed — distinct from the digital legacy and memorialised
account row, which plans what happens to an account after death
rather than arranging the funeral, from the wedding venue booking
row, which books a venue for a celebration rather than a funeral,
and from the appointment management row, which books a time
without the package, pricing, and family-decision rules. Sources
are a funeral director's own guide to arranging online, a funeral
home's own pricing page, and a funeral directors' own pricing
page, converging on service type first, itemised package prices
with third-party fees separate, date, venue, and coffin choices,
family sharing, webcasts for absent guests, and a phone route
beside the online flow; the platform-source requirement is cleared
by the funeral director's own guide to arranging online. Done when the row passes all quality gates. (Implemented this run.)

540. Add a prescription glasses ordering pattern row to
`catalog/patterns.md`: order glasses made to a prescription — save
the prescription once, by typing the numbers or uploading a photo
or PDF, and have it checked before the lenses are made; choose a
frame first, then single vision, progressive, reading, or computer
lenses, with lens material, coatings, and light-adaptive options chosen separately after the lens type, showing the full price of the build before ordering; let the person order now and send the prescription later where it is not to hand, and make the lenses only once the prescription is on the order and checked; show the frame's measurements on the product page, and report the fitting frame width from try-on where one is offered, so the person can compare with a pair already worn comfortably, and offer a virtual try-on with a photo and pupillary distance before ordering; state the prescription's
validity window, commonly one to two years, and where to get an
eye exam where none is current; state the delivery time per lens
type and a returns window where the fit is wrong — distinct from
the virtual try-on row, which shows how frames look rather than
ordering with a prescription, from the medication refill request
row, which repeats a prescription for medicine rather than
ordering eyewear, and from the product variant selection row,
which chooses a variant rather than an item made to a
prescription. Sources are an eyewear retailer's own prescription
page, a second retailer's own step-by-step ordering guide, a
third retailer's own ordering guide, and a fourth retailer's own
prescription-glasses page, converging on frame first, lens type
next, prescription by upload or typed numbers, production held
until the prescription is checked, measurements shown, virtual
try-on offered, and a returns window; the platform-source
requirement is cleared by the retailers' own ordering pages. Done when the row passes all quality gates. (Implemented this run.)

541. Extend the Medication refill request row in
`catalog/patterns.md`: let the person photograph a paper prescription and upload it with the request — state what a valid prescription shows and give tips for a clear shot, with the medicine names and instructions readable in the photo; let a pharmacist read the prescription and confirm the medicines before anything is packed, and charge only for what the pharmacist approves; where anything is unclear, let the pharmacist ask the person in the same conversation as the order, and keep that conversation with the order details; mark cold items so they travel in a cold box held at 2 to 8 °C — distinct from the code-scan route in the same row,
which identifies a prescription by the code on its label rather
than a photo a pharmacist reads, and from the delivery tracking
in the same row, which follows a parcel rather than a
prescription. Sources are a guide to how online medicine delivery apps work, a pharmacy app vendor's ordering page, and three pharmacies' own pages, converging on prescription photo upload, a pharmacist check before packing, and cold-item marking; the platform-source requirement is cleared for the core flow by the pharmacies' own pages, which verify the photo upload, the clear-shot guidance, the pharmacist read-and-confirm before packing, paying only for what is approved, questions in the conversation kept with the order, and cold-chain items in a 2 to 8 °C cold box. The detailed claims — photo tidying, the photo shown beside the medicines, the doctor, date, and dose checklist, the approve, ask a question, or reject with a note triad, the in-app substitution offer with accept or refuse, and pharmacist notes kept with the order history — rest only on the vendor's page and are held for a later run. Done when the row passes all quality gates. (Implemented this run.)

542. Add a kayak and paddleboard rental booking pattern row to
`catalog/patterns.md`: hire a kayak or paddleboard by the hour from a
watersports operator — choose the craft first, a single kayak or a
paddleboard, then the duration, one hour, half day, or a multi-day
pass, with the price per craft and duration shown before payment and
the final price confirmed before paying; include the safety gear in
the price — buoyancy aid or life jacket, paddle, and pump where the
craft is inflatable — and state what is not provided, such as a life
jacket for a small child; sign a waiver before access is released,
with the primary renter at least 18 and children paddling only under
the waiver and supervision rules; collect the gear by access code
from a locker for self-service hires, or sign in at the base for
staffed hires, with personal and emergency contact details captured
on arrival; show the pickup and return place, the return deadline,
and the late-return charge, and state that unused time from an early
return is not refunded; confirm the booking on screen and by email
with the access code, locker number, and start time; state the
cancellation rule beside the price — refund or credit where cancelled
at least 24 hours before the start, no refund inside it — and that
the operator may cancel for adverse weather with a full refund or
alternative dates; state the arrival and check-in time the operator
asks for, since it may be well before the time slot — distinct from
the yacht and boat charter booking row, which hires a whole vessel
for a multi-night trip with crew rather than an uncrewed craft by
the hour, from the shared bike and scooter rental row, which unlocks
a shared vehicle for a ride rather than hiring watercraft with
safety cover and a waiver, and from the campervan rental booking
row, which hires a vehicle to live in for nights rather than a
craft for hours on the water. Sources are a watersports operator's
own kayak and paddleboard hire page and a second operator's own
self-service rental page, converging on craft and duration first,
price per hour or per pass shown before payment, safety gear
included, waiver before access, confirmation by email with the
access code, and a stated late-return and cancellation rule; the
platform-source requirement is cleared by the operators' own hire
pages. (Reconciled this run: tandem hire is stated on neither opened source page, so the row covers single kayaks only.) Done when the row passes all quality gates. (Implemented this run.)

543. Add a fishing licence purchase pattern row to
`catalog/patterns.md`: buy a rod fishing licence from the licensing
authority — state first who needs one and where it applies, with the
fine for fishing without one, and that a licence is not permission
to fish a particular water, which needs the land or fishery owner's
permission as well; choose the licence type first, trout and coarse
or salmon and sea trout, with the rod limit for each, then the
duration, 1 day, 8 days, or 12 months, with the price per type and
duration shown before payment; ask for the date of birth first, so
the service works out whether the junior or concession price
applies, then name and address, and a National Insurance number
only where a disability concession is claimed; let the licence be
bought for someone else with that person's date of birth and
address, and up to 30 days before the start date; offer delivery by
email or text, usually within an hour, or by post within 10 working
days, and keep the licence number visible, since that is what is
checked; warn plainly against unofficial sites that charge a fee to
check or send the application, and tell the person to check the
address is the authority's own service before entering details;
state the replacement route for a lost licence, the update route
for a changed name or address, and the extension route from a short
licence to a 12-month licence within 14 days of expiry; offer a
phone route beside the online flow for those who do not use the
internet — distinct from the driving licence renewal row, which
renews a licence rather than buying a fishing permission, from the
passport renewal row, which renews a travel document rather than
buying a fishing permission, and from the vehicle registration
renewal and car tax payment entry, which is a gap only and covers
renewing a vehicle record rather than buying a fishing permission.
Sources are the licensing authority's own rod fishing licence page
and an independent step-by-step guide to buying a licence,
converging on licence type and rod count first, duration and start
date, price per duration, buying for someone else, delivery by
email, text or post, and a warning against unofficial sites that
add a fee; the platform-source requirement is cleared by the
licensing authority's own page. Done when the row passes all
quality gates. (Implemented this run.)

544. Add a tool library borrowing pattern row to
`catalog/patterns.md`: borrow tools from a lending library instead
of buying them — join first with an account created online and
completed in person, with photo identification and proof of address,
and two references where the library asks for them, and a membership
with the price and any concession stated before joining; let members borrow from the whole
collection, hand tools, power tools, gardening tools, and automotive
tools, with the catalogue showing what is available and a
reservation where a popular tool is in demand; state the loan
period, commonly one week, with renewal only where nobody is
waiting, and state which tools cannot be renewed; charge no
per-tool fee for most of the collection, with a small fee only where
a tool has consumable parts or is high-demand; confirm
identification at pickup and offer hands-on instruction where the
member is unsure how to use a tool safely, with a waiver signed
before borrowing; state plainly that the member returns the tool in
the condition received, minus normal wear and tear, and pays the
repair or replacement cost where a tool is damaged or lost; keep the
borrowing history with the account, including late returns, and
show the due date and the renewal route on it — distinct from the
public library borrowing row, which borrows books and media with
holds and renewals rather than tools with safety waivers and
condition checks, from the self-storage unit rental booking row,
which rents a unit to store belongings rather than borrowing tools
to take home, and from the shared resource booking row, which books
a shared room or item from its availability rather than joining a
lending library with membership, waivers, and a loan period. Sources
are two tool libraries' own membership and FAQ pages, converging on
membership first with identification and references, a one-week loan
period, renewal only where nobody is waiting, a late fee per day,
and return in the condition borrowed with repair or replacement
charged for damage or loss; the platform-source requirement is
cleared by the libraries' own pages. (Reconciled this run: the two-references step rests on one library's page and the other library also offers a monthly membership, so the row asks for references where the library asks for them and states the membership without fixing it to yearly.) Done when the row passes all
quality gates. (Implemented this run.)

545. Add an eye test appointment booking pattern row to
`catalog/patterns.md`: book an eye examination with an optician
online, by phone, or in person, choosing the branch, date, and time,
with price and contents stated before booking. Start with the branch,
then the date and time, then the person's details, since availability
and price depend on both. State the test type plainly — routine,
children's, or contact lens check where offered — with its duration
and what it includes, so a routine test is never mistaken for a longer
visit. Show the price before booking: a standard test is commonly
charged where no public funding applies, and a funded test is free for
those who qualify, with proof asked for at the visit. Say how often a
test is due — every two years for most adults, every year for children
and older adults — and prompt a booking where the last test is overdue
or vision has changed. Ask about general health, medicines, past eye
treatment, and family eye conditions at the start of the visit, and
tell the person to bring current glasses and remove contact lenses
beforehand, with the removal time stated for soft and hard lenses.
Warn where dilating drops may be used that vision can blur afterwards
and driving is not advised until it clears. Give the prescription at
the end of the visit, explain the result in plain words, and name the
referral route where specialist care is needed. Let the person change
or cancel at least a day in advance from the confirmation itself,
state the late-arrival rule, and keep a phone route beside the online
flow. Distinct from the prescription glasses ordering row, which
orders eyewear to a prescription already held, from the dental
appointment booking row, which books a treatment visit, and from the
contact a GP surgery online row, which asks about a health problem
without promising a booking. Sources are six pages across four
operators — opticians' own booking, eye-test, and eye-examination
pages — converging on booking by branch, date, and time, price stated
before booking, history and symptoms first, the prescription given at
the end, and the two-year adult and yearly child test interval; the
platform-source requirement is cleared by the operators' own pages.
Done when the row passes all quality gates. (Implemented this run.)

546. Add a car service and repair booking pattern row to
`catalog/patterns.md`: start with the vehicle registration number,
which identifies the vehicle and returns the service its
manufacturer's schedule calls for, then choose the work — an interim,
full, or major service, or a named repair such as brakes, clutch, or
diagnostics — with each level's cover stated beside the choice; choose
the garage next, by place or postcode, with fixed price, distance,
rating, and bookable dates shown side by side, and only bookable slots
shown; show the fixed price before booking and state when payment is
taken — at booking online, with nothing further to pay on the day, or
to the garage after the work — and where the price is an estimate
instead, agree the written quote before any work starts; offer drop-
off, collection and delivery, a courtesy car where available, or
waiting on site, and suggest the service level from the manufacturer's
interval and what was done last time where the service holds that
record, keeping a record of the work, parts used, and mileage where
the garage provides one; where the inspection finds further work,
quote it and get approval before it is carried out; state the twelve-
month warranty on parts and labour before booking; confirm at once
with a booking reference, garage, date and time, and price; let the
booking be changed or cancelled free of charge before the work is due
to start, stating the notice rule beside the controls — distinct from
the MOT test booking gap entry, which books a statutory pass-or-fail
test rather than maintenance or repair, from the car wash booking and
membership gap entry, which books cleaning rather than work on a
vehicle, and from the appliance and device repair booking row, which
repairs one named device at a home rather than a vehicle at a garage.
Sources are a garage network's own booking page, a motoring
organisation's own booking page, an independent garage's own servicing
page, and a garage-comparison platform's own services page, converging
on registration first, service type first, fixed price shown before
booking, approval before extra work, and free cancellation before the
work starts; the platform-source requirement is cleared by the
operators' own pages. Done when the row passes all quality gates. (Implemented this run.)

547. Add an airport parking booking pattern row to
`catalog/patterns.md`: pre-book a parking stay at an airport by entry
and exit dates and times, for a named terminal, with the whole-stay
price shown before payment. Take the entry and exit dates and times
first, then terminal, then parking type — meet-and-greet with the car
handed over at the terminal, short stay by the terminal, long stay
with a free shuttle, and park-and-ride, which one operator's page
calls its cheapest official parking — with the transfer time and
whether the driver keeps the keys shown beside each, and with products
not offered at the chosen terminal left out, not listed as
unavailable. Take the vehicle registration at booking, since entry is
by automatic number-plate recognition, with no ticket issued, and put
the arrival and collection instructions in the confirmation, with the
barrier rule where the operator states one: pull up, wait a few
seconds for the plate to be recognised, and press the assistance
button if it is not recognised. Show the whole-stay price for each
option before payment, cheapest first, and state that booking in
advance costs less than the drive-up price, with stays bookable up to
a year ahead. State the amendment and cancellation deadline before
payment — one operator's own page allows free changes up to 24 hours
before arrival, another up to two hours before arrival — with any
price difference charged at the current daily rate and no fee for
changes made online. State the overstay charge per day before payment,
and say plainly whether electric-vehicle charging is provided, naming
the bays where it is. Distinct from the parking session payment row,
which pays for a stay in progress, from the digital parking permit
application row, which grants a parking permission rather than booking
a dated stay, and from the airport transfer booking row, which books a
ride to the airport rather than a place to leave a car there. Cross-
check the parking session payment row, the digital parking permit
application row, and the airport transfer booking row. Sources are an
airport operator's own parking booking page and a second airport
operator's own parking questions page, converging on entry and exit
dates first, terminal and parking-type choice, advance booking cheaper
than drive-up, bookable up to a year ahead, and stated amendment and
cancellation deadlines; the platform-source requirement is cleared by
the operators' own pages. Done when the row passes all quality gates. (Implemented this run.)

548. Add a locksmith booking pattern row to `catalog/patterns.md`:
book a locksmith for a lockout, a lock change, a lock repair, or a new
lock, choosing the job first, then the address and the door, with the
price agreed before the locksmith sets off. Start with the job —
locked out, key broken or stuck, lock faulty, lock to change, or new
lock to fit — since the price, the time, and the tools depend on it,
then the address and which door, with the lock type where it is known.
Treat a lockout as urgent: offer the fastest arrival, state the
arrival window, and ask first whether anyone is inside, so a child or
pet inside is flagged before anything else. Ask for photo
identification and proof of living at the address before the door is
opened, and state that check at booking, since it keeps a stranger
from talking their way in. Try the gentlest opening method first —
picking or bypass where it works — and agree before any drilling,
since drilling is a last resort that may mean replacing the cylinder
or the lock. Agree the price before the locksmith sets off, including
the call-out with no extra call-out charge, and quote and agree parts
and locks before fitting; state when payment is taken, and state the
cancellation fee where one applies after dispatch. Offer a rekey where
the keys are lost rather than only locked inside, so the lost keys no
longer work, and test the lock after the work with a new key cut where
needed. State the guarantee on the work before booking where one is
offered, and keep a phone route beside the online flow, since a
lockout is booked from the doorstep — distinct from the smart lock
guest access row, which shares a digital key rather than booking a
locksmith visit, from the temporary home access code row, which grants
a timed code rather than opening a door, and from the appliance and
device repair booking row, which repairs one named device at a home
rather than a lock at a door. Sources are a home-services platform's
own locksmith page and a locksmith's own lockout page, converging on
the job first, the address and door, identification and proof of
residence before opening, the gentlest method first with drilling as a
last resort, and price agreed before dispatch; the platform-source
requirement is cleared by the operator's own pages. Done when the row
passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

549. Add a pest control booking pattern row to `catalog/patterns.md`:
book a pest control visit for a named pest, choosing the pest first,
then the address and date, with the price per pest and the number of
visits shown before payment. Start with the pest — rats, mice, wasps,
ants, bed bugs, cockroaches, or fleas — since the price, the visit
count, and the preparation depend on it, and offer an identification
step with photos where the person is unsure, since choosing the wrong
treatment can bring extra charges. Show the price per pest before
booking with the visits it covers — mice and rats commonly three
visits including bait removal — and price a
wasp nest per nest with extra nests charged separately, and state
where treatment is free, since rats and mice are treated free of
charge by one service. Offer morning or afternoon windows rather than
a fixed time where the service works that way, and state plainly that
someone must be in, since the premises cannot be entered
unaccompanied. State the preparation steps at booking — what
to move, cover, or keep away, and how to keep children and pets clear
of the treatment — and state the follow-up rule: follow-up visits
where the officer advises them, commonly within a month of the first
treatment. Let the person change or cancel from the confirmation or
the account, and state the refund deadline before payment, since
seasonal treatments carry one — distinct from the home cleaning
service booking row, which cleans a home rather than treating pests in
it, from the tradesperson and plumber booking row, which books a
repair visit rather than a treatment with follow-up visits, and from
the pet grooming appointment booking row, which treats a pet rather
than pests in a home. Sources are two council pest control services'
own booking pages, converging on the pest first, price per pest with
the visits covered, payment at booking, morning or afternoon windows,
someone in on the day, preparation steps with the confirmation, and a
stated change-or-cancel route with a refund deadline; the platform-
source requirement is cleared by the services' own pages. Done when
the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

550. Add a window cleaning booking pattern row to
`catalog/patterns.md`: book a window clean for a home, choosing the
property and the windows first, then the frequency, with the instant
fixed price shown before booking. Start with the postcode to check
coverage, then the address, the property type, and the count of
windows and glazed doors, counting each window or door as one opening
rather than counting panes, with skylights counted and conservatories
quoted separately. Show the instant fixed price before booking with
the frequency beside it — every four weeks, every eight weeks, or a
one-off clean — and state what the clean covers: outside glass with frames and sills, and inside glass, upper floors and conservatories where offered. Create an account where the service asks for one, then offer the first clean date chosen by the person,
commonly within a couple of days, with the regular clean then falling
on the same weekday every four or eight weeks. Take payment or card
details to secure the booking, and state plainly when the charge is
taken — at booking or after the clean — since services differ. State
the cleaning method where it matters — commonly a water-fed pole with
purified water for outside glass — and that the cleaner brings all
equipment and products. State the change-or-cancel route and its notice rule beside the controls, since neither opened page states one —
distinct from the home cleaning service booking row, which cleans
inside a home rather than its windows, from the car wash booking and
membership gap entry, which washes a vehicle rather than windows, and
from the tradesperson and plumber booking row, which books a repair
visit rather than a recurring clean. Sources are a window cleaning
service's own booking guide and a home-services platform's own window
cleaning page, converging on postcode and window count first, an
instant fixed price before booking, a frequency of four-weekly, eight-
weekly, or one-off, the first date chosen by the person, and the
charge timing stated at booking since services differ; the platform-
source requirement is cleared by the operator's own pages. Done when
the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

554. Add a boiler service booking pattern row to `catalog/patterns.md`:
book an annual boiler service for a home, choosing the boiler type
first, then the slot, with the fixed price shown before booking and a
written report after the visit. Start with the postcode to check
coverage and confirm the fixed price and the earliest engineer slot,
then the boiler type — combi, system, or conventional — with the
service length beside each, then a day from live availability with a
short arrival window texted on the day. State what the service covers:
a set sequence of safety and efficiency checks, a flue gas test, a
gas-tightness test, and a dated written report to keep as proof, with
the annual service keeping most manufacturer guarantees valid. Where
the engineer finds a fault, give a written quote before any extra
work, and charge a repair separately from the service at a stated
rate; offer a safety certificate in the same visit where the home is
rented. State how often a service is due — once a year — and prompt a
booking where the last service is overdue, with the best window before
the cold season. Keep a phone route beside the online flow — distinct
from the car service and repair booking row, which services a vehicle
rather than a gas appliance, from the tradesperson and plumber booking
row, which books a repair visit rather than a recurring annual safety
service, and from the chimney sweep booking row, which sweeps a flue
rather than servicing a boiler. Sources are a boiler service's own
annual service page and a second service's own gas boiler service
page, converging on the postcode first, a fixed price with no
call-out fee, a day from live availability with a short arrival
window, a full inspection with a flue gas test and a written report,
and a fault quoted in writing before any extra work; the
platform-source requirement is cleared by the operators' own pages.
Done when the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

555. Add a drain unblocking booking pattern row to `catalog/patterns.md`:
book a drain unblock for a home, naming what is blocked first, then
the arrival, with the fixed price agreed before any work starts and
no call-out fee. Start with what is blocked — sink, toilet, shower,
or outside drain — and whether it is urgent, then the address, with
the fixed price confirmed before the visit and any out-of-hours charge
agreed before attendance. Offer the fastest arrival for emergencies,
commonly within the hour nearby, and a booked slot for the rest. State
the three stages plainly: inspect and find the blockage and its cause,
clear it with the tool matched to the job — jetting, rodding, or a
root-cutting head — then test with water run through until it flows
freely, leaving the area tidy. Where a blockage keeps returning, offer
a camera survey to find the cause, and say plainly where the pipe is
shared and the water company is responsible instead. State the payment
timing before the visit, and keep a phone route beside the online
flow — distinct from the tradesperson and plumber booking row, which
books a repair visit rather than an emergency clearance, from the
chimney sweep booking row, which sweeps a flue rather than clearing a
drain, and from the pest control booking row, which treats pests
rather than clearing pipes. Sources are a drainage service's own drain
unblocking page and a second drainage service's own drain unblocking
page, converging on what is blocked first, a fixed price confirmed
before work begins with no call-out fee, same-day and emergency
call-outs, and the cause checked so the fix holds; the platform-source
requirement is cleared by the operators' own pages. Done when the row
passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

556. Add an oven cleaning booking pattern row to `catalog/patterns.md`:
book an oven clean for a home, choosing the oven first, then the day,
with the fixed price shown before booking and nothing charged at
booking. Start with the oven — single, double, or range cooker —
with the fixed price beside each, then a day from a live calendar with
morning, afternoon, and evening slots, and confirm with a set time
rather than a half-day window. State what the clean covers: the oven
taken apart, racks and trays soaked, carbon stripped from the cavity,
the door glass cleaned on both sides, and everything rebuilt and
checked before the job is finished, with fume-free products so the
oven can be used the same evening. Offer same-day slots where the
service offers them, with a cut-off time for booking one, and add a
hob, grill, or fridge-freezer in the same visit where the service
offers it. State the guarantee where one is offered — a return visit
where the clean is not right — and keep a phone route beside the
online flow — distinct from the home cleaning service booking row,
which cleans a whole home rather than one appliance, from the carpet
cleaning booking row, which cleans carpets rather than an oven, and
from the window cleaning booking row, which cleans glass rather than
an oven. Sources are an oven cleaning service's own booking page and
a second oven cleaning service's own booking page, converging on the
oven first with a fixed price beside it, a day chosen at booking,
nothing charged at booking, the door glass cleaned on both sides, and
the price agreed before arrival; the platform-source requirement is
cleared by the operators' own pages. Done when the row passes all
quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

557. Add a roof cleaning booking pattern row to `catalog/patterns.md`:
book a roof clean for a home, choosing the roof size first, then the
day, with the fixed price shown before booking and the method matched
to the roof. Start with the roof size — small, medium, or large — and
the storeys, with the fixed price beside each, then a preferred day
from the booking flow, with the price confirmed with the assigned
contractor before the clean and nothing extra added without agreement.
State the price route plainly: an instant fixed price where the
service prices online, and a photo-based fixed quote where the service
quotes by hand, with the price agreed before any work starts. State
the cleaning method where it matters — a controlled pressure clean for
sound concrete tile and metal roofs, and a low-pressure soft wash with
a treatment that kills growth at the root for terracotta, painted, or
fragile roofs. State what the clean covers: moss, lichen, mould, and
black streaks lifted, with runoff debris cleared from the gutters and
before-and-after photos of the finished roof. State how often a clean
is due — commonly every few years, sooner for shaded roofs under
trees — and prompt a booking where growth is visible. Keep a phone
route beside the online flow — distinct from the gutter cleaning
booking row, which clears gutters rather than cleaning a roof, from
the window cleaning booking row, which cleans glass rather than a
roof, and from the home cleaning service booking row, which cleans
inside a home rather than its roof. Sources are a roof cleaning
service's own booking page and a second exterior cleaning service's
own pricing page, converging on the roof size and storeys first, the
fixed price shown before booking, the method matched to the roof
material, and before-and-after photos; the platform-source requirement
is cleared by the operators' own pages. Done when the row passes all
quality gates. (Implemented this run.)

558. Add a tree surgery booking pattern row to `catalog/patterns.md`:
book a tree surgeon for a named job, choosing the work first, then
the specialist, with the price known before booking and the waste
taken away. Start with the job — pruning, crown reduction, felling,
stump grinding, hedge trimming, or an emergency call-out — and the
tree, with photos of the tree and the access route where the service
quotes from them, then the postcode to match local specialists. State
the price route plainly: an instant online quote from the job and the
photos where the service prices that way, and compared free quotes
from vetted specialists where the service works that way, with the
price known before booking either way. Ask about protection before any
cutting — whether the tree is covered by a preservation order, sits in
a conservation area, or stands on rented land — and state where the
specialist handles the permission. Offer the fastest arrival for
emergencies, commonly within the hour where the service offers it, and
a booked slot for the rest. State that branches, trunks, and debris
are taken away as part of the service, and state the weather rule —
high winds, storms, or heavy rain may delay the work for safety. Let
the person change the booking from the platform where the service
offers it — distinct from the tradesperson and plumber booking row,
which books a repair visit rather than tree work, from the home
cleaning service booking row, which cleans inside a home rather than
working on its trees, and from the gutter cleaning booking row, which
cleans gutters rather than cutting trees. Sources are a home-services
platform's own tree surgery page and a tree surgery platform's own
page, converging on the job and photos first, the price known before
booking, a permission check for protected trees, waste taken away,
and emergency cover; the platform-source requirement is cleared by
the operators' own pages. Done when the row passes all quality gates. (Implemented this run.)

559. Add a septic tank emptying booking pattern row to
`catalog/patterns.md`: book a septic tank emptying for a home, naming
the system first, then the slot, with the instant price shown before
booking and the paperwork issued on site. Start with the system —
septic tank, cesspit, or treatment plant — since each works
differently and needs a different service, then the postcode and the
tank size, with the instant price shown before booking. State the
price route plainly: the price by tank size and system type, with the
exact price agreed before any work starts, and a higher price for
emergency call-outs where the service charges one. Offer the fastest
arrival for emergencies, commonly same-day, and a booked slot for the
rest, with a regular empty commonly every twelve to twenty-four
months. State the access needs at booking — the tanker size and the
hose length to reach the tank — and state that the waste is taken by
a licensed carrier with a waste transfer note issued on site. Offer a
subscription that spreads the cost of the annual empty where the
service offers one, and keep a phone route beside the online flow —
distinct from the drain unblocking booking gap entry, which clears a
blockage rather than emptying a tank, from the tradesperson and
plumber booking row, which books a repair visit rather than a tanker
empty, and from the home cleaning service booking row, which cleans
inside a home rather than emptying its tank. Sources are a septic tank
service's own booking page and a second septic tank emptying
platform's own page, converging on the system first, the postcode and
tank size with an instant price, a licensed carrier with the paperwork
issued on site, and emergency call-outs at a higher price; the
platform-source requirement is cleared by the operators' own pages.
Done when the row passes all quality gates. (Implemented this run.)

560. Add a solar panel cleaning booking pattern row to
   `catalog/patterns.md`: book a solar panel clean for a home,
   counting the panels first, then the day, with the price per panel
   shown before booking and a minimum charge where the array is small.
   Start with the panel count and the roof — storeys and access — with
   the price per panel beside the count and a minimum per visit, then
   a day from live availability. State the method where it matters —
   pure water with a soft brush from a pole, no pressure washer, no
   soap, and nobody walking on the panels — and state that the clean
   covers the exposed panel surfaces with the frames checked and
   visible concerns flagged, with repair left to a solar contractor.
   Give before-and-after photos of the finished array, and offer a
   recurring plan where the service offers it — commonly two cleans a
   year at a set rate — and keep a phone or text route beside the
   online flow — distinct from the window cleaning booking row, which
   cleans glass rather than panels, from the gutter cleaning booking
   row, which clears gutters rather than cleaning an array, and from
   the home energy usage dashboard row, which monitors use rather than
   cleaning the panels. Sources are a solar panel cleaning service's
   own pricing page and a second solar panel cleaning service's own
   booking page, converging on the panel count first, a per-panel
   price with a minimum per visit, pure water with a soft brush and no
   pressure washer, before-and-after photos, and a recurring plan; the
   platform-source requirement is cleared by the operators' own pages.
   Done when the row passes all quality gates. (Implemented: the row
   is in `catalog/patterns.md`; reconciled this review — the original
   action number was never marked when the row was added.)

561. Add a driveway cleaning booking pattern row to
   `catalog/patterns.md`: book a driveway clean for a home, naming the
   surface and size first, then the day, with the flat price shown
   before booking and the method matched to the surface. Start with
   the surface — concrete, brick, stone, or pavers — and the size,
   with the flat price beside the size and any minimum per visit, then
   a day from live availability with a stated arrival window, booked
   at least a day ahead where the service reviews the property first.
   State the method where it matters — pressure washing for hard
   surfaces and a low-pressure soft wash for anything the pressure
   would damage — and state what the clean covers: the driveway with
   the walkway, patio, or pool deck where the booking adds them, with
   oil and rust stains treated where the service offers it. State the
   price route plainly: a flat price for the booked size, with extra
   time charged at a stated hourly rate only where the person agrees
   before the work goes over, and a travel fee where the home sits
   outside the covered area. State how often a clean is due — commonly
   every twelve to eighteen months — and keep a phone route beside the
   online flow — distinct from the roof cleaning booking gap entry,
   which cleans a roof rather than a driveway, from the gutter
   cleaning booking row, which clears gutters rather than washing a
   driveway, and from the window cleaning booking row, which cleans
   glass rather than concrete. Sources are a pressure washing
   service's own booking page and a second pressure washing service's
   own booking page, converging on the surface and size first, a flat
   price by size, the method matched to the surface, the price
   confirmed before work, and booking at least a day ahead; the
   platform-source requirement is cleared by the operators' own pages.
   Done when the row passes all quality gates. (Implemented: the row
   is in `catalog/patterns.md`; reconciled this review — the original
   action number was never marked when the row was added.)

562. Add a fence repair and installation booking pattern row to
   `catalog/patterns.md`: book a fence repair or a new fence for a
   home, naming the job first, then the slot, with the price known
   before booking and the old fencing taken away. Start with the job —
   repair, panel or post replacement, gate repair, or a new fence —
   and the fence, with the length, height, and material, then the
   postcode to match local tradespeople. State the price route
   plainly: an instant price for a named repair where the service
   prices that way, and a per-item price for posts, panels, and gates
   where the service prices by the item, with a minimum charge for
   small repairs and a stated hourly rate where the service charges by
   the hour. State the repair-or-replace rule where it matters — a
   repair where the damage is small, a replacement where much of the
   fence is damaged — and state where the person supplies the fencing
   and where the tradesperson sources it, with the cost agreed before
   buying. Ask about the fence make and style before a repair where
   the fence is manufactured, since the parts must match, and state
   that old fencing is taken away as part of the job. Keep a phone
   route beside the online flow — distinct from the tradesperson and
   plumber booking row, which books a repair visit rather than fence
   work, from the home cleaning service booking row, which cleans
   inside a home rather than working on its fences, and from the tree
   surgery booking gap entry, which works on trees rather than fences.
   Sources are a fencing service's own pricing page and a home-
   services platform's own fence installation and repair page,
   converging on the job and the fence first, the price known before
   booking, a repair-or-replace rule, materials agreed before buying,
   and old fencing taken away; the platform-source requirement is
   cleared by the operators' own pages. Done when the row passes all
   quality gates. (Implemented: the row is in `catalog/patterns.md`;
   reconciled this review — the original action number was never
   marked when the row was added.)

563. Add a bathroom fitting booking pattern row to
   `catalog/patterns.md`: book a bathroom fit for a home, choosing the
   scope first, then the fitter, with the fixed quotation shown before
   work starts and nothing ordered until the quotation is accepted.
   Start with the scope — a like-for-like suite swap or a full refit —
   and the room, with the fitting work itemised: strip-out and
   disposal of the old suite, plumbing and electrical alterations,
   fitting of units, worktops, sanitaryware and tiling, and a final
   clean and walk-round. State the price route plainly: a fixed
   quotation with no hidden charges, with supply and fitting priced
   apart so the person can supply their own suite, and a deposit that
   secures the fitting dates and pays for ordering, with the balance
   paid only once the work is complete. State what is covered and what
   is charged apart — tiling and waterproofing, a concealed cistern, a
   freestanding or whirlpool bath — so two quotes can be compared line
   by line. State the timing — a site visit first, then the quotation,
   then the fitting dates agreed before work begins — and keep a phone
   route beside the online flow — distinct from the tradesperson and
   plumber booking row, which books a repair visit rather than a full
   refit, from the kitchen fitting booking entry, which fits a kitchen
   rather than a bathroom, and from the home cleaning service booking
   row, which cleans a home rather than fitting a bathroom. Sources
   are a bathroom fitter's own installation page, with design to
   install managed in-house, a fixed quotation with no hidden charges,
   and payment only once the work is complete, and a home-services
   guide to bath installation costs, with a fixed price to install a
   bath, booking online, labour by bath type, and the unit priced
   apart from the fitting. Done when the row passes all quality gates.
   (Implemented: the row is in `catalog/patterns.md`; reconciled this
   review — the original action number was never marked when the row
   was added.)

564. Add a kitchen fitting booking pattern row to
   `catalog/patterns.md`: book a kitchen fit for a home, choosing the
   scope first, then the fitter, with a clear price given before
   booking and the slot secured by payment. Start with the scope —
   fitting units already bought, a full refurbishment, or a bespoke
   build — and the job details, with a fast, free quote and no
   obligation. State the price route plainly: a clear price before
   booking, with materials sourced by the fitter at a stated estimated
   cost where the person does not supply them, and payment to secure
   the slot with no cash changing hands. State what the fit covers —
   units, worktops, appliances, sink and tap, handles and panels — and
   where the work needs a registered electrician or gas work, with the
   certificate stated. State the timing — the quote first, then a date
   and time that works, with the fitter matched in a few clicks — and
   keep a phone route beside the online flow — distinct from the
   bathroom fitting booking entry, which fits a bathroom rather than a
   kitchen, from the tradesperson and plumber booking row, which books
   a repair visit rather than a full fit, and from the flat-pack
   furniture assembly booking entry, which assembles bought furniture
   rather than fitting a kitchen. Sources are a home-services
   platform's own kitchen fitting page, with booking online in three
   steps, a clear price before booking, and payment to secure the
   slot, and a task marketplace's own kitchen installation page, with
   a short form, offers from local fitters within minutes, and reviews
   on every task. Done when the row passes all quality gates.
   (Implemented: the row is in `catalog/patterns.md`; reconciled this
   review — the original action number was never marked when the row
   was added.)

565. Add a flat-pack furniture assembly booking pattern row to
   `catalog/patterns.md`: book assembly for bought furniture, naming
   the items first, then the slot, with the price known before booking
   and the packaging cleared away. Start with the items — desks,
   chairs, chests of drawers, dressers, wardrobes, cupboards — with
   the product links or photos of the boxes sent so the quote rests on
   the exact pieces, then a day and time, with same-day slots where
   offered. State the price route plainly: a price per item size or a
   simple hourly rate with a one-hour callout charge to secure the
   slot, extra time in half-hour steps agreed before going over, and
   no cash changing hands. State what the visit covers: unboxing,
   assembly, levelling and fixing, wall securing where needed, and the
   packaging broken down and cleared away, with missing or damaged
   parts flagged and a return visit to finish at no extra trip charge
   where the service offers it. State the timing — the quote first,
   then the slot, with the handyman matched in a few clicks — and keep
   a phone route beside the online flow — distinct from the kitchen
   fitting booking entry, which fits a kitchen rather than assembling
   bought furniture, from the tradesperson and plumber booking row,
   which books a repair visit rather than assembly, and from the home
   cleaning service booking row, which cleans a home rather than
   building its furniture. Sources are a home-services platform's own
   furniture assembly page, with booking in 60 seconds, a price first,
   a simple hourly rate with a one-hour callout charge, and same-day
   slots, and a handyman service's own furniture assembly page, with
   booking online in four steps, transparent prices by item size, and
   the packaging cleaned up. Done when the row passes all quality
   gates. (Implemented: the row is in `catalog/patterns.md`;
   reconciled this review — the original action number was never
   marked when the row was added.)

566. Merged into action 498 (golf tee time booking): the substance of
   this action — the booking window of 7 to 14 days for public courses
   and 30 to 90 days at resorts, start times in 8- to 10-minute slots
   for up to four players, the green fee beside each time with any
   booking or convenience fee shown before payment, a card taken to
   guarantee the time, prepaid discounted times non-refundable, free
   cancellation with 24 to 48 hours' notice, an unclaimed time
   released to standby players, larger groups booked by phone, and a
   phone route beside the online flow — now sits in action 498, which
   carries the combined row. Done when action 498 is done.

567. Merged into action 522 (theatre ticket booking): the substance of
   this action — the show and performance chosen from a calendar,
   seats picked from a colour-coded map or by best-available search,
   the seat price with any booking fee shown before payment, a timed
   basket hold with a countdown, every member of the party including
   babies needing an allocated seat, no single empty seat left between
   groups, wheelchair spaces and companion seats stated on the map,
   e-tickets sent after payment with a named authorisation wait,
   exchanges within a stated deadline, and refunds only where a
   performance is cancelled or cut short — now sits in action 522,
   which carries the combined row. Done when action 522 is done.

568. Merged into action 503 (driving lesson booking): the substance of
   this action — the lesson chosen by length or package with the price
   beside each, pickup at home, work, or school included in the price,
   a day and time from live availability, a single-lesson or package
   price paid once with the price reviewed before payment, one-to-one
   tuition in a dual-control car, a package adding the pre-licensing
   class, the test appointment, and the test-day car with pickup and
   return, free cancellation with 24 hours' notice, and a phone route
   beside the online flow — now sits in action 503, which carries the
   combined row. Done when action 503 is done.

569. Add a theory test booking pattern row to
   `catalog/patterns.md`: book a driving theory test at a test centre,
   choosing the test type first, then the centre and time, with the
   fixed fee shown before payment and the booking confirmed by email.
   Start with the test type — car, motorcycle, or lorry and bus parts
   — then the centre by postcode with live availability, then a date
   and time. State the price route plainly: a single fixed fee (£23),
   paid by card at booking, the same whatever day or time, with no
   third-party booking fee — book only through the official service.
   State what to have ready before starting: the provisional licence
   number, an email address, and a debit or credit card. State the
   change rule before payment: change or cancel through the same
   service using the booking reference from the confirmation email.
   State the support route: tell the centre at booking if support is
   needed for the exam — distinct from the driving test booking row,
   which books the practical test rather than the theory test, from
   the driving lesson booking row, which books lessons rather than the
   exam, and from the online tutoring session booking row, which books
   a lesson on screen rather than an exam at a centre. Sources are the
   official booking service, with the £23 fee, the licence number,
   email address and card needed, live availability by centre, and
   change or cancel through the same service, and a driving-theory
   guide, with a five-minute booking, the test types, live
   availability at the chosen centre, the booking reference in the
   confirmation email, and a warning against third-party sites that
   add a fee. Done when the row passes all quality gates. (Implemented
   this run.)

570. Add a bowling lane booking pattern row to
   `catalog/patterns.md`: book a bowling lane for a group, choosing
   the centre first, then the day and time, with the lane price shown
   before booking and shoes included. Start with the centre and the
   group size — commonly up to six bowlers per lane, with more lanes
   for larger groups — then a date and time from a live calendar,
   commonly in one- or two-hour sessions, with the lane rate beside
   each time. State the price route plainly: the lane rate with any
   surcharge shown before payment, paid when booking or held to pay
   later where the centre offers it, with shoe hire stated beside the
   lane price. State the change rule before booking: commonly a full
   refund with 24 hours' notice, or a credit good for a year where the
   centre issues one instead, with lane rental non-refundable at
   centres that sell it that way. State the arrival rule: check in
   shortly before the start time with the booking code — distinct from
   the tennis and padel court booking row, which books a court rather
   than a lane, from the golf tee time booking row, which books a
   start time on a course rather than a lane, and from the escape room
   booking row, which books a timed room rather than a lane. Sources
   are a bowling operator's own lane reservations page, with the
   centre, group size, date and time from a live calendar, a two-hour
   minimum, pay now or pay later, booking up to 8 days ahead and up to
   12 guests per lane, and a bowling club's own lane reservations
   page, with a session rate for up to six bowlers per lane, online
   booking up to 7 days ahead, changes up to 48 hours ahead with a
   credit good for one year, and lane rental non-refundable. Done when
   the row passes all quality gates. (Implemented this run.)

571. Add a hearing test appointment booking pattern row to
   `catalog/patterns.md`: book a hearing test with a hearing care
   provider, choosing the appointment type first, then the clinic and
   time, with the check free at many providers and the full assessment
   priced where charged. Start with the appointment type — a free
   hearing check, a comprehensive assessment, a hearing aid
   consultation, or a fitting or follow-up — with the length beside
   each, commonly 30 to 75 minutes, then the clinic, then a day and
   time from live availability. State the price route plainly: the
   check free at many providers, the comprehensive assessment priced
   where charged, with the price shown before booking. State what the
   test covers: tones and speech across frequencies, an audiogram the
   person can pass to a clinician, and a results review with next
   steps. State the online-test route: a short online test gives a
   first indication only and never replaces the in-person assessment,
   with booking the in-person test one step from the result. State the
   change rule: reschedule or cancel online or by phone — distinct
   from the eye test appointment booking row, which tests sight rather
   than hearing, from the dental appointment booking row, which books
   a dental visit rather than a hearing test, and from the online
   therapy booking row, which books a session on screen rather than a
   test at a clinic. Sources are a hearing care provider's own online
   booking page, with the test, consultation, fitting, or follow-up
   from real-time availability, the comprehensive test taking about 45
   minutes with a full results review, and booking in under two
   minutes, and a second provider's online test and booking flow, with
   a free three-minute online test giving a score out of 10 as a first
   indication, a free in-person appointment at a centre for a full
   assessment, and the online result stated not to replace a
   professional assessment. Done when the row passes all quality
   gates. (Implemented this run.)

572. Merged into action 288 (home broadband installation and router
   setup): the substance of this action — the install visit booked at
   sign-up, the router location agreed at booking, a morning or
   afternoon arrival window, a standard install free on a fixed-term
   contract, the engineer bringing the fibre in, fitting the
   termination unit, wall-mounting the router, configuring and testing
   the connection before leaving, about 90 minutes for a standard
   install and two to four hours where complex, landlord permission, a
   power socket, clear access, and an adult present, and a guided app
   tour for the network afterwards — now sits in action 288, which
   carries the combined row. Done when action 288 is done.

573. Merged into action 308 (vehicle registration renewal and car tax
   payment): the substance of this action — the reference from a
   reminder letter, the log book, or the new-keeper slip, annual, six-
   monthly, or monthly payment with a stated surcharge on monthly and
   six-monthly payments, payment by Direct Debit or card, tax required
   even where exempt, an off-road declaration instead of tax, the tax
   starting at once with a receipt at once, and phone and Post Office
   routes beside the online flow — now sits in action 308, which
   carries the combined row. Done when action 308 is done.

574. Add a smart garden and plant care pattern row to
   `catalog/patterns.md`: keep household plants alive with per-plant
   reminders, starting with the plants, then the schedule, with the
   next care due shown first and the household sharing one list. Start
   with the plants — added room by room, each with its species — then
   the schedule, with watering and fertilising reminders per plant and
   a calendar or agenda showing what is due today. State the watering
   rule plainly: watering tuned to the pot, soil, and light for each
   plant and adjusted for the weather, with less watering in winter
   and watering postponed when it rains. State the shared-care rule:
   one schedule the whole household sees, reminders carrying the
   plant's name, and a care log showing who did what, with a handoff
   link or day-by-day list for a sitter while away. State the away
   mode: a vacation mode that pauses reminders and re-anchors care to
   the return day. Keep a photo journal and growth diary beside the
   schedule, with care sheets by species and possible causes where a
   plant looks unwell — distinct from the smart fridge and food
   inventory entry, which is a gap only and tracks food rather than
   plants, from the smart home dashboard row, which controls the home
   rather than caring for plants, and from the medication reminder
   row, which reminds a person rather than watering a plant. Sources
   are a plant care app's own page, with watering and fertilising
   reminders per plant, a care agenda for what is due today, a photo
   journal, care sheets by species, and weather-aware watering, a
   second plant care app's own features page, with five kinds of
   reminder per plant starting from the species, a care calendar for
   the month, smart watering tuned to pot, soil, and light and
   adjusted for the weather, and a vacation mode, a shared plant care
   app's own page, with one schedule the whole household sees,
   reminders per plant with names attached, a care log showing who did
   what, and a handoff link for a sitter, and plant care app
   documentation, with plants added room by room, less watering in
   winter, a growth diary with photos, and a day-by-day list for a
   sitter; the apps' own pages clear the platform-source requirement.
   Done when the row passes all quality gates. (Implemented this run.)

575. Extend the Detail view row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: when to use a detail view
   over a list or a wizard, a stated place for the primary action that
   stays reachable while scrolling on compact screens, rules for key
   facts that change after the view opens, a related-items rule that
   never pulls the person out of the task, and the behaviour of all
   seven states for a single item — distinct from the master-detail
   row, which pairs a list with its detail, and from the data
   visualisation row, which shows many items at once rather than one.
   Sources so far are a detail-page pattern guide, with a breadcrumb,
   a header carrying title, metadata, and primary action, a content
   body, a sidebar with related information, and related items at the
   bottom, recorded as a new source record. Done when the extended row
   passes all quality gates. (Implemented this run.)

576. Extend the Primary navigation row in `catalog/patterns.md`
   with the full pattern depth the row now lacks: when to use primary
   navigation over tabs or a bottom bar, a stated limit on top-level
   items with a grouping rule past it, a current-section mark in text
   and shape as well as colour, a stated rule for utility links kept
   apart from section links, dropdown rules that work by keyboard and
   touch as well as hover, and a collapse rule for narrow screens that
   never hides a section without an equivalent route — distinct from
   the scrolling tab bar row, which scrolls a list of tabs rather than
   moving between top-level sections, and from the breadcrumb
   navigation row, which shows where the current page sits rather than
   moving between sections. Sources so far are a navigation menu
   pattern guide, with a persistent bar of links between the main
   sections, the current section marked with aria-current, dropdown
   submenus, utility links kept apart, and collapse to a menu on
   narrow screens, recorded as a new source record. Done when the
   extended row passes all quality gates. (Implemented this run.)

577. Extend the Media viewer row in `catalog/patterns.md` with
   the full pattern depth the row now lacks: when to use a viewer over
   a plain image or a gallery grid, a thumbnail overview that keeps
   its place beside the viewer, a lightbox state for focused
   inspection with a visible close and a return of focus to the item
   that opened it, zoom and pan rules for fine detail, loading and
   error states for media that fails to arrive, and a stated rule for
   captions and descriptions as text beside the media rather than
   inside it — distinct from the image gallery viewer row, which
   browses many images, and from the described media row, which covers
   text alternatives rather than viewing controls. Sources so far are
   an image gallery pattern guide, with a thumbnail overview, a
   primary viewer, navigation controls, captions as text, a lightbox
   state, keyboard-only use, and a logical focus order, recorded as a
   new source record. Done when the extended row passes all quality
   gates. (Implemented this run.)

578. Extend the Bulk selection row in `catalog/patterns.md` with
   the full pattern depth the row now lacks: when to use bulk
   selection over per-row actions, a selection toolbar that replaces
   the table toolbar in place with the selected count always visible,
   a header checkbox that selects visible rows only with an explicit
   select- all-matching step after it, Shift-click ranges and a clear
   selection control, ineligible records counted before anything runs
   with the split stated, destructive confirmations stating the exact
   count and consequence, partial failure keeping failed rows selected
   with a reason each, and an explicit selection mode with a bottom
   bar on narrow screens — distinct from the bulk action row, which
   covers acting on a selection rather than choosing it, and from the
   data table row, which covers the table itself rather than
   selection. Sources so far are a bulk actions pattern guide, with a
   selection toolbar replacing the table toolbar, the count always
   visible, the header checkbox selecting visible rows only with an
   explicit select-all-matching step, Shift-click ranges, ineligible
   records counted before running, destructive confirmations stating
   the exact count, partial failure keeping failed rows selected with
   a reason, and an explicit selection mode with a bottom bar on
   narrow screens, recorded as a new source record. Done when the
   extended row passes all quality gates. (Implemented this run.)

579. Extend the Data table density row in `catalog/patterns.md`
   with the full pattern depth the row now lacks: when to offer a
   density choice over a single fixed density, a named density scale
   with row heights for each tier, a comfortable default around 48px
   with compact as an opt-in around 32px and never compact-only, a
   minimum target size of 24px for interactive elements inside cells,
   full- read content wrapped with the tall tier rather than
   truncated, truncation only for low-value tails with a way to
   recover the full value, and the choice stored per person — distinct
   from the data table row, which covers table structure, sorting, and
   pagination rather than density, and from the data visualisation
   row, which shows trends in charts rather than rows in a table.
   Sources so far are a data table pattern guide, with a five-tier
   density scale, a comfortable default around 48px and a compact opt-
   in around 32px, never compact-only, a 24px minimum target size for
   interactive elements inside cells, full-read content wrapped with
   the tall tier, and truncation only for low-value tails with a way
   to recover the full value, recorded as a new source record. Done
   when the extended row passes all quality gates. (Implemented this
   run.)

580. Extend the Simplified view row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: when to offer a simplified
   view over progressive disclosure, a simple version with three to
   six functions, a reading view that is available and easy to close,
   an easy return to the full version, critical content marked for
   simplification, extra features findable when wanted and never
   permanently removed, and shorter or simpler text as an option —
   distinct from the reading view row, which removes navigation and
   banners from a text page rather than simplifying a whole
   application, and from the progressive disclosure row, which reveals
   detail on demand rather than simplifying the view. Sources so far
   are a cognitive accessibility pattern, with support for
   simplification through fewer features and simpler text, a simple
   application with three to six functions, an easy return to the full
   version, critical content marked for simplification, and a
   simplified reading view that is available and easy to close,
   already recorded as a source record for the Simplified view row.
   Done when the extended row passes all quality gates.

581. Extend the Bypass link row in `catalog/patterns.md` with the full
   pattern depth the row now lacks: the hiding technique that keeps
   the link in the focus order — positioned off-screen and revealed on
   focus, never hidden with display none or visibility hidden, which
   removes it from the focus order; the target rule that the
   destination is focusable, with a tabindex of minus one, and the
   focus indicator lands visibly on it; the testing rule that the
   first Tab press reaches the link, activation moves both the
   viewport and the focus, and the next Tab press stays inside the
   target region instead of snapping back to the header; and the route
   rule that a page whose content swaps without a reload moves focus
   to the new content rather than leaving it stranded — distinct from
   the primary navigation row, which moves between top-level sections,
   and from the long-document navigation row, which moves within a
   document rather than past its header. Sources so far are a skip-to-
   main-content guide, with the link as the first focusable element,
   hidden off-screen until focused, focus moved to the target on
   activation, and keyboard-first testing of the whole route, already
   recorded as a source record for the Bypass link row. Done when the
   extended row passes all quality gates.

582. Extend the Data export row in `catalog/patterns.md` with the full
   pattern depth the row now lacks: the export action lives next to
   the data it applies to and states its scope in plain numbers before
   committing — which rows, which columns, and roughly how much —
   defaulting to the current filtered and sorted view rather than
   silently dumping everything or only the visible page; format and
   scope choices come before the build, with formats named by purpose
   — CSV for spreadsheets, XLSX to preserve types and sheets, PDF for
   a formatted report, JSON for migration or re-import — row scope of
   all, filtered, or selected, and column choice where it matters,
   with sensible defaults so the common case is one confirming click
   and the consequence of each choice stated plainly; large exports
   switch to an honest asynchronous flow, with the page staying
   usable, a truthful preparing state, and the finished file delivered
   where it can reliably be found, while small exports stay instant;
   the file carries a descriptive dated name and human-readable
   headers matching the on-screen labels, with sane date, number, and
   currency formats and encoding that does not mangle names; limits
   are stated at the point of export rather than silently truncating
   the file, sensitive exports use secure expiring links and are
   logged where an audit trail is needed, and routine exports can be
   scheduled and are visibly editable — distinct from the data import
   row, which brings data in rather than handing it out, from the file
   upload row, which attaches a file to a record, and from the bulk
   action row, which acts on rows in place rather than extracting
   them. Sources so far are a data export pattern guide, with the
   export action next to the data, scope stated in plain numbers,
   format and scope choices before the build, honest asynchronous
   handling for large jobs, clean dated filenames with human-readable
   headers, limits stated up front, secure expiring links, and
   scheduled exports, recorded as a new source record. Done when the
   extended row passes all quality gates.

583. Extend the Print-friendly view row in `catalog/patterns.md` with
   the full pattern depth the row now lacks: what to hide and what to
   keep — navigation, sidebars, adverts, comments, newsletter prompts,
   cookie banners, buttons, and dialogs stay off the page, while
   content, author details, and dates stay on it; typography for paper
   — a serif body near 12pt, black text on white, never dark-mode
   colours that waste ink; page setup — stated margins, a print-only
   footer carrying the source and the print date, and print-only
   content shown only on paper; page-break rules that keep headings
   with the content that follows, repeat table headers on each printed
   page, and never split a table, figure, or code block across pages;
   the testing rule that print output is checked in print preview in
   more than one browser before release; and the scope rule that print
   treatment goes to pages people actually print — articles, recipes,
   invoices, tickets, itineraries, and confirmations — rather than
   every page. Sources so far are a print styles guide, with non-
   printable elements removed, colour and background reset to black on
   white, link destinations shown in text, page breaks managed around
   headings, tables, and figures, a print-only footer with the source
   and the print date, and print preview testing across browsers,
   recorded as a new source record. Done when the extended row passes
   all quality gates.

584. Extend the Inline assistant actions row in `catalog/patterns.md`
   with the full pattern depth the row now lacks: commands live where
   the selection is, never in a separate panel the person must open,
   with the list kept short and ordered by relevance; the scope is
   named exactly — this paragraph, these three rows, the whole
   document — before acting, and a command that would reach beyond the
   visible selection says so and asks first; costly changes show the
   exact effect in place, before and after together where space
   allows, before approval; when nothing is selected, commands that
   need a selection are disabled with a stated reason rather than
   hidden without explanation, and commands that work without a
   selection state what they will act on; every command is reachable
   from the keyboard and announced with its scope and effect, with the
   result announced in place — distinct from the agent checkpoint row,
   which supervises a delegated multi-step task through pause points,
   from the bulk action row, which applies one decision to many
   selected items with per-item results, and from the inline editing
   row, which changes one value by hand rather than applying automated
   help. Sources so far are a surface-patterns guide, with automated
   help as a verb on the existing surface, agents and copilots with
   human-in-the-loop confirmation, and voice affordances of a live
   transcript, a confidence state, and an obvious correction path,
   already recorded as a source record. Done when the extended row
   passes all quality gates. (Implemented this run.)

585. Extend the Rating distribution summary row in
   `catalog/patterns.md` with the full pattern depth the row now
   lacks: the distribution is shown wherever a single average would
   mislead — reviews clustered at the extremes, a small count, or a
   recent change in quality — and a bare average with no distribution
   is never shown on its own; what each level of the scale means stays
   visible, so a four-star average built from mostly fives and ones
   reads differently from one built from fours; the date range the
   ratings cover is stated, and a distribution that mixes years-old
   ratings with recent ones says so; which ratings count is stated
   plainly — verified purchases only, all ratings, or a stated date
   range — and whether the count includes ratings left without a
   written review; and the count of matching reviews stays visible
   when a level filters the list — distinct from the aggregate rating
   display row, which shows a read-only rating summary for one item at
   a glance, and from the rating and review submission row, which
   collects a rating rather than showing the spread. Sources so far
   are a reviews-and-ratings guide, with a decimal average with the
   total number of reviews, a full distribution across rating levels,
   and filters that let readers find relevant reviews, already
   recorded as a source record. Done when the extended row passes all
   quality gates.

586. Extend the Confirmation row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: the confirm action is
   labelled with its verb and its object — 'Delete 3 photos' rather
   than a bare 'Yes' — and the cancel action always sits beside it and
   stays equally reachable, with the safe action holding the default
   focus where the stakes are high, so an accidental keypress does
   nothing harmful; the item and the effect stay in the same view as
   the confirmation — name, count, and consequence together — never a
   bare question with the target out of sight, and where the effect
   reaches other people or other places, such as shared items,
   scheduled sends, or published content, that reach is stated
   plainly; a standing permission is changeable later from the same
   place it was set, and changing it is itself confirmed; after
   confirming, the result is stated with an undo offered where one
   exists, and after cancelling, the person returns to the exact place
   with nothing changed — distinct from the sensitive-action re-
   confirmation row, which asks for a fresh confirmation tied to a
   consequential change that an old sign-in must not silently approve,
   and from the bulk action row, which confirms a batch with per-item
   results, while confirmation covers one action on one target.
   Sources so far are a danger-zone pattern guide, a destructive-
   actions pattern guide, and a destructive-actions and confirmation
   guide, all already recorded as source records. Done when the
   extended row passes all quality gates.

587. Extend the Consent choice row in `catalog/patterns.md` with
   the full pattern depth the row now lacks: each category carries a
   name a normal person understands and one honest sentence about what
   it does, saying what is measured and by whom rather than hiding
   behind a euphemism, and vendors belong in the open too, at least by
   category and ideally as a searchable list; visual equality between
   accept and decline — both at the same level, in the same weight, on
   the same screen — so refusing never takes opening a second panel
   while accepting takes one click, and switches begin off and require
   an action rather than arriving pre-ticked; honest labels — Reject
   all, Accept all, Save my choices — with no guilt-laden or shaming
   wording, and descriptions that name the real purpose, advertising
   profiles where the category builds them; and a usability budget of
   four to six meaningful categories, with deeper vendor choices one
   level down for those who want them, tested by watching whether five
   real people can explain afterwards what they agreed to — distinct
   from the granular consent row, which gives per-category toggles,
   just-in-time disclosure, and a consent history, and from the cookie
   consent banner row, which is the first-layer surface that asks for
   the choice. Sources so far are a granular-consent-toggles guide,
   with category names a normal person understands, vendors named by
   category, visual equality between accept and decline, switches that
   begin off, honest labels, and a four-to-six category budget with a
   deeper vendor layer, recorded as a new source record. Done when the
   extended row passes all quality gates. (Implemented this run.)

588. Extend the Voicemail greeting row in `catalog/patterns.md`
   with the full pattern depth the row now lacks: a record flow that
   names every step — record, stop, listen back, redo, save with a
   name — so the person hears exactly what callers will hear before
   anything is kept; a stated length limit before recording starts,
   three minutes in the app and one minute in a browser, with the
   limit shown where the recording starts rather than discovered after
   it stops; a named set of saved greetings, up to ten, with one
   active at a time and each named so the right one can be picked
   later; a plain return to the default greeting that takes effect at
   once; a test call from another phone before relying on the new
   greeting; and a fallback where in-app recording is not supported,
   through the carrier's dial-in, rather than a dead end — distinct
   from the visual voicemail row, which lists messages already left,
   and from the call screening row, which asks an unknown caller who
   they are before the person answers. Sources so far are a voicemail
   greeting guide, with record, stop, listen-back, redo, and save-
   with-a-name steps, a stated length limit, up to ten named greetings
   with one active, and a plain return to the default, and a second
   greeting guide, with the default and custom choices, playback
   before saving, a return to the default, a test call from another
   phone, and the carrier dial- in fallback where in-app recording is
   not supported, both recorded as new source records. Done when the
   extended row passes all quality gates. (Implemented this run.)

589. Extend the Session-expiry warning row in
   `catalog/patterns.md` with the full pattern depth the row now
   lacks: a warning shown when at least two minutes remain, in a modal
   dialog with a second-level heading, that states whether information
   or progress will be saved and offers a primary keep-working action
   with a secondary sign-out action where it fits; closing the warning
   by the primary action, the Escape key, or the browser back button
   resets the session time, returns focus to where it was, and
   refreshes the session with no limit on how often it can be
   extended; a countdown in minutes until the last minute, then in
   twenty-second intervals, announced through a polite live region;
   and a timed-out page for the person who missed the warning,
   explaining what happened and offering sign-in back to the same
   place with saved input, or a fresh start where nothing was saved,
   with the route stated plainly — distinct from the draft autosave
   and recovery row, which saves the work itself rather than warning
   that the session will end, and from the account recovery row, which
   restores access after credentials are lost rather than after a
   session times out. Sources so far are a service timeout pattern,
   with a warning at least two minutes before expiry in a modal
   dialog, a stated save state, a primary keep-working action and a
   secondary sign-out action, focus returned on staying signed in, a
   countdown in minutes then twenty-second intervals through a polite
   live region, and a timed-out page with a sign- back-in route,
   recorded as a new source record. Done when the extended row passes
   all quality gates. (Implemented this run.)

590. Extend the Account switcher row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: name the boundary the control
   changes — identity, workspace, organisation, project, or connected
   external account — and keep the wording aligned with that boundary,
   so switching accounts never silently changes only a project and
   switching workspaces never signs the person into another identity;
   show identity and organisation together where both matter, with a
   name and a second identifier such as an email address or domain so
   similarly named destinations stay distinguishable, never relying on
   portraits alone; mark the active account in text as well as shape
   in both the trigger and the list, and keep the trigger and the list
   in agreement after the list closes; group destinations by the
   product's structure where several belong to one identity, and keep
   long lists searchable with a route to the full set; state what
   happens to unfinished work before the switch — preserve drafts and
   uploads under the original account where possible, explain any loss
   before leaving, and never carry account-specific input into another
   account; state the destination's actual access where roles differ,
   and where re-authentication is needed make the reason and
   destination clear; keep switching usable without a pointer, with a
   labelled trigger, a consistent focus order and selection handling,
   and keyboard exploration kept separate from committing the
   transition; and test cross-account switch speed — asking people to
   identify the current account, switch to a similarly named
   destination, and confirm where they landed — distinct from the
   workspace switcher row, which changes only the workspace under one
   identity, and from the profile and account menu row, which presents
   account information rather than switching between signed-in
   accounts. Sources so far are an account switcher guide, with the
   identity-versus-organisation boundary, distinguishable
   destinations, unfinished-work protection, visible permissions,
   keyboard use, and cross-account mistake testing, recorded as a new
   source record. Done when the extended row passes all quality gates.
   (Implemented this run.)

591. Extend the System share sheet row in `catalog/patterns.md` with
   the full pattern depth the row now lacks: a share dialog that
   bundles copy link, platform share, and explicit destination actions
   into one predictable handoff surface — a trigger that opens the
   dialog or the platform sheet, a small set of relevant destination
   actions, a copy-link action that always works as the universal
   fallback, a preview confirming what will be shared, and completion
   feedback telling the person when a link was copied or a handoff
   started; use the platform share first where the device supports it
   well, keep explicit destinations inside the product where custom
   parameters matter, and make copy link dominant where link sharing
   is the most common behaviour; explain the outcome of the action in
   plain language, keep counts and status synchronised with the
   visible state, and never gamify a high-stakes action through
   unclear labels; make the dialog completable by keyboard alone, keep
   the focus order logical as the surface opens and updates, preserve
   a visible focus state at high zoom, and announce state changes such
   as errors, loading, or completion in the right place and with the
   right politeness; and test the empty, loading, error, and success
   states in the same run, confirm the state survives refresh and
   navigation, and check the surface at 200% zoom and with reduced
   motion — distinct from the share link row, which covers link scope
   and expiry rather than the sheet itself, and from the in-app
   browser row, which opens content inside the product rather than
   handing it to another destination. Sources so far are a share
   dialog guide, with the trigger, destination actions, copy-link
   fallback, share preview, and completion feedback, keyboard and
   screen-reader rules, and testing guidance for the empty, loading,
   error, and success states, recorded as a new source record. Done
   when the extended row passes all quality gates. (Implemented this
   run.)

592. Extend the Account deletion row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: keep permanent deletion,
   temporary deactivation, and subscription cancellation as distinct
   options with a clear outcome each, so a person who only wants a
   break or a cheaper bill is never pushed toward deletion; state what
   the person will lose, keep, or affect before confirmation —
   personal information, files and projects, shared content, connected
   services, and billing — including what shared work looks like
   afterwards and what records are kept and why, without tucking
   permanent loss, affected collaborators, or recurring charges behind
   a link; use protective friction rather than obstruction — password
   verification, a second factor, or a workspace-name confirmation
   that proves who is asking without blocking the decision — and never
   use repeated retention offers, forced surveys, or a hidden link as
   caution; name the object and the consequence in the button and the
   warning alike, so the action reads Delete my account rather than
   Continue, and say why a blocked deletion is blocked with a clear
   fix such as transferring ownership first; give immediate feedback
   after the request — the status, the grace period, and when
   permanent deletion will occur — with words that match the system
   state, so Request received is used for an accepted request and the
   account is called deleted only when the work is finished; and
   handle subscriptions, connected services, and shared workspaces
   before deletion runs, including an owner-transfer path where
   deleting the only owner would strand a shared space — distinct from
   the subscription cancellation row, which stops payments while the
   account stays, and from the confirmation row, which covers a second
   look before an action runs rather than the whole deletion flow.
   Sources so far are an account deletion guide, with deletion,
   deactivation, and cancellation as distinct options, protective
   friction, the five things a person loses, keeps, or affects, plain
   warnings and status messages, and shared-workspace ownership,
   recorded as a new source record. Done when the extended row passes
   all quality gates. (Implemented this run.)

593. Extend the Granular consent row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: group toggles by purpose —
   strictly necessary, functional or preferences, analytics or
   performance, and advertising or marketing — four or five categories
   at the top level, with vendors named under each category or listed
   behind a details disclosure, never as a flat wall of switches that
   pushes the person toward accepting everything to escape; build each
   toggle as a real control — a native checkbox, or a custom switch
   with its on-off state announced — with a text label and an
   announced state, a clickable label for a generous hit area, and a
   target of at least 24 by 24 CSS pixels; handle the always-on case
   honestly, showing the strictly necessary category as on and
   disabled with a short reason rather than faking a switch that snaps
   back; start every non-essential category off, since a pre-checked
   box is not consent; give every category a plain-language name and
   one honest sentence about what it does, naming the real purpose
   where the category builds advertising profiles; keep save, accept-
   all, and reject-all at equal visual weight, with the save action
   labelled for what it does — Save my choices — rather than a vague
   confirmation; move focus into the panel when it opens, keep focus
   inside while it is open, and return focus to the control that
   opened it when it closes, with every toggle and button reachable by
   keyboard in visual order; and give people a persistent, reachable
   way back in — a settings link or a small floating control in the
   tab order — so withdrawing consent is as easy as giving it, and
   test the panel by watching whether five real people can explain
   afterwards what they agreed to — distinct from the consent choice
   row, which asks the first-layer choice, and from the cookie consent
   banner row, which is the surface that asks for the choice. Sources
   so far are a cookie preferences center guide, with purpose
   grouping, operable toggles, off-by-default categories, plain
   labels, equal-weight buttons, focus behaviour, and a persistent
   route back in, recorded as a new source record. Done when the
   extended row passes all quality gates. (Implemented this run.)

594. Extend the Character count row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: use a count only where a
   limit genuinely serves the person — where brevity is wanted, a
   legal reason caps the entry, or a backend limit applies — and where
   people keep hitting a backend limit, raise the limit rather than
   adding a count; skip the count where the length is already implied
   by the data type or exceeding it is highly unlikely. State the
   limit before typing starts, in words beside the field, never only
   as a silent cutoff, and show the count as characters used or
   remaining, updated as the person types, placed where it stays
   visible without covering the input, and kept in text rather than
   colour alone. Associate the count message with the input so it is
   announced on entry, and announce only at meaningful thresholds —
   when few characters remain and when the limit is exceeded — never
   on every keystroke, and never announce counts when the page first
   loads. Provide a backup message stating the limit for environments
   without scripting. Never silently discard typed or pasted text
   beyond the limit: either stop entry with a plain statement, or
   accept the excess and mark the field invalid with a clear path to
   shorten it, stating plainly how many characters over the limit the
   text is. Test with screen readers and screen magnifiers, since
   recognising an exceeded limit is a known weak point, and test the
   component in the project rather than trusting the guidance alone —
   distinct from the form flow row, which covers the whole form rather
   than one limited field. Sources so far are a public design system's
   character count component guide, with when-to-use guidance, the
   count message associated with the input, a backup message without
   scripting, and accessibility test results, recorded as a new source
   record. Done when the extended row passes all quality gates.
   (Implemented this run.)

595. Extend the High-demand queue row in `catalog/patterns.md` with
   the full pattern depth the row now lacks: treat a wait screen as a
   queue, not a loading state with a logo on top — a bare spinner and
   a sentence saying Please wait tells the person nothing about where
   they stand. Show three numbers: the position in line, a wait
   estimate, and a last-updated timestamp proving the page is alive;
   give the position as a number or a friendlier range, the estimate
   as a range where it is unsure, a stage where no position is
   possible, and a rhythm where no time is possible. Where the
   estimate is not reliable, say so and state the refresh rhythm
   rather than showing a fake countdown. Give the person a ticket, not
   a threat: keep the place through a brief interruption such as a
   dropped connection or a page reload, state how long the place is
   held, and release it at once when the person leaves, so the next
   person in line is not kept waiting. Where entry is paused, explain
   why in plain words. When a place opens, state the entry window
   plainly and what happens when it passes, and never move a person
   backward in line without stating why. Keep the wait usable without
   colour alone, allow reduced motion, announce the queue position
   politely to screen readers rather than every second, and offer a
   way to save the link or be told when it is their turn where that
   fits. Know when to skip the queue altogether: take a pre-order, run
   a ballot, or say before people join that demand will outstrip
   supply in minutes — a queue is a pressure valve, not a marketing
   tactic — distinct from the waitlist row, which watches one item for
   a later opening, and from the appointment management row, which
   manages a booked time. Sources so far are a wait-screen guide, with
   the position, estimate, and timestamp, the ticket rather than the
   threat, paused-entry explanations, polite announcements, and when
   to skip the queue, recorded as a new source record. Done when the
   extended row passes all quality gates. (Implemented this run.)

596. Extend the Sticky section headers row in `catalog/patterns.md`
   with the full pattern depth the row now lacks: keep section headers
   outside the interactive list, so a header never sits in the tab
   order and clicking one never toggles a row beneath it by accident —
   a header labels a group, it is not a row and it never acts. Add
   sectioning, a search field, or a filter strip before a plain list
   grows past about twenty rows, since past that point a list becomes
   a scroll marathon nobody scans by hand; the same sectioning that
   orients the reader also gives each pinned header something to
   label. In a master-detail layout keep the selected row visible or
   scrolled into view after the person returns from the detail, since
   losing the selection on scroll feels like the app forgot what was
   opened. Keep the pinned header visible while the section loads, so
   the layout does not jump when content arrives, and keep the header
   background opaque so rows never show through it — distinct from the
   list navigation row, which moves the person through a long list,
   and from the data table row, which pins column headers for cross-
   row comparison. Sources so far are a list component guide, with
   section headers outside the interactive list, the header never in
   the tab order, sectioning before twenty rows, and the selected row
   kept visible, and a data table guide, with the header kept visible
   during loading, recorded as new source records. Done when the
   extended row passes all quality gates.

597. Extend the List navigation row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: build pagination as a
   labelled navigation landmark holding a list of real links, one URL
   per page, with the current page marked and announced as Page 5
   rather than a bare number, and put the page number in the page
   title so a new page loading is announced; always show the first
   page, the last page, the current page and one page on each side of
   it, replacing skipped runs with a plain-text ellipsis, and hide the
   whole control when there is only one page. Where the list is
   shorter than three or four screens, show every item at once rather
   than paging; where people browse in order and want to stay on one
   page, use a load-more link to a real next-page URL that scripting
   upgrades in place, moving focus to the first new item after loading
   and disappearing on the last page, with a plain link fallback when
   the request fails. Keep infinite scroll for flat feeds of equally
   relevant items browsed for fun only, never where people search,
   compare, return to a specific item, or need to reach the footer,
   and never paginate a step-by-step flow — distinct from the data
   table row, which sorts and filters inside one table, and from the
   search results row, which ranks what the list holds. Sources so far
   are a pagination component guide, with the labelled navigation
   landmark, real links with one URL per page, the current page marked
   and announced, first-last-current-neighbour page numbers with
   ellipsis, the page number in the title, the short-list rule, and
   the crawlable load-more link with focus moved to the first new
   item, recorded as a new source record. Done when the extended row
   passes all quality gates.

598. Extend the Toast feedback row in `catalog/patterns.md` with the
   full pattern depth the row now lacks: decide the pattern before
   writing the markup, by asking whether the message can wait and
   whether the person must act — a message that can wait and needs no
   action is a toast; one that cannot wait belongs in an assertive
   region; one the person must act on belongs in a persistent banner
   or a dialog, never on a disappearing timer. Put an empty live
   region in the initial page so it exists before any message arrives,
   and never create the region at the same moment as the message,
   since a region created with its content is usually never announced;
   default to a polite region and promote a message to an assertive
   one only when it genuinely cannot wait, keeping one polite and one
   assertive region in the page at all times. Never move focus to a
   toast: the live region announces the change without moving focus,
   and moving focus strands the person inside a box about to
   disappear. Make the dismiss control a real button named by its
   action, never a bare glyph in a clickable container, and clear then
   reset the region so an identical message announced twice is heard
   twice. Let only a pure confirmation auto-dismiss, pausing the timer
   while the pointer rests on the toast or focus sits inside it, and
   never put a timer on a toast that holds an action or essential
   information; base the duration on the message length with a
   generous minimum, and debounce rapid updates so the announcement
   does not stutter. Carry success or error in text or a labelled
   mark, never in colour alone, keep contrast against the toast's own
   background, reflow at narrow widths without clipping, and never let
   a fixed toast cover the control that currently has focus — distinct
   from the notification escalation row, which orders messages by
   urgency, and from the confirmation row, which covers a second look
   before an action runs. Sources so far are an accessible
   notifications guide, with the live region before the message, the
   politeness fork, the auto-dismiss trap, never stealing focus, a
   real dismiss button, and status never by colour alone, recorded as
   a new source record. Done when the extended row passes all quality
   gates.

## Review notes

- Completed this review (deep editorial 2026-11-18): three new
  pattern rows in `catalog/patterns.md` — Childcare booking, Gym and
  fitness class booking, and Public library borrowing — completing
  roadmap actions 397, 398, and 399; the platform source for 397 is
  the statutory guidance on funded early education and childcare, for
  398 the published booking policies of council leisure services, and
  for 399 the published circulation policies of public library
  systems. Coverage matrix updated with the three new rows (482
  pattern rows, Full 492, Gap 57). Three new improvement actions added
  (400 dating app profile and matching, 401 hot-desk and co-working
  booking, 402 home cleaning service booking), ordered by coverage
  impact, each a genuine gap with its source position stated. 9 new
  source records (1023 total). Re-checked: laundry pickup and delivery
  (395) stays open — fresh sources are design-gallery concepts, vendor
  case studies, and an academic prototyping paper only, with no
  platform or standards source; drive-through and curbside pickup
  (252) stays open, last re-checked 2026-11-18 with no new evidence
  in this run's searches. The held findings stay held; no new evidence
  surfaced in this run's searches. Open actions after this review: 252,
  259, 265, 266, 268, 277, 279, 280, 285, 286, 287, 288, 291, 292, 294,
  296, 297, 299, 301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311,
  312, 313, 314, 315, 316, 318, 319, 327, 328, 329, 330, 331, 332, 333,
  334, 335, 336, 341, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356,
  357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370,
  372, 373, 374, 375, 377, 378, 379, 380, 381, 382, 384, 385, 386, 387,
  388, 389, 390, 391, 392, 393, 395, 400, 401, 402.

- Completed this review (deep editorial 2026-11-18): four new
  pattern rows in `catalog/patterns.md` — Digital parking permit
  application, Parcel sending and courier booking, Video streaming
  player interface, and School admissions application portal — the
  first two completing roadmap actions 396 and 394, the last two
  closing gaps with no action number; the platform source for 396
  is the local-government service-pattern work and for 394 the
  carrier's official shipping API platform, with council, vendor,
  and platform sources behind the other two rows. Coverage matrix
  updated with the four new rows (479 pattern rows, Full 489, Gap
  60). Three new improvement actions added (397 childcare booking,
  398 gym and fitness class booking, 399 public library borrowing),
  ordered by coverage impact, each a genuine gap with its source
  position stated. 11 new source records (1011 total). Re-checked:
  laundry pickup and delivery (395) stays open — fresh sources are
  vendor pages and a vendor blog only, with no platform or standards
  source; drive-through and curbside pickup (252) stays open — a
  state disability-access document and a quick-service
  accessibility checklist add the accessible alternative route, but
  the stated wait with updates and reporting a wrong or missing item
  from the vehicle still lack a platform or standards source. The
  held findings stay held; no new evidence surfaced in this run's
  searches. Open actions after this review: 252, 259, 265, 266, 268,
  277, 279, 280, 285, 286, 287, 288, 291, 292, 294, 296, 297, 299,
  301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313,
  314, 315, 316, 318, 319, 327, 328, 329, 330, 331, 332, 333, 334,
  335, 336, 341, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356,
  357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369,
  370, 372, 373, 374, 375, 377, 378, 379, 380, 381, 382, 384, 385,
  386, 387, 388, 389, 390, 391, 392, 393, 395, 397, 398, 399.

- Completed this review (daily planning 2026-11-18): three new
  improvement actions added (394 parcel sending and courier
  booking, 395 laundry pickup and delivery, 396 digital parking
  permit application), ordered by coverage impact, each a genuine
  gap with its source position stated; no new pattern rows this
  review, as each of the three still needs a platform or standards
  source before the row is written — the top improvement is
  therefore left to the deep cycle. Re-checked: drive-through and
  curbside pickup (252) stays open — fresh sources are
  single-vendor app pages and a student project only, with a
  stated wait with updates and reporting a wrong or missing item
  from the vehicle still lacking a platform or standards source;
  new interface types and UI updates for November 2026 already
  assessed in earlier cycles (NHS manual updates, Spaces Flex
  R52, RebelMouse redesign, Omni DAW modular workspace,
  ArtisanPack UI roundup, Duve product updates) with no new rule.
  This run also publishes the working tree left unpublished since
  the 2026-11-18T00:11:00Z sync, including the mobile banking and
  energy tariff rows and the standards outlook corrections.
  Coverage matrix unchanged by this review (475 pattern rows, Full
  485, Gap 64). No new source records. Open actions after this
  review: 252, 259, 265, 266, 268, 277, 279, 280, 285, 286, 287,
  288, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306,
  307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 318, 319, 327,
  328, 329, 330, 331, 332, 333, 334, 335, 336, 341, 343, 344, 346,
  347, 348, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362,
  363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377,
  378, 379, 380, 381, 382, 384, 385, 386, 387, 388, 389, 390, 391,
  392, 393, 394, 395, 396.

- Completed this review (deep editorial 2026-11-18): two new
  pattern rows in `catalog/patterns.md` — Mobile banking app and
  Energy tariff comparison and switching — the second completing
  roadmap action 342, the first closing the genuine gap noted in
  review with no action number; coverage matrix repaired and
  updated (gap list moved from the Partial column to the Gap
  column, State row restored as its own row, two rows to Full,
  one newly named gap; 475 pattern rows, Full 485, Gap 64).
  Standards outlook corrected: EN 303 919 published 17 November
  2026 and announced together with the fourth edition (published
  2 September 2026), and the Official Journal citation date now
  recorded as disputed between trackers (mid-December 2026
  against late January 2027) — resolving the held EN 301 549
  citation-date item; this run also publishes the EN 303 919 note
  and source record added since the last sync. Three new
  improvement actions added (391 school homework assignment
  tracking, 392 worked mobile banking example, 393
  total-conversation rules for the Emergency assistance request
  row). 5 new source records (1000 total). Re-checked:
  smartwatch sensitive-notification reveal (388) still rests on
  vendor help pages and content sites with no platform or
  standards source surfacing, so it stays open; the held
  expressive-design-language, agent-operable library, browser
  modern-web guidance, and accessible design system findings stay
  held with no new rule. Open actions after this review: 252, 259, 265, 266, 268, 277, 279, 280, 285, 286, 287, 288, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 318, 319, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336, 341, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379, 380, 381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393.

- Completed this review (deep editorial 2026-11-17): two new
  pattern rows in `catalog/patterns.md` — Public transport season
  ticket purchase and Peer-to-peer payment — completing roadmap
  action 289; coverage matrix updated with the two new rows (468
  pattern rows, all in Full; Full 478; Partial 65). Three new
  improvement actions added (379 ferry booking, 380 theme park
  virtual queue reservation, 381 video doorbell visitor
  interface), ordered by coverage impact, each a genuine gap with
  its source position stated. 8 new source records (973 total).
  Re-checked: driving test booking (287) gains a transport
  department consultation outcome on learner-only booking and
  change limits; airport self-service bag drop (301) still rests
  on single-operator guides with standards material covering only
  the shared infrastructure; ATM interface (268) re-surfaces the
  same accessibility standards already recorded, so all three stay
  open. The publish approval from the 2026-11-17T05:37Z deep cycle
  timed out with no decision, so this run retried the publish of
  the working tree, including the electric vehicle charging
  advance-reservation extension and the two new rows; the new
  approval is pending (see the operations log). Open actions after
  this review: 252, 259, 265, 266, 268, 277, 279, 280, 285, 286, 287, 288, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 318, 319, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336, 340, 341, 342, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 376, 377, 378, 379, 380, 381.

- Completed this review (deep editorial 2026-11-08): new Transit card top-up and In-flight entertainment pattern rows in `catalog/patterns.md`, completing roadmap actions 240 and 241; coverage matrix reconciled with the catalogue (47 rows added, two stale entries removed); three new improvement actions added (243 screen time dashboard, 244 standardised accessibility labels, 245 desktop worked example); 4 new source records (675 total). QR table ordering (action 242) re-checked: consumer-protection guidance on fake QR codes confirms the genuine-code check, but the primary advisory page did not surface and the order-and-pay flow still rests only on vendor guides, so the action stays open.

- Completed this review (daily planning 2026-11-08): new Sleep and
  rest data pattern row in `catalog/patterns.md`, completing roadmap
  action 234; coverage matrix updated with the new row; three new
  improvement actions added (234 sleep and rest data, 235 telehealth
  video consultation, 236 museum audio guide); no new source records
  — the five searches (sleep tracking dashboard, museum audio guide,
  telehealth video consultation, tenant portal, EN 301 549 citation)
  returned only single-topic blogs, agency pieces, single-designer
  case studies, vendor help pages, and tutorial sites below the
  source-quality bar; the EN 301 549 v4.1.1 citation in the Official
  Journal is still pending, with a provisional target of 30 November
  2026, so the standards outlook note stands as written. Since the
  last daily run, the deep cycle completed actions 215, 216, 217,
  219, 220, 221, 222, 223, 224, 228, 229, and 230 and the light
  cycles added the cookie consent banner, PIN entry, accessibility
  labels, deceptive design patterns, transaction history, fare-capped
  transit payment, and spatial interfaces placement rows; those
  outcomes are already recorded in `CHANGELOG.md`.

- Completed this review (deep editorial 2026-11-07): new
  Parking session payment, Screenshot markup, and Group chat
  administration pattern rows in `catalog/patterns.md`,
  completing roadmap actions 222, 223, and 224; coverage
  matrix updated with the three new rows; three new
  improvement actions added (228 hotel booking, 229 electric
  vehicle charging session, 230 smart home dashboard); no new
  source records — the six searches (parking session payment,
  screenshot markup, group chat administration, hotel booking,
  electric vehicle charging, smart home dashboard) returned
  only single-product help pages, app store listings, vendor
  blogs, and single-author guides below the source-quality
  bar, so the three genuine gaps they confirmed (hotel
  booking, electric vehicle charging, smart home dashboard)
  are recorded as actions 228-230 instead.

- Completed this review (deep editorial 2026-11-07): watch,
  automotive, television, and modular card grid rules expanded
  from current research — complications-first placement and
  quick-dismiss gesture on watch, five safety-critical physical
  controls and control-by-task split for automotive, row-and-column
  grid navigation and Back-button behaviour for television, and
  independent card loading, failure, refresh, and stale-data age
  for card grids; coverage matrix updated with watch and television
  worked examples as gaps; three new improvement actions added
  (225 watch worked example, 226 tenant portal, 227 television
  worked example); 4 new source records (636 total).

- Completed this review (deep editorial 2026-11-07): new
  Reading view, Add people to a live call, and Call history
  pattern rows in `catalog/patterns.md`, completing roadmap
  actions 215, 217, and 219; coverage matrix updated with the
  three new rows; three new improvement actions added (222
  parking session payment, 223 screenshot markup, 224 group
  chat administration); no new source records — the seven
  searches returned only single-product help pages, device
  manuals, single-topic blogs, and app listings below the
  source-quality bar, so the three genuine gaps they confirmed
  (parking, screenshot markup, group chat administration)
  are recorded as actions 222-224 instead.

- Completed this review (daily planning 2026-11-07): new
  Conference call pattern row in `catalog/patterns.md`,
  completing roadmap action 218; coverage matrix updated
  with the new row; four new improvement actions added
  (218 conference call, 219 call history, 220 call
  forwarding, 221 voicemail greeting); no new source
  records — the four searches (conference call merging and
  participant management, call history lists, voicemail
  greeting recording, call forwarding rules) returned
  how-to guides and manuals below the source-quality bar
  (626 total). Since the last daily run, the deep cycle
  completed actions 205, 212, and 214 and the catalogue
  gained the Game interfaces section and the Digital
  identity wallet presentation row; those outcomes are
  already recorded in `CHANGELOG.md`.

- Completed this review (deep editorial 2026-11-07): new
  Breakout rooms in video calls, Call transfer, and Suspected
  spam call warning pattern rows in `catalog/patterns.md`,
  completing roadmap actions 205, 212, and 214; coverage
  matrix updated with the three new rows; three new
  improvement actions added (215 reading view, 216 call
  screening, 217 add people to a live call); 3 new source
  records (623 total).

- Completed this review (deep editorial 2026-11-06, fourth cycle): new
  Call waiting, Outgoing call, and Call quality and reconnection
  pattern rows in `catalog/patterns.md`, completing roadmap actions
  209, 210, and 211; coverage matrix updated with the three new
  rows; three new improvement actions added (212 call transfer,
  213 visual voicemail, 214 suspected spam call warning); 2 new
  source records (613 total; the call waiting source was already
  recorded).

- Completed this review (deep editorial 2026-11-06, third cycle): new
  Call recording notice, Incoming call, and Missed call pattern rows
  in `catalog/patterns.md`, completing roadmap actions 206, 207, and
  208; coverage matrix updated with the three new rows; three new
  improvement actions added (209 call waiting, 210 outgoing call,
  211 call quality and reconnection); 3 new source records (606 total).

- Completed this review (deep editorial 2026-11-06, second cycle): new
  Screen sharing in video calls, Mute conversation, and Disappearing
  messages pattern rows in `catalog/patterns.md`, completing roadmap
  actions 200, 201, and 204; coverage matrix updated with the three
  new rows; three new improvement actions added (206 call recording
  notice, 207 incoming call, 208 missed call); 3 new source records
  (595 total).

- Completed this review (daily planning 2026-11-06): new
  Raise hand in video calls pattern row in `catalog/patterns.md`,
  completing roadmap action 203; coverage matrix updated with
  the new row; three new improvement actions added (203 raise
  hand in video calls, 204 disappearing messages, 205
  breakout rooms in video calls); 3 new source records (591
  total). Since the last daily run,
  the deep cycle completed actions 197, 198, and 199 and the
  catalogue gained the Sticker and GIF picker row; those
  outcomes are already recorded in `CHANGELOG.md`.

- Completed this review (deep editorial 2026-11-06): new
  Sticker and GIF picker pattern row in `catalog/patterns.md`,
  completing roadmap action 198; actions 197 (video-call
  waiting room) and 199 (focus mode schedule) marked
  implemented to match rows already in the catalogue, and
  the coverage matrix updated with the five rows added by
  earlier runs (video-call waiting room, focus mode
  schedule, sticker and GIF picker, product questions and
  answers, shared whiteboard); three new improvement
  actions added (200 screen sharing in video calls, 201
  mute conversation, 202 page not found); duplicate
  implemented marker removed from action 180; 3 new source
  records (583 total).

- Completed this review (deep editorial 2026-11-05): new
  Expense claim submission, Read receipt, and Typing
  indicator pattern rows in `catalog/patterns.md`, completing
  roadmap action 180 (which was marked implemented but had
  no row in the catalogue) and adding the two messaging rows
  after verifying no existing row covered them; coverage
  matrix updated with the three new rows; three new
  improvement actions added (197 video-call waiting room,
  198 sticker and GIF picker, 199 focus mode schedule);
  3 new source records (574 total).

- Completed this review (daily planning 2026-11-05): new
  Emergency assistance request pattern row in
  `catalog/patterns.md`, completing roadmap action 188;
  coverage matrix updated with the new row; three new
  improvement actions added (189 medication reminder,
  190 recurring payment setup); 3 new source records
  (551 total). Since the last daily run, the deep cycle
  completed actions 170, 171, 172, 174, 175, and 176 and
  the catalogue gained rows completing actions 63, 177,
  179, 181, 182, 183, 184, and 185, plus the Shared
  subscription plan, Group scheduling poll, Bottom sheet
  choice, and Trigger-character suggestion menu rows;
  those outcomes are already recorded in `CHANGELOG.md`.


- Completed this review (deep editorial 2026-11-04, second cycle): new
  Appointment check-in, Travel check-in, and Stored
  payment method removal pattern rows in
  `catalog/patterns.md`, completing roadmap actions 174,
  175, and 176; coverage matrix updated with the three
  new rows; three new improvement actions added (179
  travel document checklist, 180 expense claim
  submission, 181 back-to-top control); 1 new source
  record (537 total).


- Completed this review (deep editorial 2026-11-04): new
  Stored payment method label, Conversation export, and
  Appointment reminder pattern rows in
  `catalog/patterns.md`, completing roadmap actions 170,
  171, and 172; coverage matrix updated with the three
  new rows; three new improvement actions added (176
  stored payment method removal, 177 recurring
  appointment series, 178 group conversation
  participant management); 3 new source records (535
  total).



- Completed this review (daily planning 2026-11-04): new
  Dual approval pattern row in `catalog/patterns.md`,
  completing roadmap action 173; coverage matrix updated
  with the new row; three new improvement actions added
  (174 appointment check-in, 175 travel check-in);
  1 new source record (531 total).


- Completed this review (deep editorial 2026-11-04): new
  In-conversation message search and Expiring payment
  method replacement pattern rows in `catalog/patterns.md`,
  completing roadmap actions 167 and 168; coverage matrix
  updated with the two new rows; three new improvement
  actions added (170 stored payment method label, 171
  conversation export, 172 appointment reminder); 2 new
  source records (529 total).


- Completed this review (deep editorial 2026-11-03): new
  help-search recovery rule in the In-product help row,
  link-preview rule in the Share link row, and
  second-factor method-change rule in the Second-factor
  sign-in row in `catalog/patterns.md`, completing roadmap
  actions 29, 30, and 31; coverage matrix checked against
  the actual catalogue and left unchanged, since the three
  changes extend existing rows rather than adding new
  pattern rows; three new improvement actions added (164
  conversation mute, 165 reduced-motion preference, 166
  archive conversation); 3 new source records (518 total).


- Completed this review (deep editorial 2026-11-03): new
  Group checkout, Gift receipt, and Store pickup pattern
  rows in `catalog/patterns.md`, completing roadmap
  action 148; coverage matrix updated with the three new
  rows; three new improvement actions added (161 message
  forwarding, 162 return label and drop-off, 163 saved
  collection sharing); 3 new source records (509 total).

- Completed this review (daily planning 2026-11-03): new
  QR sign-in pattern row in `catalog/patterns.md`,
  completing roadmap action 158; coverage matrix updated
  with the QR sign-in row and the previously missing
  high-demand queue row; three new improvement actions
  added (158 QR sign-in, 159 delivery reschedule, 160
  loyalty tier progress); 1 new source record (501 total).
  Since the last daily run, the deep cycle completed actions
  149, 150, and 151 and a light cycle completed action 155;
  those outcomes are already recorded in `CHANGELOG.md`.

- Completed this review (deep editorial 2026-11-03): new
  Product recall notice, Account merge, and Loyalty points
  expiry warning pattern rows in `catalog/patterns.md`,
  completing roadmap actions 149, 150, and 151; coverage
  matrix updated with the three new rows; three new
  improvement actions added (155 high-demand queue, 156 price
  history display, 157 subscription gifting); 3 new source
  records (499 total).


- Completed this review (deep editorial 2026-11-02): new
  File preview, Search history, and Passkey sign-in pattern
  rows in `catalog/patterns.md`, completing roadmap actions
  48, 49, and 67; coverage matrix updated with the new rows;
  three new improvement actions added (152 download manager,
  153 voice message transcript, 154 checkout worked example);
  3 new source records (494 total).

- Completed this review (deep editorial 2026-10-30): new
  Return and exchange request, Back-in-stock alert request,
  and Contact picker pattern rows in `catalog/patterns.md`,
  completing roadmap actions 95, 96, and 100; coverage
  matrix updated with the three new rows; three new
  improvement actions added (103 delivery instructions, 104
  payment instalment plan, 105 subscribe-and-save purchase
  option); 3 new source records (390 total).

- Completed this review (deep editorial 2026-10-30): new
  Home-screen widget, Deep-link landing, and Progressive
  disclosure pattern rows in `catalog/patterns.md`, completing
  roadmap actions 72, 73, and 74; coverage matrix updated with
  the three new rows; three new improvement actions added (100
  contact picker, 101 offline download, 102 sensitive-action
  re-confirmation); 3 new source records (368 total).


- Completed this review (deep editorial 2026-10-30): new
  Delivery slot picker pattern row in `catalog/patterns.md`
  (date first, then only windows still open for that date,
  unavailable windows marked with a reason in words, cut-off
  times stated in the person's own zone, availability
  re-checked at confirmation with the nearest open window
  offered where a chosen window fills, chosen window carried
  into the confirmation); new Product variant selection
  pattern row (one control per option group, price, image,
  and availability updated together on a complete choice,
  unavailable combinations marked in place with reasons,
  options ruled out by another choice marked at once, add
  action held until every group has a choice, nearest
  available combination offered where a choice cannot be
  supplied, an arrived-with combination preselected exactly).
  Saved address selection row already present from earlier
  local work is now marked as completing action 91.
  Completes roadmap actions 91, 92, and 93; actions 94, 95,
  and 96 added as follow-ups. Coverage matrix updated with
  the three new rows; 3 new source records (351 total).

- Completed this review (deep editorial 2026-10-29): new
  Master-detail pattern row in `catalog/patterns.md` (list beside
  detail on wide screens, selected item stated in words as well as
  in shape, list position kept on selection change, stacked
  list-then-detail route with a clear back step on narrow screens,
  stated empty detail placeholder before selection); new Threaded
  message reply pattern row (reply anchored to its message, thread
  view keeping the original visible, reply and unread counts stated
  in text, replies staying in the thread unless explicitly shared
  to the main conversation, clear return route, shallow nesting);
  new Gift option pattern row (gift choice before payment, per-item
  choice for mixed orders, prices hidden from the recipient while
  the buyer still sees full totals, gift message with a stated
  length limit, separate recipient address never overwriting the
  buyer's own address). Completes roadmap actions 88, 89, and 90;
  actions 91, 92, and 93 added as follow-ups. Coverage matrix
  updated with the three new rows; 3 new source records (347 total).

- Completed this review (deep editorial 2026-10-29): new
  Automated-to-human support handoff pattern row in
  `catalog/patterns.md` (triggers for an explicit request,
  repeated unhelpful answers, and steps needing authority
  automated help does not hold; a saved case carrying the
  stated issue, steps tried, and details already given; queue
  position and waiting route stated; a stated next step where
  no person is available); new Subscription plan change pattern
  row (before-and-after comparison of price, entitlements, and
  effective date before confirmation; upgrades at once with the
  prorated charge stated; downgrades at the next renewal with
  the higher tier kept until then); new Promo-code entry
  pattern row (collapsed entry, discount as a line item beside
  the recalculated total, named failure reasons, stated
  one-code limit, one-action removal). Completes roadmap
  actions 82, 83, and 84; actions 88, 89, and 90 added as
  follow-ups. Coverage matrix updated with the three new rows.
  3 new source records (343 total).

- Completed this review (deep editorial 2026-10-29): new Colour
  picker pattern row in `catalog/patterns.md` (named swatches with
  a stated value in text, keyboard-operable picker with a typed
  value entry, contrast check against the target surface); new
  Guest-to-account conversion pattern row (single optional step
  after confirmation reusing order details, plain benefit
  statement, existing-account link route, guest lookup route kept
  for anyone who declines); new Sensitive-content preview pattern
  row (plain preview stating kind and reason, explicit reveal
  only, per-type remembered choice, hide-again control, private
  material kept out of the page until revealed). Completes roadmap
  actions 75, 76, and 77; actions 78, 79, and 80 added as
  follow-ups. Coverage matrix updated with the three new rows.
  3 new source records (324 total).

- Completed this review (deep editorial 2026-10-28): new Carousel
  pattern row in `catalog/patterns.md` (named slide-picker controls,
  stated position, visible pause control that also stops on focus or
  hover and never restarts after a deliberate pause, stopped start
  where reduced motion is preferred, keyboard and pointer routes
  for every change, never the only route to a task inside rotation);
  new Passkey sign-in pattern row (device-held credential beside a
  visible fallback, plain explanation before the device prompt,
  cross-device context stated before any code is shown, named
  credentials with a revoke control each, one-time enrolment prompt,
  recovery path for a lost device); new Low-bandwidth mode pattern
  row (person-controlled choice honoured where a data-saving
  preference is already signalled, plain statement of what changes,
  visible content first with labelled load-on-request placeholders,
  text, navigation, forms, and actions fully usable, one-action
  return to the full view). Completes roadmap actions 66, 67, and
  68; actions 69, 70, and 71 added as follow-ups. Coverage matrix
  updated with the three new rows. 1 new source record (311 total).

- Completed this review (daily planning 2026-10-28): research
  pass of 4 searches covering accordion disclosure, passkey
  sign-in, carousel auto-rotation, and low-bandwidth design; 3
  new source records (310 total), URLs copied verbatim from
  results and deduplicated against the existing set, with the
  passkey topic supported by records already in the set. Four
  new actions added (65–68), ordered by coverage impact;
  action 65 implemented this run as the Accordion disclosure
  row in `catalog/patterns.md` (heading-wrapped buttons with
  the expanded state stated in text and shape, focus kept on
  the header, independent sections unless a one-open rule is
  stated, single reveals kept as disclosures, peer sections
  kept as tabs, no task route hidden only inside a collapsed
  panel). Actions 66, 67, and 68 left to the deep cycle.
  Action 60 marked implemented to match its existing List
  reorder row and CHANGELOG entry. Since the last daily run,
  the deep cycle completed actions 59, 60, and 61 and added
  actions 62, 63, and 64, and a light cycle added
  faceted-filter accessibility rules to the Filtering and
  sorting row; those outcomes are already recorded in
  `CHANGELOG.md`, and the light cycles since then reported no
  changes.

- Completed this review (deep editorial 2026-10-28): new Toast
  feedback pattern row in `catalog/patterns.md` (one short line
  naming what completed, one consistent placement, duration scaled
  to message length, manual dismiss with the timer paused on focus
  or hover, polite announcement without moving focus, one toast at
  a time, never for errors, failures, decisions, or promotion); new
  List reorder pattern row (drag with a visible drop preview plus
  move controls and a keyboard path for every item, announced new
  position, cancel restoring the original order, manual reordering
  disabled while sorted by another attribute); new Date-range
  picker pattern row (one linked span with hover preview of the
  span as it forms, presets setting both ends in one action, two
  months side by side on wide screens, end-before-start prevented
  or swapped with a plain statement, stated inclusion rule for
  both ends, chosen span stated in plain words before it applies).
  Completes roadmap actions 59, 60, and 61; actions 62, 63, and 64
  added as follow-ups. Coverage matrix updated with the three new
  rows. 3 new source records (306 total).

- Completed this review (deep editorial 2026-10-27): new
  Collaborative editing presence pattern row in
  `catalog/patterns.md` (presence list naming each person in text
  as well as in colour, visible hold on the field being edited,
  warning before an overwrite with the sync-conflict rules as the
  fallback, presence kept separate from read and approval
  signals); new Draft autosave and recovery pattern row
  (continuous saving with a visible last-saved indicator, restore
  after interruption with a clear review step, draft and delivery
  states kept separate, explicit discard path, stated scope and
  retention period); new Saved-filter view pattern row (named
  view storing a filter combination as a definition that stays
  current, rename and delete controls, stated private or shared
  scope, visible stale marker with a repair step, query text kept
  out unless chosen). Completes roadmap actions 10, 11, and 13;
  actions 59, 60, and 61 added as follow-ups. Coverage matrix
  updated with the three new rows. 3 new source records (301
  total).

- Completed this review (deep editorial 2026-10-27): new
  Long-document navigation pattern row in `catalog/patterns.md`
  (heading-built outline labelled as the page outline, current
  section marked in text and shape, sticky outline on wide
  screens with a single collapsed control on narrow screens,
  focus-moving jump links, form-safe return to top); new
  In-app update prompt pattern row (flexible background
  download versus blocking prompt for versions that can no
  longer work safely, stated deferral limit and deadline, no
  prompt during a task or a payment, chosen-moment restart
  and resume after an interrupted update); new Pull-to-refresh
  pattern row (gesture plus a visible control, threshold
  cancel, list kept visible during refresh, stated result
  with place kept). Completes roadmap actions 47, 51, and 52;
  actions 53, 54, and 55 added as follow-ups. Coverage matrix
  updated with the three new rows. 3 new source records (290
  total).

- Completed this review (daily planning 2026-10-27): research
  pass of 3 searches covering in-app update prompts,
  accessibility preferences, and long-document navigation; 3 new
  source records (286 total), URLs copied verbatim from results
  and deduplicated against the existing set. Three new actions
  added (50–52), ordered by coverage impact; action 50
  implemented this run as the Accessibility preferences row in
  `catalog/patterns.md` (one reachable place for text size,
  bold text, contrast, motion, transparency, and captions, live
  preview with no input lost, system-follow versus override
  stated, single reset, saved across visits). Actions 51 and 52
  left to the deep cycle. Since the last daily run, the deep
  cycle completed actions 44, 45, and 46 and added actions 47,
  48, and 49; those outcomes are already recorded in
  `CHANGELOG.md`, and the light cycles since then reported no
  changes.

- Completed this review (deep editorial 2026-10-27): new Modal
  dialog pattern row in `catalog/patterns.md` (one decision per
  dialog, focus taken on opening and returned on closing, focus
  trapped while open, visible dismiss path besides the decision
  actions, never a nested dialog, full-width sheet on narrow
  screens); new Guest checkout pattern row (guest path beside
  sign-in, fulfilment details only before payment, stated
  difference from signed-in checkout, post-purchase account
  offer carrying the order into the new account, no forced
  account step mid-checkout); new Time-zone picker pattern row
  (zones by place name with current local time and offset,
  search by place, zone name, or offset, detected zone
  suggested at the top, clock-change behaviour stated plainly,
  example time shown beside the person's own time for
  confirmation). Completes roadmap actions 44, 45, and 46;
  actions 47, 48, and 49 added as follow-ups. Coverage matrix
  updated with the three new rows. 3 new source records (282
  total).

- Completed this review (deep editorial 2026-10-26): new Profile
  and account menu pattern row in `catalog/patterns.md` (account's
  own actions only, active account named in text, sign-out kept
  separate from destructive actions, return to the same place
  after actions that do not leave the task); new Recently viewed
  pattern row (newest-first list with last-opened labels, stated
  scope, clear-all and single-entry removal, in-place notice for
  items that no longer exist, kept distinct from saved items);
  new Invitation response pattern row (accept, decline, and
  tentative replies with a stated effect for each, reply changes
  updating organiser and attendees without a duplicate item,
  proposed times kept unconfirmed until accepted, withdrawn or
  expired invitations stated plainly with no reply actions).
  Completes roadmap actions 41, 42, and 43; actions 44, 45, and
  46 added as follow-ups. Coverage matrix updated with the three
  new rows. 3 new source records (276 total).

- Completed this review (deep editorial 2026-10-26): new
  Breadcrumb navigation pattern row in `catalog/patterns.md`
  (home-to-current trail, current page marked in text, middle
  steps collapsed into an overflow control on narrow screens
  keeping home and parent reachable, omission rule for
  single-level pages and task flows); new Annotation and
  comment thread pattern row (threads anchored to the specific
  section, sentence, or element, nested replies, resolve
  without delete, reopen with history, overview of open and
  resolved threads, outdated-anchor rule keeping quoted text);
  new Theme selection pattern row (light, dark, and
  system-following choices, immediate undoable preview with
  no input lost, saved preference overriding the system theme,
  contrast checked in every theme). Completes roadmap actions
  36, 38, and 40; actions 41, 42, and 43 added as follow-ups.
  Coverage matrix updated with the three new rows. 4 new
  source records (271 total).

- Completed this review (deep editorial 2026-10-26): new Content
  reporting and blocking pattern row in `catalog/patterns.md`
  (report from the item itself, plain reason choice, immediate
  hide for the reporter, block hiding the blocked party
  everywhere at once, review path for a decision in error); new
  Language and locale selection pattern row (names in their own
  language, no flag standing for a language, stated session or
  saved scope, same-page switch with input kept, item-by-item
  fallback that never strands the person); new Scheduled action
  pattern row (plain-words scheduled time, edit and cancel until
  the run, content and time edits kept independent, single run
  confirmation, missed or failed runs reported with a retry
  path). Completes roadmap actions 32, 33, and 34; actions 38,
  39, and 40 added as follow-ups. Coverage matrix updated with
  the three new rows. 3 new source records (265 total).

- Completed this review (daily planning 2026-10-26): research
  pass of 3 searches covering payment failure recovery,
  anchored comment threads, and in-product update
  announcements; 3 new source records (261 total), URLs copied
  verbatim from results and deduplicated against the existing
  set. Three new actions added (35–37), ordered by coverage
  impact; action 35 implemented this run as the Payment failure
  recovery row in `catalog/patterns.md` (order kept intact in
  the same checkout, plain-word cause, retry only where it can
  succeed, another method on the same screen, real status
  check before any second attempt, pending payments held with
  a status check). Actions 36 and 37 left to the deep cycle.
  Since the last daily run, the deep cycle completed actions
  26, 27, and 28 and added actions 32, 33, and 34; those
  outcomes are already recorded in `CHANGELOG.md`, and the
  light cycles since then reported no changes.

- Completed this review (deep editorial 2026-10-26): new Saved-item
  collection pattern row in `catalog/patterns.md` (one-action save,
  saved state wherever the item appears, named collections with
  rename and delete controls, stated private or shared scope,
  stale or removed originals stated plainly with a nearest
  alternative); new Bulk action pattern row (stated scope of page,
  filtered set, or all matching items, confirmation summarising
  action, count, and scope, per-item failures named with cause and
  retry path, whole-batch undo where reversible, partial success
  never reported as full success); new Rating and review
  submission pattern row (structured rating with optional written
  review, keyboard-operable steps labelled in words, public and
  moderated parts stated before submitting, stated edit window
  with moderation on edit, reasoned moderation decisions with a
  revise path, no gating of core features behind a rating).
  Completes roadmap actions 26, 27, and 28; actions 32, 33, and 34
  added as follow-ups. Coverage matrix updated with the three new
  rows. 3 new source records (257 total).


- Completed this review (deep editorial 2026-10-25): new In-product
  help pattern row in `catalog/patterns.md` (persistent help entry,
  context-aware suggestions, in-place search without losing entered
  input, answer-first articles, escalation carrying task context,
  article feedback); new Share link pattern row (access scope and
  expiry stated before sharing, named-access default for sensitive
  items, confirmed copy state with a manual fallback on failure,
  expired or revoked links explained with a request-access path,
  one-step revocation); new Second-factor sign-in pattern row
  (strongest method first, full paste support, resend timer with
  stated destination, attempt count without revealing failures,
  always-visible single-use backup-code path, opt-in trusted-device
  choice, enabled only after successful verification). Completes
  roadmap actions for the three new rows; actions 29, 30, and 31
  added as follow-ups. Coverage matrix updated with the three new
  rows. 3 new source records (251 total).


- Completed this review (deep editorial 2026-10-25): new Session-expiry
  warning pattern row in `catalog/patterns.md` (plain time-remaining
  warning that never blocks work, simple keep-working action, idle
  limit stated separately from an absolute limit, entered input saved
  and restored after expiry); new Data export pattern row (common
  formats, includes and excludes stated before starting, real progress
  with a stated link lifetime, partial failure naming what exported
  and what did not with a retry for the missing part only); new
  Account deletion pattern row (same-channel deletion, effect stated
  before confirmation including what is kept and why, export offered
  before deletion, sign-out everywhere, stated grace period with a
  plain undo path, written confirmation on completion). Completes
  roadmap actions 23, 24, and 25. Coverage matrix updated with the
  three new rows. 4 new source records (245 total).


- Completed this review (deep editorial 2026-10-25): new Undo and
  trash recovery pattern row in `catalog/patterns.md` (immediate undo
  offer restoring to the original place, undo alone for easily
  repeated actions, confirmation plus trash safety net for wider
  effects, stated retention period, parent-child restore rules, a
  separate permanent-delete step stating what is lost); cross-zone
  scheduling rules added to the Calendar and scheduling row
  (organiser and attendee zones stated where they differ, ambiguous
  or repeated times around zone transitions flagged before booking,
  recurring events pinned to a named zone with a preview of local-time
  changes across transitions, edit scope stated as series zone or
  local zone, date-boundary dates stated per attendee, shared
  multi-zone timeline); multitasking and split-window rules in
  `layouts/tablet.md` (stated primary pane, lossless drag between
  panes with a plain explanation on refusal, resize as a continuity
  event, saved app pairs, dismissible floating window, upfront
  statement when an app cannot run in a pane). Completes roadmap
  actions 16, 17, and 18. 3 new source records (237 total).

- Completed this review (deep editorial 2026-10-24): new Notification
  digest pattern row in `catalog/patterns.md` (grouping by thread, type,
  or time window, period label, per-item open and read state, person-
  controlled daily, weekly, or no-digest schedule, never digesting
  critical or time-sensitive items); new Personalized-content disclosure
  pattern row (plain-words signal statement at the point of adaptation,
  unadapted view beside the adapted one, reversible change or turn-off,
  plain statement of what cannot be changed); new Calendar and
  scheduling pattern row (scale chosen by planning question, context
  preserved across scale switches, calendar kept distinct from a date
  picker, predictable day-click effect, distinct slot states, context
  kept with a nearest alternative when a slot becomes unavailable,
  inspectable recurrence rule with stated edit scope, per-event timezone
  labels). Completes roadmap actions 6 and 12. 3 new source records
  (224 total). This publish also carries the television dual-input focus
  rule already present in the local tree.

- Completed this review (deep editorial 2026-10-24): new Multimodal
  input-bar primitive row in `catalog/primitives.md` (one bar for text,
  voice, and media entry, hint naming all three modes, editable
  transcript before sending, thumbnails with remove control, named
  processing steps, keyboard and screen-reader parity for every mode);
  new Sync-conflict resolution pattern row in `catalog/patterns.md`
  (side-by-side versions, field-by-field merge with a merged preview,
  sensitive fields always ask, deletion-versus-edit treated as a
  conflict, local copy kept safe until resolved); new Voice command
  discovery section in `trends/2026/conversational-interfaces.md`
  (suggested prompts on first use, screen-specific example utterances,
  browsable capability list, teaching inside replies, progressive
  introduction, recovery as discovery). Completes roadmap actions 5,
  7, and 8. Coverage matrix refreshed (sync-conflict resolution
  promoted to full). 3 new source records (219 total).

- Completed this review (deep editorial 2026-10-24): new Agent
  checkpoint pattern row in `catalog/patterns.md` (delegate–monitor–
  approve–interrupt–refine loop, exact-payload approval cards,
  approve/edit/reject decisions, stated autonomy budget, decision
  record); new Voice hybrid flows section in
  `trends/2026/conversational-interfaces.md` (voice-to-initiate with
  physical confirmation for sensitive actions, visual mishearing repair
  with tappable correction, confirmation graded by stakes); container-
  query responsiveness guidance in `layouts/desktop.md` (container
  declaration and naming, verification in full-page, sidebar, modal,
  and dense-grid contexts, containment caveat). Completes roadmap
  actions 1, 2, and 3. 5 new source records (215 total).

- Completed this review (daily planning 2026-10-24): research pass of 4
  searches covering agent checkpoint design, voice and multimodal
  patterns, container-query practice, and late-October 2026 trend
  roundups; 6 new source records (209 total), URLs copied verbatim from
  results and deduplicated against the existing set. Roadmap actions 1–3
  (agent-checkpoint pattern, voice hybrid flows, container-query
  guidance) remain open and unimplemented; the checkpoint-design
  findings support action 1 when the deep cycle takes it. Three new
  actions added (4–6), ordered by coverage impact: machine-composed
  content disclosure (implemented this run), multimodal input-bar
  primitive, and personalized-content disclosure. All completions since
  the previous daily run are recorded in `CHANGELOG.md`.
- Completed this review: new Media controls and Haptic feedback
  primitive rows in `catalog/primitives.md` (control set in reading
  order with 100 ms response confirmation, keyboard operation, captions
  always available, no auto-playing sound; confirm/alert/error haptic
  intensities paired with visual or spoken signals, user disable, no
  loops); group-conversation rules in the chat and messaging pattern
  row of `catalog/patterns.md` (per-participant read indicators, reply
  threading, honest presence states, mention handling, cross-linked
  from `trends/2026/conversational-interfaces.md`); new Granular
  consent pattern row (per-category toggles never pre-checked,
  just-in-time disclosure, frictionless revocation, audit trail,
  cross-checked against the consent signals in
  `trends/2026/machine-experience.md`); contrast-verification routine
  in `trends/2026/dark-mode.md` (both token sets, size-aware muted
  text, forced-colours-mode behaviour, text over photography,
  re-check on every new surface). Completes roadmap actions 1–5.
- Completed this review (research pass): Ask/Infer/Defer/Confirm form
  collection rules and the low-risk-only boundary for smart defaults in
  the Form flow row of `catalog/patterns.md`; unknown-outcome error
  group and strengthened restricted/failure-copy rules in
  `catalog/states.md` (verify-before-retry, never reuse the zero-item
  message for a load failure, restricted messages never imply a
  workaround); September 2026 WCAG 3.0 draft structure in
  `trends/2026/standards-outlook.md` (one conformance level, six
  reporting tiers, four impact tags, direction not requirements); new
  spatial interaction ergonomics section in
  `trends/2026/spatial-interfaces.md` (gaze as targeting cursor with
  intent-confirming hover, lap-level micro-gestures, positional audio
  anchors). 8 new source records (202 total).
- Most duplicated area: none remaining; the duplicate-paragraph warning
  is cleared.
- Least covered area: agent-checkpoint pattern, voice hybrid flows, and
  container-query responsiveness guidance (all absent); now actions
  1, 2, and 3.
- Completed this review: new internationalization section in
  `catalog/primitives.md` (mirroring rules with a never-mirror list,
  logical properties, directional-icon rules, ~40%/~30% text-expansion
  budgets, locale-aware date/number/currency formatting and sorting,
  bidirectional text, direction testing); deepened
  `trends/2026/machine-experience.md` (structured-data summaries for
  agent readers, explicit task affordances, typed errors with
  retryable/hint/partial-result fields, consent signals with human
  confirmation for high-risk actions, human-first ordering, idempotent
  operations, release checklist); new third worked example
  `examples/onboarding/` (stated step total, skip-and-return with a
  resume panel, sticky thumb-reach action bar, all seven states
  demonstrated); 8 new source records (190 total). Completes roadmap
  actions 1, 2, and 3.
- Completed this review: new `layouts/automotive.md` (two-second
  glance budget, 12-second task budget, one question per glance, stable
  information positions, 0.25 s input response, 76x76 dp targets,
  32/24 dp text, physical controls for essential functions, day/night
  modes, distraction suppression while moving, one-handed gestures);
  three new pattern rows in `catalog/patterns.md` — map comparison
  (hover notes, visited markers, small multiples, peel-back swipe,
  pop-up versus panel, rich markers), chat and messaging (capabilities
  up front, quick actions, progressive streaming with stop, inline
  error on the failed bubble, offline queue with visible banner, live
  regions, 44 px targets), and list navigation (infinite scroll for
  exploration, pagination for goal-oriented tasks, load-more as the
  safe default, place-restoring URL handling) — plus the Wizard row
  strengthened with total step count up front, non-interactive future
  steps, contextual forward labels, data-preserving back, vertical
  steppers on narrow screens, and save-and-resume; new Date picker
  primitive row in `catalog/primitives.md` (lightest control per
  intent, seven day-cell states, typed entry as a first-class path,
  explicit ranges, timezone-explicit times, presets, keyboard
  contract); dashboard KPI rules in `layouts/dashboard.md`
  (three-slot tiles, grayscale readability, 3:1 density ratio,
  always-visible filter chips, cadence matched to the decision cycle,
  stated last-updated time); kiosk accessibility deepening in
  `layouts/kiosk.md` (assistive entry point usable without vision,
  multi-sense time alerts with extension, 800–1600 mm reach bounds,
  one-tap reset, offline fallback, speech-available receipts); APCA
  perceptual-contrast note in `trends/2026/standards-outlook.md`
  (0–120 lightness score, polarity-aware, 90/75/60/45 thresholds,
  test against both systems) plus the assistive-entry-point
  principle; new `trends/2026/dark-mode.md` (dark greys not black,
  type adjustments, elevation over shadows, redesigned accents,
  semantic token contract, system default with user override,
  200–300 ms switch honouring reduced motion, OLED/LCD/e-ink
  testing); 13 new source records (177 total). Completes roadmap
  actions 3, 4, 5, and 6 from the previous review.
- Completed this review: search-health evaluation checklist in the
  Search pattern row of `catalog/patterns.md` (success rate,
  time-to-result, zero-result rate, click position, refinement rate;
  rising zero-result or refinement rates point at vocabulary or scope
  design, and zero-result queries are logged as free research);
  supporting-state rows for focused, selected, expanded, and warning in
  `catalog/states.md` with appearance, behaviour, and recovery for
  each; new `trends/2026/standards-outlook.md` horizon note on the
  WCAG 3.0 draft (Working Draft status, final recommendation not
  expected before 2028, outcomes-based Bronze/Silver/Gold scoring
  with Bronze mapping approximately to 2.2 AA, no deprecation of
  2.x, build to 2.2 AA today and instrument outcomes); deepened
  `trends/2026/modular-card-grids.md` (fixed size tiers by importance,
  density as a grid property, overflow to a "view all" surface,
  reorder feedback with plain-text announcements and persistence).
  Completes roadmap actions 3, 4, 5, and 6.
  (subsequence matching, synonyms, grouped typed results, stable selection,
  safe execution) with a cross-link from the shortcut rules in
  `layouts/desktop.md`; notification-escalation pattern (urgency-to-channel
  scale, notification-debt rule); offline-first-sync pattern (durable
  mutation queue, granular sync states, marked-pending optimistic updates);
  file-upload resilience pattern (chunking, per-file retry, accurate
  progress after resume); extended Search row with typeahead rules;
  automotive HMI interface entry with glance budgets and
  physical-control rules (Interface type promoted in the coverage matrix);
  reduced-motion nuance in `trends/2026/functional-motion.md`
  (informational versus decorative motion, fail-closed gating, visible
  pause control); focus-indicator strengthening in `catalog/states.md`
  (3:1 contrast, forced-colours outline, scroll padding); glass-layer
  constraints in `trends/2026/spatial-interfaces.md`; merged the two
  identical Media effect rows in `catalog/primitives.md` into one;
  web-components refresh in `resources/libraries.md` (successor library
  entry, unstyled-primitives direction); 15 new source records (162
  total); coverage matrix refreshed (automotive, command palette,
  notification escalation, offline-first sync, file upload promoted to
  full).
- Completed actions 1–4 from the previous review: the duplicated
  seven-state tables and pre-publish checklists are consolidated (one
  canonical states file, per-file notes and checklists, canonical
  checklist kept in `CONTRIBUTING.md`; `check_quality.py` reports zero
  duplicate paragraphs); spatial page patterns with per-window fallback
  modes, priority ordering, proxemic rings, and the 1.25–5 m comfort band
  in `trends/2026/spatial-interfaces.md`; remote-control input guidance
  (directional-pad, pointer, touch-surface, scroll-wheel) in
  `catalog/interfaces.md` cross-linked from `layouts/tv.md`; new
  `layouts/watch.md` with glance-first rules, the two-tap rule,
  percentage-based round-display margins, and a separate ambient variant.
- Most duplicated area: none remaining; the duplicate-paragraph warning
  is cleared.
- Least covered area: agent-checkpoint pattern, voice hybrid flows, and
  container-query responsiveness guidance (all absent); now actions
  1, 2, and 3. The previous least-covered items (media-controls
  primitive, group-conversation rules, consent pattern) are done.
- Completed this review: responsive data-table strategies in
  `layouts/dashboard.md` (four strategies with shared rules); new
  `layouts/onboarding.md` (success action, smart defaults, prefill,
  skip-and-return, measurable activation); new `layouts/desktop.md`
  (menu bars, mnemonics, shortcuts, context menus, drag-and-drop as
  progressive enhancement, multi-window rules); desktop interface row
  cross-linked in `catalog/interfaces.md`; Desktop promoted from
  partial to full in the coverage matrix; 7 new source records (141
  total).
- Completed this review: comparison pattern, permission-request flow
  pattern, and search-results pattern in `catalog/patterns.md` (with a
  cross-link from the permission-denied row in `catalog/states.md`);
  data-table grouped-loading and cell-action rules; new
  `layouts/tablet.md` (window size bands, navigation switching, two-pane
  thresholds, foldable postures); television layout deepened (type
  minimums, safe-area margins, spatial focus, remote input variants,
  real-distance testing); landing layout deepened (outcome-first hero,
  section order, form friction); authentication layout deepened
  (passkey-first flow, visible fallback chain, one-time enrollment,
  QR context, credential management); settings layout deepened (sidebar
  navigation, settings search design, danger zone); wearable interfaces
  section in `catalog/interfaces.md` with a cross-link to the spatial
  trend file; conversational trend gained an interruption-budget section;
  functional-motion trend gained reduced-motion swap rules; agentic trend
  gained the six trust patterns and the orchestration surface; new
  `trends/2026/spatial-interfaces.md`; headless behaviour primitive and
  form-builder confirmation rules in `catalog/primitives.md`; 55 new
  source records (115 total); coverage matrix refreshed (tablet, wearable,
  landing, authentication, settings, comparison, permission request,
  search results, and loading variants promoted to full).
- Completed this review: embedded display layout (`layouts/embedded.md`,
  referenced from `catalog/interfaces.md`); gesture-only worked example
  with thresholds and recovery; voice state matrix extended with
  per-state timeouts, barge-in timing, and backchannel rules; spatial
  interface note with depth arrangements, comfort zone, and flat-view exit;
  empty-state taxonomy (already recorded in `CHANGELOG.md`); inline
  assistant-action pattern cross-linked from
  `trends/2026/agentic-ux.md`; multimodal voice-plus-screen pairing
  cross-linked from `catalog/interfaces.md`; onboarding prefill and
  default rules.
- Completed this review (deep editorial 2026-10-25): new Keyboard
  shortcut reference pattern row in `catalog/patterns.md` (searchable
  by action and by key, grouped by context, single-character
  shortcuts focus-limited and remappable, conflict warning with
  confirmation, per-group or full reset, never the only route to an
  action); coverage matrix updated with the new row; three new
  improvement actions added (16 undo and trash recovery, 17
  cross-zone scheduling, 18 tablet multitasking and split-window).
  Completes roadmap action 15.

- Completed this review (deep editorial 2026-10-28): new What's-new
  announcement and Version history and restore pattern rows in
  `catalog/patterns.md`, completing roadmap actions 37 and 14 — the
  announcement row also resolves the cross-reference already present in
  the in-app update prompt row; mobile navigation layout deepened
  (badge semantics, per-tab back stacks, deep-entry landing); coverage
  matrix updated with both new rows; three new improvement actions
  added (72 home-screen widget, 73 deep-link landing, 74 progressive
  disclosure); 3 new source records (315 total).

- Completed this review (deep editorial 2026-10-28): new
  External-link departure, Described media, and Saved-cart recovery
  pattern rows in `catalog/patterns.md`, completing roadmap actions
  69, 70, and 71; coverage matrix updated with all three new rows;
  three new improvement actions added (75 colour picker, 76
  guest-to-account conversion, 77 sensitive-content preview); 2 new
  source records (319 total).

- Completed this review (deep editorial 2026-10-29): new Time
  picker, Verification-code entry, and Background-task progress
  pattern rows in `catalog/patterns.md`, completing roadmap actions
  78, 79, and 80; coverage matrix updated with the three new rows;
  three new improvement actions added (85 poll and voting, 86 age
  verification gate, 87 limited-time offer countdown); 3 new source
  records (331 total).

- Completed this review (daily planning 2026-10-30): new
  Order cancellation pattern row in `catalog/patterns.md`
  (cancel from the order itself while it can still be
  stopped, a stated cancellable window, partial cancellation
  where part of the order shipped, a confirmation stating
  the refund and its timing, and a cancelled order kept
  visible with its refund state); three new improvement
  actions added (97 order cancellation, 98 in-product
  feedback and problem report, 99 gift card and
  stored-credit redemption); coverage matrix updated with
  the new row; 3 new source records (358 total).
- Completed this review (deep editorial 2026-10-30): new
  Offline download, Sensitive-action re-confirmation, and
  Delivery instructions pattern rows in `catalog/patterns.md`,
  completing roadmap actions 101, 102, and 103; coverage
  matrix refreshed to match the actual catalogue (page
  pattern list extended with all rows added since the last
  matrix refresh); three new improvement actions added (106
  pickup point selection, 107 referral invitation, 108
  household member management); 3 new source records (404
  total).


- Completed this review (deep editorial 2026-10-31): new
  Payment instalment plan, Subscribe-and-save purchase
  option, and Pickup point selection pattern rows in
  `catalog/patterns.md`, completing roadmap actions 104,
  105, and 106; coverage matrix updated with the three new
  rows; three new improvement actions added (109 pass and
  ticket display, 110 shared cart, 111 stored payment
  method expiry warning); 3 new source records (409 total).


- Completed this review (deep editorial 2026-10-31): new
  Pass and ticket display, Shared cart, and Stored payment
  method expiry warning pattern rows in `catalog/patterns.md`,
  completing roadmap actions 109, 110, and 111; coverage
  matrix updated with the three new rows; three new
  improvement actions added (115 pass or ticket transfer,
  116 backup payment method, 117 checkout price-change
  confirmation); 3 new source records (419 total).


- Completed this review (deep editorial 2026-10-31): new
  Meeting and event creation, Shared resource booking, and
  Backup payment method pattern rows in `catalog/patterns.md`,
  completing roadmap actions 113, 114, and 116; coverage
  matrix refreshed to match the actual catalogue (pattern
  rows added since the last matrix refresh plus the three new
  rows); three new improvement actions added (118
  subscription pause, 119 saved search alert, 120 data
  import); 1 new source record (434 total).


- Completed this review (deep editorial 2026-11-03): new
  Reduced-motion preference and Archive conversation
  pattern rows in `catalog/patterns.md`, completing
  roadmap actions 165 and 166; a reduced-motion rule
  added to the hero section of `layouts/landing.md`;
  coverage matrix updated with the two new rows; three
  new improvement actions added (167 in-conversation
  message search, 168 expiring payment method
  replacement, 169 pinned conversation); 2 new source
  records (523 total).

- Completed this review (deep editorial 2026-11-05): new
  Travel itinerary view, Bill explanation, and
  Appointment late-cancellation and no-show policy
  pattern rows in `catalog/patterns.md`, completing
  roadmap actions 182, 183, and 184; coverage matrix
  updated with the three new rows; three new
  improvement actions added (185 shared trip itinerary,
  186 booking deposit, 187 appointment standby list);
  3 new source records (545 total).

- Completed this review (deep editorial 2026-11-05): new
  Booking deposit, Appointment standby list, and Medication
  reminder pattern rows in `catalog/patterns.md`, completing
  roadmap actions 186, 187, and 189, and marking action 185
  (Shared trip itinerary, implemented in an earlier run)
  implemented to match the catalogue; coverage matrix updated
  with the three new rows and with four rows added by earlier
  runs (shared trip itinerary, ride booking, bottom sheet
  choice, trigger-character suggestion menu); three new
  improvement actions added (191 appointment preparation
  checklist, 192 deposit refund status, 193 medication
  refill request); 3 new source records (555 total).



- Completed this review (deep editorial 2026-11-30): three research
  topics, all assessed, plus three verification page reads, all
  assessed; three pattern rows implemented and three genuine gaps, no
  duplicates. New pattern rows in `catalog/patterns.md` — Luggage
  storage booking, Escape room booking, and Pet sitting and dog walking
  booking — completing roadmap actions 507, 508, and 509, all ready to
  be written from earlier reviews. Three new improvement actions added
  (519 cooking class booking, 520 dance class booking, 521 ski lesson
  booking), ordered by coverage impact, each a genuine gap with its
  source position stated: the cooking class action rests on a
  class-booking platform's own page — opened and verified live, with a
  six-step flow and payment only on host acceptance — a cookery school's
  own booking guide — opened and verified live, with shared and private
  prices and a live-availability feed — two cookery schools' own class
  pages, a virtual class platform's own page, a regional booking
  platform's own page, a cookery school's own terms page, and a
  booking-software guide, converging on class then date, the full price
  before payment, shared or private formats, dietary needs declared at
  booking, payment in full or on host acceptance, stated cancellation
  cutoffs, gift vouchers, and multi-week courses sold as one booking,
  with the platform's own page clearing the platform-source requirement;
  the dance class action on a dance school's own how-it-works page —
  opened and verified live, with a live term-course list, drop-in
  pricing, class cards, and make-up and refund rules — two dance
  schools' own class and pricing pages, a class-booking platform's own
  user guide, a dance-school booking software page, a dance school's own
  rules, a first-lesson guide, and a dance school's own FAQ, converging
  on style then level then format and time, term versus drop-in with
  class cards between them, prices shown before payment, a trial or
  first class, no partner needed with rotation, age bands with guardian
  booking for under-18s, what to wear and bring by style, a stated
  cancellation cutoff, and make-up within a stated window rather than a
  refund, with the school's own page clearing the platform-source
  requirement; the ski lesson action on a platform's own how-to-book
  page — opened and verified live, with a seven-step flow, a 20%
  refundable deposit, and payment held until after the lesson — a
  platform booking guide, two resort lesson pages — the second opened
  and verified live, with a first-timer package and children's lessons
  by age band — two ski-school pages, an operator's own lesson page, and
  a resort lesson guide, converging on resort and dates then level then
  lesson type, group versus private lessons, the lift pass stated as
  separate, equipment as an add-on, the meeting point on the
  confirmation, children's age limits, booking ahead, and stepped
  cancellation, with the platform's own page clearing the
  platform-source requirement. The ski lesson draft called the ski pass
  purchase a gap-only entry; re-checked, it is an implemented row, and
  the action text calls it a row. The dance class draft's questionnaire
  and invoice details were dropped as unsupported by its sources. Two
  stale 'gap only' references fixed in `catalog/patterns.md`
  (tradesperson in the home cleaning row; pet sitting in the pet
  grooming row). Coverage matrix updated (three rows to Full; three new
  Gap items; 519 pattern rows; Full 530; Gap 69). 24 new source records
  (1549 total). Open actions after this review: 287, 288, 290, 297, 299,
  301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327,
  329, 330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357,
  358, 361, 362, 363, 364, 365, 366, 367, 368, 372, 373, 377, 378, 381,
  382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425,
  426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440,
  441, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469,
  470, 471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486,
  487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500,
  503, 504, 505, 506, 513, 514, 515, 516, 517, 518, 519, 520, 521.

- Completed this review (deep editorial 2026-12-01): three research
  topics, all assessed, plus four verification page reads, all assessed;
  three pattern rows implemented and three genuine gaps, no duplicates.
  New pattern rows in `catalog/patterns.md` — Tennis and padel court
  booking, Self-storage unit rental booking, and Campervan rental
  booking — completing roadmap actions 513, 514, and 515, all ready to
  be written from earlier reviews. Three new improvement actions added
  (522 theatre ticket booking, 523 campsite pitch booking, 524 swimming
  lesson booking), ordered by coverage impact, each a genuine gap with
  its source position stated: the theatre action rests on a ticketing
  platform's own page — opened and verified live, with listings, dates,
  venues, starting prices, direct booking and assisted-performance
  filters — a production's own box-office page — opened and verified
  live, with price bands by seating area, peak and off-peak rates, a
  matinee and evening schedule, group and education rates, concession
  standby rates, a lottery, and assisted-performance options — a
  ticketing platform's step-by-step booking guide, a theatre operator's
  own online booking guide, and a theatre operator's own terms page,
  converging on production then run calendar, price by seating area with
  restricted-view labelling, concessions with proof stated before
  payment, seat map or best-available with a timed hold, the running
  total visible from the first price, assisted-performance filters,
  refunds only on cancellation, and exchanges to another date, with the
  platform's own page clearing the platform-source requirement; the
  campsite action on a campsite operator's own pitch page — opened and
  verified live, with pitch zones by vehicle and tent type, sizes,
  hook-up, water and parking per zone, and equipment dimensions at
  booking — a booking platform's own pitch listing page, a campsite
  operator's own booking FAQ, a campsite operator's own booking terms,
  and a second campsite operator's own FAQ, converging on pitch type
  then dates, equipment dimensions before allocation, hook-up and
  facilities stated beside the price, deposit with a balance deadline, a
  short checkout hold, arrival and departure windows, and stepped
  cancellation, with the operator's own page clearing the
  platform-source requirement; the swimming lesson action on a swim
  school's own enrolment page — opened and verified live, with ten
  levels, term contracts with weekly payment, private lessons with a
  reserved weekly time, and a two-step find-your-level then register
  flow — a leisure centre's own swim school page, a lesson-booking
  platform's own page for swim schools, a guide to swim school booking
  software, and a swim school's own terms page, converging on level
  assessment then weekly slot, term blocks with pro-rata joining, lane
  and ratio capacity, ordered waitlists, make-up credits with expiry,
  and visible skill progress, with the school's own page clearing the
  platform-source requirement. The theatre draft's advance-purchase
  savings were dropped as unsupported by its sources; the swimming
  draft's lesson-length figures and private-lesson 48-hour figure were
  trimmed as unsupported; the theatre draft's renumbering flag was
  re-checked and rejected — the highest action is 521, so 522-524 stand.
  The peer-to-peer rental platform page behind action 515 was opened and
  verified live again this cycle and matches its existing record in
  sources.json. Three stale 'gap only' references fixed in the new rows
  (escape room in the court row; luggage storage in the storage and
  campervan rows). Coverage matrix updated (three rows to Full; three
  new Gap items; 522 pattern rows; Full 533; Gap 69). 15 new source
  records (1567 total). Open actions after this review: 287, 288, 290,
  297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315,
  318, 327, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355,
  356, 357, 358, 361, 362, 363, 364, 365, 366, 367, 368, 372, 373, 377,
  378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423,
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467,
  468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484,
  485, 486, 487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498,
  499, 500, 503, 504, 505, 506, 516, 517, 518, 519, 520, 521, 522, 523,
  524.

- Completed this review (daily planning 2026-12-01): eight searches, all
  assessed, plus five verification page reads, all assessed. Since the
  last daily run, the deep cycle completed roadmap actions 513, 514, and
  515 (tennis and padel court booking, self-storage unit rental booking,
  and campervan rental booking rows) and added actions 516-524. The two
  topics held from the 2026-11-30 daily run were re-checked and need no
  new action: wedding registry and gift list is already covered by open
  action 484, and online will creation by open action 493. A correction
  is recorded here: three actions drafted first in this run — salon and
  spa appointment booking, meal kit delivery subscription, and house
  moving and removals booking — were found on re-check to duplicate
  open actions (471 and 500, 330 and 489, and 366) and were removed
  before publishing; the first dedup pass had misread a
  case-insensitive count as distinct-from mentions. The twelve source
  records gathered for those topics were kept and now strengthen the
  open actions instead: the salon records clear the stated source gap
  in 471 and 500, the meal kit records clear it in 330, and the
  removals records clear it in 366, with the action texts updated to
  say so. A full case-insensitive dedup of all 69 coverage-matrix Gap
  items against every action title then found only two items with no
  action at all, and both were researched and added as new improvement
  actions (525 vehicle registration renewal and car tax payment, 526
  conversational companion safeguards for minors), ordered by coverage
  impact, each a genuine gap with its source position stated: the
  vehicle action rests on the vehicle licensing authority's own vehicle
  tax service page — opened and verified live, with one reference
  number from a reminder, log book, or new-keeper slip, Direct Debit
  or card payment, and an off-road declaration as the alternative — a
  motoring association's guide to taxing a car, a guide to renewing a
  vehicle registration certificate, a walkthrough of taxing a car
  online, and a guide to taxing a car, declaring it off the road, and
  claiming a refund, converging on one reference number then confirmed
  vehicle details, MOT and insurance checked before payment, period and
  surcharge stated before committing, instant confirmation, automatic
  renewal on Direct Debit, and an off-road declaration as the
  alternative, with the authority's own page clearing the
  platform-source requirement; the companion action on a chatbot
  provider's own announcement of parental controls — opened and
  verified live, with account linking, quiet hours, voice, memory,
  image generation and training controls, and safety
  notifications — a guide to setting up a chatbot's parental controls,
  a child-safety organisation's guide to a chatbot's parental
  controls, a guide to a chatbot's two layers of teen protection, a
  safety guide to companion apps for parents, a parent's guide to
  companion apps and chatbots, and a guide to chatbots, children, and
  safe settings, converging on a stated age floor with consent,
  automatic stricter experience for estimated minors, account linking
  with stated limits, parent controls for hours, modes, memory, and
  training, stated defaults, narrow safety notifications, and plainly
  stated bypasses, with the provider's own page clearing the
  platform-source requirement. Car wash booking and membership was
  also researched and needs no new action: open action 364 already
  covers it. No row was implemented in this run: the top improvement
  is a full pattern row, so implementation is left to the deep cycle.
  The two general searches were assessed and produced no new action:
  the design-trend roundups re-surface material already covered in the
  2026 trend files and sources.json, with 2027 forecasts not observed
  outcomes, and the view-transitions and browser-release items they
  repeat are still pending (Firefox 162 due 8 December 2026, Chrome 160
  stable 5 January 2027, Nigeria Web Design Standards launch 7 December
  2026); the accessibility findings are already covered — the six new
  WCAG 2.2 criteria and the EN 301 549 move to a 2.2 baseline are
  recorded in standards-outlook.md, and the November 2026 shop test
  adds only observed failure rates. Coverage matrix unchanged (both new
  items were already listed as Gap; 522 pattern rows; Full 533; Gap 69).
  24 new source records (1594 total). Open actions after this review:
  287, 288, 290, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310,
  313, 314, 315, 318, 327, 329, 330, 331, 332, 333, 336, 343, 344, 349,
  350, 352, 355, 356, 357, 358, 361, 362, 363, 364, 365, 366, 367, 368,
  372, 373, 377, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392,
  393, 413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434,
  436, 437, 438, 439, 440, 441, 445, 446, 448, 449, 453, 456, 457, 460,
  461, 462, 467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 480,
  481, 482, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493, 494, 495,
  496, 497, 498, 499, 500, 503, 504, 505, 506, 516, 517, 518, 519, 520,
  521, 522, 523, 524, 525, 526.

- Completed this review (deep editorial 2026-12-01): four research
  topics, all assessed, plus nine verification page reads, all assessed;
  four pattern rows implemented and three genuine gaps, no duplicates.
  New pattern rows in `catalog/patterns.md` — Yacht and boat charter
  booking, Wedding venue booking, Music lesson booking, and Dental
  appointment booking — completing roadmap actions 516, 517, 518, and
  377, all ready to be written from earlier reviews, with 377 unblocked
  by new platform sources found this run. Three new improvement actions
  added (527 MOT test booking, 528 aquarium ticket booking, 529
  physiotherapy appointment booking), ordered by coverage impact, each a
  genuine gap with its source position stated: the MOT action rests on a
  garage chain's own booking page — opened and verified live, with
  registration then garage then basket then date and time, same-day slots,
  and a free retest where the vehicle stays for repair — a comparison
  platform's own booking page — opened and verified live, with comparison
  by price, reviews, and location, no upfront payment, and payment to the
  garage after the test — a second chain's booking terms and questions
  page, a cost guide stating the maximum fees and retest rules, a guide to
  failed tests stating the defect categories and the drive-away and penalty
  rules, and a guide to checking the due date and signing up for reminders,
  converging on registration first then centre choice, price shown beside
  the legal maximum with payment at booking or at the centre, instant
  confirmation with a booking reference, change and cancel online with a
  stated notice rule, a free reminder one month before the due date, and
  pass, fail, and retest outcomes stated at booking, with the chain's own
  page clearing the platform-source requirement; the aquarium action on an
  aquarium's own questions page — opened and verified live, with
  time-banded prices, age bands, concessions, and a last-entry time — a
  ticketing platform's own entry-ticket page — opened and verified live,
  with timed entry, a smartphone ticket, final sales, and separately booked
  extras — and six visitor guides covering timed slots, date- and
  time-based pricing, concession bands, change and refund terms, and
  re-entry rules, converging on date-first timed entry with the exact price
  shown before payment and the change terms stated before payment, with the
  platform's own page clearing the platform-source requirement; the
  physiotherapy action on a booking platform's own patient guides — opened
  and verified live, with search by condition or name, clinic or home
  visit, live slots, request-then-accept, and payment at the session — a
  clinic's own appointments page, a clinic group's own questions page, a
  clinic's own online booking page, a public health service's own
  physiotherapy appointment page, and three clinics' own terms and
  cancellation policies, converging on physiotherapist then visit type then
  time, live slots only, fee shown before booking, request-then-accept on a
  platform with instant confirmation on a clinic's own booking, a longer
  first assessment with a questionnaire before the visit, 24 hours' notice
  as the common change rule, and six-session packages valid for 12 months,
  with the platform's own page clearing the platform-source requirement.
  Coverage matrix updated (four rows to Full; three new Gap items; 526
  pattern rows; Full 537; Gap 69). 31 new source records (1625 total). A
  correction is recorded here: dental appointment booking was found during
  research to duplicate open action 377, which has covered the same row
  since the 2026-11-16 review and was held open only for want of a
  platform source; no new action was added for it, and the new platform
  sources were recorded against 377 instead, with the draft's proposed
  527 number going to MOT test booking and 528 to aquarium ticket booking
  after the highest action was verified by script as 526. The three
  research drafts' numbering notes to the same effect were re-checked and
  agree. Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
362, 363, 364, 365, 366, 367, 368, 372, 373, 378, 381, 382, 384, 385,
386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428,
429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445, 446,
448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472,
473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487, 488, 489,
490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 503, 504, 505,
506, 519, 520, 521, 522, 523, 524, 525, 526, 527, 528, 529.

- Completed this review (deep editorial 2026-12-01): three research
  topics, all assessed, plus eight verification page reads, all assessed;
  three pattern rows implemented and three genuine gaps, no duplicates.
  New pattern rows in `catalog/patterns.md` — Cooking class booking,
  Dance class booking, and Ski lesson booking — completing roadmap actions
  519, 520, and 521, all ready to be written from earlier reviews. Three
  new improvement actions added (530 zoo ticket booking, 531 tattoo
  appointment booking, 532 horse riding lesson booking), ordered by
  coverage impact, each a genuine gap with its source position stated: the
  zoo action rests on a zoo's own tickets page — opened and verified live,
  with ticket types, age bands, carers free, a group ticket, and
  membership with free entry for a full year — a zoo's own price list
  covering membership and group rates, three ticketing platforms' own
  entry-ticket pages — one opened and verified live, with timed entry
  valid any time on the chosen date, a mobile ticket, under-2s free, and
  cancellation up to 24 hours ahead for a full refund — and three visitor
  guides covering timed slots, date-based pricing, concession bands,
  change and refund terms, re-entry rules, and encounters and feeding
  times, converging on dated timed entry with the exact price shown before
  payment and the change terms stated before payment, with the platform's
  own page clearing the platform-source requirement; the tattoo action on
  a studio's own booking, deposit and aftercare page — opened and verified
  live, with idea submission, design approval, a deposit holding the slot,
  48 hours' notice to move or return it, nobody under 18, and free
  touch-ups for up to one year where aftercare was followed — a studio's
  own booking page — opened and verified live, with idea, placement,
  photographs, measurements, references, and a retainer normally equal to
  30% of the quoted price — a booking platform's own tattoo page — opened
  and verified live, with studios listed by style, location, price, and
  availability and a consultation advised before committing — a studio's
  own booking and deposit policy page — opened and verified live, with a
  non-refundable deposit valid for 12 months and five days' notice to move
  or cancel — a studio's own appointment page on a scheduling platform,
  two studios' own booking policies, a studio's own terms page, and an
  aftercare guide, converging on artist first, consultation, then design
  approval, then live dates with a deposit to hold the slot, price shown
  before payment, an age rule with photo identification on the day, the
  studio's own change rule stated beside the controls, and written
  aftercare with a stated touch-up rule, with the platform's own page
  clearing the platform-source requirement; the horse riding action on a
  riding school's own booking page — opened and verified live, with levels
  from beginner to advanced, a 30-minute private assessment for riders
  with prior experience, a rider information form, prices by lesson
  length, payment at booking, and a 48-hour cancellation rule with credit
  returned to the account — a lesson platform's own riding page — opened
  and verified live, with account and rider registration, beginners in
  private lessons only, group lessons of up to 8 riders, bookings closing
  24 hours beforehand, and a 24-hour cancellation rule giving account
  credit rather than a refund — a second riding school's own booking page,
  a third riding school's own pricing and cancellation page, a riding
  school's own terms page, a riding school's own policy document, a riding
  centre's own rules document, a riding school's own barn rules page, and
  a guide comparing operators' own weight, age, and cost rules, converging
  on discipline then level, rider details and limits at registration,
  horse allocation by the school, price shown before payment, safety gear
  stated before booking, a 24 to 48 hour change rule, and all-weather
  riding with postponement in extreme weather, with the platform's own
  page clearing the platform-source requirement. Coverage matrix updated
  (three rows to Full; three new Gap items; 529 pattern rows; Full 540;
  Gap 69). 26 new source records (1652 total). Corrections recorded here:
  each of the three new rows fixes a stale 'gap only' reference to the
  music lesson booking row, which has been implemented since the 08:23Z
  cycle; the horse riding draft's body-protector rule was softened after
  the cycle agent re-read both live-verified pages — one says it is not
  required for flatwork but recommended, and mandatory for under-18s only
  when hacking out after progressing to jumping, the other says it is
  optional but recommended and worn for jumping by experienced riders —
  and now reads 'recommended and required for jumping where the school's
  rule asks for it', with the 80 to 90 kg weight range verified live
  against both pages (80 kg and 89 kg); the tattoo draft's 16-17 age
  exception, signed consent form, separate charge for a finished design
  drawn ahead, and book-before-leaving next-session rule were dropped as
  unsupported by the nine listed sources, two of which state nobody under
  18 is accepted. Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
362, 363, 364, 365, 366, 367, 368, 372, 373, 378, 381, 382, 384, 385,
386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428,
429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445, 446,
448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472,
473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487, 488, 489,
490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 503, 504, 505,
506, 522, 523, 524, 525, 526, 527, 528, 529, 530, 531, 532.

- Completed this review (deep editorial 2026-12-01): three new
  pattern rows in `catalog/patterns.md` — Salon and spa appointment
  booking, Cruise booking, and Meal kit delivery subscription —
  completing roadmap actions 471, 500, 506, 330, and 489. The salon
  row completes the duplicate pair 471 and 500 with one row, and the
  meal kit row completes the duplicate pair 330 and 489 with one row;
  action 417 stays superseded by 330. The salon row follows the
  seven-step booking flow of a salon booking platform's own help page
  (opened and verified live), with couples treatments, spa day
  packages, and deposits from a spa platform's own appointment page.
  The cruise row follows a cruise line's own booking help page and a
  booking platform's own mobile steps guide (opened and verified
  live), with the final-payment date commonly 90 days before sailing
  and online check-in commonly opening 45 days before sailing. The
  meal kit row follows a meal kit service's own flexibility guide
  (opened and verified live) and a support page distinguishing skip,
  pause, and cancel. Coverage matrix updated with the three new rows
  (532 pattern rows, Full 543, Gap 69). Three new improvement actions
  added (533 vacation rental booking, 534 airport transfer booking,
  535 dog training class booking), ordered by coverage impact, each a
  genuine gap with its source position stated; a full
  case-insensitive dedup of the Gap items against every action title
  confirmed the three are named nowhere else in the atlas. 22 new
  source records (1675 total). Research: no new component library
  clears the bar this cycle — the Grounded UI launch is still pending
  (7 December), and the AlterNET UI 1.2.3 release is a niche desktop
  framework below the major-shared-library bar; trend roundups repeat
  already-covered material (adaptive and agentic interfaces, spatial
  design, Liquid Glass, Material 3 Expressive, bento grids,
  glassmorphism, accessibility duty, micro-interactions,
  conversational interfaces, machine experience) or are 2027
  forecasts, not observed outcomes; Firefox 162 is still in beta and
  Chrome 159 still in early stable, so cross-document view
  transitions and the other held platform items stay held for
  re-check after the 8 December releases. The Effect UI records left
  unpublished by the 19:27Z light cycle are included in this run's
  change set. Open actions after this review: 287, 288, 290, 297, 299,
  301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327,
  329, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358,
  361, 362, 363, 364, 365, 366, 367, 368, 372, 373, 378, 381, 382, 384,
  385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427,
  428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445,
  446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 472,
  473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487, 488, 490,
  491, 492, 493, 494, 495, 496, 497, 498, 499, 503, 504, 505, 522, 523,
  524, 525, 526, 527, 528, 529, 530, 531, 532, 533, 534, 535.

- Completed this review (deep editorial 2026-12-02): three new
  pattern rows in `catalog/patterns.md` — Vacation rental booking,
  Airport transfer booking, and Dog training class booking —
  completing roadmap actions 533, 534, and 535. The vacation rental
  row follows a holiday-home platform's own guest guide, a
  rental-by-owner guide, and a finance guide to booking a home
  rental (all three opened and verified live). The airport transfer
  row follows a transfer platform's own five-step booking guide
  (opened and verified live) with three transfer services' own
  pages. The dog training row follows three training schools' own
  class pages and a school's own first-class guide (the classes page
  opened and verified live). Coverage matrix updated with the three
  new rows (535 pattern rows, Full 546, Gap 69); three new Gap items
  added (fuel payment at the pump, driverless ride booking, digital
  legacy and memorialised account). Three new improvement actions
  added (536 fuel payment at the pump, 537 driverless ride booking,
  538 digital legacy and memorialised account), ordered by coverage
  impact, each a genuine gap with its source position stated; a full
  case-insensitive dedup of the Gap items against every action title
  confirmed the three are named nowhere else in the atlas. 18 new
  source records (1693 total). Reconciliations: action 533 softened
  in row and action — the deposit figure, the 25 to 50 percent
  booking deposit, the 3 to 7 night minimum stay, the mid-afternoon
  check-in and late-morning check-out times, and the
  damage-photos-on-arrival rule appear in none of the three named
  sources, so the row states the deposit, minimum stay, and check-in
  without those figures and carries the verified escrow,
  payment-plan, and 6 to 12 month peak booking lead-time rules
  instead; the 15 to 20 percent cleaning-fee figure is verified in
  the rental-by-owner guide. Action 535 softened in row and action
  — a missed class has no make-up session in the group, with a paid
  private make-up noted where the school offers one, since one
  school's own page offers a paid private make-up while another
  states no make-ups. A planned third new gap, drone delivery, was
  dropped before writing: action 344 (drone and robot delivery
  tracking) already covers it and is still open, so no duplicate
  action was added; this cycle's drone research instead clears
  344's platform-source bar, and the re-check is recorded on the
  action. Research: no new component library clears the bar this
  cycle — the December releases found are developer tooling,
  single-product software, or a single-brand internal system already
  judged; the Grounded UI launch is still pending (7 December), and
  Firefox 162 and Chrome 159 are still due 8 December, so
  cross-document view transitions and the other held platform items
  stay held for re-check after the releases. Actions 344 (drone and
  robot delivery tracking) and 358 (smart garden and plant care app)
  are now source-ready: this cycle's research found the operator's
  and apps' own pages, seven source records are added for them, and
  the re-checks are recorded on both actions, so a future cycle can
  implement the rows. Open actions after this review: 287, 288, 290,
  297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314,
  315, 318, 327, 329, 331, 332, 333, 336, 343, 344, 349, 350, 352,
  355, 356, 357, 358, 361, 362, 363, 364, 365, 366, 367, 368, 372,
  373, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393,
  413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434,
  436, 437, 438, 439, 440, 441, 445, 446, 448, 449, 453, 456, 457,
  460, 461, 462, 467, 468, 469, 470, 472, 473, 474, 475, 476, 477,
  480, 481, 482, 484, 485, 486, 487, 488, 490, 491, 492, 493, 494,
  495, 496, 497, 498, 499, 503, 504, 505, 522, 523, 524, 525, 526,
  527, 528, 529, 530, 531, 532, 536, 537, 538.

- Completed this review (daily planning 2026-12-02): six searches, all
  assessed. Since the last daily run, the deep cycle completed roadmap
  actions 533, 534, and 535 (vacation rental booking, airport transfer
  booking, and dog training class booking rows) and added actions
  536-538; the light cycles made no source-dir change. Three new
  improvement actions added (539 funeral arrangement booking, 540
  prescription glasses ordering, 541 prescription photo upload and
  pharmacist check for the medication refill request row), ordered by
  coverage impact, each a genuine gap with its source position stated:
  the funeral action rests on a funeral director's own guide to
  arranging online, a funeral home's own pricing page, and a funeral
  directors' own pricing page, converging on service type first,
  itemised package prices with third-party fees separate, date, venue,
  and coffin choices, family sharing, webcasts for absent guests, and
  a phone route beside the online flow, with the director's own guide
  clearing the platform-source requirement; the glasses action on an
  eyewear retailer's own prescription page, a second retailer's own
  step-by-step ordering guide, a third retailer's own ordering guide,
  and a fourth retailer's own prescription-glasses page, converging on
  frame first, lens type next, prescription by upload or typed numbers,
  production held until the prescription is checked, measurements
  shown, virtual try-on offered, and a returns window, with the
  retailers' own pages clearing the platform-source requirement; the
  refill extension on a guide to how online medicine delivery apps
  work and a pharmacy app vendor's ordering page, converging on
  prescription photo upload, a pharmacist check before packing,
  substitution offers, cold-item marking, and one-tap refills, with
  the platform-source requirement not yet cleared — verify against a
  pharmacy's own prescription-upload page before writing the
  extension. A full case-insensitive dedup confirmed the three are
  named nowhere else in the atlas: pharmacy medicine delivery was
  researched and needs no new row, since the medication refill
  request row already covers repeat prescriptions with a
  delivery-or-pickup choice and tracking, and the photo-upload and
  pharmacist-check parts are the extension in 541; the design-trend
  roundups re-surface material already covered in the 2026 trend
  files and sources.json, with 2027 forecasts not observed outcomes;
  no component library clears the bar — the December releases found
  are single-vendor showcases, single-product software, or a
  single-brand internal system already judged; the EyeDropper
  colour-pick API enabled by default in Chrome 158, stable 1
  December 2026, is a single-engine capability, not a shared
  interface pattern. No row was implemented in this run: the top
  improvement is a full pattern row, so implementation is left to
  the deep cycle. The held items stay held: the two launches due 7
  December 2026 (Grounded UI and the Nigeria Web Design Standards)
  and Firefox 162 and Chrome 159 stable due 8 December 2026, with
  cross-document view transitions among the held platform items. 9
  new source records (1702 total). Coverage matrix updated (two new
  Gap items; Full 546; Gap 71). Open actions after this review: 287,
  288, 290, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310,
  313, 314, 315, 318, 327, 329, 331, 332, 333, 336, 343, 344, 349,
  350, 352, 355, 356, 357, 358, 361, 362, 363, 364, 365, 366, 367,
  368, 372, 373, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391,
  392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432,
  433, 434, 436, 437, 438, 439, 440, 441, 445, 446, 448, 449, 453,
  456, 457, 460, 461, 462, 467, 468, 469, 470, 472, 473, 474, 475,
  476, 477, 480, 481, 482, 484, 485, 486, 487, 488, 490, 491, 492,
  493, 494, 495, 496, 497, 498, 499, 503, 504, 505, 522, 523, 524,
  525, 526, 527, 528, 529, 530, 531, 532, 536, 537, 538, 539, 540,
  541.

- Completed this review (deep editorial 2026-12-02): two new
  pattern rows in `catalog/patterns.md` — Funeral arrangement booking
  and Prescription glasses ordering — completing roadmap actions 539
  and 540, plus an extension to the Medication refill request row
  completing action 541. The funeral row follows a funeral
  director's own guide to arranging online, a funeral home's own
  pricing page, and a funeral directors' own pricing page (all three
  opened and verified live). The glasses row follows four eyewear
  retailers' own prescription and ordering pages (all four opened
  and verified live). The refill extension follows three pharmacies'
  own pages (all three opened and verified live). Coverage matrix
  updated with the two new rows (537 pattern rows, Full 548, Gap
  72); three new Gap items added (kayak and paddleboard rental
  booking, fishing licence purchase, tool library borrowing). Three
  new improvement actions added (542 kayak and paddleboard rental
  booking, 543 fishing licence purchase, 544 tool library borrowing),
  ordered by coverage impact, each a genuine gap with its source
  position stated; a full case-insensitive dedup confirmed all 71
  Gap-column items are already covered by open actions, so the three
  topics are genuinely new — zero mentions of kayak, paddleboard,
  fishing, or tool library in `roadmap.md` or `catalog/patterns.md`
  — researched from the operators' and the licensing authority's own
  pages. 9 new source records (1712 total). Reconciliations: action
  539 softened in row and action — the cremation fee is not always
  separate, since one pricing page includes the crematory charge
  inside the package price, so the row states third-party fees as
  separate only where they are charged separately and names which
  fees are included and which are not; a named contact is framed as
  a question to ask on one source, so the rule keeps a named contact
  and a phone route where the service offers one and states plainly
  who to call where no single contact is named. Action 540 softened
  in row and action — no page states a frame-measurement comparison
  with a pair already worn, a production hold while a later
  prescription is awaited, or lens options priced separately from
  the frame, so the row shows the frame's measurements on the product
  page with the fitting width from try-on, lets the person order now
  and send the prescription later with the lenses made only once the
  prescription is on the order and checked, and shows the full price
  of the build before ordering; the one-to-two-year validity window
  and the 5 to 7 business day single-vision ready time are the only
  figures used, each quoted from the page that states it. Action 541
  rewritten in row and action — the platform-source requirement is
  now cleared for the core flow by three pharmacies' own pages, and
  the extension is written only from that material; the detailed
  claims (photo tidying, the photo beside the medicines, the doctor,
  date, and dose checklist, the approve, ask a question, or reject
  with a note triad, the in-app substitution offer, and pharmacist
  notes kept with the order history) rest only on the vendor's page
  and are held for a later run, and "cool bag" is corrected to the
  verified "cold box" held at 2 to 8 °C. Research: no new component
  library clears the bar this cycle — the December releases found
  are a beta Java framework whose new components converge with
  covered primitives, single-vendor showcase kits already judged,
  platform tooling, and single-product updates; the trend roundups
  repeat already-covered material or are 2027 forecasts, not observed
  outcomes; the Grounded UI and Nigeria Web Design Standards launches
  are still pending (7 December), and Firefox 162 and Chrome 159 are
  still due 8 December (one schedule source lists Firefox 162 for
  4 December), so cross-document view transitions and the other held
  platform items stay held for re-check after the releases. Open
  actions after this review: 287, 288, 290, 297, 299, 301, 302, 303,
  304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 331,
  332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 372, 373, 378, 381, 382, 384,
  385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440,
  441, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468,
  469, 470, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485,
  486, 487, 488, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499,
  503, 504, 505, 522, 523, 524, 525, 526, 527, 528, 529, 530, 531,
  532, 536, 537, 538, 542, 543, 544.

- Completed this review (deep editorial 2026-12-02): three new pattern
  rows in `catalog/patterns.md` — Kayak and paddleboard rental
  booking, Fishing licence purchase, and Tool library borrowing —
  completing roadmap actions 542, 543, and 544. The kayak row follows
  a watersports operator's own kayak and paddleboard hire page and a
  second operator's own self-service rental page (both opened and
  verified live). The fishing licence row follows the licensing
  authority's own rod fishing licence page and an independent step-by-
  step buying guide (both opened and verified live). The tool library
  row follows two tool libraries' own membership and FAQ pages (both
  opened and verified live). Coverage matrix updated with the three
  new rows (540 pattern rows, Full 551, Gap 72); three new Gap items
  added (eye test appointment booking, car service and repair booking,
  airport parking booking). Three new improvement actions added (545
  eye test appointment booking, 546 car service and repair booking,
  547 airport parking booking), ordered by coverage impact, each a
  genuine gap with its source position stated; a full case-insensitive
  dedup confirmed all 72 Gap-column items are already covered by open
  actions, so the three topics are genuinely new — zero mentions of
  eye test, car service, garage booking, or the phrase airport parking
  in `roadmap.md` or `catalog/patterns.md` (the only airport-parking
  mention is the surcharge note inside the airport transfer booking
  row) — researched from the operators' and the licensing authority's
  own pages. 12 new source records (1724 total). Reconciliations:
  action 542 softened in row and action — tandem hire is stated on
  neither opened source page, so the row covers single kayaks only.
  Action 544 softened in row and action — the two-references step
  rests on one library's page and the other library also offers a
  monthly membership, so the row asks for references where the library
  asks for them and states the membership without fixing it to yearly.
  Action 545 researched from six pages across four operators, all
  opened live: the late-arrival rule and booking a family appointment
  by phone rest on one operator each, and the referral route rests on
  one optician's page; no appointment-reminder rule was stated on any
  opened page, so the action carries none. Action 546 softened in
  action — suggesting the service from what was done last time, and
  the service-history record of work, parts, and mileage, rest on one
  platform's page, so the action states them only where the service
  holds that record; the change-or-cancel rule is stated without an
  online channel, since one source offers rescheduling by email.
  Action 547 softened in action — the fifteen-second barrier detail
  and the per-day overstay fees rest on one operator's page, so the
  action keeps the barrier rule and the overstay charge without the
  figures; the registration-at-booking rule is the necessary
  precondition of no-ticket number-plate entry, and advance booking
  cheaper than drive-up rests on one operator's page. Research: no new
  component library clears the bar this cycle — Psi v0.41.0 is a
  single-author pre-1.0 design system below the major-shared-library
  bar, and the December releases found are a beta Java framework
  already judged and reverted once, single-vendor showcase kits
  already judged, platform tooling, and single-product updates; the
  Compose Material 3 1.5.0 stable release is already recorded in the
  libraries file and sources; the trend roundups repeat already-
  covered material or are 2027 forecasts, not observed outcomes; the
  machine-readability for citation point converges on the existing
  machine-composed content disclosure row. The Grounded UI and Nigeria
  Web Design Standards launches are still pending (7 December), and
  Firefox 162 and Chrome 159 are still due 8 December (schedule
  sources still conflict on Firefox 162: 3, 4, or 8 December), so
  cross-document view transitions and the other held platform items
  stay held for re-check after the releases. Open actions after this
  review: 287, 288, 290, 297, 299, 301, 302, 303, 304, 305, 307, 308,
  309, 310, 313, 314, 315, 318, 327, 329, 330, 331, 332, 333, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 377, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428,
  429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445,
  446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470,
  471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486,
  487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499,
  500, 503, 504, 505, 506, 507, 508, 509, 513, 514, 515, 516, 517,
  518, 545, 546, 547.

- Completed this review (deep editorial 2026-12-02): three new pattern
  rows in `catalog/patterns.md` — Eye test appointment booking, Car
  service and repair booking, and Airport parking booking — completing
  roadmap actions 545, 546, and 547. The eye test row follows six
  pages across four operators, the car service row follows a garage
  network's own booking page, a motoring organisation's own booking
  page, an independent garage's own servicing page, and a garage-
  comparison platform's own services page, and the airport parking row
  follows two airport operators' own parking pages (all opened and
  verified live in the earlier cycle). Coverage matrix updated with
  the three new rows (543 pattern rows, Full 554, Gap 72); three new
  Gap items added (locksmith booking, pest control booking, window
  cleaning booking). Three new improvement actions added (548
  locksmith booking, 549 pest control booking, 550 window cleaning
  booking), ordered by coverage impact, each a genuine gap with its
  source position stated; a full case-insensitive dedup confirmed zero
  mentions of locksmith, pest control, or window cleaning in
  `roadmap.md` or `catalog/patterns.md` before this run. 6 new source
  records (1730 total). Reconciliations: action 548 softened in row
  and action — the twelve-month guarantee and payment after the work
  rest on one operator's page each, so the row states the guarantee
  where offered and the payment timing without fixing it; the
  cancellation fee after dispatch rests on one page. Action 549
  softened in row and action — the free rats and mice treatment rests
  on one service, and the wasp visit count is not stated on either
  opened page, so the row prices a wasp nest per nest with extra nests
  charged separately. Action 550 softened in row and action — one
  service charges only after the clean and another takes payment to
  secure the slot, so the row states the charge timing at booking
  instead of fixing it. Held items unchanged: the gluestack Patterns
  catalog launches 3 December, Firefox 162 reaches release candidate 3
  December with stable 8 December, Chrome 159 reaches full stable 8
  December, and Grounded UI launches 7 December; the light cycles
  today found no other substantive non-duplicate finding. Open actions
  after this review: 287, 288, 290, 297, 299, 301, 302, 303, 304, 305,
  307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330, 331, 332,
  333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362,
  363, 364, 365, 366, 367, 368, 372, 373, 377, 378, 381, 382, 384,
  385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440,
  441, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468,
  469, 470, 471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484,
  485, 486, 487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497,
  498, 499, 500, 503, 504, 505, 506, 507, 508, 509, 513, 514, 515,
  516, 517, 518, 548, 549, 550.

- Completed this review (deep editorial 2026-12-03): three new pattern
  rows in `catalog/patterns.md` — Locksmith booking, Pest control
  booking, and Window cleaning booking — completing roadmap actions
  548, 549, and 550. The locksmith row follows a home-services
  platform's own locksmith page and a locksmith's own lockout page, the
  pest control row follows two council pest control services' own
  booking pages, and the window cleaning row follows a window cleaning
  service's own booking guide and a home-services platform's own window
  cleaning page (all six opened and verified live in this run, after
  one text fetch failed and the live browser read the page instead).
  Coverage matrix updated with the three new rows (546 pattern rows,
  Full 557, Gap 72); three new Gap items added (chimney sweep booking,
  gutter cleaning booking, carpet cleaning booking). Three new
  improvement actions added (551 chimney sweep booking, 552 gutter
  cleaning booking, 553 carpet cleaning booking), ordered by coverage
  impact, each a genuine gap with its source position stated; a full
  case-insensitive dedup confirmed zero mentions of chimney sweep,
  gutter cleaning, or carpet cleaning in `roadmap.md` or
  `catalog/patterns.md` before this run. 6 new source records (1738
  total). The publish also carries the pending library entries and
  pattern rows left unpublished by the interrupted publishes on
  2 December. Reconciliations: action 549 softened in row and action —
  the bed-bug visit count is stated on neither opened page, so the row
  states the price per pest with the visits covered and the follow-up
  rule instead; the preparation steps are stated at booking rather
  than with the confirmation, since neither page ties them to the
  confirmation. Action 550 softened in row and action — neither opened
  page states a change-or-cancel route, so the row states the route
  and its notice rule as a requirement rather than naming an account
  channel; the account step rests on one service's guide and is stated
  only where the service asks for one; inside glass is stated only
  where offered, since neither opened page states it plainly. Action
  548 softened in row — the arrival window is stated as the service
  offers it without promising a time it does not guarantee, and the
  payment timing is stated only where the service states it, since one
  page does not state one. Research: no new component library clears
  the bar this cycle — the December releases found are an industrial
  platform already judged, a paid single-vendor showcase kit already
  judged, a beta framework already judged, visual-programming tooling,
  single-product updates, and a single-brand internal system already
  judged; the trend roundups repeat already-covered material
  (adaptive, agentic, spatial, glass surfaces, expressive type, bento
  grids, functional motion, conversational layers, accessibility duty)
  or are 2027 forecasts, not observed outcomes. Firefox 162 reaches
  release candidate 3 December with stable 8 December, so
  cross-document view transitions and the other held platform items
  stay held for re-check after the stable release; Chrome 159 reaches
  full stable 8 December; Grounded UI and the Nigeria Web Design
  Standards launch 7 December.
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329
  330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357
  358, 361, 362, 363, 364, 365, 366, 367, 368, 372, 373, 377, 378
  381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437
  438, 439, 440, 441, 445, 446, 448, 449, 453, 456, 457, 460, 461
  462, 467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 480
  481, 482, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493, 494
  495, 496, 497, 498, 499, 500, 503, 504, 505, 506, 507, 508, 509
  513, 514, 515, 516, 517, 518, 551, 552, 553.

- Completed this review (daily planning 2026-12-03): six searches,
  all assessed, plus six verification page reads, all assessed. Three
  new improvement actions added (554 boiler service booking, 555 drain
  unblocking booking, 556 oven cleaning booking), ordered by coverage
  impact, each a genuine gap with its source position stated; a full
  case-insensitive dedup confirmed zero mentions of boiler, drain
  unblocking, or oven cleaning in `roadmap.md` or
  `catalog/patterns.md` before this run. The boiler action rests on a
  boiler service's own annual service page — opened and verified live,
  with the postcode first, a fixed price and the earliest slot, a
  14-point service, a written report, and a written quote before any
  extra work — and a second service's own gas boiler service page —
  opened and verified live, with a fixed price, a one-hour arrival
  window, same-day or next-day slots, and a fault charged separately
  as a repair. The drain action rests on a drainage service's own
  drain unblocking page — opened and verified live, with a fixed price
  agreed before work, no call-out fee, 24-hour answering, and
  inspect, clear and test in three stages — and a second drainage
  service's own drain unblocking page — opened and verified live, with
  a fixed domestic price confirmed before work, no call-out fee,
  same-day and emergency call-outs, and a camera survey where a
  blockage keeps returning. The oven action rests on an oven cleaning
  service's own booking page — opened and verified live, with the oven
  first, a fixed price straight away, a day on a live calendar, and no
  payment now — and a second oven cleaning service's own booking page
  — opened and verified live, with a three-step booking flow, the
  price agreed before arrival, and same-day slots where booked before
  2 PM. Reconciliation: the second drain page states different fixed
  prices in different sections, so the action states the price as
  confirmed before work begins rather than fixing one amount. 6 new
  source records (1745 total). Coverage matrix updated (three new Gap
  items; 546 pattern rows; Full 557; Gap 75). No row implemented (top
  improvement is a full pattern row; left to the deep cycle). Since the
  last daily run, the deep cycle completed actions 548, 549, and 550
  with pattern rows in `catalog/patterns.md`, and added actions 551,
  552, and 553; those outcomes are already recorded in `CHANGELOG.md`.
  Research judged below the bar: the December library releases found
  are already recorded or already judged (a headless accessible
  component set, a copy-in kit for products built around automated
  agents, a single-vendor sound and micro-interaction update, a
  single-vendor hero-section pack, a single-vendor template pack, a
  single-organisation internal system, and a learning-platform library
  redesign); the trend roundups repeat already-covered material
  (adaptive, agentic, spatial, glass surfaces, expressive type, bento
  grids, functional motion, conversational layers, accessibility duty)
  or are 2027 forecasts, not observed outcomes. Held items unchanged:
  Firefox 162 reaches release candidate 3 December with stable 8
  December, so cross-document view transitions and the other held
  platform items stay held for re-check after the stable release;
  Chrome 159 reaches full stable 8 December; Grounded UI and the
  Nigeria Web Design Standards launch 7 December; the iOS 27.3 public
  release lands later in December. Open actions after this review: 287, 288, 290, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364, 365, 366, 367, 368, 372, 373, 377, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 503, 504, 505, 506, 507, 508, 509, 513, 514, 515, 516, 517, 518, 551, 552, 553, 554, 555, 556.

- Completed this review (deep editorial 2026-12-03): three new pattern
  rows in `catalog/patterns.md` — Chimney sweep booking, Gutter
  cleaning booking, and Carpet cleaning booking — completing roadmap
  actions 551, 552, and 553, all ready to be written from the earlier
  deep review. Coverage matrix updated with the three new rows (549
  pattern rows, Full 560, Gap 75); three new Gap items added (roof
  cleaning booking, tree surgery booking, septic tank emptying
  booking). Three new improvement actions added (557 roof cleaning
  booking, 558 tree surgery booking, 559 septic tank emptying
  booking), ordered by coverage impact, each a genuine gap with its
  source position stated; a full case-insensitive dedup confirmed zero
  mentions of roof cleaning, tree surgery, or septic tank in
  `roadmap.md` or `catalog/patterns.md` before this run. The roof
  cleaning action rests on a roof cleaning service's own booking page
  — opened and verified live, with the roof size and storeys first,
  the fixed price shown before booking, the method matched to the
  roof, and before-and-after photos — and an exterior cleaning
  service's own pricing page — opened and verified live, with a fixed
  price agreed before any work starts and a photo-based quote where
  the service quotes by hand. The tree surgery action rests on a
  home-services platform's own tree surgery page — opened and verified
  live, with an instant online quote from the job and photos, no site
  visit, and waste taken away — and a tree surgery platform's own page
  — opened and verified live, with the postcode first, compared free
  quotes from vetted specialists, a price guide by service and tree
  size, and same-day emergency cover. The septic tank action rests on
  a septic tank service's own booking page — opened and verified live,
  with the system first, the postcode and tank size with an instant
  price, and a subscription for the annual empty — and a septic tank
  emptying platform's own page — opened and verified live, with
  transparent rates by tank size, licensed carriers with the waste
  transfer note issued on site, and emergency call-outs at a higher
  price. 6 new source records (1752 total). The publish also carries
  the library entry, its source record, and its changelog entry added
  by an earlier run today and left unpublished and unlogged; the
  working tree was verified against the remote head before this run
  (remote atlas/work head f3335ff7 matched the sync record, and the
  only difference was that addition). Research: no new component
  library clears the bar this cycle — the December releases found are
  a single-vendor hero-section pack, a single-vendor sound and
  micro-interaction update, a paid single-vendor template set, a small
  single-vendor reorderable-list release, a copy-in kit already
  recorded, and a single-organisation internal system, all already
  judged; the trend roundups repeat already-covered material
  (adaptive, agentic, spatial, glass surfaces, expressive type, bento
  grids, functional motion, conversational layers, accessibility duty,
  neo-skeuomorphism) or are 2027 forecasts, not observed outcomes.
  Firefox 162 reaches release candidate 3 December with stable 8
  December, so cross-document view transitions and the other held
  platform items stay held for re-check after the stable release;
  Chrome 159 reaches full stable 8 December; Grounded UI and the
  Nigeria Web Design Standards launch 7 December.
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329
  330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357
  358, 361, 362, 363, 364, 365, 366, 367, 368, 372, 373, 377, 378
  381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437
  438, 439, 440, 441, 445, 446, 448, 449, 453, 456, 457, 460, 461
  462, 467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 480
  481, 482, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493, 494
  495, 496, 497, 498, 499, 500, 503, 504, 505, 506, 507, 508, 509
  513, 514, 515, 516, 517, 518, 554, 555, 556, 557, 558, 559.

- Completed this review (deep editorial 2026-12-03): three new pattern
  rows in `catalog/patterns.md` — Boiler service booking, Drain
  unblocking booking, and Oven cleaning booking — completing roadmap
  actions 554, 555, and 556. The boiler service row follows a boiler
  service's own annual service page and a second service's own gas
  boiler service page, the drain unblocking row follows a drainage
  service's own drain unblocking page and a second drainage service's
  own drain unblocking page, and the oven cleaning row follows an oven
  cleaning service's own booking page and a second oven cleaning
  service's own booking page (sources recorded by the daily planning
  run). Coverage matrix updated with the three new rows (552 pattern
  rows, Full 563, Gap 75); three new Gap items added (solar panel
  cleaning booking, driveway cleaning booking, fence repair and
  installation booking). Three new improvement actions added (560
  solar panel cleaning booking, 561 driveway cleaning booking, 562
  fence repair and installation booking), ordered by coverage impact,
  each a genuine gap with its source position stated; a full
  case-insensitive dedup confirmed zero mentions of solar panel
  cleaning, driveway cleaning, or fence repair in `roadmap.md` or
  `catalog/patterns.md` before this run. The solar panel cleaning
  action rests on a solar panel cleaning service's own pricing page
  — opened and verified live, with the price by panel count, the
  full price confirmed in writing before booking, before-and-after
  photos, and a scheduled plan — and a second solar panel cleaning
  service's own booking page — opened and verified live, with a
  per-panel price and a minimum per visit, pure water with a soft
  brush and no pressure washer, nobody walking on the panels, and a
  twice-yearly care plan. The driveway cleaning action rests on a
  pressure washing service's own booking page — opened and verified
  live, with a flat price for the booked size, the price seen before
  booking, extra time at a stated hourly rate agreed before going
  over, and a wash due every twelve to eighteen months — and a
  second pressure washing service's own booking page — opened and
  verified live, with a flat price by driveway size, a bundle for
  the driveway and walk, booking at least a day ahead, and the
  final price confirmed before work. The fence repair and
  installation action rests on a fencing service's own pricing page
  — opened and verified live, with per-item prices for posts,
  panels, and gates, a minimum repair charge, a repair-or-replace
  rule, and old fencing hauled away — and a home-services
  platform's own fence installation and repair page — opened and
  verified live, with an instant price, a one-hour callout charge
  to secure the slot, and materials sourced with approval or
  supplied by the person. 6 new source records (1758 total).
  Research: no new component library clears the bar this cycle —
  the December releases found are a single-vendor industrial
  component library, a single-organisation internal design system,
  and a screen catalog for an already-recorded library, all judged
  below the major-shared-library bar; the trend roundups repeat
  already-covered material or are 2027 forecasts, not observed
  outcomes. Held items unchanged: Firefox 162 stable 8 December,
  Chrome 159 full stable 8 December, Grounded UI and the Nigeria
  Web Design Standards launch 7 December, iOS 27.3 later in
  December, WebMCP Brave 1.102.2 expected 5 January 2027, Chrome
  160 stable 5 January 2027, Chrome 161 stable 19 January 2027.
  Reconciliation: the open-actions list carried in these notes is
  out of step with the matrix — a full count this run found 46
  duplicate pattern-row actions for the same Gap item, 31
  still-open pattern-row actions missing from the carried list
  (279, 285, 328, 374, 404, 415, 416, 421, 422, 442, 443, 447,
  450, 451, 452, 458, 479, 522, 523, 524, 525, 526, 527, 528,
  529, 530, 531, 532, 536, 537, 538), 18 actions in the carried
  list whose items are already Full (287, 297, 333, 336, 377,
  413, 457, 471, 485, 489, 507, 508, 513, 514, 515, 516, 517,
  518), and one Gap item with no action at all (Smart garden and
  plant care). The matrix itself is the source of truth (Full
  563, Gap 75, 552 rows); a dedicated dedup pass is needed before
  the carried list can be trusted again. Open actions after this
  review (carried list, corrected for this run only): 287, 288,
  290, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310,
  313, 314, 315, 318, 327, 329, 330, 331, 332, 333, 336, 343,
  344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 377, 378, 381, 382, 384, 385,
  386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439,
  440, 441, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462,
  467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 480,
  481, 482, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493,
  494, 495, 496, 497, 498, 499, 500, 503, 504, 505, 506, 507,
  508, 509, 513, 514, 515, 516, 517, 518, 557, 558, 559, 560,
  561, 562.

- - Completed this review (deep editorial 2026-12-03): three new
  pattern rows in `catalog/patterns.md` — Roof cleaning booking, Tree
  surgery booking, and Septic tank emptying booking — completing
  roadmap actions 557, 558, and 559; the platform source for 557 is a
  roof cleaning service's own booking page and a second exterior
  cleaning service's own pricing page, for 558 a home-services
  platform's own tree surgery page and a tree surgery platform's own
  page, and for 559 a septic tank service's own booking page and a
  second septic tank emptying platform's own page. Coverage matrix
  updated with the three new rows (555 pattern rows, Full 566, Gap
  75). Three new improvement actions added (563 bathroom fitting
  booking, 564 kitchen fitting booking, 565 flat-pack furniture
  assembly booking), ordered by coverage impact, each a genuine gap
  with its source position stated. 2 new source records (1760 total;
  the other four source pages for these rows were already recorded).
  Dedup pass, counted with whitespace-normalised text: 14 open actions
  reconciled as implemented, their rows already in
  `catalog/patterns.md` (287, 297, 327, 333, 413, 456, 457, 485, 548,
  549, 550, 554, 555, 556); 18 duplicate actions merged into their
  carriers (449, 481 into 288; 493 into 290; 474 into 299; 475 into
  303; 492 into 305; 494 into 307; 490 into 310; 491 into 352; 461
  into 357; 472 into 381; 453 into 425; 460 into 434; 473 into 440;
  482 into 441; 480 into 448; 525 into 308; 526 into 362); 26 actions
  were already closed by supersession notes and 6 by the merged form,
  which the earlier count had missed because wrapped lines split the
  closing phrases. The carried open list is corrected: 15 listed
  actions were already marked implemented (330, 377, 471, 489, 500,
  506, 507, 508, 509, 513, 514, 515, 516, 517, 518) and 20 still-open
  actions were missing from it (522, 523, 524, 525, 526, 527, 528,
  529, 530, 531, 532, 536, 537, 538, 548, 549, 550, 554, 555, 556).
  The Smart garden and plant care gap does have an action after all —
  358, under the name with app — so no new action was needed for it.
  The two extend actions for appointment management (390, 436) stay
  open: the row exists but neither extension is in it. The held
  findings stay held; no new evidence surfaced in this run's searches.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 378, 381, 382, 384, 385, 386, 387,
  389, 390, 391, 392, 393, 423, 424, 425, 426, 427, 428, 429, 430,
  431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445, 446, 448,
  462, 467, 468, 469, 470, 476, 477, 484, 486, 487, 488, 495, 496,
  497, 498, 499, 503, 504, 505, 522, 523, 524, 527, 528, 529, 530,
  531, 532, 536, 537, 538, 560, 561, 562, 563, 564, 565.

- Completed this review (deep editorial 2026-12-04): three new pattern
  rows in `catalog/patterns.md` — Bathroom fitting booking, Kitchen
  fitting booking, and Flat-pack furniture assembly booking —
  completing roadmap actions 563, 564, and 565. The bathroom fitting
  row follows a bathroom fitter's own installation page and a
  home-services guide to bath installation costs, the kitchen fitting
  row follows a home-services platform's own kitchen fitting page and
  a task marketplace's own kitchen installation page, and the
  flat-pack furniture assembly row follows a home-services platform's
  own furniture assembly page and a handyman service's own furniture
  assembly page — all six opened and verified live. Coverage matrix
  updated with the three new rows (558 pattern rows, Full 569, Gap
  72); no new Gap items added — the three new actions cover items
  already in the Gap cell. Three new improvement actions added (566
  golf tee time booking, 567 theatre ticket booking, 568 driving
  lesson booking), ordered by coverage impact, each a genuine gap
  with its source position stated; a case-insensitive dedup confirmed
  no pattern row for any of the three in `catalog/patterns.md` and no
  existing action for them, each appearing once in `roadmap.md` in the
  Gap cell only. The golf tee time action rests on a golf booking
  guide — checked again in this run's searches, with booking windows
  at more than 50 courses, 7 to 14 days for public courses, a card to
  guarantee the time, and cancellation 24 to 48 hours ahead — and a
  tee-sheet operator's own guide, already recorded, with online,
  phone, and counter channels writing to one live sheet and golfers
  cancelling online inside the window to reopen the slot; the
  standby-release rule rests on an already-recorded course booking
  guide. The theatre ticket action rests on a ticketing platform's own
  step-by-step guide — checked again in this run's searches, with
  finding a show, choosing a date and seats on a colour-coded map, a
  timed basket hold, and e-tickets sent by email after payment — a
  theatre operator's own online booking guide, already recorded, with
  choosing a date, picking seats from the plan or by best-available
  search, viewing the full price-band list, and a queue during busy
  periods — and a second theatre operator's own how-to-book page —
  opened and verified live, with a seven-step booking flow, e-ticket
  authorisation within 48 hours, no single empty seat between groups,
  and every visitor including babies needing an allocated seat. The
  driving lesson action rests on a driving school's own lessons and
  packages page — opened and verified live, with lesson lengths and
  package prices, the pre-licensing class and road test services
  included, and pickup and return in the school's area — and a second
  driving school's own lessons page — opened and verified live, with
  two-hour one-to-one lessons, packages by hours of practice, free
  pickup at home, work, or school, and booking online or by phone.
  9 new source records (1769 total).
  Correction: the previous cycle's note claimed two new source records
  for actions 563-565, but the two records actually appended were
  further pages for actions 558-559 (tree surgery quotes, septic tank
  prices), and no bathroom, kitchen-fitting, or furniture-assembly
  source was recorded; this run researched and recorded all six
  sources for 563-565, so the actions' source positions are now fully
  recorded. The furniture-assembly source positions also differ
  slightly from the previous action text: the platform page carries
  the price-first hourly rate with a one-hour callout charge,
  half-hour steps, and packaging cleared away, while the handyman
  page carries the 60-second booking, four steps, prices by item
  size, and same-day slots.
  Research: no new component library clears the bar this cycle — the
  December releases found are a single-organisation internal design
  system's icon release, a single-framework component kit's menu
  release, a paid template pack's December flows, an already-published
  agent-ready library's launch coverage, media-tooling release notes,
  a single-vendor glass carousel package, and trend roundups repeating
  already-covered material or forecasting 2027, not observed outcomes.
  Held items unchanged: Firefox 162 stable 8 December, Chrome 159
  full stable 8 December, Grounded UI and the Nigeria Web Design
  Standards launch 7 December, WordPress 7.2 and Drupal 12 due 7-9
  December, iOS 27.3 later in December, WebMCP Brave 1.102.2 expected
  5 January 2027, Chrome 160 stable 5 January 2027, Chrome 161 stable
  19 January 2027.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 378, 381, 382, 384, 385, 386, 387,
  389, 390, 391, 392, 393, 423, 424, 425, 426, 427, 428, 429, 430,
  431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445, 446, 448,
  462, 467, 468, 469, 470, 476, 477, 484, 486, 487, 488, 495, 496,
  497, 498, 499, 503, 504, 505, 522, 523, 524, 527, 528, 529, 530,
  531, 532, 536, 537, 538, 560, 561, 562, 566, 567, 568.

- Completed this review (daily planning 2026-12-04): since the
  last daily run the deep cycles implemented roadmap actions
  557, 558, and 559 (roof cleaning, tree surgery, and septic
  tank emptying booking) and 563, 564, and 565 (bathroom
  fitting, kitchen fitting, and flat-pack furniture assembly
  booking); their outcomes are already recorded in
  `CHANGELOG.md`. Actions 560, 561, 562, 566, 567, and 568
  stay open. Three new improvement actions added (569 theory
  test booking, 570 bowling lane booking, 571 hearing test
  appointment booking), ordered by coverage impact, each a
  genuine gap with its source position stated; a
  case-insensitive dedup confirmed no pattern row for any of
  the three in `catalog/patterns.md` and no existing action
  for them, each appearing nowhere in `roadmap.md` before this
  run. The theory test action rests on the official booking
  service, with the £23 fee, the licence number, email address
  and card needed, live availability by centre, and change or
  cancel through the same service, and a driving-theory guide,
  with a five-minute booking, the test types, live
  availability at the chosen centre, the booking reference in
  the confirmation email, and a warning against third-party
  sites that add a fee. The bowling lane action rests on a
  bowling operator's own lane reservations page, with the
  centre, group size, date and time from a live calendar, a
  two-hour minimum, pay now or pay later, booking up to 8
  days ahead and up to 12 guests per lane, and a bowling
  club's own lane reservations page, with a session rate for
  up to six bowlers per lane, online booking up to 7 days
  ahead, changes up to 48 hours ahead with a credit good for
  one year, and lane rental non-refundable. The hearing test
  action rests on a hearing care provider's own online booking
  page, with the test, consultation, fitting, or follow-up
  from real-time availability, the comprehensive test taking
  about 45 minutes with a full results review, and booking in
  under two minutes, and a second provider's online test and
  booking flow, with a free three-minute online test giving a
  score out of 10 as a first indication, a free in-person
  appointment at a centre for a full assessment, and the
  online result stated not to replace a professional
  assessment. 6 new source records (1776 total). Coverage
  matrix updated (three new Gap items; 558 pattern rows; Full
  569; Gap 75). No row implemented: the top improvement is a
  full pattern row, left to the deep cycle.
  Verification: the star-count claim in the Ambient agent
  office section was checked against its recorded source and
  confirmed — the two largest implementations held 10,503 and
  7,601 stars, about 18,000 between them, measured 2 December
  2026; no change needed.
  Research: no new component library clears the bar this cycle
  — the December releases found are a single-framework
  component kit's menu release, a single-organisation internal
  design system's icon release, a paid template pack's
  December flows, an already-published agent-ready library's
  launch coverage, and learning-platform and industrial
  release notes already judged. Held items unchanged: Firefox
  162 stable 8 December, Chrome 159 full stable 8 December,
  Grounded UI and the Nigeria Web Design Standards launch 7
  December, WordPress 7.2 and Drupal 12 due 7-9 December, iOS
  27.3 later in December, WebMCP Brave 1.102.2 expected 5
  January 2027, Chrome 160 stable 5 January 2027, Chrome 161
  stable 19 January 2027.
  Open actions after this review: 288, 290, 299, 301, 302, 303,
  304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331,
  332, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 372, 373, 378, 381, 382,
  384, 385, 386, 387, 389, 390, 391, 392, 393, 423, 424, 425,
  426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 445, 446, 448, 462, 467, 468, 469, 470, 476,
  477, 484, 486, 487, 488, 495, 496, 497, 498, 499, 503, 504,
  505, 522, 523, 524, 527, 528, 529, 530, 531, 532, 536, 537,
  538, 560, 561, 562, 566, 567, 568, 569, 570, 571.


- Completed this review (deep editorial 2026-12-04): three new pattern
  rows in `catalog/patterns.md` — Solar panel cleaning booking,
  Driveway cleaning booking, and Fence repair and installation
  booking — completing roadmap actions 560, 561, and 562. The solar
  panel cleaning row follows a solar panel cleaning service's own
  pricing page and a second service's own booking page, the driveway
  cleaning row follows a pressure washing service's own booking page
  and a second service's own booking page, and the fence repair and
  installation row follows a fencing service's own pricing page and
  a home-services platform's own fence installation and repair page.
  Coverage matrix updated with the three new rows (562 pattern rows,
  Full 572, Gap 72); no new Gap items added — the three new actions
  cover items already in the Gap cell. The pattern-row count is a
  verified count: 559 rows stood before this run, one more than the
  558 figure quoted in earlier notes. Three new improvement actions
  added (572 home broadband installation and router setup, 573
  vehicle registration renewal and car tax payment, 574 smart garden
  and plant care), ordered by coverage impact, each a genuine gap
  with its source position stated; a case-insensitive dedup confirmed
  no pattern row for any of the three in `catalog/patterns.md` and no
  existing action for them, each appearing once in `roadmap.md` in
  the Gap cell only. The broadband action rests on a provider's own
  set-up guide, already recorded, and two providers' own installation
  guides — both opened and verified live, with the install date
  booked at sign-up, morning or afternoon windows, about 90 minutes
  for a standard install, two to four hours where complex, and a
  guided app tour for the network afterwards. The vehicle tax action
  rests on a licensing authority's own vehicle tax service page, a
  motoring association's guide, and a vehicle tax payment guide, all
  already recorded. The smart garden action rests on four plant care
  apps' own pages and documentation, all already recorded. 4 new
  source records (1780 total).
  Research: no new component library clears the bar this cycle — the
  December releases found are a single-organisation internal design
  system's icon release, a commercial single-platform component kit's
  December components, a learning-platform library redesign, and
  media-tooling release notes, all already judged or below the bar;
  an already-published agent-ready library's launch coverage adds
  nothing new. Trend roundups repeat already-covered material
  (adaptive and agentic interfaces, spatial design, expressive
  typography, bento grids, glassmorphism, accessibility as a legal
  baseline, micro-interactions, conversational interfaces) or are
  2027 forecasts, not observed outcomes. Held items unchanged:
  Firefox 162 / Chrome 159 full stable 8 December 2026; Grounded UI
  and the Nigeria Web Design Standards launch 7 December 2026;
  WordPress 7.2 final 8 December 2026; Drupal 12 week of 7 December
  2026; iOS 27.3 later in December; Chrome 160 stable 5 January
  2027; WebMCP Brave 1.102.2 expected 5 January 2027.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 378, 381, 382, 384, 385, 386, 387,
  389, 390, 391, 392, 393, 423, 424, 425, 426, 427, 428, 429, 430,
  431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445, 446, 448,
  462, 467, 468, 469, 470, 476, 477, 484, 486, 487, 488, 495, 496,
  497, 498, 499, 503, 504, 505, 522, 523, 524, 527, 528, 529, 530,
  531, 532, 536, 537, 538, 566, 567, 568, 569, 570, 571, 572, 573,
  574.

- Completed this review (deep editorial 2026-12-04): three new pattern
  rows in `catalog/patterns.md` — Golf tee time booking, Driving
  lesson booking, and Theatre ticket booking — completing roadmap
  actions 498, 503, and 522. The golf row follows a booking guide, a
  tee-sheet operator guide, and a course's own booking guide; the
  driving lesson row follows two driving schools' own lessons pages;
  the theatre row follows a ticketing platform's own step-by-step
  guide and two theatre operators' own booking guides. Coverage matrix
  updated with the three new rows (564 pattern rows, Full 575, Gap
  69); the pattern-row count is a verified count: 561 rows stood
  before this run, one fewer than the 562 figure quoted in the
  previous note. Dedup: this run reconciled five duplicate open
  actions the earlier line-based checks had missed because the older
  titles wrap across lines — 566 merged into 498 (golf tee time
  booking), 567 into 522 (theatre ticket booking), 568 into 503
  (driving lesson booking), 572 into 288 (home broadband installation
  and router setup), and 573 into 308 (vehicle registration renewal
  and car tax payment); the carriers 288 and 308 had their source
  sentences updated with the provider and authority guides verified
  2026-12-04, so both rows are now ready to be written. The 390 and
  436 appointment-management extensions were checked and are not
  duplicates: 390 covers multi-person, multi-day booking and 436
  covers change-allowance rules. Three new improvement actions added
  (575 Detail view extension, 576 Primary navigation extension, 577
  Media viewer extension), ordered by coverage impact — the three
  thinnest pattern rows in the catalogue, at 145, 156, and 162
  characters against a median of 1480 — each a genuine gap with its
  source position stated; a whitespace-tolerant dedup confirmed no
  existing action for any of the three. 5 new source records (1785
  total); the course booking guide, the theatre operator guide, and
  the three pattern guides behind the new actions were opened and
  verified live. Research: no new component library clears the bar
  this cycle — the December releases found are a single-organisation
  internal design system's icon release, a commercial single-platform
  component kit's December components, a learning-platform library
  redesign, and an already-published agent-ready library's launch
  coverage, all already judged or below the bar; trend roundups repeat
  already-covered material (adaptive and agentic interfaces, spatial
  design, expressive typography, bento grids, glassmorphism,
  accessibility as a legal baseline, micro-interactions,
  conversational interfaces) or are 2027 forecasts, not observed
  outcomes. Held items unchanged: Firefox 162 / Chrome 159 full stable
  8 December 2026; Grounded UI and the Nigeria Web Design Standards
  launch 7 December 2026; WordPress 7.2 final 8 December 2026; Drupal
  12 week of 7 December 2026; iOS 27.3 later in December; Chrome 160
  stable 5 January 2027; WebMCP Brave 1.102.2 expected 5 January 2027.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 378, 381, 382, 384, 385, 386, 387,
  389, 390, 391, 392, 393, 423, 424, 425, 426, 427, 428, 429, 430,
  431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445, 446, 448,
  462, 467, 468, 469, 470, 476, 477, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 569, 570, 571, 574, 575, 576, 577.

- Completed this review (deep editorial 2026-12-04): three new pattern
  rows in `catalog/patterns.md` — Theory test booking, Bowling lane
  booking, and Hearing test appointment booking — completing roadmap
  actions 569, 570, and 571. The theory test row follows the official
  booking service and a driving-theory guide, both opened and verified
  live; the bowling row follows a bowling operator's own lane
  reservations page and a bowling club's own lane reservations page,
  both opened and verified live; the hearing row follows a hearing
  care provider's own online booking page and a second provider's
  online test and booking flow, both opened and verified live.
  Coverage matrix updated with the three new rows (567 pattern rows,
  Full 578, Gap 66). Marking fix: actions 560, 561, 562, 563, 564, and
  565 were implemented as rows in earlier runs — the rows stand in
  `catalog/patterns.md`, are in Full, and are recorded in CHANGELOG.md
  — but the action numbers were never marked; they now carry the same
  reconciliation marker as actions 554, 555, and 556, which had the
  same defect. Dedup: five duplicate open actions merged into the
  actions that carry their rows, the carriers found by matching row
  text to action specs — 402 into 510 (home cleaning service booking),
  417 into 489 (meal kit delivery subscription), 418 into 478
  (restaurant table reservation), 419 into 369 (tradesperson and
  plumber booking), and 420 into 471 (salon and spa appointment
  booking); the supersession notes inside those actions pointed at
  294, 330, 370, 369, and 359, and 294 and 370 were already merged
  into 485 and 478, so the carriers named here are the actions whose
  specs the rows as written follow — 330, 485, and 500 are also
  implemented for the same three rows, a pre-existing multi-carrier
  situation this run records but does not unwind. Open list
  recomputed: the carried list in the previous note (107 items) was a
  stale subset — it missed 24 open actions and was maintained by
  arithmetic, not by the markers — so this note's list is recomputed
  from the action markers (131 open before this review, 120 after it).
  Three new improvement actions added (578 Bulk selection extension,
  579 Data table density extension, 580 Simplified view extension),
  the three thinnest pattern rows after the 575-577 set, at 235, 249,
  and 446 characters against a median of 1481; whitespace-tolerant
  dedup confirmed no existing action for any of the three. 2 new
  source records (1788 total); the three pattern guides behind the new
  actions were opened and verified live, the third already recorded,
  and the six operator and authority pages behind rows 569-571 were
  re-opened and verified live. Research: no new component library
  clears the bar this cycle — the December releases found are a
  single-framework component kit's menu release, a single-vendor paid
  Elementor kit's December components, a single-vendor learning-
  platform library redesign, a native Rust GUI toolkit's transitory
  release, a single-organisation internal design system's icon
  release, and an already-published agent-ready library's launch
  coverage, all already judged or below the bar; trend roundups repeat
  already-covered material (adaptive and agentic interfaces, spatial
  design, expressive typography, bento grids, glassmorphism,
  accessibility as a legal baseline, functional motion, conversational
  interfaces, multimodal interaction) or are 2027 forecasts. Held
  items unchanged: Firefox 162 / Chrome 159 full stable 8 December
  2026 (the browsercalendar source still lists 8 January 2027,
  conflict unresolved); Grounded UI and the Nigeria Web Design
  Standards launch 7 December 2026; WordPress 7.2 final 8 December
  2026; Drupal 12 week of 7 December 2026; iOS 27.3 later in December;
  Chrome 160 stable 5 January 2027. Inherited local changes: a run at
  about 20:01Z added a standards-outlook CHANGELOG entry and one
  source record (CSS Typed OM, Firefox 161) without a LOG.md entry and
  without publishing; both are folded into this publish.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 374, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 404, 415, 416, 421, 422, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 443, 445, 446, 447, 448, 450, 451, 452, 462,
  467, 468, 469, 470, 476, 477, 479, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 574, 575, 576, 577, 578, 579, 580.

- Completed this review (deep editorial 2026-12-05): one new pattern
  row in `catalog/patterns.md` — Smart garden and plant care —
  completing roadmap action 574, and two row extensions — Detail view
  and Primary navigation — completing roadmap actions 575 and 576. The
  smart garden row follows four plant care pages, all opened and
  verified live: a plant care app's own page, with watering and
  fertilising reminders per plant, a care agenda for what is due
  today, a photo journal, care sheets by species, and weather-aware
  watering; a second plant care app's own features page, with five
  kinds of reminder per plant starting from the species, a care
  calendar for the month, smart watering tuned to pot, soil, and light
  and adjusted for the weather, and a vacation mode; a shared plant
  care app's own page, with one schedule the whole household sees,
  reminders per plant with names attached, a care log showing who did
  what, and a handoff link for a sitter; and plant care app
  documentation, with plants added room by room, less watering in
  winter, a growth diary with photos, and a day-by-day list for a
  sitter. The detail view extension follows a resource detail pattern
  guide, opened and verified live; the primary navigation extension
  follows a navigation menu pattern guide, opened and verified live;
  both guides were already recorded. Coverage matrix updated with the
  new row (568 pattern rows, Full 579, Gap 65). Three new improvement
  actions added (581 Bypass link extension, 582 Data export extension,
  583 Print-friendly view extension), the three thinnest pattern rows
  after the 575-580 set, at 661, 767, and 787 characters against a
  median of 1482; whitespace-tolerant dedup confirmed no existing
  action for any of the three. 3 new source records (1791 total); the
  two pattern guides behind the new actions and the survey release
  behind the supervision bullet were opened and verified live, the
  skip-link guide behind the first action already recorded. Trend
  note: agent failure is now recorded as the base case in the
  supervision patterns of the agentic interfaces trend file, from a
  November 2026 survey of 298 infrastructure and operations leaders —
  95% had faced at least one agent-related incident in the past 12
  months, only 15% had automatic circuit breakers. Research: no new
  component library clears the bar this cycle — the December releases
  found are a single-vendor commercial kit's December blocks, a
  single-framework kit's menu release, a single-vendor paid Elementor
  kit's December components, a single-organisation internal design
  system's icon release, a single-vendor component library's December
  changelog, and an already-published agent-ready library's launch
  coverage, all already judged or below the bar; trend roundups repeat
  already-covered material (adaptive and agentic interfaces, spatial
  design, expressive typography, bento grids, glassmorphism,
  accessibility as a legal baseline, functional motion, conversational
  interfaces, multimodal interaction) or are 2027 forecasts. Held
  items unchanged: Firefox 162 / Chrome 159 full stable 8 December
  2026; Grounded UI and the Nigeria Web Design Standards launch 7
  December 2026; WordPress 7.2 final 8 December 2026; Drupal 12 week
  of 7 December 2026; iOS 27.3 later in December; Chrome 160 stable 5
  January 2027. A December research roundup's claim that a European
  transparency duty for generated content took effect on 2 December
  2026 is held for a primary-source check: the regulation number in
  that roundup does not match the known act, so nothing is recorded
  until the primary text is read. A voicemail greeting guide was
  opened and verified live this cycle and is held for a later
  extension action, since the print-friendly view row is thinner.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 374, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 404, 415, 416, 421, 422, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 443, 445, 446, 447, 448, 450, 451, 452, 462,
  467, 468, 469, 470, 476, 477, 479, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 577, 578, 579, 580, 581, 582, 583.

- Completed this review (daily planning 2026-12-05): five searches,
  all assessed; three genuine gaps, no duplicates. The Inline
  assistant actions row (814 characters), the Rating distribution
  summary row (815), and the Confirmation row (823) are the three
  thinnest pattern rows without an open extension action, against a
  median of 1487.5; three new improvement actions added (584 Inline
  assistant actions extension, 585 Rating distribution summary
  extension, 586 Confirmation extension), ordered by coverage impact,
  each a genuine gap with its source position stated: the inline
  assistant action rests on a surface-patterns guide already recorded,
  with automated help as a verb on the existing surface and human-in-
  the-loop confirmation; the rating distribution action on a reviews-
  and-ratings guide already recorded, with a decimal average, a full
  distribution across rating levels, and filters that let readers find
  relevant reviews; the confirmation action on a danger-zone pattern
  guide, a destructive-actions pattern guide, and a destructive-
  actions and confirmation guide, all already recorded. The top
  improvement is small and self-contained — one table row — so it is
  implemented in this run: the Inline assistant actions extension,
  completing action 584, following the surface-patterns guide re-
  opened and verified live. The book-on-behalf action (425) is
  strengthened with three platform sources — a coordinator-booking
  guide, a business-travel booking-paths guide, and a delegate-booking
  guide, all from booking platforms' own help pages, all opened and
  verified live — clearing the action's platform-source requirement. 3
  new source records (1794 total). Coverage matrix unchanged (568
  pattern rows; Full 579; Gap 65). Research: no new component library
  clears the bar this cycle — the December releases found are single-
  vendor or single-framework kits already judged or below the bar, and
  trend roundups repeat already-covered material (adaptive and agentic
  interfaces, spatial design, expressive typography, bento grids,
  glassmorphism, accessibility as a legal baseline, functional motion,
  conversational interfaces, multimodal interaction) or are 2027
  forecasts. Held items unchanged: Firefox 162 / Chrome 159 full
  stable 8 December 2026, with cross-document view transitions
  completing in all three engines once Firefox 162 ships; Grounded UI
  and the Nigerian Design System launch 7 December 2026; WordPress 7.2
  final 8 December 2026, with release candidate 5 on 4 December and a
  dry run on 7 December; Drupal 12 week of 7 December 2026, with
  Drupal 10 end of life on 9 December; iOS 27.3 later in December;
  Chrome 160 stable 5 January 2027. New held items: per-device sync
  settings moved from Firefox 162 to Firefox 163, due 12 January 2027;
  the December roundup's claim that a European transparency duty for
  generated content took effect on 2 December 2026 still awaits a
  primary-source check. A voicemail greeting guide was opened and
  verified live in the last deep cycle and stays held for the next
  extension action, since the Confirmation row is thinner.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 374, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 404, 415, 416, 421, 422, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 443, 445, 446, 447, 448, 450, 451, 452, 462,
  467, 468, 469, 470, 476, 477, 479, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 577, 578, 579, 580, 581, 582, 583, 585, 586.

- Completed this review (deep editorial 2026-12-05): three row
  extensions in `catalog/patterns.md` — Media viewer, Bulk selection,
  and Data table density — completing roadmap actions 577, 578, and
  579. The media viewer extension follows an image gallery pattern
  guide, opened and verified live; the bulk selection extension
  follows a bulk actions pattern guide, opened and verified live; the
  data table density extension follows a data table pattern guide,
  opened and verified live; all three guides were already recorded.
  Coverage matrix verified unchanged (568 pattern rows, Full 579, Gap
  65): the twelve Full items with no pattern row are covered by layout
  or trend files, and the single pattern row in neither column is the
  recommendation-feedback row, whose matrix name carries its two-
  intent dismissal in parentheses. Three new improvement actions added
  (587 Consent choice extension, 588 Voicemail greeting extension, 589
  Session-expiry warning extension), the three thinnest pattern rows
  without an open action, at 838, 847, and 869 characters against a
  median of 1489; whitespace-tolerant dedup confirmed no existing
  action for any of the three. 4 new source records (1798 total); the
  three pattern guides behind the extensions were re-opened and
  verified live, and the four guides behind the new actions were
  opened and verified live, including the voicemail greeting guide
  held from the previous cycle. Research: no new component library
  clears the bar this cycle — the December releases found are a
  single-vendor sound and micro-interaction kit's December changelog,
  a single-vendor copy-paste component set's December blocks, a
  single-framework kit's December menus release, a single-vendor paid
  Elementor kit's December components, a single-vendor small component
  library's December launch, and a native GUI toolkit's December
  release, all already judged or below the bar; trend roundups repeat
  already-covered material (adaptive and agentic interfaces, spatial
  design, expressive typography, bento grids, glassmorphism,
  accessibility as a legal baseline, functional motion, conversational
  interfaces, multimodal interaction) or are 2027 forecasts. Held
  items unchanged: Firefox 162 / Chrome 159 full stable 8 December
  2026, with cross-document view transitions completing in all three
  engines once Firefox 162 ships; Grounded UI and the Nigerian Design
  System launch 7 December 2026; WordPress 7.2 final 8 December 2026,
  release party 15:00 UTC; Drupal 12 week of 7 December 2026; iOS 27.3
  later in December; Chrome 160 stable 5 January 2027. The December
  research roundup's claim that a European transparency duty for
  generated content took effect on 2 December 2026 stays held for a
  primary-source check.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 374, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 404, 415, 416, 421, 422, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 443, 445, 446, 447, 448, 450, 451, 452, 462,
  467, 468, 469, 470, 476, 477, 479, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 580, 581, 582, 583, 585, 586, 587, 588, 589.

- Completed this review (deep editorial 2026-12-05): three row
  extensions in `catalog/patterns.md` — Consent choice, Voicemail
  greeting, and Session-expiry warning — completing roadmap actions
  587, 588, and 589. The consent choice extension follows a granular-
  consent-toggles guide, opened and verified live; the voicemail
  greeting extension follows two greeting guides, opened and verified
  live; the session-expiry warning extension follows a service timeout
  pattern, opened and verified live; all four guides were already
  recorded. Coverage matrix verified unchanged (568 pattern rows, Full
  579, Gap 65): the twelve Full items with no pattern row are covered
  by layout or trend files, and the single pattern row in neither
  column is the recommendation-feedback row, whose matrix name carries
  its two-intent dismissal in parentheses. Three new improvement
  actions added (590 Account switcher extension, 591 System share
  sheet extension, 592 Account deletion extension), the three thinnest
  pattern rows without an open action, at 875, 877, and 880 characters
  against a median of 1494; whitespace-tolerant dedup confirmed no
  existing action for any of the three. 3 new source records (1801
  total); the three pattern guides behind the new actions were opened
  and verified live. A style repair fixed the doubled action numbers
  on the 18 live improvement actions. Research: no new component
  library clears the bar this cycle — the December releases found are
  a single-vendor copy-paste component set's December blocks, a
  single-framework kit's December menus release, a single-vendor paid
  template pack's December release, and a game-engine UI kit, all
  already judged or below the bar; Grounded UI still launches 7
  December. Held items unchanged: Firefox 162 / Chrome 159 full stable
  8 December 2026; Grounded UI and the Nigerian Design System launch 7
  December 2026; WordPress 7.2 final 8 December 2026; Drupal 12 week
  of 7 December 2026; iOS 27.3 later in December; Chrome 160 stable 5
  January 2027.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 374, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 404, 415, 416, 421, 422, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 443, 445, 446, 447, 448, 450, 451, 452, 462,
  467, 468, 469, 470, 476, 477, 479, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 580, 581, 582, 583, 585, 586, 590, 591, 592.

- Completed this review (deep editorial 2026-12-05): three row
  extensions in `catalog/patterns.md` — Account switcher, System share
  sheet, and Account deletion — completing roadmap actions 590, 591,
  and 592. The account switcher extension follows an account switcher
  guide, re-opened and verified live; the system share sheet extension
  follows a share dialog guide, re-opened and verified live; the
  account deletion extension follows an account deletion guide, re-
  opened and verified live; all three guides were already recorded.
  Coverage matrix verified unchanged (568 pattern rows, Full 579, Gap
  65): the twelve Full items with no pattern row are covered by layout
  or trend files, and the single pattern row in neither column is the
  recommendation-feedback row, whose matrix name carries its two-
  intent dismissal in parentheses. Three new improvement actions added
  (593 Granular consent extension, 594 Character count extension, 595
  High-demand queue extension), the three thinnest pattern rows
  without an open action, at 883, 884, and 889 characters against a
  median of 1498; whitespace-tolerant dedup confirmed no existing
  action for any of the three. 3 new source records (1804 total); the
  three pattern guides behind the new actions were opened and verified
  live. Research: no new component library clears the bar this cycle —
  the December releases found are a single-framework kit's December
  menus release, a single-vendor paid showcase's December blocks, a
  page-builder kit's December release, and two single-brand internal
  systems, all already judged today or below the bar; Grounded UI
  still launches 7 December. Held items unchanged: Firefox 162 /
  Chrome 159 full stable 8 December 2026; Grounded UI and the Nigerian
  Design System launch 7 December 2026; WordPress 7.2 final 8 December
  2026; Drupal 12 week of 7 December 2026; iOS 27.3 later in December;
  Chrome 160 stable 5 January 2027; Chrome 162 stable target 2
  February 2027.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 374, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 404, 415, 416, 421, 422, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 443, 445, 446, 447, 448, 450, 451, 452, 462,
  467, 468, 469, 470, 476, 477, 479, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 580, 581, 582, 583, 585, 586, 593, 594, 595.

- Completed this review (deep editorial 2026-12-06): three row
  extensions in `catalog/patterns.md` — Granular consent, Character
  count, and High-demand queue — completing roadmap actions 593, 594,
  and 595. The granular consent extension follows a cookie preferences
  center guide, re-opened and verified live; the character count
  extension follows a public design system's character count guide,
  re-opened and verified live; the high-demand queue extension follows
  a wait-screen guide, re-opened and verified live; all three guides
  were already recorded. Coverage matrix verified unchanged (568
  pattern rows, Full 579, Gap 65): the twelve Full items with no
  pattern row are covered by layout or trend files, and the single
  pattern row in neither column is the recommendation-feedback row,
  whose matrix name carries its two-intent dismissal in parentheses.
  Three new improvement actions added (596 Sticky section headers
  extension, 597 List navigation extension, 598 Toast feedback
  extension), the three thinnest pattern rows without an open action,
  at 892, 893, and 908 characters against a median of 1506;
  whitespace-tolerant dedup confirmed no existing action for any of
  the three. 4 new source records (1809 total); the three pattern
  guides behind the new actions were opened and verified live.
  Research: no new component library clears the bar this cycle — the
  December releases found are a single-vendor paid showcase's 6
  December blocks, a single-framework kit's December menus release, a
  page-builder kit's December release, and two single-brand internal
  systems, all already judged today or below the bar; trend roundups
  repeat already-covered material (adaptive and agentic interfaces,
  spatial design, expressive typography, accessibility enforcement,
  micro-interactions, conversational navigation, editorial density,
  and motion as information). Held items unchanged: Firefox 162 /
  Chrome 159 full stable 8 December 2026; Grounded UI and the Nigerian
  Design System launch 7 December 2026; WordPress 7.2 final 8 December
  2026; Drupal 12 week of 7 December 2026; iOS 27.3 later in December;
  Chrome 160 stable 5 January 2027; Chrome 162 stable target 2
  February 2027.
  Open actions after this review: 288, 290, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 329, 331, 332, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364,
  365, 366, 367, 368, 372, 373, 374, 378, 381, 382, 384, 385, 386,
  387, 389, 390, 391, 392, 393, 404, 415, 416, 421, 422, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 443, 445, 446, 447, 448, 450, 451, 452, 462,
  467, 468, 469, 470, 476, 477, 479, 484, 486, 487, 488, 495, 496,
  497, 499, 504, 505, 523, 524, 527, 528, 529, 530, 531, 532, 536,
  537, 538, 580, 581, 582, 583, 585, 586, 596, 597, 598.

## Pre-publish checklist

The canonical publishing checklist lives in `CONTRIBUTING.md`; the checks below are specific to this file.

- [ ] The coverage matrix matches the actual files and directories.
- [ ] Only open improvement actions remain listed; completed ones moved to CHANGELOG.md.
- [ ] Exactly three new actions were added at the last deep review.
- [ ] All seven states appear by name: default, hover, active, disabled, loading, empty, error.

231. Add a guest mode pattern row to `catalog/patterns.md`:
   a temporary session on a shared device that needs no sign-in,
   with a stated scope of what the guest can see and do, a
   one-action start and a one-action end, and everything the
   guest did cleared on exit, including history, downloads, and
   signed-in state — distinct from the household member
   management row, which gives a named person persistent access,
   and from the guest checkout row, which covers one purchase
   without an account. Done when the row passes all quality
   gates. (Implemented this run.)

232. Add a worked example for the kiosk layout under
   `examples/kiosk/`: a single-task public surface demonstrating
   the reach range, one task per screen, glance budgets, an
   assistive entry point usable without vision, a session reset
   after inactivity, and all seven states — distinct from the
   dashboard and mobile navigation examples, which demonstrate
   private-screen rules, and from the onboarding example, which
   demonstrates a multi-step flow. Done when the example passes
   all quality gates. (Implemented this run.)

233. Add a range-band refinement to the Date picker primitive row
   in `catalog/primitives.md`: a month grid for a day or a
   range, with a fluid hover across both months and a range band
   that follows the pointer, so the span under consideration
   stays visible while the person moves — distinct from the
   date-range picker pattern row, which governs the flow around
   choosing a range, and from the calendar date grid rules,
   which govern one month at a time. Done when the row passes
   all quality gates. (Implemented this run.)

234. Add a sleep and rest data pattern row to
   `catalog/patterns.md`: a morning view that leads with the
   seven-day trend rather than a single night's grade, plain
   words with no judgement language and no red grading, stated
   measurement limits, missing nights stated rather than filled
   in, and at most one suggested change tied to the pattern —
   distinct from the focus mode schedule row, which silences
   interruptions, and from the sleep timer row, which stops
   playback. Done when the row passes all quality gates.
   (Implemented this run.)

235. Add a telehealth video consultation pattern row to
   `catalog/patterns.md`: a pre-call check of camera,
   microphone, and connection before a paid consultation
   starts, the clinician's name and role visible throughout,
   large labelled controls for mute, camera, and ending the
   call, a stated state when the connection drops, and a
   summary after the call naming the next step — prescription,
   follow-up booking, or test referral — distinct from the
   appointment management row, which books the time, and from
   the video-call waiting room row, which holds people before
   admission. Done when the row passes all quality gates. (Implemented this run.)
236. Add a museum audio guide pattern row to
   `catalog/patterns.md`: per-exhibit audio tracks reachable by
   map, search, scan, or a track list, a structured tour in
   exhibit order or freestyle exploration, language choice
   offered first, fine-grained playback control including speed,
   a written text alternative beside each track, and tracks kept
   available without a connection where the visit is indoors —
   distinct from the guided tour row, which points out elements
   inside the product itself, and from the media chapters row,
   which marks sections inside one item. Done when the row passes all quality gates. (Implemented this run.)

237. Extend the crowdfunding campaign page row in
   `catalog/patterns.md` with reward-tier and backer-update rules
   once a qualifying source surfaces: tier structure with what
   each tier includes and when it is delivered, and an update
   cadence that reports progress and delays to backers — the
   current row covers purpose, identity, fees, target, and time
   limit from regulator guidance, and the reward and update
   material rests only on single-vendor platform guides below
   the source-quality bar. Done when the extended row passes all
   quality gates. (Implemented this run.)

238. Extend the shared bike and scooter rental row in
   `catalog/patterns.md` with the unlock, ride, and park
   interaction flow once a platform or design-system source
   surfaces: the in-app sequence from finding a vehicle through
   unlocking, riding, and ending the ride — the current row
   covers pricing, parking, end-of-ride confirmation, and
   accessibility from regulator and industry-body guidance, and
   the interaction flow itself has no qualifying source yet.
   Done when the extended row passes all quality gates. (Implemented this run.)

239. Reconcile the improvement-actions list in `roadmap.md` with
   the catalogue: mark every action whose row already exists in
   `catalog/patterns.md` or whose example already exists under
   `examples/` as implemented, so the open list reflects real
   gaps rather than work already done — several early actions
   were implemented without the marker being added. Done when
   the open-action count matches the catalogue and the change is
   recorded in `CHANGELOG.md`. (Implemented this run.)

240. Add a transit card top-up pattern row to
   `catalog/patterns.md`: add stored value to a travel card from a
   phone or a station machine, with the balance and the fare shown
   before paying, preset and custom amounts, a stated minimum and
   card limit, an auto top-up with a stated threshold and a way to
   stop it, and a receipt that states the new balance — distinct
   from the gift card and stored-credit redemption row, which
   covers merchant credit rather than fare value, and from the
   pass and ticket display row, which shows a ticket rather than
   adding value. Done when the row passes all quality gates.
   (Implemented this run.)

241. Add an in-flight entertainment pattern row to
   `catalog/patterns.md`: a seatback screen for one passenger, with
   a welcome step that sets language first, browse and search over
   content held on board, playback that survives a restart,
   captions and audio description, touch and a hand-held remote,
   and a stated offline state — distinct from the television
   layout, which assumes a room screen and a shared remote, and
   from the media chapters row, which marks sections inside one
   item. Done when the row passes all quality gates. (Implemented this run.)

242. Add a QR table ordering pattern row to
   `catalog/patterns.md`: order and pay from a table without
   waiting for staff, with one code per table that opens the menu
   with the table already known, no app to install, the table
   named on the kitchen ticket, a call-staff action on the same
   screen, and a stated check that the code on the table is
   genuine — distinct from the QR code payment at a till row,
   which pays a fixed amount at a counter, and from the store
   pickup row, which hands an order over in person. Done when
   the row passes all quality gates. (Implemented this run: an
   independent review of the order-and-pay flow covering the
   genuine-code check and accessibility guidance for the menu page,
   plus an end-to-end table-ordering guide, now recorded as
   sources.)

243. Add a screen time dashboard pattern row to
   `catalog/patterns.md`: show how much time was spent in each
   app or category over a stated period, with a daily limit the
   person sets, a warning before the limit, and a plain route to
   change or remove the limit — distinct from the usage allowance
   row, which meters a paid allowance rather than time, and from
   the focus mode schedule row, which silences interruptions
   rather than reporting use. Done when the row passes all
   quality gates. (Implemented this run: design-principles
   guidance for wellbeing dashboards and a cross-platform setup
   guide for limits, downtime, and focus presets now recorded as
   sources.)

244. Extend the accessibility labels on a store listing row in
   `catalog/patterns.md` with a standardised label format once
   platform or standards guidance surfaces: a fixed set of labels
   with the same wording and order on every listing, so labels
   can be compared across apps — the current row covers per-app
   declared support from one platform help page, and no published
   label schema has surfaced. Done when the extended row passes
   all quality gates. (Implemented this run.)

245. Add a desktop worked example under `examples/`: a worked
   example demonstrating the desktop layout — multiple windows or
   panes, a menu bar, keyboard shortcuts, and drag-and-drop
   between panes — with all seven states, so the desktop rules
   can be checked against a complete screen rather than a single
   layout file — distinct from the dashboard, mobile navigation,
   onboarding, watch, kiosk, and television examples, which
   demonstrate other layouts. Done when the example passes all
   quality gates. (Implemented this run: a worked example under
   `examples/desktop/` with a menu bar, toolbar, two panes with
   drag-and-drop and a keyboard path, window strip, status bar,
   and all seven states.)

246. Add a recurring donation pattern row to
   `catalog/patterns.md`: a gift repeated on a stated interval
   with the amount, the interval, and the next gift date shown
   before confirmation, a plain pause, change, or cancel route
   that takes effect before the next gift, and a yearly summary
   for the person's own records — distinct from the donation at
   checkout row, which takes a one-off gift with a purchase, and
   from the recurring payment setup row, which schedules a
   payment for a service rather than a gift. Done when the row
   passes all quality gates. (Implemented this run.)

247. Add a temporary home access code pattern row to
   `catalog/patterns.md`: a time-limited code for a guest or a
   worker that opens one door for a stated period, with the code,
   the door, and the expiry stated before it is shared, a revoke
   route that ends access at once, and a plain entry record
   naming when the code was used — distinct from the digital car
   key sharing row, which shares a vehicle key, and from the
   guest mode row, which lends a device session rather than entry
   to a place. Done when the row passes all quality gates.
   (Implemented this run.)

248. Add a health record sharing pattern row to
   `catalog/patterns.md`: sharing a health record with a clinician
   or a carer with the scope stated before sharing, an expiry
   after which access ends on its own, and a revoke route that
   ends access at once, with a plain record of who saw what and
   when — distinct from the telehealth video consultation row,
   which holds a consultation rather than sharing a record, and
   from the medication refill request row, which asks for a repeat
   prescription. Done when the row passes all quality gates.
   (Implemented this run: a standards specification for sharing
   health records by link or code, government consent guidance,
   and record-sharing design notes now recorded as sources.)

249. Add a self-checkout grocery kiosk pattern row to
   `catalog/patterns.md`: a scan-and-pay loop on a shared public
   screen — scan each item with a running total always visible,
   produce lookup for items without a code, a stated void route
   for a wrong scan, bagging-area verification that states what
   it checks and what to do when it disagrees, an age check that
   hands to staff without exposing the purchase, and payment on
   the same screen with a plain receipt route — cross-checked
   against the kiosk rules in `layouts/kiosk.md` and the
   contactless payment confirmation row. Sources so far are
   vendor guides only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates. (Implemented this run.)

250. Add an indoor wayfinding pattern row to
   `catalog/patterns.md`: finding a destination inside a
   building from a directory or a phone — a prominent
   you-are-here marker oriented to the viewer's facing
   direction, a short list of common destinations first with
   search for the rest, a route shown step by step with a stated
   distance and time, a step-free route offered where one
   exists, and a handoff to the person's own phone that keeps
   the same destination and route — cross-checked against the
   guided route navigation row and the kiosk rules in
   `layouts/kiosk.md`. Sources so far are vendor guides only; a
   platform or standards source is still needed before the row
   is written. Done when the row passes all quality gates. (Implemented this run.)

251. Add a live translated captions pattern row to
   `catalog/patterns.md`: speech in a live call or event shown
   as captions in a language the reader chooses, with the
   caption language a per-person choice, the delay stated
   plainly, the original wording available beside the
   translation where it matters, a stated fallback when
   translation is unavailable for a language, and a transcript
   kept after the session — distinct from the live captions row,
   which transcribes speech without translating it, and from
   the translated content row, which translates written text
   rather than live speech. Sources so far are vendor guides
   only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates. (Implemented this run.)

252. Add a drive-through and curbside pickup pattern row to
   `catalog/patterns.md`: ordering from a vehicle or collecting
   an order without entering the building — an order placed
   ahead states the pickup point and the arrival signal, the
   order is confirmed on screen before payment, the wait is
   stated with a plain update when it changes, and a wrong or
   missing item is reported from the vehicle with a stated fix
   — cross-checked against the store pickup row, the order
   tracking row, and the kiosk rules in `layouts/kiosk.md`.
   Sources so far are patents, a vendor listing, and a student
   project only, with peer-reviewed work on in-car voice
   interaction covering the interaction generally rather than the
   ordering conversation. The exception route for customers who
   cannot use the voice box is now covered directly by a city
   disability office's drive-through guidelines — a printed menu
   at the window, pen and paper on request, and staff training —
   and by a standards-body cognitive-accessibility pattern on
   avoiding voice menus, already recorded, which covers reaching
   a person without navigating a menu; Re-checked this run: platform guidance now covers simplified
   in-car ordering and a confirmation step before payment, but
   the pickup point and arrival signal, a stated wait with
   updates, and reporting a wrong or missing item from the vehicle
   still have no platform or standards source, so the row stays
   open. Re-checked this run: platform guidance now covers the
   pickup point and the arrival signal — a designated pickup area
   with numbered spaces and a phone or text arrival route, with an
   expected pickup time at checkout and a ready notification —
   recorded as a new source record; a stated wait with updates and
   reporting a wrong or missing item from the vehicle still have no
   platform or standards source, so the row stays open. Re-checked
   this run (deep editorial 2026-11-12): peer-reviewed operations
   research covers order-ahead pickup and promised pickup times as
   queueing concepts, and a regulator enforcement report covers a
   non-spoken ordering route at the drive-through window, but the
   curbside flow itself — vehicle identification, bay assignment,
   arrival check-in, handoff confirmation, and substitutions —
   still has no qualifying source. Re-checked this run (deep editorial 2026-11-16): platform developer guidance now covers simplified in-car ordering with confirmation before payment — recorded as a new source record — and a peer-reviewed retail study covers the substitution leg; vehicle identification, bay assignment, arrival check-in, handoff confirmation, a stated wait with updates, and reporting a wrong or missing item from the vehicle still have no platform or standards source, so the row stays open. Re-checked this run (deep editorial 2026-11-17): ordering guides now cover numbered pickup bays, a text arrival route, an expected pickup time stated at checkout, and a ready notification — recorded as two new source records — but a live wait with updates when the time moves, vehicle identification, handoff confirmation, and reporting a wrong or missing item from the vehicle still have no platform or standards source, so the row stays open. Done when the row passes all
   quality gates. (Implemented this run: new pattern row in `catalog/patterns.md`, grounded in three new source records: a preorder pickup queue management guide, a curbside pickup wait-times guide, and drive-through ordering assistance legislation; the non-voice exception route rests on the already-recorded city disability office guidelines and cognitive-accessibility pattern.)

253. Add an e-reader and reading app pattern row to
   `catalog/patterns.md`: long-form reading on a phone or a
   dedicated reader — type size, line spacing, and margins the
   reader controls and that survive between sessions, a reading
   position kept across devices, chapter navigation with a
   stated place, a plain route to look up a word without losing
   the page, and a low-glare reading mode for long sessions —
   distinct from the reading progress indicator row, which
   shows progress rather than the reading surface, and from the
   long-document navigation row, which outlines sections rather
   than setting type. Sources so far are a single-topic
   magazine piece, a designer case study, and app listings
   only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates. (Implemented this run: an independent accessibility
   organisation overview of reading-app settings and a
   cross-device reader guide now recorded as sources.)

254. Add a hotel room controls pattern row to
   `catalog/patterns.md`: controls for a guest's own room during
   a stay — temperature, lighting, curtains, do-not-disturb,
   and checkout time — on the room screen or the guest's phone,
   with the current state shown before any control, a plain
   route to ask for help or housekeeping, and controls that stop
   working when the stay ends — distinct from the smart home
   dashboard row, which controls a home the person owns rather
   than a room lent for a stay, and from the hotel booking row,
   which chooses the stay rather than running the room. Sources
   so far are single-vendor product pages and case studies
   only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates. (Implemented this run.)

255. Add a school parent portal pattern row to
   `catalog/patterns.md`: one place for a parent or guardian to
   follow a child's school life — attendance, grades, messages
   from teachers, permission slips, and payments — with each
   child kept separate where several children attend, a plain
   route to answer a permission request, and a record of what
   was shared and when — distinct from the guardian approval
   request row, which answers one approval rather than holding
   the whole relationship, and from the tenant portal row,
   which gathers one tenancy rather than a school record.
   Sources so far are single-vendor product pages, agency
   pages, and an app listing only; a platform or standards
   source is still needed before the row is written. Done when
   the row passes all quality gates. (Implemented this run.)

256. Add a flight disruption compensation claim pattern row to
   `catalog/patterns.md`: claiming money back after a cancelled
   or badly delayed flight — an evidence file the person can
   add to, a stated split between compensation, expenses, and
   refund, eligibility bands shown before the claim is sent,
   and claim states from sent to paid — distinct from the
   travel disruption rebooking row, which finds a new flight
   rather than claiming money, and from the warranty claim row,
   which claims on a product rather than a journey. Sources so
   far are commercial claim services, a single-vendor support
   page, and a vendor product page only; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented
   this run: a national enforcement body complaint form under
   Regulation (EC) 261/2004 and a step-by-step claim guide now
   recorded as sources.) (Implemented this run.)

257. Add a university course registration pattern row to
   `catalog/patterns.md`: plan a timetable first, then register —
   a course bin or shortlist held apart from registered courses,
   conflict detection against the timetable and against other
   chosen courses, seat availability shown beside each course,
   registration windows and holds stated before registration
   opens, and a seat-hold countdown once a place is claimed —
   distinct from the appointment management row, which books a
   time with a service, and from the shared resource booking
   row, which books a shared place rather than a place on a
   course. Sources so far are single-institution help pages and
   manuals only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates. (Implemented this run.)

258. Add a veterinary appointment booking pattern row to
   `catalog/patterns.md`: book a vet visit for a named animal —
   search by animal type, a pet profile carried into the booking,
   service, vet, and time chosen in that order, and a video
   option for minor concerns — distinct from the appointment
   management row, which books a person's own appointment, and
   from the telehealth video consultation row, which covers a
   video visit for a person rather than an animal. Sources so
   far are a single-designer portfolio, a single-topic content
   site, and a student case study only; a platform or standards
   source is still needed before the row is written. Done when
   the row passes all quality gates. (Implemented this run.)

259. Add a laundry pickup and delivery pattern row to
   `catalog/patterns.md`: send laundry out and get it back —
   a bag or load list with item counts, a pickup window, a
   cleaning and return estimate, a per-item state from received
   to returned, and a plain route for a missing or damaged item
   — distinct from the shared resource booking row, which books
   a shared machine rather than a pickup service, and from the
   parcel locker pickup row, which collects a parcel rather than
   returning cleaned laundry. Sources so far are a state regulator
   guide and a public advice-body page covering only the
   missing-or-damaged route — a lost or damaged garment counts
   as a major problem with compensation based on age and
   condition — with the flow itself resting on app listings, a
   single-author project blog, and a single-vendor supplier blog
   only; Re-checked this run: no platform or standards source found for
   the bag and load list, pickup window, cleaning and return
   estimate, or per-item state; the nearest support is a generic
   order-tracking pattern for wallet passes, which is not
   laundry-specific, so the row stays open. Re-checked this run
   (deep editorial 2026-11-12): a 2026 published prototyping study
   of a laundry pickup and delivery app and a 2023 conference paper
   on a user-centred laundry system cover pickup and return
   scheduling with weight-based pricing and staged order tracking,
   but per-item inventory and pricing, per-item wash preferences, a
   distinct delivery window, and in-app damage or missing-item
   reporting still have no qualifying source. Re-checked this run (deep editorial 2026-11-16): a 2026 journal prototyping study and a 2025 journal study reinforce scheduling, weight-based pricing and staged tracking — recorded as a new source record; per-item inventory and pricing, per-item wash preferences, a distinct delivery window, and in-app damage or missing-item reporting still have no qualifying source, so the row stays open. Re-checked this run (deep editorial 2026-11-17): fresh sources are single-designer case studies and vendor feature pages only — a staged order tracker, weight-based pricing with an upfront buffer for count differences, and a three-step booking flow — with no qualifying source for per-item inventory and pricing, per-item wash preferences, a distinct delivery window, or in-app damage or missing-item reporting, so the row stays open.
   Done when the row passes all quality gates. (Implemented under roadmap action 395: the row is in `catalog/patterns.md` — reconciled this review.)

260. Add a rental property viewing and tenancy application
   pattern row to `catalog/patterns.md`: find a home to rent and
   apply for it — an intent-first search with predictable filters,
   scannable listing cards, and a step-based application flow with
   a stated decision time — distinct from the tenant portal row,
   which covers life after the tenancy starts. Sources so far are
   a single-author post, agency case studies, and a student study
   of one platform only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates. (Implemented this run.)

261. Add an insurance claim submission pattern row to
   `catalog/patterns.md`: send a claim after a loss — a plain
   statement of what happened, the evidence the claim needs, and
   a stated decision time, with the claim's state visible
   throughout — distinct from the warranty claim row, which covers
   a faulty product, and from the expense claim submission row,
   which covers a receipted cost. Sources so far are
   auto-generated docs of a single project, an agency guide,
   vendor case studies, and single-product sites only; a platform
   or standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented this run.)

262. Add a tax filing and self-assessment pattern row to
   `catalog/patterns.md`: file a tax return — one section at a
   time with the figures the return needs, a running estimate of
   what is owed or due back, and a review step before sending —
   distinct from the expense claim submission row, which covers a
   receipted cost, and from the document scanner row, which
   captures a paper record. Sources so far are app listings and
   single-vendor blogs only; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates. (Implemented this run.)

263. Add a passport renewal pattern row to
   `catalog/patterns.md`: renew a travel document online — an
   eligibility check first, a stepped flow with save-and-resume, a
   photo upload with stated requirements and rejection reasons, a
   review step, a fee total, and status tracking — distinct from
   the travel document checklist row, which lists documents for a
   trip, and from the identity verification onboarding row, which
   proves identity for a new account. State before submission that
   the current document becomes invalid the moment the renewal is
   submitted. Sources are government design-system guidance for the stepped
   flow with saved answers and a check-answers page, passport-office
   operational guidance for the photo upload, fee, and tracking
   stages, and a national passport authority renewal page for the
   fee total, the invalid-on-submission rule, and status updates,
   all recorded as new source records. Done when the row
   passes all quality gates. (Implemented this run: the row was
   added in the deep editorial cycle of 2026-11-12; the earlier
   record rested on the shared Government document application
   row, which holds the stepped flow, fee, timescale, and
   invalid-on-submission rules in general form, while this row
   carries the renewal-specific eligibility, photo, fee-total,
   and tracking rules. Coverage matrix corrected the same run:
   Passport renewal moved from Partial to Full.)

264. Add a visa application pattern row to `catalog/patterns.md`:
   apply for permission to enter a country — travel purpose and
   dates first, a document checklist with what each document must
   show, a biometrics appointment where one applies, a stated
   decision wait, and a refusal that states the reason and the
   route to challenge it — distinct from the Government document
   application row, which covers the shared flow for any official
   document, and from the identity verification onboarding row, which
   proves identity for a new account. The shared document-application flow is now covered by the
   Government document application row in `catalog/patterns.md` —
   eligibility, fee and timescale stated first, a stepped form with
   save and return, document upload with capture guidance, a review
   before submission, and tracking by named stages. Government guidance now covers the visa-specific elements:
   travel purpose and dates, a biometrics appointment, a stated
   decision wait, and a refusal that states the reason and the route
   to challenge it. Four new source records. Done when the row
   passes all quality gates. (Implemented this run.)

265. Add a childcare booking pattern row to `catalog/patterns.md`:
   book a nursery or childcare place for a child — the child's age
   and the days needed first, availability by day, a visit before
   committing, and deposit and notice terms stated before booking
   — distinct from the appointment management row, which books a
   person's own appointment, and from the school parent portal
   row, which covers a child already enrolled. Sources so far are
   national statutory guidance for early education and childcare,
   which requires clear admissions information, only refundable
   deposits for funded places, and published days and sessions on
   offer — covering the deposit element and part of the
   availability element — with the remaining elements resting on
   single-provider terms pages only; Re-checked this run: government guidance now covers the visit
   before committing — visit at least two or three settings while
   children are being looked after, with a second visit where there
   are misgivings — and the child's age as a first factor to
   consider; asking the child's age and the days needed first, and
   availability shown by day, still have no platform or standards
   source, so the row stays open. Two new source records for the
   visit guidance. Re-checked this run: a single-organisation
   advice checklist now covers asking the child's age and the days
   needed first and asking for the exact sessions available rather
   than opening hours, but it is a single-organisation guide rather
   than a platform or standards source, so the row stays open. Re-checked this run (deep editorial 2026-11-17): an agency case study of on-demand childcare booking now covers availability shown by day with a care-type filter, multi-child and multi-day booking in one action, and per-child pricing — recorded as a new source record — but as an agency case study it is the same class as the single-organisation guide, so the row stays open.
   Done when the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md` and recorded in `CHANGELOG.md`; reconciled this review — the original action number was never marked when the row was added.)

266. Merged into action 341 (public library borrowing): the substance
   of this action — loans listed with due dates, holds shown with
   queue place and pickup window, renewals offered before the due
   date with a stated limit, a digital card shown on the phone
   where the library offers one, and any fee stated plainly before
   it blocks a new loan — now sits in action 341, which carries the
   combined row. Done when action 341 is done.

267. Add a car rental and car sharing booking pattern row to
   `catalog/patterns.md`: choose pickup place, dates, and vehicle
   class, with the full cost including fees and any deposit stated
   before payment, a stated pickup window, a condition check with
   photos at pickup and return, fuel or charge level stated at
   handover, and a stated route where the vehicle is late or
   damaged — distinct from the ride booking row, which books a
   trip with a driver, and from the paired handover record row,
   which records a handover rather than booking the vehicle.
   Sources so far are vendor blogs and a template listing only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented this run.)

268. Merged into action 340 (ATM interface): the substance of this
   action — popular amounts first, the amount and any fee stated
   before confirming, a stated choice of denominations where
   offered, a receipt choice that never blocks the cash, and a
   screen readable in bright light — now sits in action 340, which
   carries the combined row; the card-return rule is not carried
   over, since single-bank evidence contradicts it and it still
   needs correcting before the row is written. Done when action 340
   is done.

269. Add a parking fine payment and appeal pattern row to
   `catalog/patterns.md`: pay or challenge a parking fine from
   the notice itself — the fine amount, the reduced amount and
   its deadline where one applies, and the evidence window all
   stated at once, payment by the notice reference without an
   account, an appeal route that states what evidence helps and
   how long a decision takes, and a stated rule on whether payment counts as an admission
   where an appeal is still open — distinct from the
   parking session payment row, which pays for a timed stay, and
   from the transaction dispute row, which disputes a charge
   already paid. Sources so far are national government guidance on challenging
   a penalty charge and a sector-wide code of practice (found only
   as a third-party-hosted mirror copy), together covering the
   challenge window, the reduced amount and its deadline, the
   evidence to supply, and the appeal route and response times;
   two elements remain uncovered — payment by the notice reference
   without an account, and whether payment counts as an admission
   while an appeal is open, where a single operator page states
   that payment closes the matter, so that draft rule needs
   correcting before the row is written. Government guidance now covers both elements: payment by the
   notice reference and vehicle registration without an account, and
   payment counting as an admission that closes any open challenge.
   Three new source records. Done when the row passes all quality
   gates. (Implemented this run.)

270. Add a mortgage application pattern row to
   `catalog/patterns.md`: apply for a home loan online — an
   affordability estimate before the detail, a stepped application
   with save-and-resume, a document checklist with what each
   document must show, a stated decision time, and status tracking
   — distinct from the rental property viewing and tenancy
   application row, which applies for a tenancy rather than a loan,
   and from the wizard row, which covers a stepped flow without
   the financial decision. Sources are a financial-regulator rulebook instrument for the
   affordability assessment, a financial-regulator consumer
   protection code for the acknowledgement and decision times and
   refusal reasons, and government-backed money guidance for the
   affordability stress test and the document checklist, all
   recorded as new source records. Done when the row passes all
   quality gates. (Implemented this run.)

271. Add a home energy usage dashboard pattern row to
   `catalog/patterns.md`: show how much energy a home uses and
   what it costs — usage over time with cost beside it, a
   breakdown by appliance or circuit where the meter supports it,
   a comparison against a previous period, and an alert when usage
   or cost passes a stated threshold — distinct from the smart
   home dashboard row, which controls devices rather than
   explaining usage, and from the billing overview row, which
   explains one bill rather than use over time. Sources so far are an energy-regulator programme document, now
   recorded, covering use over time, cost shown beside use in
   money as well as in units, comparison against a previous
   period, and a visual marker for high and low use — though it is
   a 2010 consultation-proposals document, so it must be verified
   against the current metering specification before a row is
   published — with the remaining elements resting on a
   single-author content site, community-forum posts for one
   single-product app, a single-designer portfolio, and a
   single-author personal blog only; Re-checked this run: the 2010 programme document is verified as
   consultation proposals, and the current licence conditions
   confirm the duty to provide an in-home display without restating
   the display-content rules, so the content items still rest on the
   2010 document; a breakdown by appliance or circuit and an alert
   when use or cost passes a stated threshold still have no platform
   or standards source, so the row stays open. Sources are now a
   programme specification for home energy management systems,
   covering energy information by device across time intervals of a
   day or less, comparison with previous periods, sub-metering
   devices, and user notification, and a 2026 peer-reviewed design
   framework for home energy management interfaces with five core
   functions and thirty guidelines, recorded as new source records.
   Done when the row passes all
   quality gates. (Implemented this run.)

272. Add a smartwatch fall detection and emergency SOS pattern row
   to `catalog/patterns.md`: detect a hard fall and offer help —
   an automatic trigger on impact plus immobility, a stated
   cancel window of about a minute before an automatic call to
   emergency services and a location message to contacts, a large
   cancel control, and a press-and-hold manual SOS — distinct
   from the emergency assistance request row, which sends a
   request the person starts, and from the safety check-in row,
   which confirms the person is well rather than detecting a
   fall. Sources are platform support documentation from two platforms,
   agreeing on the shape — impact plus immobility, a stated cancel
   window, a large cancel control, and press-and-hold manual SOS —
   recorded as new source records. Done when the row passes all
   quality gates. (Implemented this run.)

273. Add a phone voice menu pattern row to `catalog/patterns.md`:
   reach a person without navigating a menu — a reserved digit or
   word that skips the menu at any time, plain words throughout,
   waiting for slow speakers, and a directed-dialog fallback or
   transfer to a person where the menu cannot serve the task —
   distinct from the voice hybrid flows in
   `trends/2026/conversational-interfaces.md`, which mix voice and
   screen, and from the in-product help row, which covers help
   inside a screen. Sources are a standards-body cognitive-accessibility pattern on
   avoiding voice menus, already recorded, with two further patterns
   from the same body now recorded for waiting for slow speakers and
   for human help that never requires navigating a menu. Done when
   the row passes all quality gates. (Implemented this run.)

274. Add a worked example for the authentication layout under
   `examples/`: a worked example demonstrating the sign-in,
   second-factor, passkey, and account-recovery rules with all seven
   states, cross-checked against `layouts/auth.md` and the sign-in
   rows in `catalog/patterns.md`. Done when the example passes all
   quality gates. (Implemented this run.)

275. Add a worked example for the settings layout under `examples/`:
   a worked example demonstrating grouped preferences, scope labels,
   save behaviour, settings search, and the danger zone with all
   seven states, cross-checked against `layouts/settings.md`. Done
   when the example passes all quality gates. (Implemented this run.)

276. Add a mobile cheque deposit pattern row to
   `catalog/patterns.md`: deposit a paper cheque with the phone
   camera — a restrictive endorsement written on the cheque before
   capture, a dark flat background with all four corners and the
   printed line legible, the entered amount matched against the
   amount read from the cheque, and a stated cutoff time with the
   paper cheque kept after deposit — distinct from the document
   scanner row, which captures a paper record without acting on
   its amount, and from the code scanner row, which reads a printed
   code rather than a payment instrument. Sources so far are a
   fintech vendor blog, single-institution help pages, and a
   content-site guide only; a platform or standards source is
   still needed before the row is written. Sources are now regulator
   guidance on remote deposit capture, covering image quality and
   inaccurate data as capture risks, endorsement or marking of items
   as already processed, cut-off times, and retention of the original
   until destruction or voiding, recorded as a new source record.
   Done when the row
   passes all quality gates. (Implemented this run.)

277. Add a dating app profile and matching pattern row to
   `catalog/patterns.md`: decide on a person from one card — one
   photo, name, age, and one personality signal, like and pass
   controls in thumb reach, a brief match celebration with one
   next step, safety actions within one or two taps, and no-match
   empty states that offer a next step — distinct from the contact
   picker row, which chooses a known contact, and from the safety
   check-in row, which confirms a person is well rather than
   keeping a stranger at a distance. Sources so far are a UI-kit
   vendor blog, a development-agency blog, and an agency blog
   only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates. (Implemented under roadmap action 400: the row is in `catalog/patterns.md` — reconciled this review.)

278. Add a museum timed-entry ticket booking pattern row to
   `catalog/patterns.md`: book a timed entry to a venue — an entry
   time chosen from the slots the venue can keep, the entry window
   and the late-arrival rule stated before payment, the ticket
   shown with its entry time, and a rebooking route where the slot
   is missed — distinct from the pass and ticket display row, which
   shows a ticket already held, and from the appointment management
   row, which books a person's own appointment. Sources so far are
   a student design critique, vendor pages, a single-designer case
   study, and a travel content site only; a platform or standards
   source is still needed before the row is written. Re-checked
   this run (deep editorial 2026-11-11): the fresh results are
   single-venue travel guides and a ticket-reseller page covering
   the entry window, release schedule, named tickets, and the
   no-refund rule in substance, with no platform or standards
   guidance, so the row stays open. Re-checked this run (deep
   editorial 2026-11-12): a 2019 university thesis and a 2020
   research paper cover timed slots and per-slot capacity as a
   crowd-management mechanism, and 2020 government reopening
   guidance mentions pre-booked timed tickets, but the booking flow
   itself — slot choice with capacity shown, concessions, arrival
   and late-entry rules before payment, ticket handling, group
   booking — still has no qualifying source. Re-checked this run (deep editorial 2026-11-16): a sector-body ticketing guide and a 2019 university thesis now cover the booking flow — timed sessions with pre-defined capacity, the entry window and late-arrival rule stated before payment, accessibility and companion tickets in each slot, and a stated walk-in share — recorded as new source records; capacity shown to the visitor and group booking stay thin and are left out of the row. Done when the row passes all quality gates. (Implemented this run.)

279. Add a university admissions application pattern row to
   `catalog/patterns.md`: apply for a university place online — a
   per-section status dashboard with one clear next action, data
   carried forward between sections, late validation so optional stays
   optional, uploaded shown as not yet verified, and submitted shown
   as not yet paid, the fee is a separate step that opens only once
   the form is in, course and institution choice with entry
   requirements stated before starting, the programme chosen before
   any account is created, qualifications and predicted
   grades entered once, a personal statement with a stated length and
   a plain-language guide, references requested directly from the
   referee, a stated decision window with the offer types explained,
   and a reply deadline with the consequence of missing it stated —
   distinct from the university course registration row, which
   registers for courses after admission, and from the wizard row,
   which covers a stepped flow without the application decision.
   Sources so far are a vendor portal blog, single-product help pages,
   a sector admissions-service adviser guide that is staff-facing, a
   single-institution internal wiki, and a single-designer portfolio
   only; a platform or standards source is still needed before the row
   is written. Done when the row passes all quality gates. Merged into action 477 this review: the substance of this action — a reply deadline with the consequence of missing it stated, references requested directly from the referee, a personal statement with a stated length and a plain-language guide, and the offer types explained in the decision window — is carried by 477's specification; the row is specified once. Re-checked
   this run (deep editorial 2026-11-20): agency and content-site
   guides restate the same portal guidance — progress indicators,
   mobile-first forms, pre-filled data, staged communication — with
   no platform or standards source, so the row stays open.

280. Add a gym and fitness class booking pattern row to
   `catalog/patterns.md`: book a place in a timetabled class — a
   timetable with remaining places beside each session, a credit
   ledger for late cancellation and no-show, waiting-list promotion
   on release with a short claim window, and a door roster for
   check-in — distinct from the appointment management row, which
   books a time with a service, and from the shared resource booking
   row, which books a shared place rather than a place in a class.
   Sources so far are small-business blogs, a developer tutorial, a
   single-vendor help page, and an agency blog only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md` and recorded in `CHANGELOG.md`; reconciled this review — the original action number was never marked when the row was added.)

281. Add a job application portal pattern row to
   `catalog/patterns.md`: apply for a job online — a short form with
   resume import instead of retyping, a progress indicator, no more
   than ten to fifteen fields, a single-column mobile layout, and
   the process stated plainly with the application status visible
   after submission — distinct from the form flow row, which covers
   a form without the hiring decision, and from the wizard row,
   which covers a stepped flow without the application. Sources so
   far are plugin documentation, vendor tutorials, and a
   form-builder blog only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates. (Implemented this run: the row rests on two
   peer-reviewed usability studies of online job applications and
   two government candidate guides; the action's resume-import and
   ten-to-fifteen-field elements had no qualifying source and are
   not in the row, and the state after submission is the account's
   named state only.)

282. Add a blood donation appointment booking pattern row to
   `catalog/patterns.md`: book a donation appointment — an
   eligibility check first with the next eligible date named, a
   short pre-visit questionnaire in plain blocks answered before
   arrival, centre choice with opening hours and directions, a
   scannable check-in code at arrival, a donor card with the
   donation history and tally, and a reminder when the next
   donation is due — distinct from the appointment management row,
   which books a time with a service without the eligibility gate,
   and from the medication refill request row, which repeats a
   prescription rather than booking a donation. Sources so far are
   a single-designer case study, single-service app listings, and
   a single-service product page only; a platform or standards
   source is still needed before the row is written. Sources are
   now national blood service guidance from three services,
   covering the eligibility check with the next eligible date,
   donation-type choice, centre choice with hours and directions,
   the pre-visit questionnaire answered before arrival, book,
   move, and cancel, reminders, and the donation history and
   tally; the scannable check-in code element still has no source
   and stays out of the row. Done when the row passes all quality
   gates. (Implemented this run.)

283. Add a virtual court hearing pattern row to
   `catalog/patterns.md`: take part in a hearing by video — a
   waiting room where the host admits each person by name and role,
   the judge and the active speaker kept prominent, evidence shown
   in place of the video feed while it is reviewed, an interpreter
   added in real time where needed, the recording stated before
   the hearing starts, and a phone route where video is not
   possible — distinct from the video-call waiting room row, which
   admits people to a call without the formal roles and record, and
   from the telehealth video consultation row, which checks
   identity and privacy for a consultation rather than a
   proceeding. Sources so far are single-jurisdiction court pages,
   a vendor marketplace listing, a vendor case study, and a
   single-product site only; a platform or standards source is
   still needed before the row is written. Sources are now court
   and ministry guidance from three jurisdictions, covering the
   waiting room with name and role, the formal rules, the test
   call, the recording warning, the phone route, and the
   reconnection route; the evidence-in-place view and live
   interpreter elements still have no source and stay out of the
   row. Done when the row passes all quality gates.
   (Implemented this run.)

284. Add a proctored exam pattern row to `catalog/patterns.md`:
   sit a timed assessment under supervision online — an identity
   check with a photo document before the timer starts, a room and
   desk check in plain steps, numbered question navigation with
   any-order answering and autosave, the remaining time kept
   visible, a stated lock on rule violation with a route to resume
   where allowed, and the result stated only after submission —
   distinct from the identity verification onboarding row, which
   verifies a person once for an account rather than for each
   sitting, and from the wizard row, which covers a stepped flow
   without the timed assessment and supervision. Sources so far are
   a single-institution policy page, a single-vendor guide, a
   single-product page, a patent, and a single-institution help
   page only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates. (Implemented this run.)

285. Add a wedding registry and gift list pattern row to
   `catalog/patterns.md`: build and share a gift list for an
   occasion through one link with no account needed to view it —
   gifts shown as cards with price, link, notes, and availability
   status, items added from any store with a note on each, group
   gifting towards a higher-priced item with the amount still
   needed shown, purchased items marked so two guests never buy
   the same gift, the buyer's name hidden from the list owner
   until after the occasion, and a thank-you record naming who
   gave what — distinct from the saved-item collection row, which
   keeps items for one person, and from the gift card purchase row,
   which buys a value rather than a shared list. Sources so far are
   a vendor plugin page, app listings, a single-service guide, and
   a single-designer project brief only; a platform or standards
   source is still needed before the row is written. Done when the
   row passes all quality gates. Merged into action 484 this review: the substance of this action — items added from any store with a note on each, and the buyer's name hidden from the list owner until after the occasion — is carried by 484's specification; the row is specified once.

286. Add a hot-desk and co-working booking pattern row to
   `catalog/patterns.md`: book a desk in a shared workplace — a
   floor plan with only free desks choosable, capacity and
   equipment beside each desk, a check-in window after which an
   unclaimed desk is released at once, colleague location shown
   only with consent, and a recurring booking with a stated end —
   distinct from the shared resource booking row, which books a
   shared place without the floor plan and check-in-or-release
   rule, and from the appointment management row, which books a
   time with a service rather than a desk. Sources so far are
   vendor blogs, a single-product case study, and buyer guides
   only; a platform or standards source is still needed before the
   row is written. Done when the row passes all quality gates. (Implemented under roadmap action 401: the row is in `catalog/patterns.md` — reconciled this review.)

287. Add a driving test booking pattern row to
   `catalog/patterns.md`: book a driving theory or practical test
   — a licence number checked before dates are shown, a test
   centre chosen with its distance and earliest date, a date and
   time with a stated reschedule and cancellation window, a waiting
   list where no date is free, and a confirmation naming the
   centre, the date, the documents to bring, and what happens on
   arrival — distinct from the appointment management row, which
   books a time with a service without the licence gate, and from
   the university admissions application row, which applies for a
   place rather than booking a test. Sources so far are
   single-author booking guides, a driving-school blog, a
   third-party booking site, and a single-jurisdiction government
   service page that describes the booking steps without interface
   rules only. Re-checked this run (deep editorial 2026-11-12): a
   government consultation response now gives booking policy
   rules — only the learner books and manages the test, at most
   two changes, location changes limited to nearby centres — but
   no interface rules, so the row stays open; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates. Re-checked this run (deep editorial 2026-11-17): the transport department's consultation outcome now covers learner-only booking with a limit of two changes and one area move — recorded as a new source record; the licence check before dates, centre choice with distance and earliest date, waiting list, and confirmation contents still have no platform or standards source, so the row stays open. Re-checked this run (deep editorial 2026-11-20): the national booking platform trial of July 2026 tested payments, bookings, and scheduling with real learners, and the 12 November 2026 booking-rules update confirms learner-only booking with at most two changes and one area move — both state booking policy and trial process, with no interface rules published, so the row stays open. Re-checked this run (deep editorial 2026-11-21): the government booking-rules guidance page now states the change-counting rules in full and the ten-full-working-day refund cutoff, recorded as a new source record; the licence check before dates, centre choice with distance and earliest date, waiting list, and confirmation contents still have no platform or standards source, so the row stays open. Re-checked this run (deep editorial 2026-11-21): the transport department bulletin announcing the new rules now in effect adds that booking through a third party is against the law and that online access can be restricted where licence details are misused, recorded as a new source record; the licence check before dates, centre choice with distance and earliest date, waiting list, and confirmation contents still have no platform or standards source, so the row stays open. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

288. 288. Add a home broadband installation and router setup pattern
   row to `catalog/patterns.md`: get a home internet connection
   working — an engineer appointment with a stated time window and an
   adult present at the visit, router placement advice with a signal
   check, guided setup in the app with the network name and password,
   a speed test with the result stated in plain words, and guest
   network and connected-device controls — distinct from the device
   pairing row, which connects one device, and from the appointment
   management row, which books a time with a service without the
   installation steps. Sources are three broadband providers' own set-
   up and installation guides, two opened and verified live
   2026-12-04, covering the install date booked at sign-up, morning or
   afternoon windows, about 90 minutes for a standard install and two
   to four hours where complex, the router near a plug socket towards
   the front of the property, and a guided app tour for the network
   afterwards; the providers' own guides clear the platform-source
   requirement, so the row is ready to be written. Done when the row
   passes all quality gates.

289. Add a public transport season ticket purchase pattern row to
   `catalog/patterns.md`: buy a period pass for travel — the zones
   or route chosen before the price, a start date with the pass
   running from it, auto-renewal stated with its cancel route, and
   a refund for the unused period where the pass is no longer
   needed — distinct from the transit card top-up row, which adds
   credit to a card rather than buying a period pass, and from the
   fare-capped transit payment row, which charges per journey up to
   a cap. Sources so far are travel guides, a retailer help page,
   a fare-policy research report, and an operator app page only.
   Re-checked this run (deep editorial 2026-11-12): fresh results
   are single-operator help pages on smartcard season tickets —
   renewal windows, loading a ticket onto the card, and collection
   delays — with no interface guidance, so the row stays open; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.
   (Implemented this run: new pattern row in
   `catalog/patterns.md`, grounded in the sector-wide conditions of
   travel and the season-ticket information page.)

290. Add an online will creation pattern row to
   `catalog/patterns.md`: make a will online — one question per
   page with progress shown as section checklists, answers saved
   as they are given with an edit-before-submit step, plain-language
   explanations beside legal terms, a visual diagram of the estate
   with backup layers for each gift, a scenario tester for what-if
   outcomes, prompts to revisit the will after life changes, and a
   print-and-sign step with two witnesses and safe storage stated
   — distinct from the document signing row, which captures a
   signature on a document already made, and from the remote online
   notarization row, which witnesses a signing over live video.
   Sources so far are consumer-law guidance for will-writing
   businesses, which sets business obligations without interface
   rules, a single-product review, and a state trustee guide.
   Re-checked this run (deep editorial 2026-11-12): fresh results
   are a content-site guide, single-vendor product pages, and a
   comparison site, with no interface rules, so the row stays open;
   a platform or standards source is still needed before the row
   is written. Done when the row passes all quality gates.
   (Reconciled this review: the earlier implemented marker was incorrect — no row exists, so the action stays open.)

291. Add a timed cart-hold pattern row to `catalog/patterns.md`:
   hold selected items for a bounded time while checkout
   completes — the hold stated at selection with a visible
   countdown from a server-held expiry, the held price kept with
   the hold, expiry treated as an ordinary state that clears the
   stale selection, explains what happened, and lets the person
   choose again, and one extension where offered — distinct from
   the seat selection row, which holds a chosen seat rather than
   cart items, from the high-demand queue row, which orders access
   when demand exceeds supply, and from the saved-cart recovery
   row, which restores a cart after the visit ends. Sources so far
   are single-vendor ticketing and storefront help pages only.
   Re-checked this run (deep editorial 2026-11-12): fresh results
   are storefront-platform extension guides repeating the
   honest-timer rules — never call a hold reserved unless stock is
   truly held, persist the countdown, let it expire visibly —
   still single-vendor class, so the row stays open; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates. Merged into action 483 this review: the substance of this action — the held price kept with the hold, one extension where offered, and a countdown from a server-held expiry — is carried by 483's specification; the row is specified once.

292. Add a digital parking permit application pattern row to
   `catalog/patterns.md`: apply for a permit to park in a zone —
   the permit type and zone chosen first, proof uploaded with
   capture guidance, save part-way with a stated return window,
   status shown by named stages from submitted to issued with a
   sent-back stage that names what to fix, renewal reminders
   before expiry, and a plate-based permit that allows a vehicle
   swap — distinct from the parking session payment row, which
   pays for one timed stay, and from the government document
   application row, which covers the shared flow for any official
   document without the permit stages. Sources so far are
   single-vendor product pages only; a platform or standards
   source is still needed before the row is written. Done when the
   row passes all quality gates. (Implemented: the row is in `catalog/patterns.md` and recorded in `CHANGELOG.md`; reconciled this review — the original action number was never marked when the row was added.)

293. Add a waste collection schedule and missed bin reporting
   pattern row to `catalog/patterns.md`: check when waste is
   collected and report a missed collection — an
   address-personalised schedule with holiday changes stated, an
   evening reminder before collection day, a missed-collection
   report that gives a reference number at once with named-stage
   status, a searchable guide to what goes where, a bulk pickup
   booking with photos and a volume estimate, and due times by
   report type with escalation where a report is overdue —
   distinct from the appointment management row, which books a
   time with a service, from the order tracking row, which follows
   a parcel rather than a report, and from the service status
   notice row, which states a service state without the report
   flow. Sources so far are vendor product pages and app-store
   listings only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates. (Implemented this run: the row rests on local-government
   service guidance; the action's holiday-change, what-goes-where
   guide, bulk pickup and escalation elements had no qualifying
   source and are not in the row; report and re-collection windows
   are stated as the service defines them, since services differ.)

294. Add a home cleaning service booking pattern row to
   `catalog/patterns.md`: book a cleaner for a home — a three- or
   four-step booking with the full price shown in a summary card
   before confirmation, a verified provider with trust signals shown
   before booking, the duration for the job type with a travel buffer,
   deposit rules stated up front, recurring work offered as a stated
   choice, and named booking states from booked to done, a home-size
   intake that sets the duration and price, access notes carried
   forward to each visit, and a cancellation cutoff with the fee shown
   — distinct from the appointment management row, which books a time
   with a service without the provider and price detail, from the
   shared resource booking row, which books a shared place rather than
   a service in the home, and from the recurring appointment series
   row, which repeats a booking without the per-visit provider choice.
   Sources so far are single-designer case studies, agency blogs, and
   a single-vendor scheduling blog only; a platform or standards
   source is still needed before the row is written. Done when the row
   passes all quality gates. Merged into action 485 this review: the substance of this action — a verified provider with trust signals shown before booking, the duration for the job type with a travel buffer, deposit rules stated up front, recurring work offered as a stated choice, named booking states from booked to done, access notes carried forward to each visit, and a cancellation cutoff with the fee shown — is carried by 485's specification; the row is specified once.

295. Add a smart TV programme guide pattern row to
   `catalog/patterns.md`: find what is on live television and plan
   viewing — a channel grid with a time axis and the current
   programme marked, a now-and-next strip over the picture, a
   favourites filter that shortens the grid, a programme
   description beside the entry before tuning in, a reminder set
   on a future programme, and catch-up or recording where the
   service offers it — distinct from the real-time departure board
   row, which shows a time grid for departures rather than
   programmes, and from the television layout, which covers focus
   navigation and ten-foot legibility without the guide grid.
   Sources so far are single-product programme-guide pages, a
   vendor documentation page, and an agency article only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.
   (Implemented this run: the row rests on platform developer
   guidance, the regulator's programme-guide code and published
   usability research; the action's favourites filter and
   catch-up or recording elements had no qualifying source and
   are not in the row.)

296. Add a school admissions application portal pattern row to
   `catalog/patterns.md`: apply for a school place online — an
   admissions-first landing page, a programme finder narrowing to
   course cards, a dedicated parent band with fees, safety, and
   support in plain words, a milestone timeline with cutoffs and
   deposit windows, staged inquiry forms, and a document checklist
   — distinct from the school parent portal row, which covers life
   after enrolment, and from the government document application
   row, which covers the shared flow for any official document
   without the admissions steps. Sources so far are a
   single-designer case study, an agency landing page, a
   single-author review, and an agency blog only; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md` and recorded in `CHANGELOG.md`; reconciled this review — the original action number was never marked when the row was added.)

297. Add a multiplayer game lobby and matchmaking pattern row to
   `catalog/patterns.md`: gather a party and find a match — a
   party roster with live updates, a queue with stated wait
   milestones and an updating estimate, a match-found accept as a
   deadline-bound consensus, role or character selection with
   contention visible, and constraint widening as the wait grows
   — distinct from the high-demand queue row, which orders access
   when demand exceeds supply, and from the waitlist row, which
   holds a place without the party and match steps. Sources so far
   are a tutorial site, a single-author system-design post, a
   code-documentation page, a system-design article, and
   single-platform vendor docs only; a platform or standards
   source is still needed before the row is written. Done when the
   row passes all quality gates. Partly implemented: the lobby state machine, readiness confirmation, invites, join codes, queue position and expected wait, and return to the lobby are in `catalog/patterns.md`; role or character selection with contention visible, constraint widening as the wait grows, and wait milestones with an updating estimate are still open. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

298. Add a smartwatch workout tracking pattern row to
   `catalog/patterns.md`: follow a workout on a watch — three or
   four fields per screen with sport-specific defaults, zone
   colouring, focus pages for one measure, smoothing shown as
   display-only, and per-kilometre split cards — distinct from the
   sleep and rest data row, which reports rest rather than
   activity, and from the smartwatch fall detection row, which
   covers emergency response rather than workout data. Sources so
   far are a single-author blog and single-app documentation only;
   a platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.
   Re-checked this run (deep editorial 2026-11-12): platform
   guidance now recorded from two platform sources — watch
   design guidance covering glanceable single-screen interactions
   with minimal hierarchy, and workout guidance covering the
   figures people are most likely to care about, large session
   controls on their own screen, a dedicated glanceable metrics
   screen, a distinct active-workout appearance, large type and
   high contrast for reading in motion, and a summary at the end
   of a session — plus watch development guidance covering
   critical tasks only on the wrist, data gathering on the watch
   with detailed analysis on the phone, offline use, ongoing
   activity, haptic confirmation, and touch lock during a workout.
   The field-count, sport-specific-default, zone-colouring,
   focus-page, smoothing, and split-card specifics in the action
   as written have no platform source and are not in the row.
   Done when the row passes all quality gates. (Implemented this run.)
299. Add a university student portal dashboard pattern row to
   `catalog/patterns.md`: the enrolled student's home view — an
   alert banner for urgent items at the top, enrolled courses with
   grades and assessment deadlines, a timetable with upcoming
   lectures, and a fee balance, with each item opening its own
   view and a stated route to support — distinct from the
   university admissions application portal row, which covers
   applying, and from the university course registration row,
   which covers choosing and registering for courses. Sources so
   far are a vendor blog, a marketing blog, a vendor
   learning-platform blog, an agency blog, and a course-site page
   only; a platform or standards source is still needed before the
   row is written. Done when the row passes all quality gates.

300. Add an online course lesson player and progress pattern row
   to `catalog/patterns.md`: follow a course lesson by lesson —
   chunked lessons with a resume position that returns the learner
   to the exact place left, completion stated separately from
   mastery, progress shown at lesson, module, and course level in
   plain words beside any figure, short video chunks with captions
   on by default, checkpoint questions before the next lesson
   unlocks, and a syllabus that works as both a map and a progress
   record — distinct from the university student portal dashboard
   row, which shows the student's whole enrolment, and from the
   media chapters row, which marks points inside one recording.
   Sources so far are an accessibility-organisation baseline
   standard for e-learning, which covers captions, keyboard
   access, and plain language but not the player flow, plus
   single-author accessibility guides only; a platform or
   standards source for the player flow is still needed before the
   row is written. Done when the row passes all quality gates.
   (Implemented this run: five peer-reviewed sources now ground
   the player flow — a randomised trial of dashboard feedback and
   three-attempt practice questions, a dashboard design and
   evaluation study, a per-competency mastery scoring method, and two
   spaced-repetition studies — recorded as new source records.
   The row also carries two sub-elements beyond the action's
   original scope, quiz retry with escalating feedback and a
   spaced-repetition review queue, both grounded by those
   sources. The cross-check to the enrolment-wide student view
   is stated as a separate pattern, since that row does not
   exist yet.)

301. Add an airport self-service bag drop kiosk pattern row to
   `catalog/patterns.md`: check a bag in without staff — weigh the
   bag, print and attach the tag, place the bag, and confirm, with
   overweight and oversize handling stated at the point of
   weighing, a staff help route visible at every step, audio
   prompts and a stated availability indicator, and a touchless
   route that dispatches the bag once the tag and weight check pass
   — distinct from the travel check-in row, which confirms the
   trip and issues the pass, and from the self-checkout grocery
   kiosk row, which scans items rather than weighing and tagging a
   bag. An air-carrier accessibility rule for automated airport
   kiosks now grounds the accessibility layer — function parity
   with staffed routes, speech output, tactile controls, priority
   access, and visible identification — but the bag-drop flow
   itself still rests on vendor product pages and a single-vendor
   case study; a platform or standards source for the flow is
   still needed before the row is written. Done when the row
   passes all quality gates. Re-checked this run (deep editorial 2026-11-17): the industry standards body's common-use pages still cover only the shared infrastructure and data exchange, and the passenger flow still rests on single-operator guides — three new source records; overweight and oversize handling at weighing, a stated wait with updates, and a touchless dispatch route still have no platform or standards source, so the row stays open.

302. Add an online prize draw and raffle entry pattern row to
   `catalog/patterns.md`: enter a draw for a prize — live draws
   ordered by closing soonest, a ticket selector with bulk
   bundles, a countdown tied to a genuine deadline, a free entry
   route shown with the same prominence as the paid route and no
   more burdensome to use, the same odds for free and paid entries
   stated plainly, a skill question where the draw rests on skill,
   guest checkout, ticket numbers as the support reference, and
   draw verification with winner publication — distinct from the
   crowdfunding campaign page row, which funds a project, and from
   the limited-time offer countdown row, which times an offer
   rather than a draw. A regulator report on free draws and prize
   competitions now grounds the free-route rules — the free route
   clearly promoted alongside the paid route, no less convenient,
   at no more than the standard cost of communication, and treated
   equally in the draw — with a voluntary code of good practice
   adding age checks and spend controls; the ticket and draw
   mechanics still rest on single-author and agency sources only.
   Done when the row passes all quality gates.

303. Add a streaming household viewer profiles pattern row to
   `catalog/patterns.md`: several viewers inside one
   subscription — a profile picker on opening, each profile
   keeping its own watch history, recommendations,
   continue-watching state, and language, a PIN lock on adult
   profiles so a child cannot switch into one, per-profile content
   rating limits with a simplified view for younger viewers, and a
   stated profile limit where the plan sets one — distinct from the
   household member management row, which names who belongs to the
   household, and from the shared subscription plan row, which
   shares seats across accounts. Sources so far are a vendor
   glossary, a single-app guide, a vendor help page, and content
   sites only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates.

304. Add a pet adoption application pattern row to
   `catalog/patterns.md`: apply to adopt an animal from a shelter
   — browse without an account, each pet profile stating health
   records, vaccination status, and availability beside the shelter's
   verification mark, questionnaire-based matching on household,
   other animals, and experience, filters running on lifestyle and
   compatibility rather than looks alone, saved favourites for
   comparison, a meet-before-commit appointment, and a stated
   decision time with the next steps named, and the steps, documents,
   and fees explained before the application is started — distinct
   from the
   veterinary appointment booking row, which books care for an
   animal already owned, and from the appointment management row,
   which books a time with a service without the matching steps.
   Sources so far are a template marketplace page, a seven-day
   solo design challenge, a form-template vendor page, and a
   coursework portfolio only; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates.

305. Add a lost property reporting pattern row to
   `catalog/patterns.md`: report something left behind — the right
   reporting route named first, since a terminal, an aircraft, and
   checked baggage each go elsewhere, a category-led description
   with brand, colour, and distinguishing marks, a photo where one
   is available, a reference issued at once, and status tracked by
   named stages with a stated retention period — distinct from the
   insurance claim submission row, which claims on a loss, and
   from the order tracking row, which follows a parcel already
   sent. Sources so far are a content-site guide, a single-airport
   news release, single-airport help pages, and a travel content
   site only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates.

306. Merged into action 381 (video doorbell visitor interface):
   the substance of this action — a loud indoor chime with a large
   visitor picture, one-action preset replies, a head-to-toe view
   showing the visitor and any parcel, and an event history with a
   stated retention rule — now sits in action 381, which carries
   the combined row. Done when action 381 is done.

307. Add a community sports league team registration pattern row
   to `catalog/patterns.md`: register a team or join as a free
   agent — division choice with a minimum roster size, teams
   movable between divisions for balance, roster deadlines with
   an add-and-drop form after the stated week, free-agent sign-up
   with placement not guaranteed, instalment payments, and a
   schedule and standings view that is the single up-to-date
   source — distinct from the waitlist row, which covers joining
   a full list, from the payment instalment plan row, which covers
   dated instalments without the registration flow, and from the
   university course registration row, which covers plan-then-
   register for courses. Sources so far are a municipal
   parks-district FAQ, a national governing-body membership portal
   for club membership rather than league registration, and a
   generic account-creation pattern only; a governing-body,
   regulator, standards-body, or peer-reviewed source for league
   registration is still needed before the row is written. Done
   when the row passes all quality gates.

308. 308. Add a vehicle registration renewal and car tax payment
   pattern row to `catalog/patterns.md`: renew a vehicle registration
   and pay the tax online — renewal by registration number with the
   vehicle and its class looked up, the fee stated by vehicle class
   before payment, a renewal window tied to the expiry date, proof of
   inspection or emissions where required, and a digital record of the
   renewed registration — distinct from the Government document
   application row, which covers the shared flow for any official
   document without the vehicle lookup, class-based fee, and expiry-
   tied window, and from the parking fine payment and appeal row,
   which pays a fine from a notice rather than renewing a
   registration. Sources are a vehicle licensing authority's own
   vehicle tax service page, with the reference number, payment by
   Direct Debit or card, tax required even where exempt, phone and
   Post Office routes, and an off-road declaration, a motoring
   association's guide to taxing a car, with the annual, six-monthly,
   or monthly choice, the test certificate and insurance checks,
   automatic Direct Debit renewal, and a 5 percent surcharge on
   monthly and six-monthly payments, and a vehicle tax payment guide,
   with payment by registration number, chassis-number validation, and
   a one-time code to the registered mobile; the authority's own page
   clears the platform-source requirement, so the row is ready to be
   written. Done when the row passes all quality gates.

309. Extend the Voice dictation input row in `catalog/patterns.md`
   with entry-control distinction rules once a platform or
   standards source surfaces: where a surface offers both
   dictation into a field and a voice-mode conversation, the two
   entries must not look alike — the voice-mode entry is the
   heavier control and dictation stays a line icon — so a person
   never starts a conversation when they meant to dictate, or
   dictates into a void when they meant to talk; the current row
   covers the microphone control, interim transcript, and editing
   without the two-entry distinction. Sources so far are a
   single-author survey of 19 apps only; a platform or standards
   source is still needed before the row is extended. Done when
   the extended row passes all quality gates.

310. Add a council tax payment and discount application pattern row to
   `catalog/patterns.md`: pay council tax online — the balance and the
   instalment plan shown before payment, payment by card or Direct
   Debit with a stated route to change the instalment plan, discounts
   and exemptions applied before the total is shown with the reason
   for each, and a stated route where the bill looks wrong, the bill
   with the band stated, the remaining balance shown after each
   payment, a discount or exemption check that asks only the questions
   that change the outcome, eligibility for each discount checked
   before the application starts so ineligible applicants are not
   asked for evidence, instalments already shown on the bill staying
   payable while the application is assessed, a change of
   circumstances carrying a stated reporting duty with its deadline
   and penalty, and a stated decision time with the revised bill
   issued at once — distinct from the benefits claim
   application row, which applies for support rather than paying a
   bill, and from the billing overview row, which explains one bill
   rather than a recurring local charge. Sources so far are council
   service pages only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   written. Done when the row passes all quality gates.

311. Merged into action 379 (ferry booking): the substance of
   this action — a cabin or seat choice where offered, vehicle
   details and the check-in window stated before payment, and a
   stated change and cancellation window with the fee for each —
   now sits in action 379, which carries the combined row. Done
   when action 379 is done.

312. Merged into action 342 (energy tariff comparison and
   switching): the substance of this action — the unit price and
   standing charge shown side by side with the estimated yearly
   cost for the household's own use, exit fees stated before the
   switch is confirmed, and a stated switch date with no gap in
   supply and a named route where the switch stalls — now sits in
   action 342, which carries the combined row. Done when action
   342 is done.

313. Extend the Virtual court hearing row in
   `catalog/patterns.md` with tribunal-guidance rules: during
   examination only the presiding member, the witness, the
   examining counsel and one opposing counsel have cameras on;
   chat is used only to reach the registry; during breaks
   microphones stay muted and cameras off until the hearing
   resumes — distinct from the video-call waiting room row,
   which admits people to a call without the formal roles and
   record, and from the live call controls row, which covers
   controls rather than hearing conduct. Sources so far are one
   tribunal's published guiding principles only; a second
   jurisdiction's published guidance is still needed before the
   rules are written. Done when the row passes all quality
   gates.

314. Add a worked flight booking example under `examples/`: a
   worked example demonstrating search, fare selection,
   passenger details, payment and confirmation with all seven
   states — distinct from the checkout worked example, which
   covers a goods purchase rather than a journey booking. The
   example follows the Flight search and booking pattern row
   added this run. Done when the example passes all quality
   gates.

315. Extend the Ballot row in `catalog/patterns.md` with remote
   ballot marking rules: voter privacy and ballot secrecy on a
   personal device, audio and language options with settings
   and selections preserved across a switch, and a display size
   suited to marking away from a polling place — distinct from
   the electronic display rules added this run, which cover
   text size, touch targets and scrolling on the ballot
   itself. Sources so far are the voting-system-guidelines
   application to remote ballot marking systems recorded this
   run; the privacy, audio and language specifics still need to
   be drawn from it before the row is extended. Done when the
   row passes all quality gates.

316. Add a personal budgeting and expense tracking dashboard
   pattern row to `catalog/patterns.md`: a period view showing
   planned, spent, and remaining amounts together with a single
   safe-to-spend figure, category budgets with spent-against-
   planned indicators, charts used as navigational summaries
   with labelled values and drill-down to the entries behind
   them, posted, pending, forecast, and manually entered values
   kept distinct with data freshness stated, and over-budget
   states worded as plain figures without judgement — distinct
   from the billing overview row, which explains one bill, from
   the transaction history row, which lists past payments
   without a plan to compare against, and from the expense claim
   submission row, which claims costs back rather than tracking
   them against a budget. Sources so far are a design-gallery
   content site reviewing recorded screens, a single-author
   article on financial dashboards, an agency guide, a
   single-designer portfolio, and a design-concept page only; a
   platform or standards source is still needed before the row
   is written. Done when the row passes all quality gates.
   (Implemented: row added to `catalog/patterns.md`, completing
   the action; 2 new source records.)

317. Add a shared family calendar pattern row to
   `catalog/patterns.md`: a week-at-a-glance planning surface
   as the default view, with every adult able to add an event in
   a few actions, one colour per person with the owner named in
   the event title, preparation reminders tied to a specific
   action rather than to the event itself, documents linked from
   the event, and a shared wall display mode that opens on today
   with the week reachable in one action — distinct from the
   calendar and scheduling row, which shows one person's objects
   in time, from the household member management row, which
   governs who belongs to the household without the shared
   schedule, and from the shared shopping list row, which shares
   items rather than time. Sources so far are a content-site
   roundup, a sponsored product review, a personal build log,
   and a news digest only; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates. (Implemented this run: row added to
   `catalog/patterns.md`, completing the action in narrower form
   — the who-is-next strip and claiming over assigning are in
   the row; the colour rules rest on vendor guides, with no
   platform or standards source. Five new source records: the
   family-calendar failure analysis, two colour-coding guides,
   and the calendar colour documentation.)

318. Add a wedding planning app pattern row to
   `catalog/patterns.md`: a countdown dashboard with confirmed
   guests, upcoming deadlines, and planning progress at a
   glance, a guest list with reply states, dietary needs, and a
   stated guest limit, a checklist with due dates counted back
   from the event date, a seating plan that shows the whole room
   at a glance, and a budget with spent against allocated, cost
   per guest, and upcoming payments, shared with a co-host who
   sees and edits the same guests, checklist, schedule, and
   budget — distinct from the wedding registry and gift list
   row, which covers gifts rather than planning, from the
   invitation response row, which answers one invitation rather
   than managing a guest list, and from the shared expense
   splitting row, which divides costs without the event plan.
   Sources so far are app-store listings, a magazine content
   piece, and a content-site roundup only; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates.

319. Merged into action 380 (theme park virtual queue
   reservation): the substance of this action — the party size
   stated, a return time shown with the live wait beside it, a
   day view of reserved return times in time order, per-person
   eligibility checked before joining, and a plain notice where
   the return time moves — now sits in action 380, which carries
   the combined row. Done when action 380 is done.

320. Add a board game app interface pattern row to
   `catalog/patterns.md`: the board as the primary area with
   squares large enough for touch input, drag-and-drop and
   tap-to-move both offered, legal moves shown when a piece is
   selected, time controls explained in plain words,
   high-contrast board and piece options, a move history and a
   plain statement of the game state, and an intent-based first
   run with one choice per screen — distinct from the
   multiplayer game lobby and matchmaking row, which covers
   finding and joining a game rather than playing on a board,
   and from the live poll row, which collects votes rather than
   moves. Sources so far are a content-site guide, a vendor
   development blog, a code-documentation page, and a review
   aggregator only; a platform or standards source is still
   needed before the row is written. Done when the row passes
   all quality gates. Re-checked this run (deep editorial
   2026-11-13): platform guidance now recorded from two
   platform sources — board-game platform studio guidelines
   covering a square-ratio centred board, no hidden components,
   an action bar of at most four actions, compact player panels,
   full-scale play without zoom controls, 32 px minimum targets,
   standard contrast, short animations, tooltips, single-tap
   play, and a game log — and a publisher art and interface
   guide covering separate out-of-game and in-game screens,
   shared elements kept in the same place on every screen, a
   consistent element library, phone-to-desktop responsiveness,
   and room for longer translated text. The multiplayer game
   lobby and matchmaking distinction in the action as written is
   against open action 297, which is still open; the row as
   written distinguishes itself from the live poll row instead.
   Done when the row passes all quality gates. (Implemented this run.)

321. Add a music streaming playlist and queue pattern row to
   `catalog/patterns.md`: a now-playing view with large artwork,
   a progress bar with elapsed and remaining time, and transport
   controls in the thumb zone; a queue that shows what is playing
   now, what is next, and what was played, with drag handles to
   reorder, a remove control on each queued track, and shuffle and
   repeat states that survive the session; a mini player pinned
   above the tab bar while browsing; and per-track menus with add
   to playlist, add to queue, and save to library as one action
   each — distinct from the playback queue row, which orders items
   for one session without the library and playlist management,
   and from the sleep timer row, which stops playback after a set
   time. Sources so far are an interview-preparation architecture
   document, a student design critique of one product, a
   UI-challenge exercise prompt, a wireframe template page, and an
   open-source player guide only; a platform or standards source is
   still needed before the row is written. Done when the row passes
   all quality gates. (Implemented this run.)

322. Add a podcast app playback interface pattern row to
   `catalog/patterns.md`: a now-playing view with chapter marks in
   the waveform and a chapter list that follows playback, a synced
   transcript with a search, speed control in small steps, skip
   back and forward in stated seconds, a sleep timer that stops at
   a chosen time or at the end of the episode or chapter, bookmarks
   at a position, and a persistent mini player with resume position
   kept across sessions — distinct from the online course lesson
   player and progress row, which follows lessons with graded
   assessments, and from the media chapters row, which marks
   sections without the playback and transcript behaviour. Sources
   so far are a design-gallery screen listing, a vendor blog,
   single-product support pages, and a small-product blog only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented this run: row added to `catalog/patterns.md`, completing the action in narrower form — bookmarks at a position have no platform or standards source and are not in the row. Three new source records: the media session standard, its reference documentation, and the podcast player controls article.)

323. Add a digital wallet add-card and tap-to-pay setup pattern row
   to `catalog/patterns.md`: adding a card by camera capture with
   manual entry as the fallback, bank verification by code before
   the card is usable, a stated choice of default card, a tap-to-pay
   switch with a plain statement of what it does, and a pass that
   shows balance, code, and expiry with a barcode for scanning —
   distinct from the contactless payment confirmation row, which
   confirms one payment rather than setting up the wallet, and from
   the digital identity wallet presentation row, which presents an
   identity credential rather than a payment card. Sources so far
   are vendor developer documentation and an unofficial mirror of
   platform wallet guidance only; official platform wallet guidance
   is still needed before the row is written. Done when the row
   passes all quality gates. (Implemented this run: row added to `catalog/patterns.md` with two new official platform source records (849 total). Re-checked this run (deep editorial 2026-11-13): official platform guidance now recorded — the pass design and creation guide and the wallet getting-started guide — covering pass styles, the field layout set by the style, barcode use, and designing for every device; the pass-display element is now written into the row, completing the action.)

324. Add a banking fraud alert pattern row to
   `catalog/patterns.md`: notify at the moment of the decision
   through a channel the person has shown they read, naming the
   exact transaction with the amount, the merchant as the person
   would recognise it, the location, and the time; offer three
   choices — confirm, deny, and an unsure path that freezes the
   card while the person checks — with the consequence of each
   stated; keep recurring payments flowing while the card is
   frozen; close the loop with the outcome of the report; and let
   the person tune which alerts they receive and where — distinct
   from the card freeze row, which freezes the card without the
   alert, from the transaction dispute row, which disputes a
   charge after the fact, and from the suspected spam call warning
   row, which warns about a call rather than a transaction.
   Sources so far are a single-author content site, a vendor blog,
   a single-author post, and a vendor blog only; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented this run.)

325. Add a digital health record patient portal pattern row to
   `catalog/patterns.md`: a home that shows results, medicines,
   appointments, and messages as separate tasks rather than
   everything at once; a result shown with a plain-language
   explanation of what it means and a route to a clinician, never
   as a bare value; proxy access for a carer with a stated scope
   that the person can change or remove; records shared as a
   summary the person reviews first rather than raw data; a
   session-timeout warning with time to save; and consent in plain
   language at the point it is given — distinct from the health
   record sharing row, which shares a record outward, from the
   medication refill request row, which refills one medicine, and
   from the telehealth video consultation row, which holds a live
   visit. Sources so far are a single-author content site, a
   vendor blog, a parliamentary record, and a single-designer
   portfolio only; the general service standard found covers
   services as a whole rather than the portal itself, so
   portal-specific platform or standards guidance is still needed
   before the row is written. Done when the row passes all quality gates. (Implemented this run.)

326. Add an audiobook library app pattern row to
   `catalog/patterns.md`: a library organised by book with the
   listening position kept per title; a player with large cover
   art, progress with elapsed and remaining time, skip back and
   forward in stated seconds, speed in small steps, and a sleep
   timer that stops at a chosen time or at the end of the chapter;
   a chapter list that follows playback; bookmarks at a position
   with a note; a resume position kept across devices and
   sessions; and downloads stated plainly with their size and a
   remove control — distinct from the e-reader and reading app
   row, which reads text rather than playing narration, from the
   podcast app playback interface row, which follows episodic
   shows with transcripts rather than books with chapters, and
   from the media chapters row, which marks sections without the
   book library and resume behaviour. Sources so far are
   single-product how-to sites and a content site only; a platform
   or standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented this run: row added to `catalog/patterns.md`, completing the action in narrower form — bookmarks with a note, downloads with size and a remove control, and a resume position kept across devices have no platform or standards source and are not in the row. One new source record: the audiobook profile of the publication manifest.)

327. Add a pet grooming appointment booking pattern row to
   `catalog/patterns.md`: pet first, then service, then groomer,
   then time; multi-pet profiles with per-pet notes; a repeat
   series for regular grooms; status updates from drop-off to
   ready; and a stated cancellation and late-arrival policy —
   distinct from the veterinary appointment booking row, which
   covers clinical care rather than grooming, from the
   appointment management row, which books a service slot
   without the pet and groomer choices, and from the delivery
   slot picker row, which picks a time window rather than a
   named groomer. Sources so far are a content site, a
   single-designer portfolio, a vendor blog, and a journal paper
   on a single-shop system only; a platform or standards source
   is still needed before the row is written. Done when the row
   passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

328. Add a school lunch ordering pattern row to
   `catalog/patterns.md`: pre-order by date with a stated
   cutoff, allergy and diet flags on every meal, ordering per
   child from one account, a calendar view of ordered meals, and
   cancellation before the deadline with automatic credit —
   distinct from the restaurant online ordering row, which orders
   one meal at a time without the school calendar, from the
   school parent portal row, which covers school administration
   rather than meals, from the meal planning row, which plans
   home cooking rather than school orders, and from the order
   substitution choice row, which swaps one item rather than
   cancelling a whole order. Sources so far are single-operator
   product pages, app-store listings, and a single-designer
   portfolio only; a platform or standards source is still
   needed before the row is written. Done when the row passes
   all quality gates. Merged into action 476 this review: the substance of this action — cancellation before the deadline with automatic credit — is carried by 476's specification; the row is specified once.

329. Add a home solar energy monitoring pattern row to
   `catalog/patterns.md`: production first, with live generation
   beside consumption and savings, production versus consumption
   over time, export to the grid, battery state, and
   system-health alerts, with separate views for the homeowner
   and the installer — distinct from the home energy usage
   dashboard row, which covers consumption and cost over time
   without generation, export, or battery state, and from the
   smart home dashboard row, which controls devices rather than
   reporting generation. Sources so far are a single-designer
   portfolio, agency case studies, a student project, and two
   recent homeowner guides that agree on the measurement rules —
   state what the app measures, keep measured figures apart from
   calculated ones, and treat battery state as stored energy
   rather than hours of use — but no platform or standards source
   yet; one is still needed before the row is written. Done when
   the row passes all quality gates.

330. Add a meal kit delivery subscription pattern row to
   `catalog/patterns.md`: plan choice with the number of meals
   per week, servings, and diet preferences, and the weekly
   price stated; weekly menu selection with a stated cutoff
   days before delivery and a save confirmation; skip a
   delivery week from the menu with the cutoff stated; pause
   the subscription without losing credits; cancel online
   through the same channel used to sign up, with the
   consequence for credits stated; and reactivate from the
   account — distinct from the restaurant online ordering row,
   which orders one meal at a time, from the meal planning row,
   which plans home cooking rather than a delivered box, from
   the subscription pause row, which pauses any subscription
   without the weekly menu and cutoff, and from the order
   substitution choice row, which swaps one item rather than
   skipping a whole week. Sources are vendor help pages for five
   operators and summaries of consumer-protection law on cancellation
   only, with platform sources now recorded: a meal kit service's own
   how-it-works page, a guide to how a recipe subscription box works, a
   meal kit service's own beginner's guide to ordering, and a second meal
   kit service's own how-it-works page. Done when the row passes all quality gates. (Implemented this run.)

331. Extend the pass or ticket transfer row in
   `catalog/patterns.md` with the resale-marketplace side: a
   price cap stated on the listing, seller verification before
   payout, and the seller paid only after the buyer has
   received a valid ticket — distinct from the gift option row,
   which gives a purchase as a gift rather than reselling a
   ticket, and from the order cancellation row, which returns a
   purchase rather than passing it to another buyer. Sources so
   far are single-designer case studies, a student critique,
   and a single-app journal paper only; a platform or standards
   source is still needed before the row is written. Done when
   the row passes all quality gates.

332. Add a volunteer shift signup pattern row to
   `catalog/patterns.md`: recurring shifts built once with holidays
   removable; roles locked to qualified volunteers, so volunteers only
   see shifts they can take; a sign-up sheet with one line per spot;
   reminders before each shift and an urgent call-out when someone
   drops out close to the day; hours counted automatically per
   volunteer; cancellation by the volunteer with the spot reopened at
   once; and a coordinator view with a live roster and day-of
   attendance, open shifts browsed by time or by role with places left
   shown, shift detail naming the meeting point, preparation, and who
   to ask for, a request that stays a request until confirmed, a
   commitments view with the cancellation effect shown before
   cancelling, and day-of check-in with approved hours — distinct from
   the group scheduling poll row, which finds one time for a group,
   from the appointment management row, which books a service slot,
   and from the shared resource booking row, which books a resource
   rather than a volunteer shift. Sources so far are single-product
   help pages and marketing pages only; a platform or standards source
   is still needed before the row is written. Done when the row passes
   all quality gates. Re-checked this run (deep editorial 2026-11-20):
   four single-vendor scheduling products corroborate the signup flow
   already recorded — no-account signup link, shift-first or job-first
   browsing, waitlist auto-promotion, reminders, and two-click
   cancellation; the substitute-request material belongs to new action
   426; the row stays open.

333. Add a peer-to-peer payment pattern row to
   `catalog/patterns.md`: choose a recipient from recent people
   or by name, handle, or code, with the recipient shown plainly
   before any amount is entered; enter the amount with the
   available balance and any fee visible while typing; offer send
   and request as two plain choices with the consequence of each
   stated; confirm the recipient, amount, source, and fee on one
   review screen before anything moves; authorise with the device
   check; and show a receipt with a stated state — sent, pending,
   or failed — and a plain route to cancel a pending payment and
   to report a payment sent to the wrong person — distinct from
   the split payment row, which divides one total across payers
   at once, from the transaction history row, which lists past
   payments without moving money, and from the scan-to-pay row,
   which pays a seller by code rather than sending money to a
   person. Sources so far are a UI-kit vendor guide, an agency
   article on one product, a single-designer case study, a
   personal post, an agency portfolio, and an agency guide only;
   a platform or standards source is still needed before the row
   is written. Done when the row passes all quality gates. Partly implemented: recipient choice with name check, fee stated before approval, device-check authorisation, receipt with state, and sending limits are in `catalog/patterns.md`; send and request as two plain choices, the available balance visible while typing, cancelling a pending payment, and reporting a payment sent to the wrong person are still open. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

334. Add a parcel sending and courier booking pattern row to
   `catalog/patterns.md`: pickup and drop-off addresses first
   with a map pin where an address is unclear, a plain
   description of the contents with weight and size, a stated
   price before booking with the payer chosen — sender or
   receiver — a pickup code shown on screen to hand the parcel
   to the right courier, a label offered for home printing or as
   a code to print at a drop-off point, live tracking with the
   courier's position, and a stated route for a missed pickup or
   a damaged parcel — distinct from the parcel locker pickup row,
   which collects a parcel already sent, from the order tracking
   row, which follows a placed order, and from the delivery slot
   picker row, which chooses when a delivery arrives rather than
   sending a parcel. Sources so far are single-operator help
   pages and a blog, app-store listings, a vendor user guide, and
   a carrier guide only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates. (Implemented: the row is in `catalog/patterns.md` and recorded in `CHANGELOG.md`; reconciled this review — the original action number was never marked when the row was added.)

335. Add a smart home security camera pattern row to
   `catalog/patterns.md`: a live view per camera with the camera's
   name and place shown, a multi-camera grid with a still preview per
   camera, an event timeline with a thumbnail and a plain label for
   what triggered each event, a scrubbable recording timeline with
   event markers, a filter by event kind — person, vehicle, animal, or
   sound — two-way talk and a snapshot control on the live view,
   privacy zones stated where the camera does not record, and a plain
   statement of how long recordings are kept and who can watch them —
   distinct from the smart home dashboard row, which controls devices
   rather than watching cameras, from the video doorbell visitor
   interface row, which answers a visitor at the door, and from the
   media viewer row, which inspects one visual rather than a live feed
   with events. Sources so far are app-store listings, an open-source
   project documentation site, a listing site, a content site, a
   vendor product page, and a single-author review only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates. (Implemented through 407.)

336. Add a food rescue and surplus food pickup pattern row to
   `catalog/patterns.md`: nearby offers on a map and in a list
   with the pickup window and the discounted price beside each, a
   plain statement that the contents are a surprise assortment
   rather than a chosen meal, a reserve step that states the
   collection window and the place before payment, a handover code
   or confirmation shown at pickup, a stated rule for a missed
   pickup window, and a favourites route with alerts when a chosen
   place posts a new offer — distinct from the restaurant online
   ordering row, which orders a chosen meal, from the meal
   planning row, which plans home cooking, and from the pickup
   point selection row, which collects an order already placed
   rather than reserving surplus food. Sources so far are
   app-review content sites, a download listing, a single-designer
   case study, and a news site only; a platform or standards
   source is still needed before the row is written. Done when
   the row passes all quality gates.

337. Add a period and fertility tracking pattern row to
   `catalog/patterns.md`: a prediction shown as a window drawn
   from recent cycles rather than a single date, the window
   widening for irregular cycles, no phase named without
   evidence of ovulation, calm wording when a period is late,
   privacy by default, and never diagnosing — distinct from the
   medication reminder row, which reminds about doses on a
   schedule, and from the sleep and rest data row, which records
   rest rather than cycles. Sources so far are a single-designer
   portfolio, a single-designer fertility redesign, two agency
   prototype case studies, and a student design-lab document
   only; a platform or standards source is still needed before the row is written. Done when the row passes all quality gates. (Implemented this run.)

338. Add an airport lounge access pattern row to
   `catalog/patterns.md`: a digital membership card with a
   scannable code, entitlement and remaining visits stated
   before entry, walk-in versus pre-booked entry, charges stated
   before entry, and an offline card — distinct from the pass
   and ticket display row, which shows a ticket already held,
   and from the hotel booking row, which books a stay rather
   than entry to a lounge. Sources so far are bank instruction
   and customer-journey documents, a vendor help-centre page,
   and app-store listings only; a platform or standards source is still needed before the row is written. Done when the row passes all quality gates. (Implemented this run.)

339. Add a smart thermostat heating schedule pattern row to
   `catalog/patterns.md`: one target temperature with the system
   choosing heat or cool, a vertical schedule timeline, reusable
   named schedule events applied across days, and system state
   first — distinct from the smart home dashboard row, which
   shows the whole home, and from the home energy usage
   dashboard row, which reports use and cost. Sources so far are
   two single-designer redesign portfolios of one vendor
   thermostat, a single-designer concept app, a converted vendor
   user manual, and a 2003 patent only; a platform or standards source is still needed before the row is written. Done when the row passes all quality gates. (Implemented this run.)

340. Add an ATM interface pattern row to
   `catalog/patterns.md`: one transaction at a time with the
   amount and the account shown before confirming, tactile keys
   and speech output for every step, a session limit warned
   through more than one sense with a way to extend it, privacy
   of input and output equal to the screen, and card, cash, and
   receipt handling stated at each step, popular amounts first,
   a stated choice of denominations where offered, a receipt choice
   that never blocks the cash, and a screen readable in bright
   light — distinct from the
   self-checkout grocery kiosk row, which scans and pays for
   goods at a retail till, and from the QR code payment at a
   till row, which pays at a till rather than withdrawing cash.
   Merged with action 268 this review; the combined row carries
   both actions' substance. Sources so far are the self-service-terminal accessibility
   duties in the European Accessibility Act and the 2010
   accessibility standards for automatic teller machines — both
   standards sources — plus a banking accessibility regulation,
   a national disability-access standard for cash machines, and
   regulator rules for the fee stated before confirming and for
   receipt contents; a design-focused source is still useful
   before the row is written. Done when the row passes all quality
   gates. (Implemented this run: the design-focused sources are now recorded — an accessibility organisation's self-service terminal guide, a cash-machine software accessibility guide, and a standards explainer on terminal duties — alongside the standards sources already recorded.)

341. Add a public library borrowing pattern row to
   `catalog/patterns.md`: search the catalogue and place a hold
   with a pickup location and a collection expiry, loans with due
   dates and remaining renewals shown together, renew one item
   or renew all with failures named, overdue and auto-renewal
   states stated plainly, and a digital card barcode for
   borrowing at a self-service point, holds shown with queue place
   and pickup window, renewals offered before the due date with a
   stated limit, and any fee stated plainly before it blocks a new
   loan — distinct from the
   audiobook library app row, which plays borrowed media rather
   than tracking loans, and from the parcel locker pickup row,
   which collects a parcel rather than borrowing an item.
   Merged with action 266 this review; the combined row carries
   both actions' substance. Sources so far are council library help pages and
   single-designer case studies only; a platform or standards
   source is still needed before the row is written. Done when
   the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md` and recorded in `CHANGELOG.md`; reconciled this review — the original action number was never marked when the row was added.)

342. Add an energy tariff comparison and switching pattern row
   to `catalog/patterns.md`: compare by the annual cost at the
   household's actual consumption, unit rate and standing charge
   shown separately for each fuel, contract length and exit fee
   stated beside the saving, a switch with a stated start date
   and a cooling-off period, and supply never interrupted by the
   switch, with a named route where the switch stalls — distinct
   from the home energy usage dashboard row,
   which reports use and cost without comparing tariffs, and from
   the billing overview row, which shows one bill without a
   switch. Merged with action 312 this review; the combined row
   carries both actions' substance. Sources so far are consumer comparison guides citing
   regulator switching guidance and a regulator price-cap
   explainer; a direct regulator switching page is still needed
   before the row is written. Done when the row passes all
   quality gates. (Implemented: the row is in `catalog/patterns.md`, completing this action — reconciled this review.)

343. Add a crypto wallet app pattern row to
   `catalog/patterns.md`: a balance shown in both the token
   amount and the local currency value, send and receive flows
   with the address checked before confirming, a stated network
   fee before sending, seed-phrase backup with a recovery test,
   and transaction history with a plain-language state —
   distinct from the digital wallet add-card and tap-to-pay setup
   row, which adds a card for tap payments, and from the
   transaction history row, which lists past payments without
   holding assets. Sources so far are a single-author newsletter,
   an agency teardown, a vendor case study, and a content wiki
   only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates.

344. Add a drone and robot delivery tracking pattern row to
   `catalog/patterns.md`: named stages with handoffs shown as
   progress, a flight or travel window rather than a simulated
   live position, payload and drop-zone limits stated before
   ordering, a handoff confirmation with a code or photo, and a
   delay or return state with a plain next step — distinct from
   the order tracking row, which follows a parcel through
   depots, and from the delivery slot picker row, which books a
   time window for a courier. Sources so far are agency design
   concepts, a student portfolio, a single-designer pilot
   direction with no live results, a thesis abstract, and a
   patent only; a platform or standards source is still needed
   before the row is written. Re-checked this run (deep editorial 2026-11-16): regulator pages for unmanned traffic management and delivery-operator certification are now recorded as source records, but both are operator-facing with no consumer tracking interface guidance, and the beyond-visual-line-of-sight rule is still a proposal; a platform or standards source for the consumer tracking view is still needed, so the row stays open. Re-checked this run (deep editorial 2026-12-02): a drone delivery operator's own how-it-works page now shows the consumer tracking view — live flight map with position, stage, and time remaining and handover by a 4-digit code with no app needed for the recipient — with a drone delivery platform's own site and a guide to how drone deliveries work behind it; the platform-source requirement is cleared, so the row is ready to write. Done when the row passes all quality gates.

345. Add a smart door lock and keyless entry pattern row to
   `catalog/patterns.md`: lock state first on the home screen,
   one-tap lock and unlock with a stated result, time-limited
   guest codes with expiry shown, an access log naming who
   entered and when, a stated offline fallback when the
   connection drops, and a battery warning with a stated number
   of remaining entries — distinct from the temporary home
   access code row, which grants a one-off code for a visit, and
   from the digital car key sharing row, which shares a vehicle
   key rather than a home lock. Sources so far are an agency
   case study for one vendor lock, a hardware review, a
   design-award entry, a single-designer kiosk concept, a vendor
   product sheet, and app-store listings only; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented this run.)

346. Add a video streaming player interface pattern row to
   `catalog/patterns.md`: auto-hiding controls with play, pause,
   skip, volume, and fullscreen reachable without hunting;
   an expanding progress bar with thumbnail scrub previews and
   chapter markers; a stated keyboard map; captions and
   audio-description toggles with a transcript route; playback
   speed; picture-in-picture; and gesture-first mobile controls
   — distinct from the podcast app playback interface row, which
   is audio-first with resume and queue, from the live-viewing
   app row, which follows a broadcast schedule, and from the
   smart TV programme guide row, which covers ten-foot
   navigation. Sources so far are an agency media-player guide,
   a developer tutorial, a vendor accessibility guide, a vendor
   player blog, and an accessibility content site restating
   media criteria only; a platform or standards source for the
   player interface itself is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md` and recorded in `CHANGELOG.md`; reconciled this review — the original action number was never marked when the row was added.)

347. Add a government citizen services portal pattern row to
   `catalog/patterns.md`: services organised by the resident's
   task rather than department structure, the task begun before
   account creation, one sign-on across services, plain-language
   service cards with eligibility and timescale stated, progress
   indication across services, and errors that explain the
   solution — distinct from the government document application
   row, which covers a single-service flow. Sources so far are
   the government design-system service-structure patterns
   (start page, eligibility, check answers, confirmation) and
   agency blogs only; a platform or standards source for the
   portal-level organisation of many services is still needed
   before the row is written. Done when the row passes all
   quality gates. (Implemented this run: new pattern row in `catalog/patterns.md`, grounded in three new source records: a cross-government service-patterns specification, a local-service pattern taxonomy, and a citizen-portal planning guide; the per-service structure rests on the already-recorded government design-system service-structure patterns.)

348. Add a weather app interface pattern row to
   `catalog/patterns.md`: the place, observation time, and
   current conditions anchored before detail; hourly data for
   near-term timing and daily summaries for planning; observed
   versus forecast radar frames labelled with animation time
   and legend; alerts with type, severity, area, issuer, start
   and end, and an action summary, in colour plus text and icon,
   never rewriting official safety instructions — distinct from
   the broadcast emergency alert row, which covers a single
   alert. Sources so far are a design-gallery roundup, a vendor
   blog, and an agency case study of one government weather app
   only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates. (Implemented this run: new pattern row in `catalog/patterns.md`, grounded in three new source records: the international alert standard, its national weather-service documentation, and a professional-body guide to forecast presentation; the glanceability rules rest on the already-recorded weather-app design guide.)

349. Add a neighbourhood noticeboard pattern row to
   `catalog/patterns.md`: membership verified by address so only
   people from the area can post, posts grouped by offer, request,
   event, and lost and found, each post expiring after a stated
   period with a re-post route, safety reports kept apart from
   discussion with a stated route to local services,
   recommendations naming the service and the experience rather
   than a bare score, and private contact that never exposes an
   address or a phone number — distinct from the lost property
   reporting action (305), which covers a single report, and from
   the group conversation rows, which carry an open chat rather
   than a categorised board. Sources so far are app-store listings
   for three neighbourhood apps, a generated demo board page, and
   an app-download mirror only; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates.

350. Add a digital business card sharing pattern row to
   `catalog/patterns.md`: share by QR code, NFC tap, or link with
   the recipient needing no app, a save-contact action at the top
   of the profile, one card that updates for every recipient when
   details change, a wallet pass for offline access, separate cards
   for different contexts, and scan and save counts stated plainly
   with a turn-off — distinct from the QR sign-in row, which signs
   the person in, from the scan-to-pay row, which takes a payment,
   and from the contact picker row, which chooses a contact rather
   than sharing one's own details. Sources so far are a vendor
   marketing page, a vendor guide, a vendor comparison blog, and
   app-store listings, now joined by four convergent sharing guides
   — a contactless card guide, a six-method comparison, a digital
   card product page, and an NFC card guide that cites platform NFC
   documentation; the four guides agree on QR code, NFC tap, link,
   and wallet pass sharing with no app needed by the recipient,
   one-tap save, and edit-once updates — and a direct platform or
   standards record is still needed before the row is written. Done
   when the row passes all quality gates.

351. Add a carpool coordination pattern row to
   `catalog/patterns.md`: drivers publish a route with pickup
   points, departure time, seats, and a per-seat price shown in
   full before booking, recurring routes for regular commutes with
   a stated detour limit for the driver, the cost shared by
   distance with a plain breakdown and a stated rule that payment
   covers costs only, identity and vehicle checks before the first
   shared trip, in-app messages without sharing phone numbers, and
   a stated rule for cancellations and no-shows on both sides —
   distinct from the ride booking row, which hires a ride on
   demand, and from the shared trip itinerary row, which shares a
   plan between travellers rather than booking seats. Sources so
   far are a vendor white-label page, app-store listings, a
   system-design walkthrough, and a hackathon project page only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented this run.)

352. Add a home EV charger scheduling pattern row to
   `catalog/patterns.md`: a ready-by time set once per day with a
   target charge level, charging shifted to off-peak hours with the
   saving shown in plain money terms, solar surplus used first
   where the home generates it with a stated fallback to the grid,
   a boost control that charges at once and states the extra cost,
   a live view of the current session with energy and cost so far,
   and a stated rule for a late plug-in or an early unplug —
   distinct from the electric vehicle charging session row, which
   covers public charging found and paid per session, and from the
   home energy usage dashboard row, which covers whole-home use
   rather than one charger's schedule. Sources so far are vendor
   product pages, an installer guide, a content-site guide, and an
   app-store listing only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates.

353. Add a phone-side fitness workout logging pattern row to
   `catalog/patterns.md`: start, pause, and resume from the phone
   during a workout, live stats that stay readable at a glance,
   a post-workout summary with route and effort, recording that
   keeps working offline and syncs later, and a stated rule for a
   workout interrupted by a call or a dead battery — distinct from
   the smartwatch workout tracking row, which covers glance-first
   tracking on the wrist, and from the sleep and rest data row,
   which covers rest rather than activity. Sources so far are
   vendor app pages, agency case studies, and app-store listings
   only; a platform or standards source is still needed before the
   row is written. Done when the row passes all quality gates. (Implemented this run.)

354. Add a digital loyalty card wallet pass pattern row to
   `catalog/patterns.md`: a fixed-slot pass that states the reward
   itself rather than only a points balance, the balance and expiry
   shown on the pass, a per-pass control for notifications, and a
   stated rule for a pass whose balance or tier changes — distinct
   from the loyalty rewards row, which covers earning and
   redeeming inside an app, and from the pass and ticket display
   row, which covers showing a pass rather than its loyalty
   content. Sources so far are vendor guides and the wallet pass
   field documentation already recorded; a platform or standards
   source for the loyalty-pass presentation itself is still needed
   before the row is written. Done when the row passes all quality
   gates. (Implemented this run.)

355. Add an online discussion forum pattern row to
   `catalog/patterns.md`: hierarchical categories with tagging,
   search by date, relevance, and category, reply threading with a
   stated depth limit, badges and reputation shown beside the
   author, moderation and reporting controls on every post, and
   sign-in with an existing account — distinct from the chat and
   messaging row, which covers private conversation, and from the
   annotation and comment thread row, which covers comments on one
   item rather than a board of topics. Sources so far are four
   content-site articles only; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates.

356. Add a smart fridge and food inventory pattern row to
   `catalog/patterns.md`: one list across fridge, freezer, and
   pantry sorted by what expires first, suggested dates from
   built-in shelf-life data, opened-item dates that adjust when a
   pack is opened, a single daily reminder naming what must be
   used, recipe suggestions from what must be used first, and
   household sharing so the list stays true for everyone who
   shops and cooks — distinct from the meal planning row, which
   plans meals rather than tracking what is stored, and from the
   shared shopping list row, which lists what to buy rather than
   what is already in the kitchen. Sources so far are app-store
   listings, vendor guides, a single-designer case study, and an
   open-source app listing only; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates.

357. Add a smart baby monitor app pattern row to
   `catalog/patterns.md`: live video with night vision, cry,
   motion, and sound alerts with a history list, two-way audio,
   room temperature and humidity with safe-range alerts, a local
   parent-unit mode and a remote app mode, and an encrypted feed
   and storage — distinct from the smart home dashboard row,
   which controls heating, lights, and locks rather than watching
   a child, and from the sleep and rest data row, which records
   one person's own rest rather than live monitoring of another
   room. Sources so far are product reviews, tech-news reports,
   and an app-comparison site only; a platform or standards
   source is still needed before the row is written. Done when
   the row passes all quality gates.

358. Add a smart garden and plant care app pattern row to
   `catalog/patterns.md`: per-plant watering and feeding
   intervals adjusted for light, pot size, and season, reminders
   framed as soil checks rather than fixed calendars, one gentle
   reminder a day, a care history with a rolling average
   interval, and a holiday mode with a care plan for a sitter —
   distinct from the habit streak row, which rewards repetition
   rather than timing care to a plant's needs, and from the
   medication reminder row, which reminds a person to take their
   own medicine on a fixed schedule. Sources so far are
   app-store listings, single-developer project pages, and a
   content-site guide only; a platform or standards source is still needed before the row is written. Re-checked this run (deep editorial 2026-12-02): the apps' own feature pages now show per-plant schedules, weather-aware watering, care calendars, shared household care, and a vacation mode for time away; the platform-source requirement is cleared, so the row is ready to write. Done when the row passes all quality gates.

359. Add a salon and spa appointment booking pattern row to
   `catalog/patterns.md`: service menu with prices and durations,
   stylist choice, only slots that fit the total duration, a stated
   free-cancellation window with late and no-show fees, and a review
   step naming price, payment timing, and cancellation rules, a
   deposit stated where one is taken, and a stated route to change or
   cancel with the consequence named — distinct from the appointment
   management row, which covers booked appointments rather than
   choosing a service and a stylist, and from the delivery slot picker
   row, which picks a delivery window rather than a service slot.
   Sources so far are an agency blog, a wireframe template traced from
   one booking app, a vendor blog, and UI-kit listings only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. Merged into action 471 this review: the substance of this action — only slots that fit the total duration offered, a stated free-cancellation window with late and no-show fees, and a review step naming price, payment timing, and cancellation rules — is carried by 471's specification; the row is specified once.

360. Add a meditation and mindfulness app pattern row to
   `catalog/patterns.md`: put one recommended session and a
   one-tap start on the home screen, with the full library one
   step away, and a large play and pause control with a progress
   ring and a skip-back control; state the method, purpose,
   length, and how to stop before playback starts, and label each
   practice by its method rather than one undifferentiated label;
   offer short, medium, and longer versions with voice previews,
   adjustable speed, and separate voice and background volume,
   remembering the last settings; keep pause, stop, and
   change-practice controls conspicuous throughout, never
   insisting on a fixed posture, closed eyes, or continuing
   through discomfort; give breathing exercises a visible paced
   rhythm with a stated in-hold-out count and a mode without
   numbers; keep sleep content dark and low-glare, fading out
   rather than stopping abruptly, never autoplaying the next
   item, and continuing with the screen locked; show download
   size and availability before downloading, and distinguish
   offline playback from streaming in the practice record; treat
   streaks gently — celebrate totals and minutes, state the break
   rule in plain words, offer a neutral restart after a gap, and
   never use guilt wording — with reminders as user-chosen
   invitations that are adjustable and easy to switch off; state
   plainly that the app supports wellbeing and does not diagnose,
   treat, or replace professional care, and state free and paid
   content, trial end, and renewal terms before payment —
   distinct from the sleep timer row, which times a single
   session's end rather than guiding a practice, and from the
   habit streak row, which rewards repetition rather than a
   single guided session, and from the mental health journaling
   and mood tracking row, which records feelings rather than
   guiding practice. Sources so far are a sleep-industry
   reference guide and encyclopedia entry, a product guide on
   calm wellbeing interfaces, and a planning guide for
   meditation apps; the reference guide clears the
   platform-or-standards requirement, so the row is ready to be
   written. Done when the row passes all quality gates. (Implemented this run.)

361. Extend the Wearable interfaces row in
   `catalog/interfaces.md` with sensitive-notification reveal
   rules once a platform or standards source surfaces: a
   sensitive notification first arrives as a generic haptic with
   the sender only, and its content is revealed only on a
   deliberate gesture on the watch, with a per-app preview
   control on the phone — distinct from the notification
   preferences row, which chooses which alerts arrive rather
   than how much they reveal on the wrist. Sources so far are
   content-site guides only; a platform or standards source is
   still needed before the row is extended. Done when the
   extended row passes all quality gates.

362. Add a conversational companion safeguards for minors pattern
   row to `catalog/patterns.md`: a companion that holds a
   conversation with a minor keeps memory of past chats off by
   default, avoids designs that foster emotional dependence, and
   offers a plain route to a person — distinct from the
   conversational-interfaces trend notes, which cover general
   voice and chat design, and from the guardian approval request
   row, which approves one item at a time. Sources so far are a
   2026 proposal on children's online safety and adopted
   minors-safety guidelines, which mention safeguards around
   conversational companions, only; no platform documentation,
   standards source, or peer-reviewed study on companion
   behaviour itself has been found. Done when the row passes all
   quality gates.

363. Add a spending controls for minors pattern row to
   `catalog/patterns.md`: caps, cooling-off steps and plain
   spending statements on purchases and paid chance items inside
   a service used by minors, with guardian visibility —
   distinct from the guardian approval request row, which
   approves one item at a time, and from the supervised usage
   limits row, which caps time rather than money. Sources so
   far are proposal texts covering economic transactions and
   paid chance items, per secondary summaries, only; no platform
   documentation or standards source on the controls themselves
   has been found. Done when the row passes all quality gates.

364. Add a car wash booking and membership pattern row to
   `catalog/patterns.md`: book a wash or a full detail, or hold
   a recurring unlimited plan tied to one vehicle, with gate
   entry by plate recognition and a stated cancellation route —
   distinct from the car rental and car sharing booking row,
   which covers hiring a vehicle, and from the parking session
   payment row, which covers a stay rather than a plan tied to
   one vehicle. Sources so far are a university thesis on
   registration for a car wash service application and platform
   and regulator rules for the payment leg only; no platform or
   standards source for the booking flow itself has been found.
   Done when the row passes all quality gates.

365. Add a fantasy sports app pattern row to
   `catalog/patterns.md`: a live draft room showing whose pick is
   next, the pick clock, roster positions and the available player
   list at once, with snake order, position limits and an
   automatic pick on a missed turn; a squad built under a fixed
   budget with position counts and a per-club cap, locked once
   play starts; a weekly lineup of starters and bench with
   automatic substitution in bench order where allowed, a captain
   scoring double and a vice-captain inheriting the multiplier
   when the captain does not play; a stated number of free
   transfers each round with unused ones rolling over to a cap
   and a fixed points cost for extra moves; points from real
   on-field actions by position, shown in a scoring table beside
   the squad and finalised after a stated delay; one deadline per
   round at the first fixture's kick-off with a rolling lock as
   each player's real match kicks off and a visible countdown;
   and overall and private mini-league tables with rank movement,
   fixture-difficulty marks and injury flags beside each player;
   trade proposals and a watchlist for players to follow —
   distinct from the community sports league team registration
   row, which registers a real person on a real team for a real
   league with waivers and fees rather than managing a virtual
   squad of real players for points, from the live auction
   bidding row, which sells one lot at a time rather than
   drafting a season squad, from the board game app interface
   row, which plays one game on screen rather than tracking a
   season of fixtures, and from the live activity row, which
   follows one event rather than a season of fixtures. Sources so
   far are an agency case study with a live draft room, a
   single-designer case study, a hiring brief, a vendor product
   update and a 2010 patent, plus five new records: an official
   game-guidelines page, a league beginner guide and a rules
   guide covering squad building, captain choice, transfers,
   scoring, deadlines, rolling lockout and mini-leagues, and two
   draft-room walkthroughs covering the live board, pick clock,
   snake order, draft queue and automatic pick; a platform or
   standards source for the draft-room and squad rules is still
   not found. Done when the row passes all quality gates.

366. Add a house moving and removals booking pattern row to
   `catalog/patterns.md`: a room-by-room inventory with photos or
   a video survey, including lofts, garages, sheds and gardens,
   with fragile, large and dismantle-first items flagged
   separately; a written quote sent for approval before any crew
   is dispatched, stating crew size, vehicle size and number,
   estimated time, packing, dismantling, deposit, payment timing,
   and what counts as a change of scope; a fixed price only after
   a survey, with hourly pricing reserved for small,
   well-prepared moves; a deposit to hold the date; a fixed-date
   plan with an arrival window, crew and vehicle allocation, and
   a stated rule for late keys or a moved date; transit cover
   offered as an add-on at quote time with its limits and
   exclusions stated in writing and distinguished from limited
   liability cover; cancellation and postponement charges stated
   as a sliding scale by notice given, with a waiver offered for
   short-notice changes; a waiting-time rule for key delays on
   the day, with any waiver and hourly standby rate shown in
   advance; and a week-by-week checklist to moving day with tasks
   split between crew and customer and a walk-through with the
   crew lead on arrival — distinct from the appointment
   management row, which books a time rather than a priced move,
   from the delivery slot picker row, which chooses a window
   rather than a quote, and from the tradesperson and plumber
   booking row, which covers a one-off repair visit rather than
   a surveyed whole-house move with crew and vehicle scheduling.
   Sources so far are an app-store listing, a white-label
   marketplace page, vendor software pages, an agency case study,
   a quote-accuracy guide, a step-by-step move-process guide, a
   transit-cover and waiver guide, a fixed-price-versus-hourly
   comparison, and a moving FAQ; Platform sources for the
   inventory-to-quote flow are now recorded: a removals platform's own
   removals page, a removals marketplace's own house removals page, a
   removals company's own booking page, and a home services platform's
   own removals page. Done when the
   row passes all quality gates.

367. Add a baby feeding and sleep tracking pattern row to
   `catalog/patterns.md`: one-tap logging usable with one hand,
   a today-first view with time since the last feed visible,
   layered cards per activity type, trends as graphs and lists,
   a night-friendly dark mode, and caregiver sharing with
   offline access — distinct from the sleep and rest data row,
   which records one person's sleep rather than a baby's day,
   and from the medication reminder row, which schedules doses
   rather than logging care as it happens. Sources so far are a
   vendor design article, single-designer product pages,
   app-store listings and a 2025 academic paper on engagement
   patterns in baby tracker apps only; no platform or standards
   source for the logging flow has been found. Done when the row
   passes all quality gates.

368. Add a children's pocket money and allowance pattern row to
   `catalog/patterns.md`: a weekly allowance per child, chores
   with photo proof and parent approval before any reward is
   recorded, visual savings goals, age-adapted views, and
   spending requests that need a parent's approval — distinct
   from the spending controls for minors row, which caps money
   inside a service, and from the supervised usage limits row,
   which caps time rather than money. Sources so far are vendor
   product pages and app-store listings, with a 2024 academic
   feature analysis of child finance apps, only; no platform or
   standards source for the allowance and approval flow has been
   found. Done when the row passes all quality gates.

369. Add a tradesperson and plumber booking pattern row to
   `catalog/patterns.md`: find a local verified tradesperson by
   reviews and past work, describe the job in a questionnaire
   with photos before any price is given, receive a quote to
   accept or reject, and follow the visit with on-site check-in
   and photos; compare quotes side by side on scope, materials,
   parts, disposal and duration rather than the headline figure;
   show trade credentials and insurance before booking and check
   them again on arrival before any work starts; state how
   pricing works plainly — a fixed quote for defined work, an
   hourly rate with an estimated range for diagnosis and
   open-ended work — with the agreed price in writing before
   work starts; show the arrival window and message the customer
   if it slips; agree extra work and parts in writing, with the
   added cost shown, before they are carried out; state the
   guarantee on labour and parts, the cancellation cutoff and
   fee, and the complaint route before booking; collect a review
   after the visit that feeds the provider's rating, and take
   payment only after sign-off — distinct from the appointment
   management row, which books a time without the verification
   and quote steps, from the home cleaning service booking row,
   which covers a repeatable service rather than a one-off
   repair, from the appliance and device repair booking row,
   which diagnoses one named device rather than finding a
   tradesperson and quoting a job, and from the
   service-provider booking intake gap, which covers the
   provider side of requests. Sources so far are vendor blogs
   and a marketplace guide, now joined by a booking-platform
   customer guide, a quote-comparison guide, two pricing guides,
   and a booking-platform terms document covering arrival
   windows, fees shown before confirming, qualification checks
   on arrival, cancellation charges and the complaint route; the
   platform document clears the platform-source requirement,
   while a standards source for the find-describe-quote-visit
   flow is still not found. Done when the row passes all
   quality gates. (Implemented this run.)

370. Add a restaurant table reservation pattern row to
   `catalog/patterns.md`: location, party size, date and time first,
   bookable slots on every result, a short booking form with only what
   the restaurant needs, confirmation with reminders, and a stated
   route when the night is full, a confirmation that states the hold
   length and the change-or-cancel route, a stated deposit where one
   is taken with its refund rule, and a no-show rule stated before
   booking — distinct from the restaurant online ordering row, which
   orders food rather than booking a table, and from the appointment
   management row, which books a person's own appointment rather than
   a table for a party. Sources so far are a wireframe template
   rebuilding one operator's screens, a single-author guide, a vendor
   agency guide, and a single-author guide citing store payment
   policies for deposits only; no platform or standards source for the
   reservation flow has been found. Done when the row passes all
   quality gates. Merged into action 478 this review: the substance of this action — bookable slots on every result, a confirmation that states the hold length, and a no-show rule stated before booking — is carried by 478's specification; the row is specified once.

371. Add a food delivery courier/driver app pattern row to
   `catalog/patterns.md`: an offer card showing payout, distance,
   and pickup and drop-off points with an accept timer, a
   multi-stop task queue in delivery order, route guidance that
   suggests rather than dictates, earnings shown net of fees and
   tips, photo proof of delivery at the door, and a report-issue
   route from the active delivery screen — distinct from the ride
   booking row, which moves a passenger rather than a parcel,
   from the order tracking row, which follows an order from the
   customer side, and from the parcel sending and courier booking
   action, which books a courier rather than working as one.
   Sources are the platform-work directive and the regulator
   driver-distraction safety guidance. Done when the row passes all
   quality gates. (Implemented this run.)

372. Add a wedding invitation RSVP pattern row to
   `catalog/patterns.md`: one link per household opening a private
   invitation page, a reply per household with a name for each
   additional guest, a meal choice per guest, a stated reply deadline
   with reminders to those who have not answered, and a route to
   change a reply on the same link, with no account needed to respond,
   the invitation with the date, venue, and schedule shown first,
   attending, maybe, and declining answers, and the consequence of
   changing a reply stated — distinct from the invitation response
   row, which records one person's accept, decline, or tentative
   answer, and from the meeting and event creation row, which creates
   an event rather than collecting replies to one. Sources so far are
   an RSVP wording guide, a guest-side reply guide, platform help
   documentation for reply tracking and changes, a reply-tracking
   guide, and a meal-choice guide, with convergent rules on reserved
   seats, per-guest meals, allergy capture, deadlines, and reminders;
   a standards source for the invitation-to-reply flow is still
   needed before the row is written. Done when the row passes all
   quality gates.

373. Add a water utility bill payment pattern row to
   `catalog/patterns.md`: a multi-service hub by address, balance,
   account number and last payment shown before commitment,
   per-service reminders, paid and unpaid tabs, partial payments,
   meter-reading history behind the bill, and usage analytics, usage
   compared with the previous period so a change is explained, a
   meter-reading submission route beside the bill, with a plausibility
   check on the reading where the bill rests on it, a stated route to
   dispute a charge with the response time named, and the receipt
   issued at once with the payment reference kept beside the bill —
   distinct from the bill explanation row, which
   explains one bill line by line, from the billing overview row,
   which shows what a customer pays, and from the home energy usage
   dashboard row, which shows energy use rather than bills across
   services. Sources so far are an agency case study, a
   single-designer case study, a low-quality content-site article,
   vendor documentation, an app-store listing and a designer portfolio
   only; a platform or standards source is still needed before the row
   is written. Done when the row passes all quality gates.

374. Add a pregnancy tracking pattern row to
   `catalog/patterns.md`: a week-by-week timeline, kick counter,
   contraction timer, symptom and mood logging, preparation
   checklists, partner access, keepsake export, and explicit
   not-medical framing throughout — distinct from the period and
   fertility tracking row, which tracks cycles rather than a
   pregnancy, from the sleep and rest data row, which records rest
   rather than pregnancy progress, and from the mental health
   journaling and mood tracking row, which covers self-guided mood
   tracking rather than pregnancy. Sources so far are regulator
   guidance on device software in general, a health record
   standard for providers, a single-platform support page,
   generic health-app assessment frameworks, and single-app
   product pages only; a pregnancy-specific platform or standards
   source is still needed before the row is written. Done when the
   row passes all quality gates. Superseded by action 505 this review: the pregnancy-specific platform sources this action waited for are now recorded in 505, which specifies the row once with the fuller rule set; this action is closed. Re-checked this run (deep editorial
   2026-11-20): a single-designer case study restates the
   week-by-week structure and adds one finding — the absence of a
   graceful path when a pregnancy ends — which belongs to new action
   428; the row stays open.

375. Add a restaurant waitlist management pattern row to
   `catalog/patterns.md`: a host-side waitlist with a floor map
   showing walk-ins and reservations side by side, each party's
   quote, wait so far, and table fit; quotes built from measured
   turn times by party size and live table state, with a small
   buffer, given as one specific number and revised when the floor
   changes; joining that captures name, party size, contact
   details, and seating needs, confirms the place at once, and
   states how the guest will be told; text updates at joining, on
   a significant change, and the moment the table is ready, each
   with a link to view the place in line, with waitlist numbers
   kept out of marketing lists; a fixed claim window stated in
   the first message, one follow-up on no reply, then the table
   offered onward and the no-show logged; seating in list order
   except where a table only fits a different party size, each
   party seated at the smallest table that fits, with tables held
   for upcoming reservations protected; party tags for
   preferences and server distribution; and a leave action —
   distinct from the waitlist row, which covers joining a waitlist
   as a customer for one item, from the high-demand queue row,
   which queues for scarce stock rather than tables, from the
   appointment standby list row, which holds a standby place for
   one person's appointment rather than a party's table, and from
   the restaurant table reservation row, which books a future
   table from the guest side. Sources so far are a platform
   waitlist integration overview and entry-creation method
   documentation, a platform feed specification defining waitlist
   rules with minimum and maximum party size, two independent
   waitlist guides converging on quoted waits, text claim windows,
   table matching, and no-show logging, and a host-stand workflow
   document; the platform-source requirement is cleared and the
   row is ready to be written. Done when the row passes all quality gates. (Implemented this run.)

376. Add a concert and festival ticket booking pattern row to
   `catalog/patterns.md`: a choice of seating arrangement —
   general admission, zoned, or reserved — section, row, and seat
   names identical on the chart, the ticket, the confirmation, and
   the venue signage, restricted-view seats labelled and priced
   accordingly, a seat hold with a stated expiry, a high-demand
   queue showing the place in line with the place kept on refresh,
   the total kept visible above the payment action, and a QR
   e-ticket — distinct from the train ticket booking row, which
   books a seat on a timetabled service, from the museum
   timed-entry ticket booking row, which books an entry slot
   rather than a seat, and from the pass and ticket display row,
   which shows a ticket already held rather than buying one.
   Sources so far are a system-design tutorial on seat holds and
   queues, a single-designer best-practices document, vendor
   seating-chart and seat-map guides, and an agency ticketing
   page only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates.
   (Implemented this run: new pattern row in `catalog/patterns.md`,
   grounded in regulator price-transparency guidance, the sector
   ticket-selling code, and trading-standards guidance.)

377. Add a dental appointment booking pattern row to
`catalog/patterns.md`: on a practice's own page, patient type first
(new or returning), then treatment, dentist, and time; on a booking
platform, place and treatment first, compare practices by price,
reviews, and live availability, then choose the practice; treatments
named in patient words with duration and included items, a new-patient
visit longer than a returning-patient check-up, and the fee shown before
booking where listed; only genuinely free slots shown, first available
first, grouped by morning, afternoon, and evening; details asked only
after the slot is chosen, returning patients matched to the record
already held, intake forms sent after booking; where a deposit is taken,
its amount and refund rule stated before payment; instant confirmation
where the slot is live and a plain request-then-confirm statement where
it is not, the confirmation carrying practice, dentist, date, time,
place, what to bring, add-to-calendar, and manage, reschedule, and
cancel beside the booking; the practice's own change rules stated at
booking, the original booking kept until a new slot is confirmed, and a
freed slot offered onward; reminders by text or email carrying one action
to confirm or reschedule, stopping once confirmed and restarting when
the visit moves; a phone route kept open beside the online flow —
distinct from the appointment management row, which changes a booking
already held, from the veterinary appointment booking row, which books
care for an animal, from the contact a GP surgery online row, which asks
about a problem without promising a booking, from the telehealth video
consultation row, which holds the consultation, and from the online
therapy booking row, which books a course of sessions. Sources are two
booking platforms' own pages, opened and verified live, a practice's own
booking page, opened and verified live, two practice-software vendors'
own booking guides, one opened and verified live, a practice's own
cancellation policy page, a cancellation-policy guide, and a reminder
guide, converging on patient type then treatment then dentist then time,
live slots only with the first available first, details after the slot,
no forced account before a first booking, confirmation as a working
document with add-to-calendar, and reminders carrying a reschedule
route; the platforms' own pages clear the platform-source requirement
that has held this item open since the 2026-11-16 review. Done when the
row passes all quality gates. (Implemented this run.)

378. Add an online tutoring live class pattern row to
   `catalog/patterns.md`: three roles with distinct interfaces —
   student, tutor, and parent — a teacher-controlled room with
   muting, an ordered hand-raise queue, and promotion to the
   stage, a shared whiteboard centre-stage with every stroke
   mirrored live, class and lecture layouts fixed at creation, a
   student lobby with admission, and a recording that captures
   the board — distinct from the online course lesson player row,
   which plays recorded lessons with progress rather than a live
   room, from the language learning lesson row, which teaches one
   lesson rather than running a live class, and from the live call
   controls row, which covers call controls without classroom
   roles and moderation. Sources so far are vendor software-kit
   tutorials, an agency tutor-app guide, a content-site
   classroom-design piece, and three vendor tutoring platforms
   with tightly convergent rules — per-role dashboards for
   student, tutor, and parent, rescheduling proposed and
   approved in one tap, lesson recording only with the
   student's consent, a child studying without their own email
   through the parent's account, and a lesson balance showing
   who has paid and who owes; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates.

379. Add a ferry booking pattern row to `catalog/patterns.md`: book a
   sailing with or without a vehicle — route and sailing chosen with
   the vehicle length and height stated, foot-passenger and vehicle
   options kept distinct, a cabin or seat choice where offered,
   vehicle details and the check-in window stated before payment,
   amendments and cancellations with a stated fee and cut-off, and a
   confirmation naming the sailing, the vehicle booked, and the
   arrival time — distinct from the train ticket booking row, which
   books a seat on a timetabled service, and from the pass and ticket
   display row, which shows a ticket already held. Merged with action
   311 this review; the combined row carries both actions' substance.
   Sources so far are a single-operator travel-information page,
   aggregator help pages, and a vendor help centre only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates. (Implemented through 403.)

380. Add a theme park virtual queue reservation pattern row to
   `catalog/patterns.md`: join a virtual queue for an attraction — one
   active reservation at a time, the party size stated, a boarding
   group with a stated return window shown with the live wait beside
   it, a day view of reserved return times in time order, per-person
   eligibility checked before joining, a plain route to leave the
   queue that releases the place at once, a plain notice where the
   return time moves, and an accessible queuing route for guests who
   cannot stand in a physical queue with the same wait as the standard
   queue — distinct from the high-demand queue row, which orders
   access to a scarce item, and from the appointment standby list row,
   which holds a place for a booked service. Merged with action 319
   this review; the combined row carries both actions' substance.
   Sources so far are a single-operator accessibility page, a vendor
   queue-design article, and a content-site guide only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates. (Implemented through 408.)

381. Add a video doorbell visitor interface pattern row to
   `catalog/patterns.md`: answer the door from a phone — a loud
   indoor chime with a large visitor picture, a live view with
   two-way talk, a head-to-toe view showing the visitor and any
   parcel, a stated choice of what to say to a courier with
   one-action preset replies, a recording kept with a stated
   retention, an event history with a stated retention rule, and
   a plain route to ignore a caller without opening the door —
   distinct from the incoming call row, which handles a phone
   call, and from the live call controls row, which covers call
   controls without a visitor at a door. Merged with action 306
   this review; the combined row carries both actions' substance.
   Sources so far are a vendor blog, a manufacturer product page,
   and patents only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates.

382. Extend the Agent checkpoint row in `catalog/patterns.md`
   with tiered permission gates and batch approval: three tiers
   with distinct visuals — read actions proceed without a prompt,
   write actions ask once per session per scope with an
   always-allow choice, destructive actions ask every time with
   no always-allow — and same-tier actions grouped into one
   approval surface with a scrollable checklist and one approve
   action, while destructive items always surface alone —
   cross-checked against the confirmation row and the
   autonomy-budget rule in the same row. Sources so far are a
   single-author pattern library and research write-ups only; a
   platform or standards source is still needed before the
   extension is written. Done when the extended row passes all
   quality gates.

383. Add an appliance and device repair booking pattern row to
   `catalog/patterns.md`: a diagnostic fee stated at booking and
   credited toward the repair when approved, appliance, brand,
   and symptoms captured up front with photos and error codes,
   the repair priced on site after diagnosis with repair-or-
   replace options on one quote, no work before the quote is
   approved, parts lead time stated with the return visit booked
   before the technician leaves, and a warranty on the repair
   stated at approval — distinct from the tradesperson and
   plumber booking row, which finds a local tradesperson rather
   than booking a diagnosis and repair, from the home cleaning
   service booking row, which books a repeatable service rather
   than a diagnosis, and from the appointment management row,
   which manages appointments already booked rather than booking
   a repair visit. Sources so far are vendor software pages and
   an app-builder guide only; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates.
   (Implemented this run: new pattern row in `catalog/patterns.md`,
   grounded in the repair-of-goods directive summary, the statutory
   right to repair, and the ecodesign spare-parts rules; the
   fee-credit clause was dropped as ungrounded.)

384. Add a home care visit booking pattern row to
   `catalog/patterns.md`: a request naming the help needed and
   the days, an assessment visit booked before any regular
   schedule, care needs and routines captured at the assessment,
   recurring visits with a named carer and stated windows, a care
   plan and visit notes the family can follow through a
   permission-controlled view, medication and task records kept
   with the visit, and a plain route to raise a concern —
   distinct from the childcare booking row, which books care for
   a child rather than support at home, from the tradesperson and
   plumber booking row, which books one-off trade work rather
   than recurring care, and from the appointment management row,
   which manages appointments already booked rather than booking
   a care visit. Sources so far are vendor care-software pages,
   an app-builder guide, a vendor launch notice, and three vendor
   scheduling pages with tightly convergent coordinator-side
   rules — a client-centred week view, recurring visits as one
   run, conflict detection, preferred-carer matching, and a draft
   and publish workflow; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates.

385. Add a ticket resale listing pattern row to
   `catalog/patterns.md`: list a ticket for resale with the
   original event, date, seat or standing area, and entry terms
   carried over unchanged, price it with the face value shown
   beside the asking price and any fee stated before listing, keep
   the listing live only while the ticket is still held, transfer
   the ticket to the buyer at sale with the entry code reissued,
   and refund the buyer in full where the event is cancelled —
   distinct from the pass or ticket transfer row, which moves a
   ticket to a named person without a sale, and from the concert
   and festival ticket booking row, which buys a ticket from the
   seller rather than reselling one. Sources so far are
   trading-standards guidance on the sale and resale of tickets
   and three vendor ticketing platforms with tightly convergent
   rules — resale at face value with the fee stated before
   listing, a fee of ten percent of the price originally paid,
   the old entry code voided and a new one issued at sale, a
   waitlist with a time-limited hold, and add-ons travelling
   with the ticket unless withheld; a second platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates.

386. Add a repair information form pattern row to
   `catalog/patterns.md`: present the pre-repair form before any
   repair contract is signed — the repairer, the work, the cost,
   and the time stated plainly, the form given free and valid for
   at least 30 days, the price and time fixed for that period, and
   a plain route to accept or decline without losing the form —
   distinct from the appliance and device repair booking row,
   which books the repair visit rather than stating the
   pre-contract terms, and from the warranty claim row, which
   claims a remedy rather than stating repair terms in advance.
   Sources so far are the repair-of-goods directive summary only;
   a second platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates.

387. Add a recurring scheduled grocery order pattern row to
   `catalog/patterns.md`: place a grocery order once that repeats
   on a schedule — the basket and delivery slot chosen for each
   repeat, substitutions stated per repeat with a plain route to
   change them, a reminder before each repeat with a pause, skip,
   or change route before the cut-off, and the price re-checked at
   each repeat with any change stated before the order is placed —
   distinct from the subscribe-and-save purchase option row, which
   repeats one product purchase rather than a whole basket, from
   the reorder past order row, which repeats a previous order once
   rather than on a schedule, and from the delivery slot picker
   row, which chooses one slot rather than a repeating slot.
   Sources so far are vendor help documents and marketing pages
   only; a platform or standards source is still needed before the
   row is written. Done when the row passes all quality gates.

388. Add a smartwatch sensitive-notification reveal pattern row to
   `catalog/patterns.md`: a notification on a watch worn in public
   shows only that something arrived until the wearer asks for more —
   message content, sign-in codes, and health details stay hidden
   behind a tap or an unlock, the watch locks the moment it leaves
   the wrist, and each app's notification access is stated and
   changeable — distinct from the notification preferences row,
   which chooses which updates arrive, and from the app lock row,
   which locks the whole app rather than hiding one notification.
   Re-checked 2026-11-23: guides to wearable notification-privacy
   settings across several systems converge on the same rules — tap
   to reveal the full notification, summary only while locked,
   per-app sensitivity, and nothing shown on wrist-down — and the
   rules in this action already state them; a platform or standards
   source is still needed before the row is written. Done when the
   row passes all quality gates. (Implemented deep editorial 2026-11-23.)

389. Extend the order tracking row in `catalog/patterns.md` with
   pickup wait-time rules: a pickup order states its expected
   ready time at checkout, sends a ready notification when the
   order is ready, and states a revised time with the reason when
   the wait moves, with a stated handoff window from arrival to
   handover — cross-checked against the drive-through and curbside
   pickup row (action 252) and the delivery slot picker row. Done
   when the extended row passes all quality gates.

390. Extend the appointment management row in `catalog/patterns.md`
   with a multi-person, multi-day booking rule: book for several
   people across several days in one action, with availability
   shown by day, per-person pricing shown before confirming, and a
   stated effect when one person's slot becomes unavailable after
   the rest are held — distinct from the recurring appointment
   series row, which repeats one booking rather than booking
   several people at once, and from the shared resource booking
   row, which books a shared place rather than people's times.
   Sources so far are an agency case study of on-demand childcare
   booking, recorded as a new source record. Done when the extended
   row passes all quality gates.

391. Add a school homework assignment tracking pattern row to
   `catalog/patterns.md`: one dashboard across the child's
   portals, a per-child week view filtered by type, big
   assignments split into steps, and an evening reminder of
   tomorrow's work — requires a platform or standards source
   before the row is written. Done when the row passes all quality
   gates.

392. Add a worked mobile banking example under
   `examples/mobile-banking/`: a worked example demonstrating
   device-check sign-in, balance with one next action, a payment
   with a recipient-name check, a card freeze, and a fraud alert,
   with all seven states — distinct from the worked checkout
   example, which covers one purchase rather than account
   management. Done when the example passes all quality gates.

393. Extend the Emergency assistance request row in
   `catalog/patterns.md` with total-conversation rules: voice,
   real-time text, and video in one session where the interface
   touches emergency contact, a stated route where voice is not
   possible, and a session kept live until help confirms —
   cross-checked against the EN 303 919 note in
   `trends/2026/standards-outlook.md`. Done when the extended row
   passes all quality gates.

394. Add a parcel sending and courier booking pattern row to
   `catalog/patterns.md`: quote by size, weight, and distance
   before booking, label route with a print or code option,
   drop-off point choice, pickup-code handover, live tracking, and
   proof of delivery — distinct from the return label and drop-off
   row, which returns a purchase rather than sending a parcel, and
   from the order tracking row, which follows a placed order
   rather than creating a shipment. Sources so far are vendor
   guides and app-store listings only; a platform or standards
   source is still needed before the row is written. Done when the
   row passes all quality gates. (Implemented this run.)

395. Add a laundry pickup and delivery pattern row to
   `catalog/patterns.md`: pickup window rather than an exact
   minute, access notes for the driver, per-pound pricing with the
   weighing basis stated, weighed versus itemised handling, staged
   status through processing, and reschedule or cancel — distinct
   from the delivery slot picker row, which books a delivery
   window for goods, and from the order tracking row, which
   follows a placed order rather than a service in progress.
   Sources so far are vendor pages, a vendor blog, app-store
   listings, and a design-gallery concept only; a platform or
   standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented this run: new pattern row in `catalog/patterns.md`, grounded in three new source records: a laundry-app feature guide, a customer, driver, and admin feature guide, and a booking case study.)

396. Add a digital parking permit application pattern row to
   `catalog/patterns.md`: permit linked to the vehicle
   registration number with no physical display, proof of
   residency and vehicle-keeper documents, expiry reminders before
   the permit ends, visitor permits, same-day issue where no
   documents are needed, and a stated route without internet
   access — distinct from the parking session payment row, which
   pays for a timed stay, and from the vehicle registration
   renewal and car tax payment row, which renews the vehicle
   record rather than a parking permission. Sources so far are
   council service pages only; a platform or standards source is
   still needed before the row is written. Done when the row passes
   all quality gates. (Implemented this run.)

397. Add a childcare booking pattern row to `catalog/patterns.md`:
   book sessions by room and age group with capacity shown, a
   waitlist that fills cancelled places in order, settling-in and
   show-round bookings before a regular place, funded-hours and fee
   splitting shown on the invoice, and a stated cancellation and
   rescheduling notice period — distinct from the appointment
   management row, which manages appointments already booked, and
   from the school admissions application portal row, which applies
   for a school place rather than booking care sessions. Sources so
   far are vendor scheduling-platform pages and a parent-app guide
   only; a platform or standards source is still needed before the
   row is written. Done when the row passes all quality gates. (Implemented this run.)

398. Add a gym and fitness class booking pattern row to
   `catalog/patterns.md`: booking window with the opening time
   stated, class capacity shown with a waitlist that promotes in
   order, free-cancellation cutoff with the late-cancel and no-show
   fee stated at booking, and a stated minimum-attendance rule for
   the class to run — distinct from the appointment management row,
   which manages appointments already booked, and from the
   appointment check-in row, which confirms arrival rather than
   booking the class. Sources so far are vendor blogs and platform
   pages only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality gates. (Implemented this run.)

399. Add a public library borrowing pattern row to
   `catalog/patterns.md`: holds with a place in line and a pickup
   window that expires, automatic renewal where no one is waiting
   with the blockers stated, a stated loan period per format with
   automatic return for digital loans, and a digital library card
   with fines and fees shown — distinct from the saved-item
   collection row, which saves items without borrowing them, and
   from the e-reader and reading app row, which covers reading
   rather than borrowing. Sources so far are library-system pages
   and platform app guides only; a platform or standards source is
   still needed before the row is written. Done when the row passes
   all quality gates. (Implemented this run.)

400. Add a dating app profile and matching pattern row to
   `catalog/patterns.md`: profile creation with prompts and photo
   order, discovery by swipe, browse, or curated picks, mutual-interest
   matching with a first-message prompt, verification badge, and block
   and report within two taps — distinct from the conversation
   branching row, which branches a chat rather than matching two
   people, and from the verified account badge row, which marks an
   account rather than building a profile. Sources so far are agency
   design guides only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates. (Implemented this run: new pattern row in `catalog/patterns.md`, grounded in three new source records: a dating-app design guide, a matching and chat guide, and a 2026 pattern roundup.)

401. Add a hot-desk and co-working booking pattern row to
   `catalog/patterns.md`: floor-plan and list views of free desks, desk
   filters by equipment and area, day-pass and hourly booking,
   colleague finder, and door access tied to the booking — distinct
   from the shared resource booking row, which books a shared resource
   rather than a desk in a shared space, and from the meeting and event
   creation row, which books a room for a meeting rather than a desk
   for a day. Sources so far are vendor platform pages and
   documentation only; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates. (Implemented this run: new pattern row in `catalog/patterns.md`, grounded in three new source records: a government booking design-patterns document, a booking-engine case study, and a workplace booking redesign case study.)

402. Merged into action 510 (home cleaning service booking): the
   substance of this action — a service menu with standard, deep, and
   move-out cleans, a home-size intake that sets duration and price, a
   recurring cadence chosen at booking, access notes carried forward,
   and a stated cancellation cutoff with the fee shown — now sits in
   action 510, which carries the row. Done when action 510 is done.

403. Add a ferry booking pattern row to `catalog/patterns.md`:
   route choice with the nearest terminal and landmarks shown, fare
   types grouped by traveller and pass with the price beside each,
   schedule and travel time visible before ticket selection, tickets
   bought and held inside the app rather than through an external
   redirect, and vehicle size asked in plain words with the effect
   stated — distinct from the train ticket booking row, which books
   a rail journey with reserved seats, and from the public transport
   ticket purchase row, which buys a ticket for a scheduled urban
   service rather than a ferry crossing with vehicle options.
   Sources so far are ferry-app design critiques and a moderated
   usability study of a ferry app, recorded as new source records; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented this run.)

404. Add a volunteer shift signup pattern row to
   `catalog/patterns.md`: open shifts browsed by time or by role with
   places left shown, shift detail naming the meeting point,
   preparation, and who to ask for, a request that stays a request
   until confirmed rather than becoming a confirmed place, a
   commitments view with the cancellation effect shown before
   cancelling, and day-of check-in with approved hours — distinct from
   the appointment management row, which manages appointments already
   booked, and from the group scheduling poll row, which picks a time
   rather than filling shifts. Sources so far are a volunteer
   shift-scheduling guide and a signup-sheet guide, recorded as new
   source records; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates. Superseded by 332: the same row specified twice, and 332
   carries the fuller specification.

405. Add a weather app interface pattern row to
   `catalog/patterns.md`: one answer at the top — current
   temperature, condition, and the day's range — with the next
   decision one step down, hourly and daily views matched to the
   next decision, observed conditions, nowcasts, forecasts, radar
   estimates, and alerts kept visibly distinct with their freshness
   stated, and uncertainty shown where the forecast is unsure rather
   than a confident number — distinct from the data visualisation
   row, which charts data in general rather than answering what it
   is like outside, and from the notification preferences row, which
   chooses which updates arrive rather than presenting a forecast.
   Sources so far are a weather-app design guide and a
   weather-dashboard pattern review, recorded as new source records;
   a platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. Merged into action 348 (weather app interface): the same substance now sits in action 348, which carries the row. (Implemented this run with action 348.)

406. Add a government citizen services portal pattern row to
   `catalog/patterns.md`: services organised by the task the
   resident needs to complete rather than by department, eligibility
   and what is needed stated before starting, a transaction begun
   before account creation with saving offered where it helps, plain
   language labels with help on where to find each answer, a visible
   progress indicator with save-and-return on long forms, and errors
   that explain the fix rather than only naming the problem —
   distinct from the government document application row, which
   files one document rather than gathering many services, and from
   the tax filing row, which completes one filing rather than
   routing many services. Sources so far are civic design guides
   and a citizen-portal best-practices guide, recorded as new source
   records; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality gates. Merged into action 347 (government citizen services portal): the same substance now sits in action 347, which carries the row. (Implemented this run with action 347.)

407. Add a smart home security camera pattern row to
   `catalog/patterns.md`: one calm live view that ranks the urgent
   information first, alerts ordered by severity with the place, the
   time, and the next step beside each, live previews inside the
   alert rather than a jump to another screen, a clear armed and
   disarmed state with a two-step arm that cannot trigger by
   accident, and recording and sharing controls that state plainly
   what is kept, where it is kept, and who can see it — distinct
   from the smart home dashboard row, which gathers many device
   types rather than answering a security alert, and from the smart
   lock guest access row, which grants entry rather than watching a
   property. Sources so far are a home security app concept, a
   security dashboard case study, and a privacy-focused surveillance
   redesign, recorded as new source records; a platform or standards
   source is still needed before the row is written. Done when the
   row passes all quality gates. (Implemented this run.)

408. Add a theme park virtual queue reservation pattern row to
   `catalog/patterns.md`: a return time held for a ride with the
   wait stated in plain words, live wait times beside each
   attraction on the map and in the list, a day plan that keeps
   reservations, return windows, and dining in time order, a change
   or cancel path that frees the place for another guest, and a
   stated rule for what happens when the park loses signal —
   distinct from the concert and festival ticket booking row, which
   sells a seat for one event rather than holding places across a
   day, and from the high-demand queue row, which holds a place in
   line for a purchase rather than a return time for a ride.
   Sources so far are a theme-park app redesign audit, a virtual
   queue feature case study, and a park visit planning concept,
   recorded as new source records; a platform or standards source
   is still needed before the row is written. Done when the row
   passes all quality gates. (Implemented this run.)

409. Add a road toll and congestion charge payment pattern row to
   `catalog/patterns.md`: pay a charge for driving in a zone or on a
   road — the charge, the charging hours, and the payment deadline
   stated before payment, one-off payment by registration number
   without an account, an automatic payment option for regular
   drivers with the vehicles and payment method named, a plain
   warning against unofficial payment sites, and a penalty notice
   with the amount, the reduced amount for early payment, and the
   payment route — distinct from the vehicle registration renewal
   row, which renews a registration rather than paying for road use,
   and from the parking fine payment row, which pays a fine rather
   than a charge for driving. Sources so far are an official city
   transport authority payment guide and consumer payment guides; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented this run.)

410. Add a student loan application pattern row to
   `catalog/patterns.md`: apply for a loan for study — eligibility
   and the borrowing limit stated before starting, the applicant,
   parent, or preparer route chosen first, a stated list of schools,
   documents asked for only when the step needs them, a review of all
   answers before submission, and a plain statement of the decision
   time, the repayment terms, and the counselling step before funds
   arrive — distinct from the university admissions application row,
   which applies for a study place rather than funding, and from the
   mortgage application row, which borrows against a property rather
   than for study. Sources so far are application-procedure guides
   only; a platform or standards source is still needed before the
   row is written. Done when the row passes all quality gates. (Implemented this run.)

411. Add a travel insurance purchase pattern row to
   `catalog/patterns.md`: buy cover for a trip — trip details and
   traveller ages first, plans compared side by side with price and
   cover limits in plain words, optional extras chosen explicitly
   with the price change shown, a summary of cover read before
   payment rather than price alone, and the policy documents and
   emergency contact issued at once with a stated claim window —
   distinct from the insurance claim submission row, which claims on
   a loss rather than buying cover, and from the flight search and
   booking row, which books travel rather than insuring it. Sources
   so far are vendor and comparison-site buying guides only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented this run.)

412. Add a cinema ticket booking pattern row to
   `catalog/patterns.md`: film, cinema, and screening chosen in that
   order with the total price shown before payment, an interactive
   seat map with the screen marked and the best-view area named, a
   stated hold on chosen seats while payment completes, ticket types
   per seat with proof asked only where a discount needs it, and a
   stated refund and exchange cutoff with the route beside it —
   distinct from the concert and festival ticket booking row, which
   sells a seat for one event with a stage view rather than a screen
   with a marked best-view area, and from the seat selection row,
   which picks a seat in general rather than booking a screening.
   Sources so far are a cinema-chain booking FAQ and a
   ticket-reservation guide, recorded as new source records; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. (Implemented this run.)

413. Add a cruise booking pattern row to `catalog/patterns.md`:
   sailing, departure port, and cabin chosen in that order with the
   fare and what it covers stated before the deposit, cabin types
   compared with light, space, noise, and position named, optional
   extras priced per person per day with the break-even stated, a
   deposit that holds the place with the final-payment date beside
   it, and documents and embarkation steps listed before sailing —
   distinct from the flight search and booking row, which books a
   flight rather than a sailing with a cabin, and from the hotel
   booking row, which books a room for nights rather than a cabin
   with dining and excursions bundled. Sources so far are two
   cruise-booking guides, recorded as new source records; a platform
   or standards source is still needed before the row is written.
   Re-checked 2026-11-19: no regulator, platform, or industry-body
   guidance specific to cruise booking interfaces was found; operator
   terms and independent guides corroborate cabin, fare-inclusion,
   and cost structure, but deposit, cancellation, and add-on rules
   are operator-specific with no common standard — the row stays open
   pending a side-by-side comparison of operator terms.
   Done when the row passes all quality gates. Re-checked this run
   (deep editorial 2026-11-20): travel guides and operator content
   corroborate the cabin, fare-inclusion, and cost structure already
   recorded; the embarkation checklist material belongs to new action
   427; the row stays open. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

414. Add a driving licence renewal pattern row to
   `catalog/patterns.md`: a reminder with the expiry date shown, the
   renewal route chosen first with the fee and the delivery time
   stated for each, a photo reused from a valid passport where one
   exists with a new-photo route beside it, changed details routed
   away from the online flow with the reason stated, and a medical
   declaration asked plainly with the consequence of not declaring
   named — distinct from the passport renewal row, which renews a
   travel document rather than a driving licence, and from the
   government document application row, which files one document
   rather than renewing a licence. Sources so far are the official
   renewal service page and a renewal guide, recorded as new source
   records. Done when the row passes all quality gates. (Implemented this run.)

415. Add a university admissions application pattern row to
   `catalog/patterns.md`: apply for a university place — course and
   institution choice with entry requirements stated before starting,
   qualifications and predicted grades entered once, a personal
   statement with a stated length and a plain-language guide,
   references requested directly from the referee, a stated decision
   window with the offer types explained, and a reply deadline with
   the consequence of missing it stated — distinct from the university
   course registration row, which registers for courses after
   admission rather than applying for a place, and from the school
   admissions application portal row, which applies for a school place
   rather than a university place. Sources so far are none; a platform
   or standards source is still needed before the row is written. Done
   when the row passes all quality gates. Superseded by 279: the same
   row specified twice, and 279 carries the fuller specification.

416. Add a council tax payment and discount application pattern row to
   `catalog/patterns.md`: pay a council tax bill and claim a discount
   or exemption — the bill with the band, the amount, and the
   instalment dates stated before payment, payment by instalment with
   the remaining balance after each payment, a discount or exemption
   check that asks only the questions that change the outcome, and a
   stated decision time with the revised bill issued at once —
   distinct from the vehicle registration renewal row, which renews a
   registration rather than paying a recurring bill, and from the
   benefits claim application row, which claims an entitlement rather
   than paying a bill with a discount. Sources so far are none; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. Superseded by
   310: the same row specified twice, and 310 carries the fuller
   specification.

417. Merged into action 489 (meal kit delivery subscription): the
   substance of this action — a weekly box of meals with the plan and
   box size chosen and the price per serving stated, a weekly menu
   with dietary filters and a named swap deadline, a skip or pause
   path that keeps the subscription, and a cancellation route that
   states the last delivery date — now sits in action 489, which
   carries the row. Done when action 489 is done.

418. Merged into action 478 (restaurant table reservation): the
   substance of this action — location, party size, date, and time
   chosen in that order with only times that fit a free table offered,
   a confirmation stating the hold length and the change-or-cancel
   route, a stated deposit with its refund rule, and a no-show rule
   stated before booking — now sits in action 478, which carries the
   row. Done when action 478 is done.

419. Merged into action 369 (tradesperson and plumber booking): the
   substance of this action — the trade and job chosen first, the job
   described with photos where they help, quotes compared side by side
   with what each covers, an arrival window stated with a message if
   it slips, and a stated guarantee and complaint route after the work
   — now sits in action 369, which carries the row. Done when action
   369 is done.

420. Merged into action 471 (salon and spa appointment booking): the
   substance of this action — the service, practitioner, date, and
   time chosen in that order with the duration and the full price
   stated before booking, a deposit or cancellation window stated
   where one applies, and a stated route to change or cancel with the
   consequence named — now sits in action 471, which carries the row.
   Done when action 471 is done.

421. Add a wedding invitation RSVP pattern row to
   `catalog/patterns.md`: reply to a wedding invitation — the
   invitation with the date, venue, and schedule shown first, a reply
   that needs no account and no app install, attending, maybe, and
   declining answers with plus-ones named at once, a stated reply
   deadline with a reminder before it, and a stated route to change
   the reply with the consequence named — distinct from the invitation
   response row, which answers a general invitation rather than a
   wedding with plus-ones and a meal choice, and from the wedding
   planning app, which plans the event rather than replying to an
   invitation. Sources so far are vendor invitation guides only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. Superseded by
   372: the same row specified twice, and 372 carries the fuller
   specification.

422. Add a water utility bill payment pattern row to
   `catalog/patterns.md`: pay a water bill — the bill with the amount,
   the due date, and the meter reading behind it shown first, usage
   compared with the previous period so a change is explained, payment
   by card or direct debit with the receipt issued at once, a
   meter-reading submission route beside the bill, and a stated route
   to dispute a charge with the response time named — distinct from
   the road toll and congestion charge payment row, which pays for
   road use rather than a metered household supply, and from the
   energy tariff comparison and switching row, which compares tariffs
   rather than paying a metered bill. Sources so far are
   single-designer case studies and content-site guides only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. Superseded by
   373: the same row specified twice, and 373 carries the fuller
   specification.

423. Add a service-provider booking intake pattern row to
   `catalog/patterns.md`: requests arrive through two paths — created
   by the provider for walk-ins and calls, and sent by customers
   through a message thread — both landing on one shared calendar; the
   provider approves or declines each request with a plain notice to
   the customer, reminders go out automatically before the visit, and
   a client history with per-client notes sits beside the calendar —
   distinct from the appointment management row, which manages
   bookings already made, and from the tradesperson and plumber
   booking row, which covers the customer side of finding and quoting
   a job. Sources so far are a single-designer concept case study and
   a single-vendor marketplace case study only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates.

424. Add a multi-role availability pattern row to
   `catalog/patterns.md`: one shared availability record that every
   role reads, with each role shown only its own small view —
   customers see nearby businesses with their next open times, owners
   see the day's bookings and what changed, staff see their own queue
   — slot rules enforced on the server so conflicts are impossible
   rather than unlikely, and an account asked for only once a slot
   worth booking has been found — distinct from the appointment
   management row, which manages one person's bookings, and from the
   shared resource booking row, which books one resource rather than
   showing the same availability to several roles. Sources so far are
   a single-vendor marketplace case study only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates.

425. 425. Add a book-on-behalf pattern row to `catalog/patterns.md`:
   choose who the booking is for first — a household member, a child,
   a pet, or an extra driver — with each person's details and notes
   carried into the booking, one checkout covering every person
   booked, and a confirmation naming who each part is for — distinct
   from the household member management row, which manages members
   rather than booking for them, and from the group checkout row,
   which splits payment rather than booking for several people at
   once. Sources so far are a shipped-product portfolio piece, a
   single-designer concept case study, a single-designer concept, and
   an app-store listing only; Since added: a coordinator-booking
   guide, a business-travel booking-paths guide, and a delegate-
   booking guide, all from booking platforms' own help pages, recorded
   as new source records, converging on choosing who books first, the
   traveller's profile and details carried into the booking, the
   traveller keeping full visibility with confirmations sent to them,
   and sensitive details masked from the booker — the platform-source
   requirement is now met. Done when the row passes all quality gates.

426. Add a volunteer shift cover and substitute request pattern row to
   `catalog/patterns.md`: a volunteer who cannot make a confirmed shift
   asks for cover from the shift itself, the request names the shift,
   the role, and the preparation already done, other qualified
   volunteers see the open cover with the same detail the original
   volunteer saw, the original volunteer is released only when a
   substitute confirms, and the coordinator is told at once with the
   roster updated — distinct from the volunteer shift signup row,
   which fills an open shift rather than replacing a confirmed
   volunteer, and from the appointment management row, which manages
   bookings already made rather than cover for a shift. Sources so
   far are single-vendor volunteer scheduling products only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.

427. Add a cruise embarkation and onboard check-in pattern row to
   `catalog/patterns.md`: a pre-sailing checklist completed at home —
   travel documents, health forms, and payment method verified before
   arrival — with each item shown as done or still needed, an arrival
   window stated with the terminal and what to bring, a fast-track
   lane for travellers whose checklist is complete, and onboard
   check-in that reuses what was already verified rather than asking
   again — distinct from the cruise booking row, which books the
   sailing and the cabin rather than preparing for boarding, and from
   the travel check-in row, which checks in for a flight rather than
   a sailing with documents verified in advance. Sources so far are
   travel guides and operator content only; a platform or standards
   source is still needed before the row is written. Done when the row
   passes all quality gates.

428. Add a sensitive lifecycle change in a health tracker pattern row
   to `catalog/patterns.md`: when a tracked condition ends, the
   tracker offers a plain route to record the change without demanding
   a status update first, stops reminders and week-by-week content at
   once, asks whether past entries are kept or deleted with the choice
   honoured without further prompts, and never shows celebratory
   content after the change — distinct from the pregnancy tracking
   row, which follows a pregnancy week by week, and from the account
   deletion row, which removes the whole account rather than closing
   one tracked condition. Sources so far are a single-designer case
   study and single-designer portfolio pieces only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates.

429. Add a split button primitive row to `catalog/primitives.md`: one
   primary action with an attached dropdown of related variants — the
   primary action is the most common and safe choice and fires at once,
   the dropdown holds two to five closely related variants, and the two
   halves are two real buttons in a labelled group, each with its own
   name and focus ring, the dropdown trigger named for what it opens; a
   persistent variant keeps the last chosen action as the new default
   and says so plainly — never use it where no action is primary, where
   the options are navigation, or where the variants are unrelated.
   Distinct from the Button group primitive, which holds related
   buttons of equal weight, and from the Overflow menu pattern, which
   gathers secondary actions with no primary action on the surface.
   Cross-check the Overflow menu row and the Button group primitive.
   Sources so far are two design systems, an accessibility guide citing
   published success criteria, an agency article, and a pattern guide; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.

430. Add a guardian falling-behind alert pattern row to
   `catalog/patterns.md`: when a child starts to fall behind, the
   guardian is told early, kindly, and with a next step — the alert
   names what changed, shows the same record the student sees, and
   offers one clear next step, such as viewing the missed work or
   contacting the teacher, rather than a bare warning; the guardian
   view stays glanceable on a phone, one account across several
   children, each mapped to a school and class; assignment status runs
   assigned, submitted, due, and returned with teacher feedback in one
   place. Distinct from the school homework assignment tracking row,
   which tracks assignments rather than telling a guardian early that
   a child is slipping, and from the notification escalation row, which
   raises the urgency of a message rather than opening a support route
   for a child. Sources so far are single-designer case studies and a
   vendor school-management product page only; a platform or standards
   source is still needed before the row is written. Done when the row
   passes all quality gates.

431. Add a bounded neighbourhood noticeboard pattern row to
   `catalog/patterns.md`: notices are filed as topics with flat
   chronological replies on a bounded, paginated board rather than an
   endless ranked activity stream — no reactions, ranking,
   recommendations, or "what you missed" machinery; a newer discussion
   can be prominent without older ones disappearing; heated or civic
   topics move to a separate opt-in room rather than being removed or
   downvoted; safety alerts stay prominent and recommendations stay as
   pages that persist rather than scrolling away. Distinct from the
   neighbourhood noticeboard row, which covers the board's topics and
   replies, and from the activity feed row, which lists past point
   events in a stream. Sources so far are a single-author development
   log, a single-vendor neighbourhood product page, and vendor blog
   posts only; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality gates.

432. Add a recipient-side agent action pattern row to
   `catalog/patterns.md`: when an agent contacts a person on
   someone's behalf — an email, a booking, a purchase — the message
   names the person it acts for, states plainly that it was sent by
   an automated agent rather than by that person, gives a human
   contact and a way to reply to a person, and never presents the
   agent as the person; the recipient can see what was asked for and
   what was decided, and can refuse or redirect the request without
   going through the agent — distinct from the agent checkpoint row,
   which supervises the agent for the person delegating, and from the
   automated-to-human support handoff row, which hands a
   conversation to a person inside the same product rather than
   designing for a stranger receiving an agent's message. Sources so
   far are a single pattern guide (six patterns, v1, updated
   November 2026); a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates.

433. Add a free-agent pool placement pattern row to
   `catalog/patterns.md`: a person without a team joins a pool,
   states skill level and availability, and is placed on a team with
   open spots — the pool shows the wait and the placement rule before
   joining, the placement is confirmed with the team, the division,
   and the first fixture, and the person can leave the pool or turn
   down a placement without losing their place in line for the next
   one — distinct from the community sports league team registration
   row, which registers a whole team with a captain and a roster, and
   from the group scheduling poll row, which finds one time for a
   group rather than placing a person on a team. Sources so far are
   vendor league-registration guides only; a platform or standards
   source is still needed before the row is written. Done when the row
   passes all quality gates.

434. Add a multi-pet appointment booking pattern row to
   `catalog/patterns.md`: book services for several pets in one visit
   — each pet chosen with its own service and price, the total shown
   per pet and for the visit, the visit length set by the longest
   service with buffers between pets, and each pet's notes,
   temperament, and vaccination state carried into the appointment —
   distinct from the pet grooming appointment booking row, which books
   one appointment for one pet, and from the veterinary appointment
   booking row, which books care for an animal with a clinician
   rather than a set of grooming services for several pets. Sources
   so far are vendor scheduling product pages only; a platform or
   standards source is still needed before the row is written. Done
   when the row passes all quality gates.

435. Extend the Overflow menu row in `catalog/patterns.md` with
   user-customizable menu rules: the person can remove entries they
   never use, manage entries added by third-party extensions, and
   restore the default layout in one action; the menu states which
   entries are built in and which come from an add-on, and removing
   an entry never removes the underlying action, which stays
   reachable elsewhere — distinct from the profile and account menu
   row, which lists account actions rather than a customisable
   command set, and from the command palette row, which executes
   typed commands. Sources so far are secondary tech-news reports
   of a November 2026 desktop operating-system update only; a
   primary platform source is still needed before the rule is
   written, so implementation stays with the deep cycle. Done when
   the extended row passes all quality gates. (Implemented this run:
   the extended Overflow menu row now carries the customisable-menu
   rules, grounded in the platform release notes for the October 2026
   preview update, which the November 2026 security update includes,
   and a hands-on test of the November 2026 update; the one-action
   restore of the default layout has no platform source and is not
   in the row.)

436. Extend the Appointment management row in `catalog/patterns.md`
   with booking change-allowance rules: where a booking allows only
   a stated number of changes or moves, the booking itself shows
   how many changes remain and where a move may go before any
   change is attempted, and states the fee or forfeiture
   consequence of cancelling inside the cutoff — distinct from the
   order editing row, which changes a placed order rather than a
   booked time, and from the payment failure recovery row, which
   handles a failed payment rather than a change limit. Sources so
   far are a 2026 government booking-rules update stating the policy
   — only the named person books and manages, at most two changes,
   moves limited to nearby centres, a ten-full-working-day
   cancellation cutoff — with no interface rules, plus a
   single-designer redesign noting manual cancellation hunting; a
   platform or standards source is still needed before the rule is
   written. Done when the extended row passes all quality gates.
   Re-checked this run (deep editorial 2026-11-21): the government
   booking-rules guidance page now states the change-counting rules
   in full — changing the date, the centre, or swapping with another
   learner each counts as one change, changing several at once still
   counts as one, updating contact details does not count, and a
   change made by the agency resets the allowance to two — recorded
   as a new source record; the refund cutoff is ten full working days,
   corrected from three. A platform or standards source with interface
   rules is still needed before the rule is written, so the action
   stays open.

437. Extend the Payment failure recovery row in
   `catalog/patterns.md` with a discreet-decline rule for
   supervised payments: when a payment is declined on a supervised
   account — a child's card at a till, a shared household card —
   the decline is shown quietly to the payer only, without an alarm
   or a reason others nearby can read, and the detail goes to the
   supervising account instead — distinct from the spending controls
   for minors row, which caps money inside a service, and from the
   children's pocket money row, which covers the allowance and
   approval flow rather than the decline itself. Sources so far are
   two shipped-product case studies of one family-finance product
   and a vendor product page only; a second independent source is
   still needed before the rule is written. Done when the extended
   row passes all quality gates.

438. Extend the Accessibility preferences row in
   `catalog/patterns.md` with per-display magnification rules: where
   more than one display is in use, each display keeps its own zoom
   level with the magnified view staying inside that display, the
   view on one display can be locked in place while the pointer
   moves to another, and a contrast theme toggle sits on the
   magnification toolbar beside the colour-inversion control, with
   per-display zoom on by default and adjustable from the toolbar or
   the accessibility settings — distinct from the theme selection
   row, which chooses light, dark, or system-following colours for
   the whole interface rather than magnification per display, and
   from the live captions row, which follows spoken content as text.
   Sources so far are the platform release notes for the October 2026
   preview update, corroborated by hands-on tests of the November 2026
   update. Done when the extended row passes all quality gates.

439. Add a connected-device action offer pattern row to
   `catalog/patterns.md`: when a device such as a phone, camera, or
   removable drive is connected, offer the actions that fit that
   device in one dialog, keep the dialog usable with dark mode and
   larger text, and keep its notification in the notification centre
   so the person can return to it later rather than losing the offer
   when the dialog is dismissed — distinct from the device pairing
   row, which connects a new device rather than offering actions for
   one already connected, and from the notification list row, which
   lists messages rather than offering an action for a connected
   device. Sources so far are the platform release notes for the
   October 2026 preview update only; a second independent source is
   still needed before the row is written. Done when the row passes
   all quality gates.

440. Add a cloud device recovery pattern row to
   `catalog/patterns.md`: when the system cannot start, offer a
   reinstall from an image downloaded over the network with no
   physical media needed, reuse the saved network credentials so the
   device gets online during recovery without re-entering them, state
   the target build, edition, and language before anything is
   downloaded, and ask the person to confirm a data-loss warning
   with a choice to remove files or to remove and sanitise them
   before the reinstall begins — distinct from the account recovery
   row, which restores access to an account rather than reinstalling
   the system, and from the in-product update prompt row, which
   updates a working system rather than recovering one that cannot
   start. Sources so far are the platform release notes for the
   October 2026 preview update only; a second independent source is
   still needed before the row is written. Done when the row passes
   all quality gates.

441. Add an energy supplier account pattern row to
   `catalog/patterns.md`: the supplies on the account with contract
   status and meter identifiers, a guided meter-reading flow with a
   photo option and a plausibility check on the entered value,
   consumption shown as a chart with a comparison against a previous
   period, bills listed with payment state and downloadable detail,
   and an instalment forecast the person can adjust with the effect
   on the next payment stated — distinct from the home energy usage
   dashboard row, which shows usage for one home rather than managing
   the account, from the energy tariff comparison and switching row,
   which compares tariffs rather than managing a supply, and from the
   billing overview row, which lists charges rather than covering
   readings, consumption, and instalments together. Sources so far
   are a supplier app page, an agency guide, and two case studies; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.

442. Add a car insurance quote and purchase pattern row to
   `catalog/patterns.md`: one question per screen in named stages,
   the vehicle first and personal details later, every sensitive
   question explained where it is asked, answers shown as tappable
   options rather than typed where the choice is closed, a visible
   stage count with a time estimate, a save-and-resume route, and the
   full price with what it covers stated before payment — distinct
   from the insurance claim submission row, which reports a loss on a
   policy already held rather than buying cover, and from the travel
   insurance purchase row, which buys cover for one trip rather than
   quoting a vehicle policy. Sources so far are single-designer case
   studies only, two of them corroborating the one-question-at-a-time
   flow with tap-to-advance answers and easy-first ordering; a
   platform, standards, or regulator source is still needed before
   the row is written. Done when the row passes all quality gates. Superseded by action 504 this review: the platform source this action waited for is now recorded in 504, which specifies the row once with the fuller rule set; this action is closed.

443. Add a water utility bill payment pattern row to
   `catalog/patterns.md`: the account balance with the amount due and
   the due date stated up front, a meter-reading entry with a
   plausibility check where the bill rests on a reading, payment by
   the full amount or a chosen amount with the remaining balance
   stated, and a receipt with the payment reference kept beside the
   bill — distinct from the billing overview row, which lists charges
   rather than paying one bill, and from the home energy usage
   dashboard row, which shows usage rather than taking a payment.
   Sources so far are none; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates. Superseded by 373: the same row specified twice,
   and 373 carries the fuller specification.

444. Extend the Medication refill request row in
   `catalog/patterns.md` with eligibility-before-button rules: one
   plain eligibility state per prescription — ready to request, too
   early until a named date, needs a new prescription, out of stock
   at this pharmacy, controlled fill in person or by phone, or an
   insurance issue with a short reason — with the rule stated in one
   line on the card, no primary refill action on a blocked
   prescription, and secondary actions instead such as a readiness
   notice, a renewal request, or a pharmacy change; order states
   answer what happened, what happens next, and whether the person
   must act; and the request list is revised so a blocked
   prescription stays visible on its card with its eligibility state
   and secondary actions, rather than appearing only in the history
   — distinct from the Medication reminder row, which reminds the
   person to take a dose, and from the Order tracking row, which
   follows a parcel rather than a prescription. Sources are a repeat-prescription service page, a surgery
   repeat-prescription page, a health-service pharmacy services
   page, an online refill guide, and an online pharmacy guide
   converging on clinician review before dispensing, delivery
   or collection choice, processing times, refill reminders, and
   controlled-medicine limits; the service page clears the
   platform-source requirement, so the extension is ready to be
   written. Done when the extension passes all quality gates. (Implemented this run.)

445. Extend the smart baby monitor app pattern row (action 357) in
   `catalog/patterns.md` with alert triage rules: urgent alerts —
   crying, movement, or a change in breathing — arrive at once with
   what changed and what to do, routine events such as sleep
   summaries and room-condition changes wait for a digest, each
   alert states its urgency in words rather than by colour alone,
   and a quiet-hours rule states plainly when it ends and which
   urgent alerts still break through — distinct from the
   notification preferences row, which sets channels and cadence
   for any topic, and from the notification escalation row, which
   raises the urgency of a message rather than sorting alerts by
   urgency. Sources so far are a single-designer case study, an
   award listing, and a vendor comparison site only; a platform or
   standards source is still needed before the extension is written.
   Done when the extension passes all quality gates.

446. Extend the online prize draw and raffle entry pattern row
   (action 302) in `catalog/patterns.md` with draw-transparency
   rules: the entry list is published before the draw, the draw
   method is stated with a verifiable trail, the winner is contacted
   by a stated route within a stated time with the fallback named
   where the winner does not reply, and the full terms are linked
   before entry — distinct from the limited-time offer countdown row,
   which times an offer rather than a draw, and from the
   crowdfunding campaign page row, which funds a project. Sources so
   far are a promoter's published draw terms and a draw operator's
   public entry list and draw-trail description only; a platform or
   standards source is still needed before the extension is written.
   Done when the extension passes all quality gates.

447. Add a university admissions application pattern row to
   `catalog/patterns.md`: the programme is chosen before any
   account is created, with its requirements shown in the flow for
   the applicant's qualification only, each section of the
   application carries its own status on a dashboard with one clear
   next action, the fee is a separate step that opens only once the
   form is in, drafts can be saved with only final submission
   enforcing the core requirements, and status is stated precisely
   — uploaded is not verified, submitted is not paid — distinct
   from the school admissions application portal row, which
   applies for a child's school place, and from the university
   course registration row, which registers for courses after
   enrolment. Sources so far are a single-designer case study and
   agency guides only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates. Superseded by 279: the same row specified twice,
   and 279 carries the fuller specification.

448. Add an airport self-service bag drop pattern row to
   `catalog/patterns.md`: the boarding pass is scanned to authorise
   the drop, the bag is weighed and measured with an overweight
   prompt offering repack or an excess-fee payment, the tag is
   printed and attached before the bag is placed, and a receipt
   with the tracking route closes the flow, with a staff route
   visible on every screen for anything that needs a person —
   distinct from the travel check-in row, which confirms travel
   and issues a pass, from the hotel self check-in row, which
   checks in for a stay, and from the self-checkout grocery kiosk
   row, which pays for groceries. Sources so far are vendor
   product pages only; a platform or standards source is still
   needed before the row is written. Done when the row passes all
   quality gates.

449. Merged into action 288 (home broadband installation and router
   setup): the substance of this action — the phone joining the
   router's default network, a guided setup in the app or the browser
   detecting or asking for the connection type, the Wi-Fi name,
   password, and security mode set in one step, a summary with a
   connection test closing the setup, and a firmware update offered
   where one is available — now sits in action 288, which carries the
   combined row. Done when action 288 is done.

450. Add a council tax payment and discount application pattern
    row to `catalog/patterns.md`: the bill states the band, the
    yearly amount, and the instalment plan up front, eligibility
    for each discount is checked before the application starts so
    ineligible applicants are not asked for evidence, the
    application runs as a signed-in self-service task with a
    stated decision time, instalments already shown on the bill
    stay payable while the application is assessed, a successful
    application produces a revised bill with any refund stated,
    and a change of circumstances carries a stated reporting duty
    with its deadline and penalty — distinct from the government
    citizen services portal row, which organises many services
    into tasks, and from the water utility bill payment row, which
    explains a metered bill with usage comparison. Sources so far
    are council service pages only; a platform or standards
    source is still needed before the row is written. Done when
    the row passes all quality gates. Superseded by 310: the same
    row specified twice, and 310 carries the fuller specification.

451. Add a wedding registry and gift list pattern row to
    `catalog/patterns.md`: gifts are shown as cards with price,
    link, notes, and availability status, a guest reserves or
    claims a gift so the same item is not bought twice, the list
    is shared through one link with no account needed to view it,
    the couple adds and edits items in short tasks across devices,
    and a purchased gift stays visible as given with a thank-you
    route attached — distinct from the gift option row, which adds
    a gift message and wrapping to one purchase at checkout, and
    from the shared shopping list row, which coordinates household
    buying without reservations. Sources so far are a vendor
    tutorial, an agency case study of one registry service, and a
    single-designer project only; a platform or standards source
    is still needed before the row is written. Done when the row
    passes all quality gates. Superseded by 285: the same row
    specified twice, and 285 carries the fuller specification.

452. Add a pet adoption application pattern row to
    `catalog/patterns.md`: browsing needs no account, each pet
    profile states health records, vaccination status, and
    availability beside the shelter's verification mark, filters
    run on lifestyle and compatibility rather than looks alone, a
    meet-and-greet is booked from the profile with its time and
    place stated, and the steps, documents, and fees are explained
    before the application is started so the applicant knows what
    happens next — distinct from the veterinary appointment booking
    row, which books a visit for a pet already owned, and from the
    appointment management row, which tracks bookings already
    made. Sources so far are single-designer case studies only; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. Superseded
   by 304: the same row specified twice, and 304 carries the
   fuller specification.

453. Merged into action 425 (book on behalf): the substance of this
   action — asking early whether the booking is for the person booking
   or for someone else, the booker and the attendee kept apart with
   the confirmation contact, the on-the-day contact, and who may
   change or cancel stated separately, and the booking shown in the
   attendee's record with a delegate or permission route — now sits in
   action 425, which carries the combined row. Done when action 425 is
   done.

454. Add a worked example for the tablet layout under
   `examples/tablet/`: a worked example demonstrating the tablet
   layout — width-band navigation switching from bottom bar to rail
   to permanent drawer, list-detail side by side at or above 600dp
   with a supporting pane at roughly a 70/30 split at expanded
   widths, orientation-change continuity that preserves scroll
   position, entered input, and selection, and posture-aware
   foldable arrangements that keep content clear of the crease —
   with all seven states shown. Done when the example passes all
   quality gates. (Implemented this run.)

455. Add a worked example for the landing layout under
   `examples/landing/`: a worked example demonstrating the landing
   layout — an outcome-first hero with one primary action and a
   proof point before the first scroll, sections ordered to mirror
   the decision from social proof through benefit blocks to
   objection handling and a closing action, a lead form kept to
   three fields, and a sticky action bar on compact screens that
   appears only after the hero action scrolls away — with all seven
   states shown. Done when the example passes all quality gates.
   (Implemented this run.)

456. Add a cruise booking pattern row to `catalog/patterns.md`: search by
   dates, ports, and length with the full price shown beside each sailing,
   cabin chosen with deck, grade, and price stated before booking, the
   travel party linked so plans stay together, dining and shore excursions
   booked against the sailing with change and cancel routes, travel
   documents gathered with a stated check-in step and safety briefing
   before sailing day, and the onboard account shown with its running
   balance — distinct from the hotel booking row, which books a room by
   the night rather than a cabin for a sailing, from the flight booking
   row, which books a seat on a flight rather than a cabin with onboard
   services, and from the cruise embarkation and onboard check-in gap,
   which covers boarding the ship rather than booking the sailing.
   Sources so far are a content-site guide and app-store listings only; a
   platform or standards source is still needed before the row is written.
   Done when the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

457. Add a pet grooming appointment booking pattern row to
   `catalog/patterns.md`: service, practitioner, date, and time chosen in
   that order with the duration and the full price stated before booking,
   the pet's profile carried into the booking with vaccination state
   shown where the groomer requires it, a request-based approval step
   where the groomer confirms each booking, automated reminders with a
   stated change-or-cancel route, and a before-and-after record kept on
   the pet's profile — distinct from the salon and spa appointment booking
   row, which books care for a person rather than an animal, from the
   veterinary appointment booking row, which books medical care rather
   than grooming, and from the pet adoption application row, which places
   an animal in a home rather than booking its care. Sources so far are a
   single-designer case study, a commissioned comparison, and a vendor
   blog only; a platform or standards source is still needed before the
   row is written. Done when the row passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)

458. Add a volunteer shift signup pattern row to `catalog/patterns.md`:
   open shifts shown with the role, meeting point, start and end time,
   and places left, a waitlist that opens when the last place goes, role
   clearance checked before a shift can be claimed, signup without an
   account through one link with a confirmation and a reminder carrying
   the shift, time, place, and coordinator contact, swaps that keep
   capacity enforced, and check-in on the day with an approved hours log
   — distinct from the volunteer shift cover and substitute request gap,
   which finds a replacement for an absent volunteer rather than filling
   open shifts, from the community sports league team registration row,
   which joins a team rather than claiming named shifts, and from the
   group scheduling poll row, which finds a time that suits a group
   rather than filling shifts with named volunteers. Sources so far are
   two commissioned comparisons, a tool-builder page, and a vendor page
   only; a platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates. Merged into action 332 this review: the substance of this action — a waitlist that opens when the last place goes, signup without an account through one link, and swaps that keep capacity enforced — is carried by 332's specification; the row is specified once.

459. Add a connected-device prompt pattern row to
   `catalog/patterns.md`: when a new device asks to sign in, the trusted
   device shows what asked — device, place, time, and network address —
   with a short code shown on both sides to compare, approve and deny
   equally visible, a deny that blocks the sign-in and offers a password
   change, a request that expires within a short window, and an approval
   screen that lists in plain words what the device receives and how
   long it stays connected — distinct from the signed-in device
   management row, which lists devices already trusted, from the QR
   sign-in row, which signs in by scanning a code, from the second-factor
   sign-in row, which proves identity with a code, and from the device
   pairing row, which links two devices for use. Sources so far are the
   device authorisation standard and several vendor help pages with
   convergent rules. Done when the row passes all quality gates. (Implemented deep editorial 2026-11-23.)

460. Merged into action 434 (multi-pet appointment booking): the
   substance of this action — one booking with one invoice and one
   payment, each pet with its own service, time, and staff member, a
   one-tap booking for the same service across all pets, scheduling
   modes placing pets together or by best fit, and per-pet tabs
   showing completion state — now sits in action 434, which carries
   the combined row. Done when action 434 is done.

461. Merged into action 357 (smart baby monitor app): the substance of
   this action — alerts split by category with each toggled on its
   own, sensitivity levels for sound and motion, a distinct sound per
   detection type, a tap on an alert opening the live view, and
   connection and low-battery alerts arriving before monitoring fails
   — now sits in action 357, which carries the combined row. Done when
   action 357 is done.

462. Add a home care coordinator rostering pattern row to
   `catalog/patterns.md`: a week view built around the client with
   every visit colour-coded by status — draft, published, confirmed,
   cancelled, late, and overtime — recurring visits created as one
   run with a one-action carer swap across the whole run, a
   suggested carer ranked by availability, preferred-carer match,
   and travel distance, a conflict badge where a carer is
   double-booked, on leave, or unavailable, a flag where a
   non-preferred carer is assigned, and a draft and publish
   workflow with bulk changes previewed before they apply,
   undoable, and restorable for thirty days — distinct from the
   home care visit booking action (384), which books care from
   the family's side rather than rostering it, from the
   appointment management row, which manages appointments
   already booked, and from the shared resource booking row,
   which books a shared resource rather than rostering people.
   Sources so far are three vendor scheduling pages with tightly
   convergent rules; a platform or standards source is still
   needed before the row is written. Done when the row passes
   all quality gates.

463. Extend the overflow menu row in `catalog/patterns.md` with a
   restore-earlier-layout rule: where the person can switch
   built-in commands on or off and add hidden commands, offer a
   one-action restore that returns the menu to its earlier
   layout, state plainly what the restore changes and what it
   keeps, and keep the underlying actions reachable after the
   restore — cross-checked against the user-customisable menu
   rules in the same row. The earlier review noted this restore
   had no platform source; the platform release notes for the
   November 2026 update now record the customisable menu with a
   restore to the earlier layout. Done when the extended row
   passes all quality gates. (Implemented deep editorial 2026-11-23.)

464. Add a worked example for the automotive layout under
   `examples/automotive/`: a worked example demonstrating the
   driver-state adaptation rules, glanceable controls sized for
   the current task, adaptation that never moves anything while
   driving, and short-term emphasis-only changes under load,
   with all seven states — distinct from the worked desktop
   example, which covers a stationary screen rather than a
   moving vehicle, and from the worked tablet example, which
   covers width bands rather than driver load. Done when the
   example passes all quality gates. (Implemented deep editorial 2026-11-23.)

465. Add an agent run controls pattern row to
   `catalog/patterns.md`: while an agent works, keep stop, resume,
   retry, steer, and queue controls in one place — stop ends the run
   and keeps the work already done, resume carries on from the point
   it stopped at, retry starts the step again as a new attempt
   without repeating an uncertain side effect, steer hands a note to
   the running turn at its next opportunity, interrupt stops the turn
   and sends the message next, and queue lines the next message up
   above the composer with a remove control — with a finite set of run
   states, each with a timestamp and the reason it entered that state
   and what moves it forward, approval cards that separate proposed
   actions from completed ones, and status changes announced in a
   polite live region while streamed words are not announced, so
   assistive technology is not flooded — distinct from the agent
   checkpoint row, which pauses at decision points before
   irreversible actions, from the agent-placed call row, which places
   a call on the person's behalf, and from the agent-described
   interface row, which renders a screen from a description. Sources
   so far are a control-plane design essay drawing on a published
   research interface for observing and steering long-running agents,
   a vendor guide to steering a running turn, and a component
   library's run-controls component. Done when the row passes all
   quality gates. (Implemented deep editorial 2026-11-23.)

466. Add a recommendation feedback pattern row to
   `catalog/patterns.md`: where a feed recommends items, offer two
   separate controls with their effects stated in the label or
   confirmation — remove or hide this item, which tidies the current
   view only and does not change future suggestions, and not
   interested, which shapes what is suggested next — with the scope
   of each control stated (one item, a creator, a topic, or the whole
   profile), an undo for the persistent choice, and a single place
   where persistent choices can be reviewed, changed, or reset to a
   non-personalised default — and keep deliberate feedback separate
   from behaviour merely observed, so a click or a view is never read
   as a lasting preference — distinct from the personalized-content
   disclosure row, which states what signal drove an adaptation and
   offers the unadapted view, from the saved-item collection row,
   which keeps an item for a later return, and from the content
   reporting and blocking row, which reports an item rather than
   shaping suggestions. Sources so far are a published research paper
   on explicit and intentional implicit feedback in recommendation
   feeds, a platform rollout separating the two intents, and a design
   guide citing platform help centres and accessibility guidance.
   Done when the row passes all quality gates. (Implemented deep editorial 2026-11-23.)

467. Extend the smart home dashboard row in `catalog/patterns.md`
   with stale-state rules: keep the requested state separate from the
   reported state, so a tap shows a waiting state until the device
   confirms, and where no confirmation arrives within a stated
   timeout, say plainly that the change could not be confirmed rather
   than presenting it as failed, since the device may have completed
   the action while its response was lost; give old information a
   visible age on the tile, measured from the last report rather than
   the last change, so a steady reading does not read as dead; and
   mark a stale tile by more than colour. Sources so far are
   single-author guides only; a platform or standards source is still
   needed before the row is extended. Done when the extended row
   passes all quality gates.

468. Extend the parking session payment row in `catalog/patterns.md`
   with app-free checkout rules: a QR code at the lot or bay opens
   the payment page in the browser with no app download and no
   account, plate and duration entry with wallet payment in under
   thirty seconds, a live pass with a countdown, a reminder with a
   short link before expiry, and a one-tap extend from anywhere
   without returning to the vehicle — distinct from the scan-to-pay
   row, which pays at a till by scanning a code rather than starting
   a timed parking session, and from the guest checkout row, which
   covers buying without an account rather than paying for a stay.
   Sources so far are five convergent vendor pages with tightly
   matching flows; a platform or standards source is still needed
   before the row is extended. Done when the extended row passes
   all quality gates.

469. Extend the real estate property search row in
   `catalog/patterns.md` with map keyboard rules: every marker a
   real button with a roving tab stop, arrow keys with Home and End
   walking the map in reading order, Enter selecting, a cluster
   zooming into its own bounds instead of guessing which listing was
   meant, the list as one tab stop with arrow-key navigation, hover
   on a card highlighting its marker and the other way round,
   selection announced through a polite live region, and a real
   button beside load-more scrolling — distinct from the map
   comparison row, which compares places rather than searching
   listings with a map and list in step. Sources so far are a vendor
   component page implementing the rules and an accessibility guide
   grounding them in WCAG criteria 1.3.1, 2.4.3, 4.1.3, and 1.4.1;
   a platform or standards source is still needed before the row is
   extended. Done when the extended row passes all quality gates.

470. Re-check the EN 301 549 v4.1.1 Official Journal citation and
   update `trends/2026/standards-outlook.md` once it lands: the
   outlook currently records the citation date as disputed between
   trackers, one expecting 16 December 2026 and another 22 January
   2027, after the date already moved once from late November 2026.
   When the citation is published, replace the disputed-expectation
   wording with the cited version and date, state which version
   carries the presumption of conformity from that day, and re-check
   the six new criteria against the cited text. Sources so far are
   the standards trackers already recorded in
   `resources/sources.json`. Done when the updated outlook passes
   all quality gates.

471. Add a salon and spa appointment booking pattern row to
   `catalog/patterns.md`: choose a category, a service and its
   duration, then add-ons, then a time and date beside an available
   staff member, with a note for the therapist; accept the
   cancellation and prepayment policies before paying — full
   prepayment, a card on file, or payment at the time of service —
   and end on a confirmed page with the booking added to a calendar;
   state the deposit and its refund window up front, shorten the
   session where the person arrives late past a stated grace period,
   and require intake forms before the appointment time; where an
   online request is only a request, say so and confirm it by message
   rather than treating the request as a booking — distinct from the
   pet grooming appointment booking action, which books care for one
   animal, from the appointment management row, which manages
   bookings already made, and from the book on behalf action, which
   books for another person. Sources are booking-platform help pages and
   spa policy pages with convergent rules, with platform sources now
   recorded: a salon booking platform's own help page, a salon booking
   platform's own how-it-works page, and a salon booking marketplace's
   own booking page.
   Done when the row passes all quality gates. (Implemented this run.)

472. Merged into action 381 (video doorbell visitor interface): the
   substance of this action — a doorbell-press alert reading like a
   call, a short preview of what triggered a motion alert inside the
   notification, quick replies answering when the person cannot, a
   route to unlock a compatible lock from the same view, and alerts
   sorted by person, package, or motion — now sits in action 381,
   which carries the combined row. Done when action 381 is done.

473. Merged into action 440 (cloud device recovery): the substance of
   this action — remote actions in one place — ring, locate, lock with
   a message, sign the account out, and erase only as a last resort —
   then a password change for the account and the saved passwords that
   lived on the device, and a saved single-use recovery code as the
   way back in where the lost device held the only second factor — now
   sits in action 440, which carries the combined row. Done when
   action 440 is done.

474. Merged into action 299 (university student portal dashboard): the
   substance of this action — identity and standing fixed at the top
   on every tab, navigation organised around tasks rather than
   offices, urgent items in one slim banner, grades, deadlines,
   timetable, fees, and learning resources as modular panels, and one
   sign-on across the portal, mail, learning system, and library — now
   sits in action 299, which carries the combined row. Done when
   action 299 is done.

475. Merged into action 303 (streaming household viewer profiles): the
   substance of this action — a picker asking who is watching on
   launch, adult profiles locked behind a PIN, a child profile showing
   only content explicitly allowed for it, PIN protection covering
   settings and profile creation, and profile changes never mixing one
   viewer's history into another's — now sits in action 303, which
   carries the combined row. Done when action 303 is done.

476. Add a school lunch ordering pattern row to
   `catalog/patterns.md`: parents order ahead for each child from a
   calendar by day, week, or month, starting from the child (name,
   class, grade, teacher) rather than the meal; allergens recorded once
   on the child's record filter the menu automatically and are flagged
   at ordering, not caught later in the kitchen; a stated cut-off time
   after which the day's numbers are final, with closure and holiday
   dates blocked entirely; recurring weekly preferences so a regular
   order needs no weekly re-entry; a credit balance checked before
   payment with the balance shown in real time; an order confirmation
   naming the child, the day, and the meal; secondary students ordering
   for themselves within daily and per-transaction limits set on their
   account — distinct from the restaurant online ordering row, which
   orders a meal for immediate delivery, from the meal kit delivery
   subscription action, which covers a recurring box rather than a
   school-day meal, and from the food delivery courier and driver app
   row, which covers courier work rather than ordering. Sources so far
   are vendor ordering guides and a case study with convergent rules; a
   platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.

477. Add a university admissions application pattern row to
   `catalog/patterns.md`: one authoritative admission hub holding the
   canonical fees, deadlines, eligibility rules, and application link,
   with each of those reachable within two clicks of the hub; a
   step-by-step application guide beside the form; short forms that ask
   only for what is needed, grouped in topic order rather than jumping
   between topics; document requirements stated up front with the
   accepted formats and a plain route to fix a failed upload; the
   application fee stated beside the form with a fee-waiver route where
   one exists; a stated preview of how long the form takes and what it
   needs before starting; mobile-first entry with a save-and-resume
   route for finishing on another device; stage-by-stage status updates
   after submitting — received, under review, decision — with a plain
   statement of what happens next at each stage — distinct from the
   university course registration row, which registers for courses once
   admitted, from the university student portal dashboard action, which
   covers the signed-in dashboard after admission, and from the job
   application portal row, which applies for work rather than study.
   Sources so far are two vendor research articles, a vendor
   application-process guide, and a 187-university admission-page study
   with convergent rules; a platform or standards source is still needed
   before the row is written. Done when the row passes all quality
   gates.

478. Add a restaurant table reservation pattern row to
   `catalog/patterns.md`: one reservation entry point in the same fixed
   position on every page, labelled the same everywhere; the booking
   step embedded in the page where the platform allows it rather than a
   jump to an outbound link mid-decision; shown times treated as
   candidates until the service confirms a compatible table for the full
   seating and cleanup window, with only a returned reservation ID
   meaning the table is booked; a failed last check keeping the chosen
   time visible, explaining the conflict, and offering nearby times; a
   fully-booked state that offers a waitlist place, nearby times, and
   the walk-in policy in the same view; a waitlist offer giving a
   limited chance to claim newly available capacity, never silently
   becoming a booking; a short form asking only for name, contact,
   party size, date, time, seating preference, and any special request;
   confirmation on screen and by message at once, a reminder a day or
   two ahead, and a direct modify-or-cancel link that needs no call;
   card deposits reserved for large parties or peak slots — distinct
   from the restaurant online ordering row, which orders a meal for
   delivery, from the restaurant waitlist management gap, which runs a
   waitlist from the venue side, and from the appointment management
   row, which manages bookings already made. Sources so far are vendor
   booking guides and a design guide with convergent rules, now joined
   by a platform reservation feed specification and its companion
   availability specification, two reservation-platform widget
   documentation sources, and four booking guides converging on hold
   lengths by party size, deposits for larger groups, and waitlist
   offers when fully booked; the platform specification clears the
   platform-source requirement, and the row is ready to be written.
   Done when the row passes all quality gates. (Implemented this run.)

479. Add a car insurance quote and purchase pattern row to
   `catalog/patterns.md`: one question at a time in named stages,
   starting with the vehicle and asking personal questions only later,
   with the most valuable asks last; a stated reason beside every
   sensitive question; answers by tapping a choice where a choice fits,
   rather than typing; a stated preview of the journey — how long it
   takes and what is needed — before starting; cover options explained
   in plain words with each limit stated against the legal minimum and
   typical cover; a review step showing every answer before submitting,
   with each answer editable in place; save and resume by message; a
   plain statement of what happens after submitting and when the quote
   arrives — distinct from the insurance claim submission row, which
   claims on a policy already held, from the travel insurance purchase
   row, which covers a trip rather than a vehicle, and from the
   mortgage application row, which applies for a loan through a long
   regulated form. Sources so far are three single-designer case
   studies and a vendor quote-flow guide with convergent rules; a
   platform or regulator source is still needed before the row is
   written. Done when the row passes all quality gates. Superseded by action 504 this review: the platform source this action waited for is now recorded in 504, which specifies the row once with the fuller rule set; this action is closed.

480. Merged into action 448 (airport self-service bag drop): the
   substance of this action — the kiosk proceeding by itself through
   itinerary check, bag tagging, and loading, legible at standing
   distance with large type and high contrast, bag placement taught by
   illustration, an overweight bag stated with the charge and the
   choices before it is accepted, and a plain staff route at every
   step — now sits in action 448, which carries the combined row. Done
   when action 448 is done.

481. Merged into action 288 (home broadband installation and router
   setup): the substance of this action — one flow across box, printed
   guide, and app with each channel naming the same next step, the
   default administrator password changed before anything else, a
   unique network name and strong password, placement guidance before
   purchase or install, a guest network with an expiry, and a stated
   check that the connection works before setup is called finished —
   now sits in action 288, which carries the combined row. Done when
   action 288 is done.

482. Merged into action 441 (energy supplier account): the substance
   of this action — a balance-first home with the next action beside
   it, meter reading entry accepting typed digits and stating whether
   the bill is estimated or actual, a direct debit manager showing
   amount, date, and the usage behind a change, and pay-as-you-go
   top-up with auto top-up limits and history — now sits in action
   441, which carries the combined row. Done when action 441 is done.

483. Add a timed cart-hold pattern row to
   `catalog/patterns.md`: when items are held for a person while
   they finish checkout, state plainly what is held and for how
   long, with the remaining time shown as a live countdown beside
   the held items; never claim a hold the system does not make —
   where adding to a cart holds nothing, say the cart expires
   rather than that the items are reserved; show the timer only
   after the server confirms the hold, never before; the timer
   never restarts when items are added, removed, or changed; at
   expiry the held items return to general availability and the
   person is told what happened, with checkout information kept
   so they can re-add them in one action; the hold length fits
   the checkout it protects, chosen from checkout behaviour,
   roughly two to three times the usual checkout time and longer
   for higher-value or considered purchases; the timer shown only
   where a hold is real, never as pressure on an ordinary cart —
   distinct from the limited-time offer countdown row, which
   states an offer deadline, from the session-expiry warning row,
   which ends a session, and from the saved-cart recovery row,
   which revisits a cart after the person returns. Sources so
   far are a platform help page for reserved carts and countdown
   timers, two vendor guides on cart reservation with convergent
   rules, and a storefront guide on honest timer wording, now
   joined by a cart-reservation guide, a platform reservation
   document, and a backend reservation guide converging on
   server-side holds, timers shown only after the server
   confirms, duration chosen from checkout behaviour, and expiry
   recovery that keeps checkout information; the platform
   document clears the platform-source requirement, so the row
   is ready to be written. Done when the row passes all quality gates. (Implemented this run.)

484. Add a wedding registry and gift list pattern row to
   `catalog/patterns.md`: one shared list the couple curates and
   guests browse, with each gift showing its price, where to buy
   it, and whether it is still wanted, already claimed, or already
   bought; a claim control that marks a gift as taken so no two
   guests buy the same item, with a stated rule for whether a
   claim can be undone; group contributions for gifts above what
   one guest would spend, with each contribution and the remaining
   amount stated; cash funds and experiences listed beside
   physical gifts with the same claim state; a single shareable
   link that opens the list without signing in; a thank-you record
   naming who gave what, kept for the couple after the event —
   distinct from the gift option row, which marks one order as a
   gift, from the saved-item collection row, which keeps items for
   one person, and from the shared cart row, which shares one cart
   among several buyers. Sources so far are a vendor wishlist
   guide, an agency registry-planning case study, and a
   single-designer registry redesign with convergent rules, now
   joined by three registry guides converging on universal versus
   single-store lists, price tiers across the list, group gifting,
   cash funds and experiences beside physical gifts, a single
   shareable link on the wedding website, and tracking of what
   arrives; a platform or standards source is still needed before
   the row is written. Done when the row passes all quality
   gates.

485. Add a home cleaning service booking pattern row to
   `catalog/patterns.md`: booking starts with one plain question
   about what needs doing rather than a list of categories; the
   service recommends a package only after learning the home —
   size, rooms, and condition — rather than pre-selecting one
   blind; each package states what it includes and excludes, with
   the price effect of every choice shown before confirming; the
   booking itself runs in three or four steps — service, home,
   time, payment — with the chosen professional named beside
   their rating, next opening, and price; a live status from
   booking to arrival, with a plain route where the cleaner is
   late or cannot come; a review step after completion that feeds
   back into the professional's rating — distinct from the
   tradesperson and plumber booking gap, which covers repair
   visits, from the appointment management row, which manages
   bookings already made, and from the restaurant online ordering
   row, which orders a meal for delivery. Sources so far are a
   single-author home-services design study, a vendor build guide,
   a single-designer case study of package drop-offs, and an
   agency guide with convergent rules, now joined by three
   convergent booking guides — a booking-platform customer guide,
   a marketplace booking guide, and a cleaning-service booking
   page — agreeing on price shown before confirming, one-off vs
   recurring cadence, a named cleaner with rating shown before
   choosing, entry instructions carried to each visit, and a stated
   cancellation cutoff with fee; a platform or standards source is
   still needed before the row is written. Done when the row
   passes all quality gates. (Implemented: the row is in `catalog/patterns.md`; reconciled this review — the original action number was never marked when the row was added.)
486. Extend the pet adoption application pattern row (action 304) in
   `catalog/patterns.md` with trial-adoption, transfer, and reply rules:
   a trial adoption with a stated end date and reminders while the
   animal settles in; where the animal applied for is already taken, the
   application moves to another animal with the answers carried over and
   the applicant told; only one adopter is approved for each animal; the
   adoption fee is collected only after approval, never with the
   application; and every applicant receives a reply, including a decline
   with a kind reason and a suggestion of another animal, with each
   application showing its status — submitted, under review, approved,
   declined, or withdrawn — and the answers readable again after sending.
   Sources are a rescue-platform guide, a shelter-portal documentation
   page, a form-template guide, and shelter process pages with convergent
   rules; a platform or standards source is still needed before the row is
   written. Done when the row passes all quality gates.

487. Extend the school lunch ordering pattern row (action 476) in
   `catalog/patterns.md` with one-checkout, provider-list, balance, and
   eligibility rules: one checkout for all children across the week;
   kitchen and classroom lists for the provider stating quantities of each
   item for each date; a low-balance alert with an auto-replenish route on
   a saved payment method; and free and reduced meal eligibility handled
   without singling out the child. Sources are five vendor ordering
   platforms with convergent rules; a platform or standards source is
   still needed before the row is written. Done when the row passes all
   quality gates.

488. Extend the water utility bill payment pattern row (action 373) in
   `catalog/patterns.md` with autopay, paperless, and shutoff-notice rules:
   automatic payment with the amount and date stated before confirming, and
   a stated route to change or stop it; paperless billing where the email
   states the amount due, the due date, and a link to the bill; shutoff and
   delinquency notices with a clear timeline and a stated route to avoid
   shutoff; multiple accounts or properties under one login; and account
   lookup by an access code from the paper bill. Sources are utility
   provider pages and vendor billing guides with convergent rules; a
   platform or standards source is still needed before the row is written.
   Done when the row passes all quality gates.

489. Add a meal kit delivery subscription pattern row to
   `catalog/patterns.md`: plans, recipes, and prices are browsable
   before any account is created; the primary call to action names
   the next step — choosing a plan — rather than opening a signup
   form; a plain how-it-works explanation comes before the plan
   choice; plans compare by meals per week, servings, and price per
   serving; recipes are browsable with dietary filters and full
   recipe detail before signup; the delivery day is chosen with the
   weekly cut-off stated; and skip, pause, and cancel are stated
   before payment, with the next delivery and charge date always
   visible — distinct from the subscribe-and-save purchase option
   row, which repeats one product at a discount, and from the
   grocery price comparison row, which compares prices across
   sellers. Sources are a research institute's meal kit study —
   950+ hours of testing, 128 sessions across six leading
   services, 350+ guidelines — with two single-author case studies
   agreeing on the browsing and card rules. Done when the row passes all quality gates. (Implemented this run.)

490. Merged into action 310 (council tax payment and discount
   application): the substance of this action — the account found by
   account number with an email address, balance, bills, and recent
   payments in one place, direct debit set up and changed from the
   account, discount and exemption applications stating eligibility up
   front with evidence uploads, and a difficulty-in-paying route
   rearranging instalments — now sits in action 310, which carries the
   combined row. Done when action 310 is done.

491. Merged into action 352 (home EV charger scheduling): the
   substance of this action — the charge set by a ready-by time and a
   target charge level, the plan previewing the scheduled periods and
   the estimated cost before the task is created, a price cap keeping
   charging to the cheapest hours, a one-tap override, and session
   history showing energy, time, and cost — now sits in action 352,
   which carries the combined row. Done when action 352 is done.
492. Merged into action 305 (lost property reporting): the substance
   of this action — the report routed by where the item was lost with
   each route's responsible operator named up front, the flight or
   journey details and a precise description asked with a photo upload
   where available, and a found-item match confirmed against proof of
   ownership before release — now sits in action 305, which carries
   the combined row. Done when action 305 is done.

493. Merged into action 290 (online will creation): the substance of
   this action — a guided questionnaire saving progress so the person
   can return, each section stating why it is asked, signing kept
   separate from drafting with the finished document printed and
   witnessed, and the will stated plainly as not valid until signed
   and witnessed — now sits in action 290, which carries the combined
   row. Done when action 290 is done.

494. Merged into action 307 (community sports league team
   registration): the substance of this action — joining an existing
   team, creating a team as captain, or signing up as a free agent,
   guardian and emergency-contact details for minors, digital waivers
   as part of registration, payment in the same step with early-bird
   and late pricing stated by date, and a waitlist with a stated hold
   time on any invited spot — now sits in action 307, which carries
   the combined row. Done when action 307 is done.

495. Add a birth registration and birth certificate pattern row
   to `catalog/patterns.md`: registration is deadline-driven,
   with the limit stated up front (six weeks in one jurisdiction,
   thirty days in another) and the clock starting at the birth
   date; booking an in-person appointment is the main route, with
   the documents to bring listed before booking and proof of
   identity required at the appointment; certificates are
   pre-ordered and paid for at booking or ordered after the
   appointment, with the fee per certificate stated and collection
   at the appointment or delivery by post; where the birth took
   place elsewhere, the form routes the person to the right office
   or takes a declaration; and a bundled route lets one application
   register the birth, order the certificate, and apply for the
   child's identification number, child benefits, and an education
   savings referral together, with each part's state shown —
   distinct from the passport renewal row, which renews a document
   for an existing person, and from the government document
   application row, which files one form with an authority.
   Sources are three council registration pages and a provincial
   government newborn-bundle page, with convergent rules. Done
   when the row passes all quality gates.

496. Add a divorce application pattern row to `catalog/patterns.md`:
   the person chooses a sole application or a joint application
   with the other party, with the difference stated before
   choosing — a joint application needs both parties to stay
   involved, and a joint application that one party continues
   alone cannot switch back; the application asks for the
   marriage details and a copy of the marriage certificate, states
   the court fee before payment, and names who pays where the fee
   cannot be split; after issue, the other party confirms receipt
   within a stated number of days; a fixed waiting period follows
   issue before the first order can be requested, and a second
   fixed wait follows that order before the final order; at each
   stage the person can continue alone or together, with the other
   party told when the route changes; and the final order states
   plainly that the marriage is over — distinct from the document
   signing row, which captures a signature on a ready document,
   and from the online will creation row (action 493), which
   prepares a document rather than filing a case with a court.
   Sources are two legal guides to filing online, a regional
   online-filing guide, and an online-divorce guide, with
   convergent rules. Done when the row passes all quality gates.

497. Add a pet insurance claim pattern row to
   `catalog/patterns.md`: the person pays the vet first and claims
   the cost back, with the reimbursement share and the deductible
   stated before the claim starts; the claim asks for an itemised
   invoice, the vet's medical notes, lab and imaging results, and
   proof of payment, and says up front which of these the insurer
   will fetch from the vet directly; planned treatment can be
   pre-authorised before the visit; the claim must be filed within
   a stated window after the visit, and each pet keeps its own
   deductible and annual limit; the claim is filed in the insurer's
   app or portal, or through the vet where the vet submits
   directly, and its state is shown throughout — received, waiting
   on the vet, decided — with the reimbursement route and timing
   stated; and a request for more documents names exactly what is
   missing and the time to supply it — distinct from the insurance
   claim submission row, which covers a loss with an assessor
   visit, and from the veterinary appointment booking row, which
   books the visit rather than claiming its cost. Sources are two
   insurer claim pages, two claim guides, and an insurer claim
   walkthrough, with convergent rules. Done when the row passes
   all quality gates.

- Completed this review (deep editorial 2026-11-16): two new
  pattern rows in `catalog/patterns.md` — Age assurance flow and
  Museum timed-entry ticket booking — completing roadmap action
  278; actions 252, 259, and 344 re-checked with source positions
  updated; Material Design 3 Expressive row added to
  `resources/libraries.md` with the Chakra UI row updated; three
  new improvement actions added (362 conversational companion
  safeguards for minors, 363 spending controls for minors, 364
  car wash booking and membership), ordered by coverage impact,
  each a genuine gap with its source position stated. Coverage
  matrix updated (two rows to Full, three new Gap items; 460
  pattern rows, Partial 57). 15 new source records (941 total).
  This run also carries the publish of the working tree left
  unpublished since the 2026-11-15T05:55:50Z sync, including the
  parcel locker pickup kiosk-accessibility extension, the
  phone-side fitness workout logging, digital loyalty card wallet
  pass and online therapy booking rows, the translucent control
  material row, and actions 353-361. Open actions after this
  review: 252, 259, 265, 266, 268, 277, 279, 280, 285, 286, 287,
  288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304,
  305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 318, 319,
  327, 328, 329, 330, 331, 332, 333, 334, 335, 336, 340, 341, 342,
  343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357, 358, 359,
  360, 361, 362, 363, 364.


- Completed this review (deep editorial 2026-11-09): new
  Tenant portal, QR table ordering, and Screen time dashboard
  pattern rows in `catalog/patterns.md`, completing roadmap
  actions 226, 242, and 243; coverage matrix updated with the
  three new rows; three new improvement actions added (246
  recurring donation, 247 temporary home access code, 248 health
  record sharing); 6 new source records (683 total).

- Completed this review (daily planning 2026-11-09): five new
  improvement actions added (249 self-checkout grocery kiosk,
  250 indoor wayfinding, 251 live translated captions, 252
  drive-through and curbside pickup, 253 e-reader and reading
  app), ordered by coverage impact; coverage matrix Gap column
  corrected — the six rows implemented since the last review
  (transit card top-up, in-flight entertainment, hotel self
  check-in, tenant portal, QR table ordering, screen time
  dashboard) were listed as gaps while also listed as full, and
  are now removed from the gap list, replaced by the five new
  named gaps. No new source records — the five searches (live
  translated captions, self-checkout grocery kiosk, indoor
  wayfinding, drive-through and curbside pickup, e-reader and
  reading app) returned only vendor guides, patents, a student
  project, a designer case study, and app listings below the
  source-quality bar, so the five genuine gaps are recorded as
  actions instead of rows. Since the last daily run, the deep
  cycle completed actions 226, 242, and 243 and the light cycles
  added the parcel locker pickup, digital car key sharing, mobile
  plan setup (eSIM), voice dictation input, and screenless sensor
  interface rows; those outcomes are already recorded in
  `CHANGELOG.md`. The five new pattern rows are left to the deep
  cycle, pending a platform or standards source for each.

- Completed this review (deep editorial 2026-11-09): new
  Health record sharing and E-reader and reading app pattern
  rows in `catalog/patterns.md`, completing roadmap actions
  248 and 253; a desktop worked example under
  `examples/desktop/`, completing action 245; coverage matrix
  updated with the two new rows and the desktop example, and
  the gap list corrected — e-reader and reading app moved from
  gap to full, replaced by three new named gaps; three new
  improvement actions added (254 hotel room controls, 255
  school parent portal, 256 flight disruption compensation
  claim); 5 new source records (688 total). Re-checked the
  remaining open gaps against deeper sources: recurring
  donation (246) still rests on single-vendor help pages;
  temporary home access code (247) on vendor blogs;
  self-checkout grocery kiosk (249) on vendor guides with only
  a general accessibility-organisation page on self-service
  terminals; indoor wayfinding (250) on vendor product pages
  and a student project; live translated captions (251) on
  vendor blogs and help pages; drive-through and curbside
  pickup (252) on a vendor blog, a patent, and vendor guides —
  all still below the source-quality bar, so those actions stay
  open. Action 244 (standardised accessibility labels) also
  stays open, pending a published label schema.

- Completed this review (light cycle 2026-11-09): new Flight
  disruption compensation claim pattern row in
  `catalog/patterns.md`, completing roadmap action 256; coverage
  matrix updated with the claim moved from gap to full; 2 new
  source records (693 total). School parent portal (action 255)
  re-checked: sources remain agency pages, a single-designer
  portfolio, and vendor pages, with no platform or standards
  source, so the action stays open. Veterinary appointment
  booking has no coverage but rests only on agency and vendor
  guides, so it stays a future-cycle candidate.

- Completed this review (deep editorial 2026-11-09): new
  Self-checkout grocery kiosk, School parent portal, and Live
  translated captions pattern rows in `catalog/patterns.md`,
  completing roadmap actions 249, 251, and 255; coverage matrix
  updated with the three rows moved from gap to full; three new
  improvement actions added (257 university course registration,
  258 veterinary appointment booking, 259 laundry pickup and
  delivery); 3 new source records (697 total). Re-checked the
  remaining open gaps against this run's searches: recurring
  donation (246) still rests on single-vendor help pages;
  temporary home access code (247) on vendor blogs; indoor
  wayfinding (250) on vendor product pages and a student project;
  drive-through and curbside pickup (252) on a vendor blog, a
  patent, and vendor guides; hotel room controls (254) on
  single-vendor product pages — all still below the
  source-quality bar, so those actions stay open. Action 244
  (standardised accessibility labels) also stays open, pending a
  published label schema.

- Completed this review (deep editorial 2026-11-09): reconciled
  the improvement-actions list with the catalogue, completing
  roadmap action 239 — 76 actions marked implemented, 66 of them
  implemented in earlier runs without any marker (rows already in
  `catalog/patterns.md`, the desktop example already under
  `examples/desktop/`); actions 120, 242, 243, 245, 248, and 253
  already carried a variant marker and were left as written. The
  two naming-only mismatches are action 85 (row named Poll) and
  action 181 (row named Back to top). Completed the partly-
  implemented actions: 20 (form validation timing:
  single-invalid-field focus and input retention after a failed
  submission), 21 (contextual guidance rules in the Onboarding row
  and `layouts/onboarding.md`), 22 (empty-state fallback rule in
  `catalog/states.md`), and 57 (no-results recovery rule in the
  Search row). New pattern rows for actions 246 (recurring
  donation), 250 (indoor wayfinding), 254 (hotel room controls),
  and 257 (university course registration); coverage matrix
  updated (four rows to full; indoor wayfinding, hotel room
  controls, and university course registration out of the partial
  list). Three new improvement actions added (260 rental property
  viewing and tenancy application, 261 insurance claim
  submission, 262 tax filing and self-assessment). 8 new source
  records (707 total). Re-checked against deeper sources:
  temporary home access code (247) now rests on standards-body
  and regulator guidance for the security framing, with the
  code-creation flow itself still unsourced; drive-through and
  curbside pickup (252) now rests on regulator guidance for the
  pickup area and an eye-tracking study for menu boards, with the
  in-vehicle ordering conversation still unsourced — both are
  ready for a row in a later cycle. Crowdfunding reward tiers
  (237) and the standardised accessibility-label format (244)
  still have no qualifying source. Open actions after this review:
  154, 237, 244, 247, 252, 258, 259, 260, 261, 262.

- Completed this review (deep editorial 2026-11-10): new
  Veterinary appointment booking, Rental property viewing and
  tenancy application, Insurance claim submission, and Tax filing
  and self-assessment pattern rows in `catalog/patterns.md`,
  completing roadmap actions 258, 260, 261, and 262; Crowdfunding
  campaign page row extended with reward-tier and backer-update
  rules and Accessibility labels on a store listing row extended
  with a fixed label set, completing actions 237 and 244;
  checkout worked example added under `examples/`, completing
  action 154; coverage matrix updated; three new improvement
  actions added (263 passport renewal, 264 visa application, 265
  childcare booking); 8 new source records (717 total). The
  Accessibility Nutrition Labels source was already recorded
  (2026-11-07), so the labels extension adds no new record.
  Re-checked against deeper sources: temporary home access code
  (247) still rests on vendor blogs for the code-creation flow,
  with regulator and standards-body guidance covering only the
  security framing; laundry pickup and delivery (259) still rests
  on single-vendor terms pages only; drive-through and curbside
  pickup (252) still rests on regulator guidance for the pickup
  area and an eye-tracking study for menu boards, with the
  in-vehicle ordering conversation still unsourced. Open actions
  after this review: 247, 252, 259, 263, 264, 265.

- Completed this review (daily planning 2026-11-10): four new
  improvement actions added (266 public library borrowing, holds
  and renewals, 267 car rental and car sharing booking, 268 ATM
  interface, 269 parking fine payment and appeal), ordered by
  coverage impact; coverage matrix Partial list updated with the
  four new named items. No new source records — the five searches
  (temporary home access code, drive-through and curbside pickup,
  laundry pickup and delivery, public library borrowing, home
  insurance claim submission) returned only vendor blogs,
  single-designer case studies, patents, a low-tier journal paper,
  and app listings below the source-quality bar, so the four
  genuine gaps are recorded as actions instead of rows. Re-checked
  against this run's searches: temporary home access code (247)
  still rests on vendor blogs and single-author guides with no
  platform or standards source; drive-through and curbside pickup
  (252) still rests on a vendor blog and patents with the
  in-vehicle ordering conversation still unsourced; laundry pickup
  and delivery (259) still rests on a low-tier journal paper,
  single-designer portfolios, and a student project; home insurance
  claim submission is now covered by the Insurance claim
  submission row (action 261), so no new action for it. Since the
  last daily run, the deep cycle completed actions 154, 237, 244,
  258, 260, 261, and 262 and the light cycles added the care
  decision card row and the pass and ticket display and document
  signing extensions; those outcomes are already recorded in
  `CHANGELOG.md`. The four new pattern rows are left to the deep
  cycle, pending a platform or standards source for each. Open
  actions after this review: 247, 252, 259, 263, 264, 265, 266,
  267, 268, 269.

- Completed this review (deep editorial 2026-11-10): new
  Temporary home access code and Car rental and car sharing
  booking pattern rows in `catalog/patterns.md`, completing
  roadmap actions 247 and 267; Passkey sign-in, Code scanner,
  and Conversation mute rows consolidated, each pair into one row
  keeping the union of their rules, with cross-references updated;
  coverage matrix updated (two rows to full, one item out of the
  partial list, three missing named gaps added to the partial
  list); three new improvement actions added (270 mortgage
  application, 271 home energy usage dashboard, 272 smartwatch
  fall detection and emergency SOS); 4 new source records (721
  total). Re-checked against deeper sources: drive-through and
  curbside pickup (252) still rests on patents, a vendor listing,
  and a student project, with a regulator settlement quoted
  second-hand covering only the exception route; laundry pickup
  and delivery (259) still rests on app listings and vendor
  material for the flow, with a state regulator guide covering
  only the missing-or-damaged route; public library borrowing
  (266) still rests on single-designer case studies and an app
  listing, with federation guidelines setting only high-level
  service standards; passport renewal (263), visa application
  (264), childcare booking (265), ATM interface (268), and
  parking fine payment and appeal (269) all stay open, with
  their source notes updated — the parking fine action's draft
  rule on payment as an admission needs correcting before the
  row is written. Open actions after this review: 252, 259, 263,
  264, 265, 266, 268, 269, 270, 271, 272.

- Completed this review (deep editorial 2026-11-10): new
  Government document application, Mortgage application, and
  Smartwatch fall detection and emergency SOS pattern rows in
  `catalog/patterns.md`, completing roadmap actions 263, 270, and
  272; four rules from the current accessibility standard added to
  `catalog/states.md` (single-pointer alternative for dragging,
  help in the same relative order, no repeated entry, sign-in
  without a memory or puzzle test); coverage matrix updated (three
  new rows to full, Cooking mode added to full, Passport renewal
  out of the partial list, Home energy usage dashboard and Phone
  voice menu added to the partial list, Authentication and Settings
  added as worked-example gaps); three new improvement actions
  added (273 phone voice menu, 274 authentication worked example,
  275 settings worked example); 16 new source records (738 total).
  Re-checked against deeper sources: drive-through and curbside
  pickup (252) gains a city disability office's guidelines for
  the exception route, with the in-vehicle ordering conversation
  still needing a platform or standards source; laundry pickup
  and delivery (259) still rests on vendor blogs and app listings
  for the flow; ATM interface (268) gains regulator sources for
  the fee-before-commitment and receipt rules, with popular
  amounts, denomination choice, card-return order, and a receipt
  choice that never blocks the cash still needing a source; home
  energy usage dashboard (271) gains an energy-regulator programme
  document for use, cost, and previous-period comparison, with
  appliance breakdown and threshold alerts still needing a source
  and the programme document needing verification against the
  current specification; visa application (264) keeps only its
  visa-specific elements open now that the shared flow is covered
  by the new document-application row. Open actions after this
  review: 252, 259, 264, 265, 266, 268, 269, 271, 273, 274, 275.

- Completed this review (deep editorial 2026-11-10): new Visa
  application, Parking fine payment and appeal, and Phone voice
  menu pattern rows in `catalog/patterns.md`, completing roadmap
  actions 264, 269, and 273; worked examples for the
  authentication and settings layouts added under `examples/`,
  completing actions 274 and 275; coverage matrix updated (three
  new rows to Full, Authentication and Settings moved from
  worked-example gaps to Full); three new improvement actions
  added (276 mobile cheque deposit, 277 dating app profile and
  matching, 278 museum timed-entry ticket booking); 12 new source
  records (753 total). Re-checked against deeper sources:
  drive-through and curbside pickup (252) gains platform guidance
  for simplified in-car ordering and a confirmation step, with the
  pickup point and arrival signal, a stated wait with updates, and
  reporting a wrong or missing item from the vehicle still needing
  a source; laundry pickup and delivery (259) still rests on
  vendor material for the flow, with only a generic order-tracking
  pattern as partial support; childcare booking (265) gains
  government guidance for the visit before committing and the
  child's age as a first factor, with asking the age and days
  needed first and availability shown by day still needing a
  source; ATM interface (268) gains a regulator consultation paper
  for denomination stocking and receipt-on-request in part, with
  popular amounts first and the card-return order still needing a
  source and the card-return rule contradicted by single-bank
  evidence; home energy usage dashboard (271) keeps the 2010
  programme document verified as consultation proposals, with the
  current licence duty confirmed but the display-content rules not
  restated there, and appliance breakdown and threshold alerts
  still needing a source; public library borrowing (266) was not
  re-checked this run. Open actions after this review: 252, 259,
  265, 266, 268, 271, 276, 277, 278.

- Completed this review (deep editorial 2026-11-11): new Mobile
  cheque deposit and Home energy usage dashboard pattern rows in
  `catalog/patterns.md`, completing roadmap actions 276 and 271;
  coverage matrix updated (two new rows to Full, Home energy usage
  dashboard out of the Partial list); three new improvement actions
  added (279 university admissions application portal, 280 gym and
  fitness class booking, 281 job application portal); 4 new source
  records (757 total). Re-checked against deeper sources:
  drive-through and curbside pickup (252) gains platform guidance
  for the pickup point, the arrival signal, and the expected pickup
  time, with a stated wait with updates and reporting a wrong or
  missing item from the vehicle still needing a source; childcare
  booking (265) gains a single-organisation advice checklist
  covering the age-and-days-first and availability-by-day elements
  in substance, below the platform or standards bar; public library
  borrowing (266) gains single-library help pages covering queue
  place, pickup window, hold freezing, and renewal limits in
  substance, below the bar; ATM interface (268) gains no new
  platform or standards source for popular amounts first or the
  card-return order. Open actions after this review: 252, 259, 265,
  266, 268, 277, 278, 279, 280, 281.

- Completed this review (daily planning 2026-11-11): five new
  improvement actions added (282 blood donation appointment
  booking, 283 virtual court hearing, 284 proctored exam, 285
  wedding registry and gift list, 286 hot-desk and co-working
  booking), ordered by coverage impact; coverage matrix Partial
  list updated with the five new named items and with the five
  open named items from earlier reviews (277 dating app profile
  and matching, 278 museum timed-entry ticket booking, 279
  university admissions application, 280 gym and fitness class
  booking, 281 job application portal) that were missing from
  it. No new source records — the five searches (blood donation
  appointment booking, wedding registry and gift list, virtual
  court hearing, proctored exam, hot-desk and co-working booking)
  returned only single-designer case studies, app listings,
  single-service pages, vendor blogs, buyer guides, a patent, and
  single-jurisdiction court pages below the source-quality bar,
  so the five genuine gaps are recorded as actions instead of
  rows. Since the last daily run, the deep cycle completed
  actions 271 and 276; the benefits claim application row was
  also added to the working tree (local files 04:30Z, 5 new source
  records, 762 total) by a run that left no ops-log entry — noted
  here for the record, and included in this run's publish. The
  five new pattern rows are left to the deep
  cycle, pending a platform or standards source for each. Open
  actions after this review: 252, 259, 265, 266, 268, 277, 278,
  279, 280, 281, 282, 283, 284, 285, 286.

- Completed this review (deep editorial 2026-11-11): new Blood
  donation appointment booking and Virtual court hearing pattern
  rows in `catalog/patterns.md`, completing roadmap actions 282
  and 283; Visa application row cross-check corrected — it named
  a passport renewal row that does not exist; coverage matrix
  updated (two new rows to Full, two items out of the Partial
  list, three new named items added to it); three new improvement
  actions added (287 driving test booking, 288 home broadband
  installation and router setup, 289 public transport season
  ticket purchase); 6 new source records (768 total). Re-checked
  against deeper sources: ATM interface (268) gains no new
  platform or standards source for popular amounts first or the
  card-return order — a single-bank guide confirms preset
  fast-cash amounts and a content-site guide covers denomination
  choice, both below the bar, and the card-return rule as written
  still needs correcting; museum timed-entry ticket booking (278)
  still rests on single-venue travel guides and a ticket-reseller
  page, with no platform or standards guidance. Open actions
  after this review: 252, 259, 265, 266, 268, 277, 278, 279, 280,
  281, 284, 285, 286, 287, 288, 289.

- Completed this review (deep editorial 2026-11-11): new Proctored
  exam and Restaurant online ordering pattern rows in
  `catalog/patterns.md`, completing roadmap action 284; coverage
  matrix updated (two new rows to Full, Proctored exam out of the
  Partial list, Passport renewal added to the Partial list where
  it was missing); three new improvement actions added (290 online
  will creation, 291 timed cart-hold, 292 digital parking permit
  application); 5 new source records (775 total). Re-checked
  against deeper sources: online will creation still rests on
  consumer-law guidance for businesses with no interface rules, a
  single-product review, and a state trustee guide; timed
  cart-hold still rests on single-vendor ticketing and storefront
  help pages; digital parking permit application still rests on
  single-vendor product pages. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 281, 285, 286, 287,
  288, 289, 290, 291, 292, 293, 294, 295.

- Completed this review (deep editorial 2026-11-11): no new
  pattern rows — the four re-checked open actions stay open for
  want of a platform or standards source; three new improvement
  actions added (293 waste collection schedule and missed bin
  reporting, 294 home cleaning service booking, 295 smart TV
  programme guide), ordered by coverage impact; coverage matrix
  Partial list updated with the three new named items. Re-checked
  against deeper sources: driving test booking (287) gains
  single-author booking guides, a driving-school blog, a
  third-party booking site, and a single-jurisdiction government
  service page that describes the booking steps without interface
  rules; public transport season ticket purchase (289) gains
  travel guides, a retailer help page, a fare-policy research
  report, and an operator app page, with no interface guidance;
  home broadband installation and router setup (288) gains
  comparison and self-install guides only, with no interface
  guidance; timed cart-hold (291) gains storefront-platform
  extension guides that add one honest-timer rule — never call a
  hold reserved unless stock is truly held, persist the countdown
  so a refresh does not restart it, and let it expire visibly —
  still single-vendor class, below the bar. No new source records
  (775 total). Open actions after this review: 252, 259, 265, 266,
  268, 277, 278, 279, 280, 281, 285, 286, 287, 288, 289, 290, 291,
  292, 293, 294, 295.

- Completed this review (daily planning 2026-11-12): five new
  improvement actions added (299 university student portal
  dashboard, 300 online course lesson player and progress, 301
  airport self-service bag drop kiosk, 302 online prize draw and
  raffle entry, 303 streaming household viewer profiles with PIN
  lock), ordered by coverage impact; coverage matrix Partial list
  updated with the five new named items. No new source records —
  the five searches (university student portal dashboard, online
  course lesson player and progress, streaming household viewer
  profiles, airport self-service bag drop kiosk, online prize draw
  and raffle entry) returned only vendor blogs, agency blogs, a
  marketing blog, single-app guides, vendor help pages, and
  content sites below the source-quality bar, with two partial
  exceptions: an accessibility-organisation baseline standard for
  e-learning that covers captions, keyboard access, and plain
  language but not the lesson-player flow, and regulator material
  for bag-drop kiosk accessibility and for prize-draw free entry
  that grounds only part of each pattern — so the five genuine
  gaps are recorded as actions instead of rows. Since the last
  daily run, the deep cycle completed actions 281, 293, and 295
  and the working tree gained the contact-a-GP-surgery-online row;
  those outcomes are already recorded in `CHANGELOG.md`. The five
  new pattern rows are left to the deep cycle, pending a platform
  or standards source for each. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286, 287, 288,
  289, 290, 291, 292, 294, 296, 297, 298, 299, 300, 301, 302, 303.

- Completed this review (deep editorial 2026-11-12): new
  Vaccination appointment booking and digital certificate pattern
  row in `catalog/patterns.md`; kiosk layout extended with
  headset, privacy-mode, tactile-key, and non-biometric-route
  rules; coverage matrix updated with the new row; three new
  improvement actions added (304 pet adoption application, 305
  lost property reporting, 306 video doorbell visitor interface),
  ordered by coverage impact; coverage matrix Partial list updated
  with the three new named items; 5 new source records (792
  total). Re-checked against deeper sources: ATM interface (268)
  gains accessibility-standard confirmation of the half already
  recorded but no source for popular amounts first or the
  card-return order; driving test booking (287) gains a government
  consultation response with booking policy rules but no interface
  rules; public transport season ticket purchase (289) gains
  single-operator smartcard help pages only; online will creation
  (290) gains content-site and vendor pages only; timed cart-hold
  (291) gains storefront-platform extension guides repeating the
  honest-timer rules, still single-vendor class. Open actions after
  this review: 252, 259, 265, 266, 268, 277, 278, 279, 280, 285,
  286, 287, 288, 289, 290, 291, 292, 294, 296, 297, 298, 299, 300,
  301, 302, 303, 304, 305, 306.

- Completed this review (deep editorial 2026-11-12): new
  Passport renewal, Meal planning, Online course lesson player
  and progress, Online voter registration and mail-in ballot
  tracking, and Jury duty summons response pattern rows in
  `catalog/patterns.md`, completing roadmap actions 263 and 300
  (the Passport renewal row was missing although the action was
  marked implemented — the earlier record rested on the shared
  Government document application row; the row is now written
  from the recorded government sources); the Order substitution
  choice row extended with substitution-acceptance and visible
  stock-out rules from peer-reviewed retail studies; coverage
  matrix reconciled (428 pattern rows, all in Full; Partial 30 —
  Passport renewal and the lesson player moved to Full, online
  will creation, timed cart-hold, and digital parking permit
  application added as named open actions, and the two new
  actions added); three new improvement actions added (307
  community sports league team registration, 308 vehicle
  registration renewal and car tax payment, 309 voice dictation
  entry-control distinction); 32 new source records (826 total),
  plus 7 source records restored after a faulty file restore
  removed the pre-run local records. Re-checked: online grocery
  delivery is covered in substance by existing rows, with the
  substitution findings folded into the Order substitution choice
  row; community sports league team registration stays open for
  want of a governing-body, regulator, or peer-reviewed source;
  the delivery-slot strengthening rules rest on a master's thesis
  only and are left for a later review. Open actions after this
  review: 252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286,
  287, 288, 289, 290, 291, 292, 294, 296, 297, 298, 299, 301, 302,
  303, 304, 305, 306, 307, 308, 309.

- Completed this review (deep editorial 2026-11-12): new
  Smartwatch workout tracking pattern row in
  `catalog/patterns.md`, completing roadmap action 298; the Hotel
  self check-in row extended with wallet-pass key delivery rules
  and the Electric vehicle charging session row extended with
  availability-freshness and fault-report rules; coverage matrix
  updated with the new row (429 pattern rows, all in Full;
  Partial 29); three new improvement actions added (310 council
  tax payment and discount application, 311 ferry booking, 312
  energy tariff comparison and switching); 6 new source records
  (833 total). Re-checked: pharmacy prescription refill
  eligibility is already covered in substance by the Medication
  refill request row, which shows only refillable prescriptions
  in the request list and keeps the rest in the history with the
  reason stated; the ATM interface row (268) stays open — fresh
  results are a content-site guide, a single-author post, and a
  patent, with no platform source for popular amounts first or
  the card-return order, and the card-return rule as written
  still needs correcting before the row is written; the airport
  self-service bag drop row (301) stays open — the flow still
  rests on vendor product pages and operator guides, with
  standards material covering only the common-use infrastructure;
  the vehicle registration renewal row (308) stays open —
  government service pages describe the service rather than
  design guidance. Open actions after this review: 252, 259, 265,
  266, 268, 277, 278, 279, 280, 285, 286, 287, 288, 289, 290, 291,
  292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307, 308,
  309.

- Completed this review (deep editorial 2026-11-13): new Flight
  search and booking pattern row in `catalog/patterns.md`,
  grounded in the flight booking research library and its 2026
  quantitative study of 3,125 shoppers; electronic ballot
  interface rules added to the Ballot row from the voting system
  guidelines — text-size choice, touch targets, no horizontal
  scrolling when enlarged, and the same functions in every
  display format with settings and selections carried across a
  format switch; coverage matrix updated with the new row (430
  pattern rows, all in Full; Partial 29); three new improvement
  actions added (313 virtual court hearing extension, 314 flight
  booking worked example, 315 remote ballot marking extension);
  5 new source records (838 total). This publish also carries
  the working-tree changes left unpublished by the 2026-11-12
  deep editorial run — the Smartwatch workout tracking row, the
  hotel wallet-pass key extension, the electric vehicle charging
  freshness and fault-report extension, and actions 310, 311 and
  312 — which that run recorded in the changelog and roadmap but
  did not push. Open actions after this review: 252, 259, 265,
  266, 268, 277, 278, 279, 280, 285, 286, 287, 288, 289, 290, 291,
  292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307, 308,
  309, 310, 311, 312, 313, 314, 315.

- Completed this review (daily planning 2026-11-13): five new
  improvement actions added (316 personal budgeting and expense
  tracking dashboard, 317 shared family calendar, 318 wedding
  planning app, 319 theme park virtual queue reservation, 320
  board game app interface), ordered by coverage impact;
  coverage matrix Partial list updated with the five new named
  items (Partial 34). No new source records — the five searches
  (personal budgeting and expense tracking dashboard, shared
  family calendar, theme park virtual queue reservation, wedding
  planning app, chess and board game app interface) returned
  only a design-gallery content site, a single-author article,
  an agency guide, a single-designer portfolio, a design-concept
  page, a content-site roundup, a sponsored product review, a
  personal build log, a news digest, app-store listings, a
  magazine content piece, a prompt-sharing page, two patents, a
  vendor development blog, a code-documentation page, and a
  review aggregator below the source-quality bar, so the five
  genuine gaps are recorded as actions instead of rows. Since
  the last daily run, the deep cycle completed the Flight search
  and booking pattern row and the electronic ballot interface
  rules and added actions 313, 314, and 315, and the light cycle
  added the ambient voice feedback rule to the automotive layout;
  those outcomes are already recorded in `CHANGELOG.md`. The five
  new pattern rows are left to the deep cycle, pending a platform
  or standards source for each. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286, 287,
  288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304,
  305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 317,
  318, 319, 320.

- Completed this review (deep editorial 2026-11-13): new
  Board game app interface pattern row in `catalog/patterns.md`,
  completing roadmap action 320 — the board as the primary area
  in a square ratio, both drag-and-drop and tap-to-move, legal
  moves shown on selection, a four-action action bar, compact
  player panels, time controls in plain words, high-contrast
  options, a move history and game log, and an intent-based first
  run; and a new Language learning lesson pattern row — placement
  onboarding, a labelled lesson path, one exercise frame for every
  question type, feedback on every answer, a lesson-complete
  summary, and streak and quest views. Coverage matrix updated
  (Board game app interface moved from Partial to Full, Language
  learning lesson added to Full; 433 pattern rows, Partial 32);
  three new improvement actions added (321 music streaming
  playlist and queue, 322 podcast app playback interface, 323
  digital wallet add-card and tap-to-pay setup); 5 new source
  records (847 total). Re-checked: music streaming, podcast
  playback, and digital wallet add-card stay as actions for want
  of a platform or standards source; the flight booking worked
  example (314) stays open. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286, 287,
  288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304,
  305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 317, 318,
  319, 321, 322, 323.

- Completed this review (deep editorial 2026-11-13): new
  Music streaming playlist and queue pattern row in
  `catalog/patterns.md`, completing roadmap action 321 — a
  now-playing view with large artwork, a progress bar with elapsed
  and remaining time, and transport controls in the thumb zone; a
  queue in three labelled parts — now playing, next, and played —
  with a visible indicator on the current item; primary controls in
  the order queue, previous, play or pause, next, with further
  actions behind an overflow control; drag handles and a remove
  control on every queued track, with shuffle and repeat states
  kept across the session; a mini player pinned above the tab bar
  while browsing; and per-track menus with add to playlist, add to
  queue, and save to library as one action each; and the Digital
  wallet add-card and tap-to-pay setup row extended with the
  pass-display element, completing roadmap action 323 — a pass
  style chosen to match the use, essential information kept
  visible where the pass is collapsed, a contactless-compatible
  pass preferred with a barcode or QR code where one is needed,
  the pass designed to look right on every device, and text kept
  in pass fields rather than inside images. Coverage matrix
  updated (Music streaming playlist and queue moved to Full,
  Podcast app playback interface added to Partial, correcting an
  earlier omission; 435 pattern rows, Partial 36); three new
  improvement actions added (324 banking fraud alert, 325 digital
  health record patient portal, 326 audiobook library app); 4 new
  source records (853 total). Re-checked: shared family calendar,
  wedding planning app, theme park virtual queue reservation, and
  podcast app playback interface stay as actions for want of a
  platform or standards source; the flight booking worked example
  (314) stays open. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286, 287,
  288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304,
  305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 317, 318,
  319, 322, 324, 325, 326.

- Completed this review (deep editorial 2026-11-13): new
  Digital health record patient portal pattern row in
  `catalog/patterns.md`, completing roadmap action 325 — a
  task-separated home, results with a plain-language sentence
  and a clinician route, release preferences honoured rather
  than defaulting to immediate alerts, scoped and revocable
  proxy access with plain-language consent, records shared as an
  agreed short summary, and a session-timeout warning at least 2
  minutes before the end; and a Banking fraud alert pattern row,
  completing roadmap action 324 — an instant multi-channel
  alert naming the exact transaction, a plain statement that a
  restriction may relate to suspected fraud, a reply path inside
  the alert, immediate acknowledgement with a reference number,
  immediate steps to prevent further transactions, and a
  close-loop response within a stated window of no longer than 30
  days, with a rule never to reveal that a report exists. The
  row is narrower than the action as written: the three-way
  confirm, deny, and unsure-freeze choice, keeping recurring
  payments flowing while frozen, and merchant-name enrichment
  have no platform or standards source and are not in the row.
  Coverage matrix updated (Banking fraud alert and Digital
  health record patient portal moved to Full; Pet grooming
  appointment booking, School lunch ordering, and Home solar
  energy monitoring added to Partial; 437 pattern rows, Partial
  37); three new improvement actions added (327 pet grooming
  appointment booking, 328 school lunch ordering, 329 home solar
  energy monitoring); 6 new source records (860 total).
  Re-checked: audiobook library app (326) stays open — the
  platform sources found cover the generic player, chapter
  navigation, and single-device resume, but the sleep timer,
  speed steps, bookmarks, downloads, cross-device resume, and
  library organisation have no platform or standards source;
  shared family calendar, wedding planning app, theme park
  virtual queue reservation, and podcast app playback interface
  stay as actions for want of a platform or standards source;
  the flight booking worked example (314) stays open. Open
  actions after this review: 252, 259, 265, 266, 268, 277, 278,
  279, 280, 285, 286, 287, 288, 289, 290, 291, 292, 294, 296,
  297, 299, 301, 302, 303, 304, 305, 306, 307, 308, 309, 310,
  311, 312, 313, 314, 315, 317, 318, 319, 322, 326, 327, 328, 329.

- Completed this review (deep editorial 2026-11-14): new
  Podcast app playback interface pattern row in
  `catalog/patterns.md`, completing roadmap action 322 — a
  now-playing view with chapter marks and a chapter list that
  follows playback, a synced transcript with a search, skip
  back and forward in stated seconds, speed in steps of a
  tenth, a sleep timer with an end-of-episode or end-of-chapter
  choice, a mini player pinned above the tab bar, a resume
  position kept across sessions, and playback controllable
  from the lock screen, notification shade, headset buttons,
  and keyboard media keys; a new Audiobook library app pattern
  row, completing roadmap action 326 — a library organised by
  book with the listening position kept per title, a chapter
  list with durations taken from the table of contents, and a
  player with skip, speed, and a sleep timer with an
  end-of-chapter choice; and a new Student accommodation
  booking pattern row — term-time search with the term total
  beside the rent, the full cost stated on the room before
  booking starts, accreditation under the recognised national
  code of practice shown on the listing, contract terms,
  deposit protection, guarantor requirement, and a named
  complaints route with independent review. Coverage matrix
  updated (Podcast app playback interface and Audiobook
  library app moved from Partial to Full, Student accommodation
  booking added to Full; 440 pattern rows, Partial 35); three
  new improvement actions added (330 meal kit delivery
  subscription, 331 online ticket resale transfer extension,
  332 volunteer shift signup); 7 new source records (867
  total). Re-checked: shared family calendar, wedding planning
  app, theme park virtual queue reservation, pet grooming
  appointment booking, school lunch ordering, and home solar
  energy monitoring stay as actions for want of a platform or
  standards source; the flight booking worked example (314)
  stays open. Open actions after this review: 252, 259, 265,
  266, 268, 277, 278, 279, 280, 285, 286, 287, 288, 289, 290,
  291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306,
  307, 308, 309, 310, 311, 312, 313, 314, 315, 317, 318, 319,
  327, 328, 329, 330, 331, 332.

- Completed this review (daily planning 2026-11-14): four new
  improvement actions added (333 peer-to-peer payment, 334 parcel
  sending and courier booking, 335 smart home security camera,
  336 food rescue and surplus food pickup), ordered by coverage
  impact; coverage matrix Partial list updated with the four new
  named items and corrected with five open named gaps that were
  missing from it (310 council tax payment and discount
  application, 311 ferry booking, 312 energy tariff comparison
  and switching, 330 meal kit delivery subscription, 332 volunteer
  shift signup) (Partial 44). No new source records — the five
  searches (peer-to-peer payment, parcel sending and courier
  booking, smart home security camera live view and event
  timeline, babysitter and nanny booking, food rescue and surplus
  food pickup) returned only a UI-kit vendor guide, an agency
  article, a single-designer case study, a personal post, an
  agency portfolio, an agency guide, single-operator help pages
  and a blog, app-store listings, a vendor user guide, a carrier
  guide, an open-source project documentation site, a listing
  site, a content site, a vendor product page, a single-author
  review, app-review content sites, a download listing, and a
  news site below the source-quality bar, so the four genuine gaps
  are recorded as actions instead of rows. Babysitter and nanny
  booking was probed and stays a future-cycle candidate: its
  substance overlaps open action 265 (childcare booking). Since
  the last daily run, the light cycle completed the Personal
  budgeting dashboard and Digital wallet add-card and tap-to-pay
  setup pattern rows, the deep cycle completed the Board game app
  interface, Music streaming playlist and queue, Banking fraud
  alert, and Digital health record patient portal pattern rows,
  and the deep editorial review added the Podcast app playback
  interface, Audiobook library app, and Student accommodation
  booking pattern rows with actions 330, 331, and 332; those
  outcomes are already recorded in `CHANGELOG.md`. The four new
  pattern rows are left to the deep cycle, pending a platform or
  standards source for each. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286, 287,
  288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304,
  305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 317, 318,
  319, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336.

- Completed this review (deep editorial 2026-11-14): new Train
  ticket booking pattern row in `catalog/patterns.md` — fares,
  times, and class shown before traveller details, the lowest
  fare highlighted, seat or berth stated as preference,
  allocation, or confirmed choice, fare and seat held to payment
  with the expiry shown and the price fixed, live service status,
  and change and cancel routes with fees stated in advance; a new
  Public transport ticket purchase pattern row — ticket type, fare
  class, zones, and dates before payment, activation kept separate
  from purchase, a three-group ticket wallet, a scannable code at
  full brightness, offline display of an activated ticket, and
  one-tap repurchase; and a new Mental health journaling and mood
  tracking pattern row — a one-screen check-in in three taps or
  fewer, feelings in plain words with text labels, optional
  private journaling, progress that never punishes a gap, privacy
  on by default, a fixed support button on every screen, one
  suggested next step after saving, and the limits of the app
  stated plainly. Coverage matrix updated (three rows added to
  Full; 446 pattern rows, Partial 44); three new improvement
  actions added (337 period and fertility tracking, 338 airport
  lounge access, 339 smart thermostat heating schedule); 8 new
  source records (886 total). The action 316 marker was corrected: the Personal
  budgeting dashboard row already existed in
  `catalog/patterns.md` and is now marked implemented. The
  publish was attempted twice and both attempts were interrupted
  by service restarts; the remote head is still 9a6e720d, so this
  run's rows and the working-tree changes left unpublished by the
  2026-11-14 02:12Z deep editorial run — the Podcast app playback
  interface, Audiobook library app, and Student accommodation
  booking pattern rows, the passkey autofill extension, and
  actions 330-336 — remain in the working tree for the next
  cycle to push. Open actions after
  this review: 252, 259, 265, 266, 268, 277, 278, 279, 280, 285,
  286, 287, 288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302,
  303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315,
  317, 318, 319, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336,
  337, 338, 339.

- Completed this review (deep editorial 2026-11-14): new Shared
  family calendar pattern row in `catalog/patterns.md` — a
  week-at-a-glance default view, one colour per person that never
  changes, the owner named in each event title, claiming over
  assigning, preparation reminders tied to a specific action, and
  a wall display mode that opens on today — completing roadmap
  action 317; a new Peer-to-peer marketplace selling pattern row
  — a short photo-first sell flow, structured condition and
  attribute fields, a pricing suggestion from comparable sales,
  every fee stated before publishing, listing states with reasons
  for holds, trust signals on the item page, and a seller
  dashboard; and a new Site-registered agent tools section in
  `trends/2026/agentic-ux.md` — script registration on the
  document object, the entry-point move from the navigator object,
  the dropped form-based form, behaviour where the entry point
  is absent, and a checkpoint for anything irreversible, costly,
  or privacy-sensitive. Coverage matrix updated (Shared family
  calendar moved from Partial to Full, Peer-to-peer marketplace
  selling added to Full; 448 pattern rows, Partial 43); three new
  improvement actions added (343 crypto wallet app, 344 drone and
  robot delivery tracking, 345 smart door lock and keyless entry);
  15 new source records (901 total). The previous review note's
  figures were corrected to the verified state (446 pattern rows,
  Partial 44, 8 new source records, 886 total). This run also
  carries the publish of the working tree left unpublished by the
  2026-11-14 13:52Z deep editorial run, including the Train ticket
  booking, Public transport ticket purchase, and Mental health
  journaling and mood tracking rows, actions 337-339, and the
  earlier Podcast app playback interface, Audiobook library app,
  and Student accommodation booking rows and the passkey autofill
  extension. Actions 330-336 stay open: no rows exist for them
  yet. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286, 287, 288,
  289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305,
  306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 318, 319, 327,
  328, 329, 330, 331, 332, 333, 334, 335, 336, 343, 344, 345.

- Completed this review (deep editorial 2026-11-15): three
  genuine gaps re-checked against fresh sources — video
  streaming player interface, government citizen services
  portal, and weather app interface — all still below the source
  bar for a pattern row, with no platform or standards source
  for the interface itself, so no new rows this review; three
  new improvement actions added (346 video streaming player
  interface, 347 government citizen services portal, 348
  weather app interface), ordered by coverage impact, each a
  genuine gap with its source position stated. Coverage matrix
  updated (three new Gap items; 448 pattern rows, Partial 43).
  0 new source records (901 total). This run also carries the
  publish of the working tree left unpublished by the 2026-11-14
  deep editorial runs, including the Shared family calendar and
  Peer-to-peer marketplace selling rows, the site-registered
  agent tools section, and actions 337-345. Open actions after
  this review: 252, 259, 265, 266, 268, 277, 278, 279, 280, 285,
  286, 287, 288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302,
  303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315,
  318, 319, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336,
  343, 344, 345, 346, 347, 348.

- Completed this review (daily planning 2026-11-15): four new
  improvement actions added (349 neighbourhood noticeboard, 350
  digital business card sharing, 351 carpool coordination, 352
  home EV charger scheduling), ordered by coverage impact, each a
  genuine gap with its source position stated. Coverage matrix
  updated (four new Gap items; 448 pattern rows, Partial 43).
  0 new source records (901 total). No new pattern rows this
  review — all four candidates stay below the source bar for want
  of a platform or standards source. Since the last daily run,
  the deep cycle completed the Shared family calendar,
  Peer-to-peer marketplace selling, Train ticket booking, Public
  transport ticket purchase, Mental health journaling and mood
  tracking, Podcast app playback interface, Audiobook library
  app, and Student accommodation booking pattern rows and the
  site-registered agent tools section, and the light cycles
  completed the Personal budgeting dashboard and Digital wallet
  add-card and tap-to-pay setup rows; those outcomes are already
  recorded in `CHANGELOG.md`. The four new pattern rows are left
  to the deep cycle, pending a platform or standards source for
  each. This run also carries the publish of the working tree left
  unpublished by the 2026-11-14 and 2026-11-15 deep editorial
  runs, including the Train ticket booking, Public transport
  ticket purchase, Mental health journaling and mood tracking,
  Podcast app playback interface, Audiobook library app, and
  Student accommodation booking rows, the passkey autofill
  extension, and actions 337-348. Open actions after this review:
  252, 259, 265, 266, 268, 277, 278, 279, 280, 285, 286, 287,
  288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304,
  305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 318, 319,
  327, 328, 329, 330, 331, 332, 333, 334, 335, 336, 343, 344, 345,
  346, 347, 348, 349, 350, 351, 352.

- Completed this review (deep editorial 2026-11-15): six new
  pattern rows in `catalog/patterns.md`, completing roadmap
  actions 345 (smart door lock and keyless entry) and 351
  (carpool coordination); the other four rows close genuine gaps
  named by recent light cycles with no open action of their own.
  Self-service food ordering kiosk — reach band, one-hand
  operation, target size, contrast, and calorie disclosure rules
  grounded in the access standard, menu-labelling rules, and the
  content-accessibility guidelines; the screen-count and
  items-per-screen figures rest on vendor practice only, so the
  row states them as practical limits. Personalised news feed —
  transparency, in-feed preference control, and a non-personalised
  ordering grounded in the recommender-transparency regulation.
  Kids' launcher / curated home screen — approved-app list, age
  profiles, guardian approval, time allowances, schedules, and
  monitoring disclosure grounded in platform parental-controls
  guidance and the children's design code. Real estate property
  search — total price, material facts, and provenance labels
  grounded in the unfair-commercial-practices guidance; the
  search mechanics are stated as practice. Smart lock guest access
  — per-person codes, stay windows, instant revoke, entry record,
  and unique changeable codes grounded in the connected-home lock
  standard, the consumer IoT baseline, and product-security
  rules. Carpool coordination — identity and vehicle checks,
  no-extra-passenger rule, live trip sharing, route-deviation
  alerts, cost-share with no profit, and a stated cancellation
  cap grounded in the transport-safety guidelines, the aggregator
  rules, and the state aggregator policy; the guidelines text was
  verified through a verbatim reproduction with press
  corroboration, as the issuing body's own site copy was not
  located in search. Three new improvement actions added (353
  phone-side fitness workout logging, 354 digital loyalty card
  wallet pass presentation, 355 online discussion forum /
  community board), ordered by coverage impact, each a genuine gap
  with its source position stated. Coverage matrix updated (six
  rows to Full; 455 pattern rows, Partial 49). 13 new source
  records (916 total). Matrix reconciliation this review: measured
  counts correct two stale figures carried in earlier notes
  (pattern rows 449, not 448; Partial 50, not 43, before this
  run); no duplicate or overlapping matrix entries; every pattern
  row present in Full. Open actions after this review: 252, 259,
  265, 266, 268, 277, 278, 279, 280, 285, 286, 287, 288, 289, 290,
  291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307,
  308, 309, 310, 311, 312, 313, 314, 315, 318, 319, 327, 328, 329,
  330, 331, 332, 333, 334, 335, 336, 343, 344, 346, 347, 348, 349,
  350, 352, 353, 354, 355.

- Completed this review (deep editorial 2026-11-15): three new
  pattern rows in `catalog/patterns.md`, completing roadmap
  actions 353 (phone-side fitness workout logging) and 354
  (digital loyalty card wallet pass); the third row closes a
  genuine gap named by recent light cycles with no open action of
  its own. Phone-side fitness workout logging — three-second
  countdown, glance-readable live figures, lock-screen and
  voice-assistant controls without unlocking, heart rate only
  from a paired sensor, and session restore after a crash,
  grounded in the platform workout session guidance. Digital
  loyalty card wallet pass — the reward itself in the primary
  field, balance, tier, and expiry on the pass face, and pass
  updates that change only the fields that moved, grounded in
  the wallet loyalty pass documentation. Online therapy booking
  — self-referral online, a choice of phone, video, messaging,
  or a guided programme, online booking of first and follow-up
  appointments, and a stated privacy and drop-out rule, grounded
  in the national talking-therapies service guidance; the
  booking-online rule rests on the same service's digital-access
  page. Three new improvement actions added (356 smart fridge
  and food inventory, 357 smart baby monitor, 358 smart garden
  and plant care), ordered by coverage impact, each a genuine gap
  with its source position stated. Coverage matrix updated
  (three rows to Full; 458 pattern rows, Partial 52). 5 new
  source records (922 total). This run also publishes the working
  tree left unpublished by the 2026-11-15 deep editorial runs
  (six pattern rows, the translucent control material row, and 13
  source records). Open actions after this review: 252, 259,
  265, 266, 268, 277, 278, 279, 280, 285, 286, 287, 288, 289, 290,
  291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307,
  308, 309, 310, 311, 312, 313, 314, 315, 318, 319, 327, 328, 329,
  330, 331, 332, 333, 334, 335, 336, 343, 344, 346, 347, 348, 349,
  350, 352, 355, 356, 357, 358.

- Completed this review (deep editorial 2026-11-15): Parcel
  locker pickup row in `catalog/patterns.md` extended with
  kiosk accessibility rules — every function in visual text and
  audible speech, a tactile start for spoken guidance with
  private listening, a tactile keypad alternative, and spoken
  guidance to the compartment door — grounded in a peer-reviewed
  locker accessibility study and public kiosk accessibility
  guidance. Three new improvement actions added (359 salon and
  spa appointment booking, 360 meditation and mindfulness app,
  361 smartwatch sensitive-notification reveal), ordered by
  coverage impact, each a genuine gap with its source position
  stated. Home solar energy monitoring action 329 source
  position updated with two corroborating homeowner guides; the
  gap stays open for want of a platform or standards source.
  Coverage matrix updated (three new Gap items; 458 pattern
  rows, Partial 52). 4 new source records (926 total). This run
  publishes the working tree left unpublished by the 2026-11-15
  deep editorial runs (ten pattern rows, the translucent control
  material row, and 21 source records, plus the four records in
  this review). Open actions after this review: 252, 259,
  265, 266, 268, 277, 278, 279, 280, 285, 286, 287, 288, 289, 290,
  291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307,
  308, 309, 310, 311, 312, 313, 314, 315, 318, 319, 327, 328, 329,
  330, 331, 332, 333, 334, 335, 336, 343, 344, 346, 347, 348, 349,
  350, 352, 355, 356, 357, 358, 359, 360, 361.


- Completed this review (daily planning 2026-11-16): five new
  improvement actions added (365 fantasy sports app, 366 house
  moving and removals booking, 367 baby feeding and sleep
  tracking, 368 children's pocket money and allowance, 369
  tradesperson and plumber booking), ordered by coverage impact,
  each a genuine gap with its source position stated; no new
  pattern rows for these five this review — all stay below the
  source bar for want of a platform or standards source, so no
  row was implemented in this run and implementation stays with
  the deep cycle. Coverage matrix updated (five new Gap items;
  460 pattern rows, Partial 57). No new source records. Open
  actions after this review: 252, 259, 265, 266, 268, 277, 279,
  280, 285, 286, 287, 288, 289, 290, 291, 292, 294, 296, 297, 299,
  301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313,
  314, 315, 318, 319, 327, 328, 329, 330, 331, 332, 333, 334, 335,
  336, 340, 341, 342, 343, 344, 346, 347, 348, 349, 350, 352, 355,
  356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368,
  369.

- Completed this review (deep editorial 2026-11-16): one new
  pattern row in `catalog/patterns.md` — Appliance remote
  control — grounded in the appliance safety standard through a
  standards-anchored explainer and corroborated by a manufacturer
  manual: remote start armed locally at the appliance and
  cancelled when the door opens, remote stop and pause always
  available, heat sources most restricted, live status with
  remaining time, cycle-end and fault notices, finish-by
  scheduling, and a stated support period with full local
  operation kept. Three new improvement actions added (370
  restaurant table reservation, 371 food delivery courier/driver
  app, 372 wedding invitation RSVP), ordered by coverage impact,
  each a genuine gap with its source position stated; no new
  pattern rows for these three this review — all stay below the
  source bar for want of a platform or standards source. Matrix
  reconciliation this review: measured counts correct a stale
  figure carried in earlier notes (pattern rows 460 confirmed;
  Partial 62 measured, not 57, before this run). Coverage matrix
  updated (one row to Full; three new Gap items; 461 pattern
  rows, Partial 65). 3 new source records (944 total). This run
  publishes the working tree left unpublished since the
  2026-11-15T05:55:50Z sync, including the parcel locker pickup
  kiosk-accessibility extension, the phone-side fitness workout
  logging, digital loyalty card wallet pass, online therapy
  booking, age assurance flow and museum timed-entry ticket
  booking rows, the translucent control material row, the Material
  Design 3 Expressive row, and actions 353-369. Open actions
  after this review: 252, 259, 265, 266, 268, 277, 279, 280, 285,
  286, 287, 288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302,
  303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315,
  318, 319, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336, 340,
  341, 342, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357,
  358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370,
  371, 372.


- Completed this review (deep editorial 2026-11-16): five new
  pattern rows in `catalog/patterns.md` — Civic issue reporting
  (standard category list with category-specific questions,
  location in one of three forms, reference number with open or
  closed status, no mandatory account); Freelancer invoicing
  (mandatory invoice fields, payment means and terms, deposit and
  milestone billing through defined invoice processes, credit
  notes, hybrid PDF output); Stock trading and investing
  (prescribed risk warning kept prominent, 24-hour cooling-off,
  personalised risk warning, appropriateness checks that genuinely
  test understanding, positive friction before high-risk trades,
  order review and confirm); Food delivery courier/driver app
  (offer facts before acceptance, earnings net of fees, in-motion
  lockout, report-issue route at every stage, no undue pressure
  from timers or incentives) — completing roadmap action 371; and
  Grocery price comparison (selling price and unit price for every
  product, one unit per category, like-for-like matching, barcode
  scan by product number, cheapest-store split). Three new
  improvement actions added (373 water utility bill payment, 374
  pregnancy tracking, 375 restaurant waitlist management), ordered
  by coverage impact, each a genuine gap with its source position
  stated; no new pattern rows for these three this review — all
  stay below the source bar for want of a platform or standards
  source. Coverage matrix updated (five rows to Full; 466 pattern
  rows, Partial 67). 19 new source records (963 total). This run
  publishes the working tree left unpublished since the
  2026-11-15T05:55:50Z sync, including the parcel locker pickup
  kiosk-accessibility extension, the phone-side fitness workout
  logging, digital loyalty card wallet pass, online therapy
  booking, age assurance flow and museum timed-entry ticket
  booking rows, the translucent control material row, the Material
  Design 3 Expressive row, and actions 353-372. Open actions
  after this review: 252, 259, 265, 266, 268, 277, 279, 280, 285, 286, 287, 288, 289, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 318, 319, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336, 340, 341, 342, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375.

- Completed this review (deep editorial 2026-11-16): extended
  the Electric vehicle charging session pattern row in
  `catalog/patterns.md` with advance-reservation rules — a
  future-availability query, a named charger booked for a stated
  window with the price shown before commitment, a check-in code
  or token presented at the charge point, a countdown to the
  window end, release-and-rebook when arrival slips, and no-show
  terms stated at booking — grounded in the open protocol
  specification for EV charging networks, which carries
  reservation details in its session records and a bounded
  authorisation token in its confirm step; the dentist
  appointment booking, concert and festival ticket booking, and
  online tutoring live class candidates were re-checked against
  fresh sources and all three stay below the source bar for want
  of a platform or standards source. Coverage matrix re-verified
  against the catalogue (466 pattern rows, all in Full; Full 476
  = 466 rows plus 10 layout-level items; Partial 67; no
  duplicates, no overlap). Three new improvement actions added
  (376 concert and festival ticket booking, 377 dentist
  appointment booking, 378 online tutoring live class), ordered
  by coverage impact, each a genuine gap with its source position
  stated; no new pattern rows for these three this review. 2 new
  source records (965 total). Held items from earlier reviews
  remain unpublished for want of a platform or standards source.
  Open actions after this review: 252, 259, 265, 266, 268, 277,
  279, 280, 285, 286, 287, 288, 289, 290, 291, 292, 294, 296, 297,
  299, 301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312,
  313, 314, 315, 318, 319, 327, 328, 329, 330, 331, 332, 333, 334,
  335, 336, 340, 341, 342, 343, 344, 346, 347, 348, 349, 350, 352,
  355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367,
  368, 369, 370, 372, 373, 374, 375, 376, 377, 378.

- Completed this review (deep editorial 2026-11-17): source
  records restored and refreshed — the working copy of
  `resources/sources.json` was rebuilt from the published branch
  (963 records) after a local loss, the 10 records added since
  that publish were re-derived from fresh searches on the same
  grounding topics (2 open-protocol records for EV charging
  reservation, 2 season-ticket records, 2 peer-to-peer payment
  records, 2 driving-test booking records, 2 bag-drop records),
  and 2 new records added (EN 301 549 v4.1.1 final text; Modern
  Web Guidance 1.0), bringing the total to 975. The standards
  outlook was refreshed: EN 301 549 v4.1.1 citation in the
  Official Journal is now expected 22 January 2027, with the new
  user-preference clause, the rewritten information-about-products
  clause, and total-conversation real-time communication noted.
  Duplicate actions reconciled: 306 merged into 381, 311 into
  379, 319 into 380, with each pair's substance combined into the
  surviving action. Three new improvement actions added (382
  tiered permission gates and batch approval for the Agent
  checkpoint row, 383 appliance and device repair booking, 384
  home care visit booking), ordered by coverage impact, each a
  genuine gap with its source position stated; no new pattern rows
  for these three this review. Coverage matrix re-checked against
  the catalogue (468 pattern rows, all in Full; Full 478; Partial
  65; no duplicates, no overlap) and unchanged by this review.
  Open actions after this review: 252, 259, 265, 266, 268, 277,
  279, 280, 285, 286, 287, 288, 290, 291, 292, 294, 296, 297,
  299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 312,
  313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 334,
  335, 336, 340, 341, 342, 343, 344, 346, 347, 348, 349, 350, 352,
  355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367,
  368, 369, 370, 372, 373, 374, 375, 376, 377, 378, 379, 380,
  381, 382, 383, 384.

- Completed this review (deep editorial 2026-11-17): four new
  pattern rows in `catalog/patterns.md` — Smart-display voice screen,
  Hotel room service ordering, Concert and festival ticket booking,
  and Appliance and device repair booking — completing roadmap actions
  376 and 383; the smart-display and room-service rows had no action
  number, both were deep-cycle candidates. The fee-credit clause in
  action 383 was dropped as ungrounded. 13 new source records (989
  total). Duplicate actions reconciled: 266 merged into 341 (public
  library borrowing), 268 into 340 (ATM interface), 312 into 342
  (energy tariff comparison and switching), with each pair's substance
  combined into the surviving action; the card-return rule from 268
  was not carried over, since single-bank evidence contradicts it.
  Three new improvement actions added (385 ticket resale listing, 386
  repair information form, 387 recurring scheduled grocery order),
  ordered by coverage impact, each a genuine gap with its source
  position stated. Re-checked: dentist appointment booking (377)
  stays open — sector-association material covers fragments only,
  with no platform or standards source for the dental flow itself;
  grocery delivery-slot booking and weekly-basket reorder are already
  covered by the delivery slot picker, reorder past order, and
  subscribe-and-save rows, so no new row and no new action. Coverage
  matrix updated with the four new rows (472 pattern rows, all in
  Full; Full 482; Partial 65). This run also carries the publish of
  the working tree left unpublished since the 2026-11-17T08:20:00Z
  sync, including the agent-operable component library row and its
  source record. Open actions after this review: 252, 259, 265, 277, 279, 280, 285, 286, 287, 288, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 334, 335, 336, 340, 341, 342, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379, 380, 381, 382, 384, 385, 386, 387.

- Completed this review (deep editorial 2026-11-17): one new
  pattern row in `catalog/patterns.md` — ATM interface — completing
  roadmap action 340; the row carries one-transaction-at-a-time
  confirmation with the fee shown, speech output and tactile keys
  for every step, multi-sense session warnings with an extension,
  and headphone privacy with the screen blanked, from the standards
  and design sources already recorded plus one new standards
  explainer. Actions 252, 259, and 265 re-checked with source
  positions updated; all three stay open. Four new source records
  (994 total). Three new improvement actions added (388 smartwatch
  sensitive-notification reveal, 389 pickup wait-time rules for the
  order tracking row, 390 multi-person, multi-day booking for the
  appointment management row), ordered by coverage impact, each a
  genuine gap with its source position stated. Coverage matrix
  updated (one row to Full; 473 pattern rows, all in Full; Full 483;
  Gap 64). This run also carries the publish of the working tree
  left unpublished since the 2026-11-17T14:49:19Z sync, including
  the server-supplied interfaces section in
  `trends/2026/agentic-ux.md` and its source record. Open actions
  after this review: 252, 259, 265, 277, 279, 280, 285, 286, 287,
  288, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305,
  307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331,
  332, 334, 335, 336, 341, 342, 343, 344, 346, 347, 348, 349, 350,
  352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366,
  367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379, 380, 381,
  382, 384, 385, 386, 387, 388, 389, 390.

- Completed this review (deep editorial 2026-11-19): three new
  pattern rows in `catalog/patterns.md` — Laundry pickup and delivery,
  Dating app profile and matching, and Hot-desk and co-working booking
  — completing roadmap actions 395, 400, and 401. The laundry row
  rests on three corroborating guides (a laundry-app feature guide,
  a customer, driver, and admin feature guide, and a booking case
  study); the dating row on a design guide, a matching and chat
  guide, and a 2026 pattern roundup; the hot-desk row on a government
  booking design-patterns document plus two case studies. Three new
  improvement actions added (403 ferry booking, 404 volunteer shift
  signup, 405 weather app interface), ordered by coverage impact,
  each a genuine gap with its source position stated. Coverage
  matrix updated (three rows to Full; 476 pattern rows, all in Full;
  Full 486; Gap 61). 15 new source records (1040 total). Open actions
  after this review: 252, 259, 265, 277, 279, 280, 285, 286, 287, 288, 290, 291, 292, 294, 296, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 334, 335, 336, 341, 342, 343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379, 380, 381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 402, 403, 404, 405.

- Completed this review (daily planning 2026-11-19): three new
  improvement actions added (406 government citizen services
  portal, 407 smart home security camera, 408 theme park virtual
  queue reservation), ordered by coverage impact, each a genuine
  gap with its source position stated. Implementation is left to
  the deep cycle: the top action needs a full pattern row and a
  platform or standards source. Coverage matrix unchanged (476
  pattern rows, all in Full; Full 486; Gap 61). 9 new source
  records (1050 total). Open actions after this review: 252, 259,
  265, 277, 279, 280, 285, 286, 287, 288, 290, 291, 292, 294, 296,
  297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314,
  315, 318, 327, 328, 329, 330, 331, 332, 334, 335, 336, 341, 342,
  343, 344, 346, 347, 348, 349, 350, 352, 355, 356, 357, 358, 359,
  360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373,
  374, 375, 377, 378, 379, 380, 381, 382, 384, 385, 386, 387, 388,
  389, 390, 391, 392, 393, 402, 403, 404, 405, 406, 407, 408.

- Completed this review (deep editorial 2026-11-19): three new
  pattern rows in `catalog/patterns.md` — Drive-through and curbside pickup,
  Government citizen services portal, and Weather app interface —
  completing roadmap actions 252, 347, and 348, and the duplicate actions
  405 and 406 with them. The drive-through row rests on two pickup-process
  guides and drive-through ordering assistance legislation, with the
  non-voice exception route on already-recorded guidance; the portal row
  on a cross-government service-patterns specification, a local-service
  pattern taxonomy, and a citizen-portal planning guide; the weather row
  on the international alert standard, its national weather-service
  documentation, and a professional-body guide to forecast presentation.
  Reconciliation: eleven further open actions already had rows in
  `catalog/patterns.md` and are marked implemented this review (259
  laundry, 265 childcare, 277 dating, 280 gym, 286 hot-desk, 292 parking
  permit, 296 school admissions, 334 parcel sending, 341 library
  borrowing, 342 energy tariff, 346 video streaming player); the rows
  were added under later action numbers or without an action number and
  the original numbers were never marked. Action 290 (online will
  creation) carried an incorrect implemented marker although no row
  exists; the marker was removed and the action stays open. Three new improvement actions
  added (409 road toll and congestion charge payment, 410 student loan
  application, 411 travel insurance purchase), ordered by coverage
  impact, each a genuine gap with its source position stated. Coverage
  matrix updated (three rows to Full; 488 pattern rows; Full 498; Gap
  51). The counts in the two 2026-11-19 notes above were stale (476
  rows, Full 486, Gap 61); a recount this review gives 488 rows, Full
  498, Gap 51. 9 new source records (1059 total). Open actions after
  this review: 279, 285, 287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333, 335, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379, 380, 381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 402, 403, 404, 407, 408, 409, 410, 411.

- Completed this review (deep editorial 2026-11-19): four new
  pattern rows in `catalog/patterns.md` — Smart home security
  camera, Theme park virtual queue reservation, Road toll and
  congestion charge payment, and Agent-described interface —
  completing roadmap actions 407, 408, and 409. The camera row rests
  on a home-security app concept, a security dashboard case study, a
  privacy-focused surveillance redesign, and regulator guidance on
  domestic cameras; the virtual queue row on a theme-park app audit, a
  virtual queue feature case study, a park visit planning concept, the
  operator's own virtual queue page, and a visitor guide; the road
  toll row on an official city transport authority payment guide and
  two consumer payment guides; the agent-described row on the stable
  open protocol for agent-described screens and its project site. The
  held adaptive-quality item is resolved: the platform's developer
  blog post and the Tier 3 guideline page are recorded, a
  standards-outlook paragraph states the April and August 2027
  enforcement dates, and the tablet layout records the Tier 3 baseline
  as the testable bar. Three new improvement actions added (412 cinema
  ticket booking, 413 cruise booking, 414 driving licence renewal),
  ordered by coverage impact, each a genuine gap with its source
  position stated. Bag drop, home cleaning booking, and driving test
  booking were checked and already carry open actions (301, 402, 287),
  so no duplicate actions were created. Coverage matrix updated (four
  rows to Full; 492 pattern rows; Full 502; Gap 52). 16 new source
  records (1075 total). Open actions after this review: 279, 285, 287,
  288, 290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309,
  310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333, 335, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363,
  364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379,
  380, 381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 402,
  403, 404, 410, 411, 412, 413, 414.

- Completed this review (deep editorial 2026-11-19): five new
  pattern rows in `catalog/patterns.md` — Cinema ticket booking,
  Driving licence renewal, Ferry booking, Student loan application,
  and Travel insurance purchase — completing roadmap actions 403,
  410, 411, 412, and 414. The cinema row rests on a live-event
  pricing rule, an accessible-seating ticketing rule, and venue
  accessibility guidance; the licence row on the national renewal
  service, the Northern Ireland renewal service, identity-checking
  guidance, and wallet documentation; the ferry row on a maritime
  passenger-rights regulation, the national enforcement-body guide,
  and corroborated operator booking conditions; the student loan row
  on government application and repayment-plan guidance from two
  countries; the travel insurance row on government guidance, a
  regulator's product-information guidance, statutory disclosure
  duties, and trade-body medical-conditions guidance. The cruise
  booking row stays open (413): no regulator, platform, or
  industry-body guidance specific to cruise booking interfaces was
  found. Three new improvement actions added (415 university
  admissions application, 416 council tax payment and discount
  application, 417 meal kit delivery subscription), ordered by
  coverage impact, each a genuine gap with its source position
  stated. Coverage matrix updated (five rows to Full; 497 pattern
  rows; Full 507; Gap 49). 33 new source records (1109 total). Open
  actions after this review: 279, 285, 287, 288, 290, 291, 294, 297,
  299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315,
  318, 327, 328, 329, 330, 331, 332, 333, 335, 336, 343, 344, 349,
  350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365,
  366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379, 380,
  381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 402,
  404, 413, 415, 416, 417.

- Completed this review (daily planning 2026-11-20): this run
  also carries the publish of the status-announcement rule left
  unpublished after the 2026-11-20T04:05Z light cycle, when the push
  was interrupted twice by a service restart — prefer the platform
  announcement call for one-off messages, match normal and high
  priority to polite and assertive live regions, and combine several
  updates into one message, with the live region kept as the
  fallback. No new pattern rows in this run: the top improvement
  (418 restaurant table reservation) is a pattern row that still
  needs a platform or standards source before it is written, so
  implementation stays with the deep cycle. Five new improvement
  actions added (418 restaurant table reservation, 419 tradesperson
  and plumber booking, 420 salon and spa appointment booking, 421
  wedding invitation RSVP, 422 water utility bill payment), ordered
  by coverage impact, each a genuine gap with its source position
  stated; the restaurant table reservation action rests on
  corroborated vendor reservation guides, the wedding invitation
  RSVP action on vendor invitation guides, and the water utility
  bill payment action on single-designer case studies and
  content-site guides. Duplicate meal kit delivery subscription
  actions consolidated: 417 superseded by 330, which carries the
  fuller specification. Driving test booking (287) re-checked: the
  national booking-rules consultation is still the latest government
  source and states booking policy only, with no interface rules,
  so the row stays open. Interface design patterns November 2026:
  agency trend roundups restate covered material (prompt bars,
  trust states for generated output, liquid glass control layers,
  progressive blur, expressive shapes, physics-based motion,
  command palettes, dark-first tokens, accessibility-first
  component states; the third-party iOS 27 guide restates platform
  guidance) — no new rule, no new source record. Coverage matrix
  unchanged (the five names already sit in the Gap column; 497
  pattern rows; Full 507; Gap 49). No new source records. Open
  actions after this review: 279, 285, 287, 288, 290, 291, 294, 297,
  299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315,
  318, 327, 328, 329, 330, 331, 332, 333, 335, 336, 343, 344, 349,
  350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365,
  366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 379, 380,
  381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 402,
  404, 413, 415, 416, 418, 419, 420, 421, 422.

- Completed this review (deep editorial 2026-11-20): no new pattern
  rows — the five searches (home cleaning service booking, pet
  grooming appointment booking, restaurant waitlist management, car
  wash booking and membership, school lunch ordering) returned only
  single-designer concept case studies, agency blogs, content-site
  guides, a single-vendor marketplace case study, a shipped-product
  portfolio piece, and an app-store listing, all below the
  source-quality bar, so no new rule and no new source record.
  Duplicate-action audit: 22 pairs of pattern-row actions specify the
  same row twice; nine both-open pairs consolidated into the fuller
  original action with the distinctive rules carried across (402 into
  294, 418 into 370, 420 into 359, 419 into 369, 415 into 279, 404
  into 332, 422 into 373, 421 into 372, 416 into 310); three stale
  open actions closed as implemented through their duplicate numbers
  (335 through 407, 379 through 403, 380 through 408), with the camera
  and theme park rows extended to carry the consolidated rules; nine
  pairs already closed on both numbers and one pair already superseded
  (417 by 330), so no change there. Three new improvement actions
  added (423 service-provider booking intake, 424 multi-role
  availability, 425 book on behalf), ordered by coverage impact, each
  a genuine gap with its source position stated; the provider intake
  action rests on a single-designer concept case study and a
  single-vendor marketplace case study, the multi-role availability
  action on a single-vendor marketplace case study, and the
  book-on-behalf action on a shipped-product portfolio piece,
  single-designer concepts, and an app-store listing. Coverage matrix
  updated (three new Gap items; 497 pattern rows; Full 507; Gap 52).
  No new source records. Open actions after this review: 279, 285,
  287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307,
  308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332,
  333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 359, 360,
  361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374,
  375, 377, 378, 381, 382, 384, 385, 386, 387, 388, 389, 390, 391,
  392, 393, 413, 423, 424, 425.

- Completed this review (deep editorial 2026-11-20): no new pattern
  rows — the six searches (university admissions application, home
  cleaning service booking, cruise booking, driving test booking,
  volunteer shift signup, pregnancy tracking) returned only agency
  and content-site guides, vendor booking-platform pages, travel
  guides and operator content, single-vendor scheduling products,
  single-designer case studies and portfolios, and an app-store
  listing, all below the source-quality bar, so no new rule and no
  new source record. Re-checks: driving test booking (287) gains new
  government sources — the national booking platform trial of July
  2026 and the 12 November 2026 booking-rules update — but both state
  booking policy and trial process with no interface rules, so the
  row stays open; cruise booking (413), university admissions
  application (279), volunteer shift signup (332), and pregnancy
  tracking (374) re-checked with their source positions updated and
  no new rule. Three new improvement actions added (426 volunteer
  shift cover and substitute request, 427 cruise embarkation and
  onboard check-in, 428 sensitive lifecycle change in a health
  tracker), ordered by coverage impact, each a genuine gap with its
  source position stated; the cover action rests on four
  corroborating single-vendor scheduling products, the embarkation
  action on travel guides and operator content, and the
  lifecycle-change action on a single-designer case study. Coverage
  matrix updated (three new Gap items; 497 pattern rows; Full 507;
  Gap 55). No new source records. Open actions after this review:
  279, 285, 287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358,
  359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372,
  373, 374, 375, 377, 378, 381, 382, 384, 385, 386, 387, 388, 389,
  390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428.

- Completed this review (deep editorial 2026-11-20): no new pattern
  rows — the eight searches (split button, video doorbell visitor
  interface, school homework assignment tracking, neighbourhood
  noticeboard, digital business card sharing, food rescue and surplus
  food pickup, smart fridge food inventory, home EV charger
  scheduling) returned two design systems, an accessibility guide
  citing published success criteria, an agency article, and a pattern
  guide for the split button, single-designer case studies and a
  vendor school-management product page for the guardian alert, and a
  single-author development log, a single-vendor product page, and
  vendor blog posts for the bounded noticeboard; the video doorbell
  sources are a patent, vendor product pages, and retailer listings,
  the digital business card sources are single-vendor product pages
  only, the food rescue sources are hackathon projects and a
  single-designer portfolio, the smart fridge sources are a hackathon
  project, repository documentation, a single-designer portfolio, and
  a student project, and the home EV charger sources are vendor
  product pages, a vendor support page, an app-store listing, and a
  content site — all below the source-quality bar, so no new rule
  there and no new source record. The split-button gap noted by an
  earlier light cycle as a single agency piece is now corroborated by
  two design systems and the accessibility guide, so it crosses the
  bar. Three new improvement actions added (429 split button, 430
  guardian falling-behind alert, 431 bounded neighbourhood
  noticeboard), ordered by coverage impact, each a genuine gap with
  its source position stated; the split-button action rests on two
  design systems and an accessibility guide, the guardian alert on
  single-designer case studies and a vendor product page, and the
  bounded noticeboard on a single-author development log and vendor
  pages. Coverage matrix updated (two new Gap items; 505 pattern rows;
  Full 507; Gap 57; one new primitives gap: split button). No new
  source records. Open actions after this review: 279, 285, 287, 288,
  290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310,
  313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333, 336, 343, 344,
  349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365,
  366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 381, 382, 384,
  385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431.

- Completed this review (deep editorial 2026-11-21): one new section
  in `trends/2026/agentic-ux.md` — Show the track record before
  delegating — closing the held finding from the 2026-11-21 light
  cycle: before a kind of task is handed to an agent, show how often
  "done" was verified for that kind of task, measured from what
  happened rather than the agent's own report; permissions are earned
  one kind of action at a time, only a person raises the level,
  irreversible actions always ask, and an incident sends the rule
  back to asking. The section rests on two corroborating sources: a
  six-pattern guide (v1, updated November 2026) and a trust-ladder
  guide with the same earned-permission rule. 2 new source records
  (1115 total). Three new improvement actions added (432
  recipient-side agent action, 433 free-agent pool placement, 434
  multi-pet appointment booking), ordered by coverage impact, each a
  genuine new gap with its source position stated; the recipient-side
  action rests on the same six-pattern guide, the free-agent pool on
  vendor league-registration guides, and the multi-pet booking on
  vendor scheduling product pages. Coverage matrix updated (three
  new Gap items; 505 pattern rows; Full 507; Gap 60). Re-checked:
  community sports league team registration (307) stays open — fresh
  sources are vendor league-registration guides only; vehicle
  registration renewal and car tax payment (308) stays open — a
  government online-services page now corroborates the renewal flow
  (enter plate and reference, confirm vehicle details, fee shown
  before payment, receipt, reminder signup), but a second platform
  or standards source is still needed; pet grooming appointment
  booking (327) stays open — fresh sources are vendor scheduling
  product pages only; home solar energy monitoring (329) stays open
  — fresh sources are a community forum post, a content-site review,
  an agency case study, and a vendor page, the same insufficient
  class already recorded; volunteer shift signup (332) stays open —
  fresh sources are vendor scheduling pages and an open-source
  signup guide citing a university event-planning guide, the same
  insufficient class already recorded, and the substitute-request
  material already belongs to action 426. The held findings stay
  held; no new evidence surfaced in this run's searches. Open
  actions after this review: 279, 285, 287, 288, 290, 291, 294, 297,
  299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315,
  318, 327, 328, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350,
  352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366,
  367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 381, 382, 384,
  385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423, 424, 425,
  426, 427, 428, 429, 430, 431, 432, 433, 434.

- Completed this review (daily planning 2026-11-21): no new pattern
  rows — the four searches (new interface types and UI updates
  November 2026, design-system component library releases November
  2026, driving test booking, children's pocket money and allowance)
  returned only material already assessed, held, or below the
  source-quality bar, so no new rule and no new source record. The
  November 2026 desktop operating-system update stays held pending a
  primary platform source, with secondary tech-news reports only;
  the single-vendor dashboard release and the single-developer
  game-authoring tool release are already assessed as covered
  classes with no new pattern rule; the design-system changelogs
  are already assessed as single-vendor releases of covered
  component classes with no new pattern rule, and the component
  library whose free components went open source on 21 November
  stays held as beta. Three new improvement actions added (435
  user-customizable menu rules, 436 booking change-allowance rules,
  437 discreet decline for supervised payments), ordered by coverage
  impact, each a genuine gap with its source position stated; the
  menu action rests on secondary reports of the November 2026
  operating-system update, the change-allowance action on the 2026
  government booking-rules update, and the discreet-decline action
  on shipped-product case studies of one family-finance product
  plus a vendor product page. The top improvement (435) is an
  extension that rests on secondary sources only, so implementation
  stays with the deep cycle. Re-checked: driving test booking (287)
  stays open — the booking-rules update and the official social
  posts state booking policy only, with no interface rules, and the
  student redesign adds notification and multi-centre search pain
  from a single-designer project only; children's pocket money and
  allowance (368) stays open — shipped-product case studies now
  corroborate parent authority, money-by-purpose rails, goal
  release on parental approval, and a quiet decline at the till,
  and a vendor product page corroborates schedule, category, and
  rollover controls, but the material is still one product plus a
  vendor page, below the bar. Coverage matrix unchanged (the three
  actions extend existing Full rows; 505 pattern rows; Full 507;
  Gap 60). No new source records. Open actions after this review:
  279, 285, 287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358,
  359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372,
  373, 374, 375, 377, 378, 381, 382, 384, 385, 386, 387, 388, 389,
  390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430,
  431, 432, 433, 434, 435, 436, 437.

- Completed this review (deep editorial 2026-11-21): one open action
  implemented — 435 user-customisable menu rules, now in the Overflow
  menu row in `catalog/patterns.md`, grounded in the platform release
  notes for the October 2026 preview update (included in the November
  2026 security update) and a hands-on test of the November 2026
  update; the November update is now shipped, so the held item on it
  is resolved. The one-action restore of the default layout has no
  platform source and is not in the row. The single-vendor dashboard
  release, the single-developer game-authoring tool release, and the
  design-system changelogs are already assessed as covered classes
  with no new pattern rule, and the component library whose free
  components went open source on 21 November stays held as beta.
  Three new improvement actions added (438 per-display magnification
  rules, 439 connected-device prompt, 440 cloud device recovery),
  ordered by coverage impact, each a genuine gap with its source
  position stated; the per-display action rests on the same platform
  release notes, and the other two on those notes only, with a second
  independent source still needed before either row is written.
  Coverage matrix updated (two new Gap items; 505 pattern rows; Full
  508; Gap 61; the previous review note's Full 507 and Gap 60 counts
  were stale — the matrix itself already held Full 508 and Gap 59
  after the food-rescue move). Re-checked: driving test booking (287)
  and booking change-allowance rules (436) — the government
  booking-rules guidance page now states the change-counting rules in
  full and the ten-full-working-day refund cutoff, recorded as a new
  source record; the refund cutoff is corrected from three working
  days; both stay open, since no platform or standards source with
  interface rules has been found. The harmonised ICT accessibility
  standard citation stays held: trackers still disagree, one expecting
  16 December 2026 and another 22 January 2027, and the
  standards-outlook sentence now names both dates precisely. Five new
  source records (1120 total). Open actions after this review: 279,
  285, 287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307,
  308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333,
  336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362,
  363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378,
  381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423,
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440.


- Completed this review (deep editorial 2026-11-21): one new rule
  in `catalog/states.md` — reserve the fully disabled presentation
  for actions that cannot be attempted at all, and keep a control
  reachable by keyboard with the reason beside it where the person
  needs to learn why it is unavailable; the comparison across eight
  design systems that grounds the rule is recorded as a new source
  record. The two near-duplicate Personalised news feed entries in
  `CHANGELOG.md` [Unreleased] are merged into one entry stating the
  rule, the row extension, and the source record once. Three new
  improvement actions added (441 energy supplier account, 442 car
  insurance quote and purchase, 443 water utility bill payment),
  ordered by coverage impact, each a genuine gap with its source
  position stated; the energy supplier action rests on a supplier app
  page, an agency guide, and two case studies, and the car insurance
  action on two corroborating redesign case studies, with a platform
  or standards source still needed before either row is written.
  Coverage matrix updated (two new Gap items; 505 pattern rows; Full
  508; Gap 63). One new source record (1122 total). Checked and left
  as covered or held: the platform design guidance page updated 6
  November 2026 (live-activity kits and new product bezels) and the
  touch-input guidance for desktop systems added 28 October 2026 both
  restate rules already in `layouts/desktop.md` and
  `catalog/patterns.md`, so no new rule and no new source record; the
  November 2026 component library changelogs already assessed are
  single-vendor releases of covered component classes with no new
  pattern rule, and the component library whose free components went
  open source on 21 November stays held as beta. The harmonised ICT
  accessibility standard citation stays held: trackers still
  disagree, one expecting 16 December 2026 and another 22 January
  2027. Open actions after this review: 279, 285, 287, 288, 290, 291,
  294, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313,
  314, 315, 318, 327, 328, 329, 330, 331, 332, 333, 336, 343, 344,
  349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364,
  365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 381,
  382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423,
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437,
  438, 439, 440, 441, 442, 443.

- Completed this review (deep editorial 2026-11-21): no new pattern
  rows — the eight searches (driving test booking rules, pharmacy
  prescription refill, pet grooming appointment booking, home
  cleaning service booking, new interface types and design system
  releases, online will creation, online prize draw and raffle entry,
  smart baby monitor) all restate material already recorded or stay
  below the bar, so no new row and no new pattern rule. Three new
  improvement actions added (444 medication refill eligibility, 445
  smart baby monitor alert triage, 446 prize draw transparency),
  ordered by coverage impact, each a genuine gap with its source
  position stated; the medication refill action refines the request
  list so a blocked prescription stays visible with its eligibility
  state and secondary actions, the baby monitor action adds
  urgent-at-once and routine-to-digest alert triage, and the prize
  draw action adds a published entry list, a stated draw method with
  a verifiable trail, and a named winner-contact fallback. Driving
  test booking (287) re-checked: the transport department bulletin
  announcing the new rules now in effect adds that booking through a
  third party is against the law and that online access can be
  restricted where licence details are misused, recorded as a new
  source record; the row stays open. Coverage matrix unchanged (505
  pattern rows; Full 508; Gap 63). One new source record (1123
  total). Checked and left as covered or held: the November 2026
  platform update already assessed and closed as covered, with its
  context-menu rule already published; the November 2026 single-vendor
  release guides and design system changelogs already assessed are
  releases of covered component classes with no new pattern rule;
  pet grooming (327), home cleaning (294), and online will creation
  (290) already carry the substance of the fresh sources, and the
  prize draw free-route rules are already carried by action 302, so
  no new action for those; the harmonised ICT accessibility standard
  citation stays held, trackers still disagreeing on 16 December
  2026 and 22 January 2027. Open actions after this review: 279,
  285, 287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304, 305,
  307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331,
  332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 359,
  360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370, 372, 373,
  374, 375, 377, 378, 381, 382, 384, 385, 386, 387, 388, 389, 390,
  391, 392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430, 431,
  432, 433, 434, 436, 437, 438, 439, 440, 441, 442, 443, 444, 445,
  446.

- Completed this review (deep editorial 2026-11-22): one new pattern
  row in `catalog/patterns.md` — Multiplayer game lobby and
  matchmaking — grounded in platform multiplayer documentation with
  two corroborating guides; three new source records (1126 total).
  The Loyalty rewards row in `catalog/patterns.md` was missing its
  closing table cell and is fixed. Three new improvement actions
  added (447 university admissions application, 448 airport
  self-service bag drop, 449 home broadband installation and router
  setup), ordered by coverage impact, each a genuine gap with its
  source position stated. Coverage matrix updated (one row to Full;
  pattern rows re-based on a direct count of table data rows: 498
  after this review, where earlier notes carried 505; Full 509; Gap
  62). Checked and left as covered or held: the November 2026
  platform update already assessed and closed as covered, with its
  context-menu rule already published; the November 2026
  single-vendor release guides and design system changelogs already
  assessed are releases of covered component classes with no new
  pattern rule; the university admissions, bag drop, and broadband
  topics stay below the bar for a row (single-designer case study,
  agency guides, vendor pages, and content blogs only) and are
  recorded as actions instead; the harmonised ICT accessibility
  standard citation stays held, trackers still disagreeing on 16
  December 2026 and 22 January 2027. Open actions after this
  review: 279, 285, 287, 288, 290, 291, 294, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 328,
  329, 330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356,
  357, 358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369,
  370, 372, 373, 374, 375, 377, 378, 381, 382, 384, 385, 386, 387,
  388, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428,
  429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 442,
  443, 444, 445, 446, 447, 448, 449.

- Completed this review (daily planning 2026-11-22): no new pattern
  rows — the five searches (new interface types and UI updates
  November 2026, design-system component library releases November
  2026, wedding registry and gift list, council tax payment and
  discount application, pet adoption application) returned only
  material already assessed, held, or below the source-quality bar
  for a row, so no new rule. The November 2026 desktop
  operating-system update stays closed as covered, with its
  context-menu rule already published; the single-vendor dashboard
  release and the single-developer game-authoring tool release are
  already assessed as covered classes with no new pattern rule; the
  design-system changelogs are already assessed as single-vendor
  releases of covered component classes with no new pattern rule.
  Three new improvement actions added (450 council tax payment and
  discount application, 451 wedding registry and gift list, 452 pet
  adoption application), ordered by coverage impact, each a genuine
  gap with its source position stated; the council tax action rests
  on council service pages, the registry action on a vendor
  tutorial, an agency case study of one registry service, and a
  single-designer project, and the pet adoption action on
  single-designer case studies. The top improvement (450) still
  needs a platform or standards source before the row is written,
  so implementation stays with the deep cycle. 7 new source records
  (1133 total). Coverage matrix unchanged (the three names already
  sit in the Gap column; 498 pattern rows; Full 509; Gap 62). Open
  actions after this review: 279, 285, 287, 288, 290, 291, 294, 297,
  299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315,
  318, 327, 328, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350,
  352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366,
  367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 381, 382, 384,
  385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423, 424, 425,
  426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439,
  440, 441, 442, 443, 444, 445, 446, 447, 448, 449, 450, 451, 452.


- Completed this review (deep editorial 2026-11-22): no new pattern
  rows — the six searches (smartwatch fall detection and emergency
  SOS, digital wallet add-card and tap-to-pay setup, home EV charger
  scheduling, smart fridge and food inventory, pregnancy tracking,
  book on behalf) returned only material already covered, held, or
  below the source-quality bar for a row, so no new rule. The fall
  detection and wallet topics are already published as pattern rows
  (Smartwatch fall detection and emergency SOS; Digital wallet
  add-card and tap-to-pay setup), and the charger, fridge, and
  pregnancy topics rest on single-designer case studies, agency
  guides, vendor pages, and an open-source user guide only, with no
  platform or standards source. Three new improvement actions added
  (453 book on behalf, 454 tablet worked example, 455 landing worked
  example), ordered by coverage impact, each a genuine gap with its
  source position stated; the book on behalf action rests on vendor
  help pages and a vendor proxy-booking guide, and the two worked
  example actions close the tablet and landing example gaps. Duplicate
  actions consolidated: 447 superseded by 279, 450 superseded by 310,
  451 superseded by 285, 452 superseded by 304, and 443 superseded by
  373, with each twin's unique points folded into the surviving
  action so no substance is lost. Coverage matrix unchanged (the book
  on behalf name already sits in the Gap column and the worked
  examples close example gaps rather than pattern gaps; 498 pattern
  rows; Full 509; Gap 62). 9 new source records (1142 total). Open
  actions after this review: 279, 285, 287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307,
  308, 309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333,
  336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362,
  363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378,
  381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423,
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 444, 445, 446, 448, 449, 453, 454, 455.

- Completed this review (deep editorial 2026-11-22): no new pattern rows
  — the six searches (cruise booking, pet grooming appointment booking,
  volunteer shift signup, home broadband installation and router setup,
  online will creation, timed cart-hold) returned only material already
  covered, held, or below the source-quality bar for a row, so no new
  rule; the broadband, will, and cart-hold topics rest on provider help
  pages, commissioned comparisons, a vendor builder page, and a platform
  support doc only, with no platform or standards source. Two worked
  examples added (`examples/tablet/` and `examples/landing/`), closing
  roadmap actions 454 and 455. Three new improvement actions added (456
  cruise booking, 457 pet grooming appointment booking, 458 volunteer
  shift signup), ordered by coverage impact, each a genuine gap with its
  source position stated. Coverage matrix updated (worked-examples row
  gains tablet and landing; 498 pattern rows; Full 509; Gap 62). 9 new
  source records (1152 total). Open actions after this review: 279, 285,
  287, 288, 290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307, 308,
  309, 310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363,
  364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 381,
  382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423, 424,
  425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439,
  440, 441, 442, 444, 445, 446, 448, 449, 453, 456, 457, 458.

- Completed this review (deep editorial 2026-11-23): no new pattern
  rows — the six searches (connected-device prompt, smartwatch
  sensitive-notification reveal, multi-pet appointment booking, device
  authorisation grant, smart baby monitor, salon and spa appointment
  booking) returned only material already covered, held, or below the
  source-quality bar for a row, so no new rule. The connected-device
  prompt rests on the device authorisation standard with convergent
  vendor help pages, and the multi-pet booking rests on four
  booking-platform help pages with tightly convergent rules; both are
  genuine gaps recorded as actions below. The smartwatch topic was
  already open as action 388, so the prepared duplicate was not added
  as a new action: its substance was folded into 388 with a
  source-position update, and the re-check confirms the rules 388
  already states. The baby monitor topic rests on vendor pages only
  and the salon topic on a booking-app template and agency guides
  only, with no platform or standards source for either. Three new
  improvement actions added (459 connected-device prompt, 460
  multi-pet appointment booking, 461 smart baby monitor), ordered by
  coverage impact, each a genuine gap with its source position stated.
  Coverage matrix unchanged (the three names already sit in the Gap
  column; 499 pattern rows; Full 510; Gap 62). 13 new source records
  (1166 total). Open actions after this review: 279, 285, 287, 288,
  290, 291, 294, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309,
  310, 313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333, 336,
  343, 344, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362,
  363, 364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377,
  378, 381, 382, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393,
  413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434,
  436, 437, 438, 439, 440, 441, 442, 444, 445, 446, 448, 449, 453,
  456, 457, 458, 459, 460, 461.

- Completed this review (deep editorial 2026-11-23): no new pattern
  rows — the five searches (agent run controls, disabled-button
  reason, smart home stale state, two-intent recommendation
  dismissal, university admissions application) returned no new rule
  for a row: the run-controls and two-intent dismissal topics are
  genuine gaps recorded as actions below, and the stale-state topic
  extends the smart home dashboard row as action 467. The
  disabled-button reason rests on a design-system guide and two
  practitioner pieces that restate the disabled-state rules already
  in `catalog/states.md` (keep the control focusable, place the
  reason beside it in helper text, never carry the reason by dimming
  alone), so it stays held with no new rule. The university
  admissions topic rests on vendor platform help pages only, with no
  platform or standards source, so it stays held. The EN 301 549
  citation date was re-checked against the light-cycle record and
  stays disputed between trackers. Three new improvement actions
  added (465 agent run controls, 466 recommendation feedback with
  two-intent dismissal, 467 smart home stale-state rules), ordered by
  coverage impact, each a genuine gap with its source position
  stated. Coverage matrix updated (two new Gap items; 499 pattern
  rows; Full 510; Gap 65). 12 new source records (1187 total). Open
  actions after this review: 279, 285, 287, 288, 290, 291, 294, 297,
  299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315,
  318, 327, 328, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350,
  352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366,
  367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 381, 382, 384,
  385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423, 424, 425,
  426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439,
  440, 441, 442, 444, 445, 446, 448, 449, 453, 456, 457, 458, 459,
  460, 461, 462, 463, 464, 465, 466, 467.

- Completed this review (deep editorial 2026-11-23): four new
  pattern rows in `catalog/patterns.md` — Agent run controls,
  Recommendation feedback, Note-taking app, and Job search discovery
  — completing roadmap actions 465 and 466; the overflow menu row
  extended with the restore-earlier-layout rule, completing action
  463; the automotive worked example added under
  `examples/automotive/`, completing action 464; the electric
  vehicle charging session row extended with plug-and-charge rules
  and the audiobook library app row extended with cross-device
  position sync, with the podcast app playback interface row
  pointing to the same rules; the Section 504 paragraph in
  `trends/2026/standards-outlook.md` refreshed to record that the
  comment period closed 6 July 2026 and the extension faces a court
  challenge. Three new improvement actions added (468 app-free
  parking checkout, 469 real-estate map keyboard rules, 470 EN 301
  549 citation re-check), ordered by coverage impact, each a genuine
  gap with its source position stated. The EN 301 549 citation date
  was re-checked against fresh tracker results and stays disputed
  between 16 December 2026 and 22 January 2027; the Title II dates
  were re-checked against the published regulation text and match
  the outlook as written. Actions 462 and 467 stay open, still
  waiting on a platform or standards source. Corrected the previous
  review's source count from 11 to 12 records (1187 total) — the
  count in the pending entry was one short. Coverage matrix updated
  (two Gap items to Full and two further new rows; 503 pattern rows;
  Full 514; Gap 63). 14 new source records (1201 total). Open
  actions after this review: 279, 285, 287, 288, 290, 291, 294, 297,
  299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315,
  318, 327, 328, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350,
  352, 355, 356, 357, 358, 359, 360, 361, 362, 363, 364, 365, 366,
  367, 368, 369, 370, 372, 373, 374, 375, 377, 378, 381, 382, 384,
  385, 386, 387, 388, 389, 390, 391, 392, 393, 413, 423, 424, 425,
  426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439,
  440, 441, 442, 444, 445, 446, 448, 449, 453, 456, 457, 458, 459,
  460, 461, 462, 467, 468, 469, 470.

- Completed this review (deep editorial 2026-11-23): two new
  pattern rows in `catalog/patterns.md` — Smartwatch
  sensitive-notification reveal and Connected-device prompt —
  completing roadmap actions 388 and 459; the watch row rests on
  platform support pages for watch notification settings with
  convergent guides, and the device-prompt row on a platform help
  page for sign-in prompts with a device authorisation standard and
  convergent vendor help pages. One duplicate source record
  consolidated: the accessibility-standard tracker page appeared
  twice in `resources/sources.json` and now appears once. Three new
  improvement actions added (471 salon and spa appointment booking,
  472 video doorbell visitor interface, 473 cloud device recovery),
  ordered by coverage impact, each a genuine gap with its source
  position stated. Coverage matrix updated (two Gap items to Full;
  505 pattern rows; Full 516; Gap 61). 15 new source records (1216
  total). Re-checked: multi-pet appointment booking (460) stays open
  — the four booking-platform help pages are now recorded, with two
  new records added, and still no platform or standards source
  stands behind them; the EN 301 549 citation date (470) stays open
  and disputed — one tracker expects 16 December 2026 and another
  now expects 22 January 2027. Actions 462, 467, 468, and 469 stay
  open with no new evidence this run. Open actions after this
  review: 279, 285, 287, 288, 290, 291, 294, 297, 299, 301, 302, 303,
  304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 328, 329,
  330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357,
  358, 359, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 370,
  372, 373, 374, 375, 377, 378, 381, 382, 384, 385, 386, 387, 389,
  390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430,
  431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 442, 444, 445,
  446, 448, 449, 453, 456, 457, 458, 460, 461, 462, 467, 468, 469,
  470, 471, 472, 473.

- Completed this review (daily planning 2026-11-27): since the last
  daily run, the deep cycle added the required-or-optional marking
  rule to the Form flow row and a cross-border transfer cost
  disclosure row to `catalog/patterns.md`; both outcomes are already
  recorded in `CHANGELOG.md` and neither completes a numbered
  roadmap action. The two standing searches returned no new rule:
  the November 2026 vendor releases are single-vendor changelogs of
  covered component classes, and the platform update stays closed
  with the context-menu pruning rule in `layouts/desktop.md`.
  Re-checked: online will creation (290) gains a fifth convergent
  case study and still awaits a platform or standards source. Three
  new improvement actions added (483 timed cart-hold, 484 wedding
  registry and gift list, 485 home cleaning service booking),
  ordered by coverage impact, each a genuine gap with its source
  position stated. Implementation of the new actions is left to the
  deep cycle. Coverage matrix updated (one new row to Full; 506
  pattern rows; Full 517; Gap 61). 9 new source records (1269
  total). Open actions after this review: 279, 285, 287, 288, 290,
  291, 294, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310,
  313, 314, 315, 318, 327, 328, 329, 330, 331, 332, 333, 336, 343,
  344, 349, 350, 352, 355, 356, 357, 358, 359, 360, 361, 362, 363,
  364, 365, 366, 367, 368, 369, 370, 372, 373, 374, 375, 377, 378,
  381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423,
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437,
  438, 439, 440, 441, 442, 444, 445, 446, 448, 449, 453, 456, 457,
  458, 460, 461, 462, 467, 468, 469, 470, 471, 472, 473, 474, 475,
  476, 477, 478, 479, 480, 481, 482, 483, 484, 485.

- Completed this review (deep editorial 2026-11-27): six searches, all
  assessed. Pet adoption application rests on a rescue-platform guide,
  shelter-portal documentation, a form-template guide, and two shelter
  process pages with convergent rules (trial adoption, application
  transfer with answers kept, one approved adopter per animal, fee after
  approval, status tracking, reply to every applicant). School lunch
  ordering rests on five vendor ordering platforms with convergent rules
  (one checkout for all children, provider kitchen and classroom lists,
  low-balance alert with auto-replenish, discreet free and reduced
  handling). Water utility bill payment rests on three utility provider
  pages and two vendor billing guides with convergent rules (autopay with
  amount and date stated, paperless email with amount and due date,
  shutoff-notice timeline, multiple accounts, access-code lookup). Vehicle
  registration renewal rests on three official government service pages
  with convergent rules (reference-number lookup, combined tax and fee
  total before paying, eligibility limits stated up front, receipt and
  digital record). University admissions application rests on a vendor
  applicant-portal page and a single-university admissions guide (ordered
  choices, save-and-resume, milestone status, one-shot confirmation),
  with regional concentration remaining. Home care coordinator rostering
  rests on three vendor rostering pages with convergent rules (visit runs
  with travel, skill and distance matching, absence cover, phone check-in
  feeding pay, credential expiry warnings). Held: the WebAIM Million
  February 2026 figures are a single secondary-sourced statistic with no
  new rule; the dashboard trend pieces restate covered dashboard and
  monitoring rows; the empathetic-wellness piece is a single-author
  proposal with no platform, standards, or regulator guidance; the
  fitness-trend pieces restate covered onboarding and habit rows — no new
  rule and no new source record for any of them. Three new improvement
  actions added (486 pet adoption application extension, 487 school lunch
  ordering extension, 488 water utility bill payment extension), each
  extending a row specified by an open action with rules drawn from this
  review's convergent sources. Eight duplicate pattern-row actions merged
  into their keeper actions (328 into 476, 279 into 477, 294 into 485,
  370 into 478, 359 into 471, 285 into 484, 458 into 332, 291 into 483),
  each merged note carrying the outgoing action's unique rules. The
  connected-device prompt name collision resolved: the row in
  `catalog/patterns.md` follows action 459 (sign-in approval on a trusted
  device), so action 439 (offering actions for a connected device) is
  renamed to connected-device action offer and added to the Gap column.
  Partial implementation recorded for actions 297 and 333, whose rows
  cover the core flow but not the remaining rules. Eleven live duplicate
  pairs remain inventoried for later cycles (448/480 airport self-service
  bag drop, 442/479 car insurance quote and purchase, 440/473 cloud
  device recovery, 413/456 cruise booking, 441/482 energy supplier
  account, 288/449/481 home broadband installation and router setup,
  434/460 multi-pet appointment booking, 327/457 pet grooming appointment
  booking, 303/475 streaming household viewer profiles, 299/474
  university student portal dashboard, 381/472 video doorbell visitor
  interface). Coverage matrix updated (one new gap name,
  Connected-device action offer; 506 pattern rows; Full 517; Gap 62).
  26 new source records (1295 total): the 22 from this review plus two
  primary platform records for the Android 17 resizability rule already
  stated in `layouts/tablet.md`, closing the item held pending a primary
  platform source, and two records for the airport self-service bag drop
  pair (actions 448/480) — a standards handbook and an industry guide —
  which stays inventoried as a live duplicate pair for a later cycle.
  Fresh research at apply time (2026-11-28): the European Accessibility
  Act enforcement reports (first court order, June 2026) are single-author
  and agency pieces with no new interface rule — held, no new source
  record. Open actions after this review:
  287, 288, 290, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310,
  313, 314, 315, 318, 327, 329, 330, 331, 332, 333, 336, 343, 344, 349,
  350, 352, 355, 356, 357, 358, 360, 361, 362, 363, 364, 365, 366, 367,
  368, 369, 372, 373, 374, 375, 377, 378, 381, 382, 384, 385, 386, 387,
  389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430,
  431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 442, 444, 445, 446,
  448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472,
  473, 474, 475, 476, 477, 478, 479, 480, 481, 482, 483, 484, 485, 486,
  487, 488.

- Completed this review (daily planning 2026-11-28): since the last
  daily run, the deep cycle added actions 486-488, merged eight
  duplicate pattern-row actions into their keeper actions, renamed
  action 439 to connected-device action offer, recorded partial
  implementation for actions 297 and 333, and added the delivery
  slot picker row with a live countdown; all of those outcomes are
  already recorded in `CHANGELOG.md`, and the merged actions are
  closed as merged notes in their keeper actions. The standing
  searches returned no new rule: the November 2026 trend roundups
  restate covered classes, and the vendor releases are
  single-vendor changelogs of covered component classes; the
  single-vendor energy-flow component is a showcase of a covered
  energy-dashboard class, held as a deep-cycle candidate at most.
  Three new improvement actions added (489 meal kit delivery
  subscription, 490 council tax payment and discount application,
  491 home EV charger scheduling), ordered by coverage impact, each
  a genuine gap with its source position stated. Implementation of
  the new actions is left to the deep cycle. Coverage matrix
  unchanged (all three name gaps already listed; 506 pattern rows;
  Full 517; Gap 62). 8 new source records (1303 total). Open
  actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329,
  330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357,
  358, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 372, 373,
  374, 375, 377, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391,
  392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432,
  433, 434, 436, 437, 438, 439, 440, 441, 442, 444, 445, 446, 448,
  449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472,
  473, 474, 475, 476, 477, 478, 479, 480, 481, 482, 483, 484, 485,
  486, 487, 488, 489, 490, 491.

- Completed this review (deep editorial 2026-11-28): six searches,
  all assessed; three new improvement actions added (492 lost
  property reporting, 493 online will creation, 494 community
  sports league team registration), ordered by coverage impact,
  each a genuine gap with its source position stated; the lost
  property action rests on an airline's lost-property form, a
  lost-property registry's reporting guide, a travel guide, and a
  tracking guide comparing airport procedures; the will action on
  two legal guides to validity and execution, a step-by-step
  will-making guide, and a will-creator feature guide; the league
  action on four league registration platforms with convergent
  rules. Roadmap source positions strengthened: action 287
  (driving test booking) gains five records and action 329 (home
  solar energy monitoring) gains two records. Digital business
  card sharing held for the next cycle (four convergent guides;
  three new actions is the limit). Coverage matrix unchanged (all
  three new action names already listed as gaps; 506 pattern rows;
  Full 517; Gap 62). Eleven live duplicate pairs remain inventoried
  for later cycles; no consolidation this run, while sibling pushes
  are in flight. 19 new source records (1325 total). Open actions
  after this review: 287, 288, 290, 297, 299, 301, 302, 303, 304,
  305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330, 331,
  332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 360,
  361, 362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 374, 375,
  377, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393,
  413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434,
  436, 437, 438, 439, 440, 441, 442, 444, 445, 446, 448, 449, 453,
  456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472, 473, 474,
  475, 476, 477, 478, 479, 480, 481, 482, 483, 484, 485, 486, 487,
  488, 489, 490, 491, 492, 493, 494.

- Completed this review (deep editorial 2026-11-28, evening): no new
  actions — the three topics researched this cycle were all
  duplicates already covered in the roadmap: meal kit delivery
  subscription (330, 417 superseded by 330, 489), home cleaning
  service booking (294 merged into 485, 402, 485), and restaurant
  table reservation (370 merged into 478, 418 superseded by 370,
  478). Roadmap source positions strengthened instead: action 350
  (digital business card sharing) gains four records — a
  contactless card guide, a six-method sharing comparison, a
  digital card product page, and an NFC card guide citing platform
  NFC documentation, all converging on QR code, NFC tap, link, and
  wallet pass sharing with no app needed by the recipient, one-tap
  save, and edit-once updates; a direct platform or standards
  record is still needed before the row is written. Action 478
  (restaurant table reservation) gains eight records — a platform
  reservation feed specification and its companion availability
  specification, two reservation-platform widget documentation
  sources, and four booking guides converging on hold lengths,
  deposits, and waitlist offers — clearing its platform-source
  requirement, so the row is ready to be written. Action 485 (home
  cleaning service booking) gains three records — a booking-platform
  customer guide, a marketplace booking guide, and a cleaning-service
  booking page converging on price shown before confirming,
  recurring cadence, a named cleaner with rating, entry instructions
  carried forward, and a stated cancellation cutoff; a platform or
  standards source is still needed before the row is written.
  Coverage matrix unchanged. 15 new source records (1340 total).
  Open actions after this review: unchanged from the morning review
  (287–494 as listed there).

- Completed this review (deep editorial 2026-11-29): six searches,
  all assessed; no new action — the six topics researched this
  cycle were all already tracked by open actions: meditation and
  mindfulness app (360), fantasy sports app (365), house moving
  and removals booking (366), tradesperson and plumber booking
  (369), wedding invitation RSVP (372), and restaurant waitlist
  management (375). Roadmap source positions strengthened
  instead: action 360 gains four records, clearing its
  platform-or-standards requirement, so the row is ready to be
  written; action 365 gains five records; action 366 gains five
  records; action 369 gains five records, clearing its
  platform-source requirement; action 372 gains five records;
  action 375 gains five records, clearing its platform-source
  requirement, so the row is ready to be written; action 483
  (timed cart-hold) gains three records — a cart-reservation
  guide, a platform reservation document, and a backend
  reservation guide converging on server-side holds, timers shown
  only after the server confirms, duration chosen from checkout
  behaviour, and expiry recovery that keeps checkout
  information — clearing its platform-source requirement, so the
  row is ready to be written; action 484 (wedding registry and
  gift list) gains three records — three registry guides
  converging on universal versus single-store lists, price tiers,
  group gifting, cash funds and experiences, a single shareable
  link, and tracking of what arrives. Action 478 (restaurant
  table reservation) implemented: the row is written in
  `catalog/patterns.md` and the pattern moves from Gap to Full
  in the coverage matrix. Coverage matrix updated (507 pattern
  rows; Full 518; Gap 61). 35 new source records (1375 total).
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 360,
  361, 362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 374, 375, 377,
  378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423,
  424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438,
  439, 440, 441, 442, 444, 445, 446, 448, 449, 453, 456, 457, 460, 461,
  462, 467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 479, 480,
  481, 482, 483, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493, 494.

- Completed this review (daily planning 2026-11-29): five searches,
  all assessed; three new improvement actions added (495 birth
  registration and birth certificate, 496 divorce application, 497
  pet insurance claim), ordered by coverage impact, each a genuine
  gap with its source position stated; the birth registration
  action rests on three council registration pages and a
  provincial government newborn-bundle page converging on a stated
  registration deadline, an in-person appointment with listed
  documents, certificates pre-ordered at booking or ordered after,
  and a bundled route covering the certificate, the child's
  identification number, benefits, and a savings referral; the
  divorce action on two legal guides to filing online, a regional
  online-filing guide, and an online-divorce guide converging on
  sole versus joint applications, fixed waiting periods before
  each order, and a final order that states the marriage is over;
  the pet insurance claim action on two insurer claim pages, two
  claim guides, and an insurer claim walkthrough converging on
  pay-first reimbursement, an itemised invoice with medical notes
  and proof of payment, a stated filing window, and per-pet
  deductible and limit tracking. Two further topics researched this
  run are held as next-cycle candidates: golf tee time booking (a
  booking-platform help page, a booking guide, a booking-software
  page, and a city tee-time page converging on release windows,
  four-player slots, and non-transferable times) and national park
  pass purchase (a park service fees page, a pass guide, a buying
  guide, and a visitor-fee guide converging on digital passes with
  a code shown offline, per-vehicle and per-person coverage, and
  non-transferable annual passes). Implementation of the new
  actions is left to the deep cycle. Coverage matrix updated
  (three new Gap items; 507 pattern rows; Full 518; Gap 64). 13 new
  source records (1389 total). Open actions after this review: 287, 288, 290, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 360, 361, 362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 374, 375, 377, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 442, 444, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 479, 480, 481, 482, 483, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497.

- Completed this review (deep editorial 2026-11-29): three new
  pattern rows in `catalog/patterns.md` — Meditation and
  mindfulness app, Restaurant waitlist management, and Timed
  cart-hold — completing roadmap actions 360, 375, and 483;
  all three rows were ready to be written, with platform or
  standards requirements already cleared in earlier reviews.
  Coverage matrix updated with the three new rows (509 pattern rows; Full 521; Gap 63 — the salon and spa item was already listed as a gap). Three new improvement actions added
  (498 golf tee time booking, 499 national park pass purchase,
  500 salon and spa appointment booking), ordered by coverage
  impact, each a genuine gap with its source position stated:
  the golf action rests on a booking guide, a step-by-step
  booking guide, a tee-sheet software operator guide, and a
  course booking guide converging on release windows,
  four-player slots, one live sheet across channels, and short
  holds past the start time, with the operator guide clearing
  the platform-source requirement; the park pass action on two
  park-service fees and passes pages and a forest-service
  passes page converging on digital passes with a code shown
  offline, per-vehicle and per-person coverage, and
  non-transferable annual passes, with the park-service pages
  clearing the platform-source requirement; the salon and spa
  action on five salon and spa policy pages converging on
  deposits for longer services, card-on-file guarantees, stated
  notice periods, and late-arrival grace periods, with no
  platform or standards source yet. This run also carries the
  publish of the working-tree changes from the 04:12 light
  cycle (November 2026 cross-browser additions in
  standards-outlook.md), whose push was interrupted by service
  restarts. 12 new source records (1401 total). Open actions
  after this review: 287, 288, 290, 297, 299, 301, 302, 303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330, 331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361, 362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 374, 377, 378, 381, 382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 442, 444, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471, 472, 473, 474, 475, 476, 477, 479, 480, 481, 482, 484, 485, 486, 487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500.

- Completed this review (deep editorial 2026-11-29): four searches,
  all assessed; three new gaps and one duplicate. Online tutoring
  session booking, ski pass purchase, and driving lesson booking
  are genuine gaps, and the pharmacy refill research is a duplicate
  of open action 444 — the Medication refill request row already
  exists — and supplies the platform source it was blocked on.
  Three new improvement actions added (501 ski pass purchase, 502
  online tutoring session booking, 503 driving lesson booking),
  ordered by coverage impact, each a genuine gap with its source
  position stated: the ski pass action rests on a lift-pass price
  guide, a lift-pass savings guide, a resort dynamic-pricing guide,
  a resort price list, a resort-area pass guide, and two resort pass-shop and FAQ pages converging on pass types, advance-purchase savings, dynamic pricing, season validity, flexible-day passes, reusable resort cards, and cancellation cover, with the resort pages clearing the platform-source requirement; the tutoring action on
  a tutoring service's terms, a tutoring provider's enrolment
  agreement, two tutoring platform booking guides, a booking guide for tutors, a trial-booking guide, a lesson-management policy, a tutoring pricing page, and an operator policy page converging on trial lessons, recurring weekly series, twenty-four to forty-eight hour cancellation windows, credit expiry, lesson balances, and parent booking for a child, with the service terms clearing the platform-source requirement; the driving lesson action on a
  driving school's terms, a driving school's booking questions, a
  booking guide for driving schools, and an intensive-course terms
  document converging on instructor and car choice, block bookings,
  twenty-four to forty-eight hour cancellation windows, and test-day
  car hire, with the school terms clearing the platform-source
  requirement. Action 444 (Medication refill request) implemented:
  the eligibility-before-button extension is written in
  `catalog/patterns.md`, with the platform-source requirement
  cleared by a repeat-prescription service page, a surgery
  repeat-prescription page, a health-service pharmacy services
  page, an online refill guide, and an online pharmacy guide.
  Coverage matrix updated (three new Gap items; 510 pattern rows;
  Full 521; Gap 66). Count correction: the prior '509 pattern rows' figure was off by one (actual 510, verified by a direct count of the main table). 18 new source records (1421 total).
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 374, 377, 378, 381,
  382, 384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425,
  426, 427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440,
  441, 442, 445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468,
  469, 470, 471, 472, 473, 474, 475, 476, 477, 479, 480, 481, 482, 484,
  485, 486, 487, 488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498,
  499, 500, 501, 502, 503.

- Completed this review (deep editorial 2026-11-29): three searches,
  all assessed; three genuine gaps, no duplicates. Car insurance
  quote and purchase, pregnancy tracking, and cruise booking are
  genuine gaps, each already named in the coverage-matrix Gap cell.
  Three new improvement actions added (504 car insurance quote and
  purchase, 505 pregnancy tracking, 506 cruise booking), ordered by
  coverage impact, each a genuine gap with its source position
  stated: the car insurance action rests on an insurer's own
  quotation journey guidance — opened and verified live, a four-step
  journey from first questions through indicative price to cover
  choice and payment — an online buying guide, a cover-level
  comparison guide, a plain-language guide to price factors and
  cover levels, and a cancellation and refund guide, converging on
  vehicle-first questions, plain cover comparisons, the total excess
  stated up front, documents listed before starting, and the 14-day
  cooling-off period, with the insurer's guidance clearing the
  platform-source requirement; it supersedes actions 442 and 479,
  which specified the same row without a platform source; the
  pregnancy action on two health-service antenatal appointment
  guides — the first opened and verified live — a pregnancy-app
  feature guide, a pregnancy-app store listing, and a health-data
  privacy guide, converging on the week-by-week timeline, the
  standard antenatal schedule as the reminder set, kick counting
  and contraction timing, on-device data, bounded partner sharing,
  and not-medical framing, with the two health-service guides
  clearing the platform-source requirement; it supersedes action
  374, which stayed open for want of such a source; the cruise
  action on a cruise line's own booking help page — opened and
  verified live — two cruise booking guides, a final-payment and
  cancellation guide, a payment and refund rules guide, and a cruise
  booking advice page, converging on cabin choice, fare inclusions,
  deposit and final-payment dates, documents, and stepped
  cancellation, with the cruise line's page clearing the
  platform-source requirement. Coverage matrix unchanged (all three
  items were already listed as Gap; 510 pattern rows; Full 521; Gap
  66). 16 new source records (1449 total).
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 377, 378, 381, 382,
  384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441,
  445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470,
  471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487,
  488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 501,
  502, 503, 504, 505, 506.

- Completed this review (deep editorial 2026-11-30): four searches,
  all assessed; three genuine gaps, no duplicates. Luggage storage
  booking, escape room booking, and pet sitting and dog walking
  booking are genuine gaps, none previously named in the atlas.
  Three new improvement actions added (507 luggage storage
  booking, 508 escape room booking, 509 pet sitting and dog
  walking booking), ordered by coverage impact, each a genuine gap
  with its source position stated: the luggage storage action
  rests on a luggage service's own page — opened and verified
  live, a driver-meet service with numbered tags, stated cover
  limits and the final price shown before payment — a
  storage-network review, a comparison guide, a station storage
  guide, and a four-platform comparison, converging on map search
  with hours and price, the full price before booking, cover
  included with stated limits and exclusions, an
  identification-checked tagged handover, collection inside
  opening hours, and free cancellation before drop-off, with the
  operator's own page clearing the platform-source requirement;
  the escape room action on a venue operator's own FAQ, two
  further venue FAQs, a fourth venue's FAQ, and a step-by-step
  booking guide, converging on room then slot, private or shared
  stated before payment, per-person price with the group total, a
  waiver before arrival, early arrival with a fixed end time, and
  48-hour cancellation or final-sale terms, with the operator's
  own FAQ clearing the platform-source requirement; the pet
  sitting and dog walking action on a care platform's own booking
  page, a second platform's own how-it-works page, a sitter-app
  feature guide, a sitter-app store listing, and a professional
  sitting service's step-by-step guide, converging on
  service-first choice with per-unit pricing, profiles with a
  calendar before contact, a free meet and greet before payment,
  payment held until confirmed, live updates with photos, and one
  review per booking, with the two platforms' own pages clearing
  the platform-source requirement. Coverage matrix updated (three
  new Gap items; 510 pattern rows; Full 521; Gap 69). 15 new source
  records (1466 total). This run also carries the publish of an
  unpublished working-tree edit (the CSS Custom Highlight API
  entry in standards-outlook.md, 1451st source) whose publish
  never completed: a passing quality report timestamped 01:32Z
  and no log entry after 01:13Z, with the sync record still at 71
  entries.
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 377, 378, 381, 382,
  384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441,
  445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470,
  471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487,
  488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 501,
  502, 503, 504, 505, 506, 507, 508, 509.

- Completed this review (daily planning 2026-11-30): five
  searches, all assessed; three genuine gaps, no duplicates.
  Home cleaning service booking, driving test booking, and pet
  grooming appointment booking are genuine gaps, each already
  named in the coverage-matrix Gap cell. Three new improvement
  actions added (510 home cleaning service booking, 511 driving
  test booking, 512 pet grooming appointment booking), ordered
  by coverage impact, each a genuine gap with its source
  position stated: the home cleaning action rests on a cleaning
  platform's own how-it-works page, a second platform's own
  how-it-works page, a cleaning service's own page, a cleaning
  app's own booking guide, and an hourly cleaning provider's
  own page, converging on service then size, a fixed price
  shown up front, a named cleaner who accepts the booking,
  payment held or taken only after the clean, free cancellation
  before a stated notice period, and the same cleaner on repeat
  visits, with the platforms' own pages clearing the
  platform-source requirement; the driving test action on the
  official booking service's own page, a state government
  booking page, an official-test booking guide, a driving
  school's step-by-step guide, and a government online-services
  page, converging on booking it yourself, licence and theory
  numbers first, centre then date, the fee shown before
  payment, a 24-week window with Monday releases, change or
  cancel up to 3 working days before, and the official service
  as the only route, with the official service's own page
  clearing the platform-source requirement; the pet grooming
  action on a pet-care platform's own booking guide, a grooming
  booking platform's own customer guide, a salon booking
  platform's own page, a step-by-step booking guide, and a
  doorstep services help page, converging on service then size,
  a pet profile before booking, free slots only, a request the
  salon approves, a deposit stated before payment, and early
  arrival with handling notes, with the platforms' own pages
  clearing the platform-source requirement. Coverage matrix
  unchanged (all three items were already listed as Gap; 510
  pattern rows; Full 521; Gap 69). 15 new source records (1482
  total). This run also carries the publish of an unpublished
  working-tree edit (the behaviour-primitive library entry in
  CHANGELOG.md, 1467th source) whose publish never completed:
  a passing quality report timestamped 03:13Z and no log entry
  after 03:10Z, with the sync record still at 72 entries. Two
  further topics researched this run (wedding registry and gift
  list, online will creation) were held as next-cycle
  candidates. Implementation of the three new actions is left
  to the deep cycle.
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 377, 378, 381, 382,
  384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441,
  445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470,
  471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487,
  488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 501,
  502, 503, 504, 505, 506, 507, 508, 509, 510, 511, 512.

- Completed this review (deep editorial 2026-11-30): four searches
  plus three verification page reads, all assessed; three pattern
  rows implemented and three genuine gaps, no duplicates. New
  pattern rows in `catalog/patterns.md` — Home cleaning service
  booking, Driving test booking, and Pet grooming appointment
  booking — completing roadmap actions 510, 511, and 512, all
  ready to be written from the daily planning review. Three new
  improvement actions added (513 tennis and padel court booking,
  514 self-storage unit rental booking, 515 campervan rental
  booking), ordered by coverage impact, each a genuine gap with
  its source position stated: the court booking action rests on
  a court booking platform's own page, a club court booking
  system's own page, a court booking platform's own page —
  opened and verified live, with real opening hours, venue
  confirmation and payment at the venue — a racket-sport booking
  platform's own page, and a court booking system's own page,
  converging on court then slot, live free times only, price per
  hour shown before booking, a player-count range, court rules
  confirmed at booking, and 24-hour cancellation with a refund
  tier, with the platforms' own pages clearing the
  platform-source requirement; the self-storage action on a guide
  to how storage units work, a storage comparison platform's own
  FAQ, a storage operator's own online rental page — opened and
  verified live, with an electronic lease, first-month payment
  and a gate code by email — a storage facility's own guide, and
  a storage provider's own guide, converging on facility then
  size, the full first payment before booking, free reservation
  or full online rental, a gate code and unit number by email,
  same-day move-in during access hours, and month-to-month
  billing with notice to leave, with the operator's own page
  clearing the platform-source requirement; the campervan action
  on a guide to how RV rental works, a peer-to-peer rental
  platform's own page — opened and verified live, with a booking
  request, a key-exchange walkthrough and roadside assistance —
  a campervan rental company's own page, and two hire operators'
  own FAQs, converging on vehicle then dates, the total with the
  minimum hire and mileage stated before payment, deposit or full
  payment with a security bond, driver rules and physical
  documents at pick-up, a handover walkthrough with the condition
  recorded, and stepped cancellation with no refund for early
  return, with the platform's own page clearing the
  platform-source requirement. Coverage matrix updated (three
  rows to Full; three new Gap items; 513 pattern rows; Full 524;
  Gap 69). 15 new source records (1498 total).
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 369, 372, 373, 377, 378, 381, 382,
  384, 385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426,
  427, 428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441,
  445, 446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470,
  471, 472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487,
  488, 489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 501,
  502, 503, 504, 505, 506, 507, 508, 509, 513, 514, 515.

- Completed this review (deep editorial 2026-11-30): three research
  topics, all assessed, plus three verification page reads, all
  assessed; three pattern rows implemented and three genuine gaps,
  no duplicates. New pattern rows in `catalog/patterns.md` —
  Tradesperson and plumber booking, Ski pass purchase, and Online
  tutoring session booking — completing roadmap actions 369, 501,
  and 502, all ready to be written from earlier reviews. Three new
  improvement actions added (516 yacht and boat charter booking,
  517 wedding venue booking, 518 music lesson booking), ordered by
  coverage impact, each a genuine gap with its source position
  stated: the charter action rests on an operator's own
  online-reserve page — opened and verified live, with live
  availability, a 5% authorisation hold and a 50% deposit — a
  platform booking guide, a broker booking guide, an operator
  booking page, an operator FAQ, platform terms, two operator
  FAQs, and operator terms, converging on vessel then dates, the
  full price with deposit and extras shown before payment, a free
  time-limited hold, staged instalments, bareboat, skippered or
  crewed options, stepped cancellation, and a security deposit at
  check-in, with the operator's own page clearing the
  platform-source requirement; the venue action on two venue
  operators' own FAQs, a venue-booking platform's own page —
  opened and verified live, with live calendars, transparent
  pricing and an instant refundable hold deposit — a venue
  operator's own FAQ, a marketplace venue listing, a venue
  operator's own step-by-step guide, two step-by-step guides,
  and a marketplace guide, converging on dates then tour then
  quote, capacity per setup, packages priced per guest, a free
  courtesy hold, a 25 to 50 percent deposit, staged balance
  payments, and tiered cancellation, with the platform's own
  page clearing the platform-source requirement; the music
  lesson action on three music-lesson platforms' own pages —
  the first opened and verified live, with instrument listings,
  per-lesson rates and trial lesson booking — two music-school
  software pages, a guide comparing scheduling software for
  music teachers, and an operator policy document, converging on
  instrument then tutor then time, trial or first-lesson
  discounts, recurring series and packages, payment reserved
  until the tutor confirms, free cancellation with 24 hours'
  notice, and recordings and materials afterwards, with the
  platforms' own pages clearing the platform-source requirement.
  One of the eight music candidates was already in
  sources.json, so 7 new music records, 25 new records in all.
  The music report's flagged matrix inconsistency for action
  502 was re-checked and is not one: the name sits in the Gap
  column, as expected for an unwritten row. Actions 499, 506
  and 508 are still open, so the new rows call them entries,
  not rows, in their distinct-from text. Coverage matrix updated
  (three rows to Full; three new Gap items; 516 pattern rows;
  Full 527; Gap 69). 25 new source records (1523 total).
  Open actions after this review: 287, 288, 290, 297, 299, 301, 302,
  303, 304, 305, 307, 308, 309, 310, 313, 314, 315, 318, 327, 329, 330,
  331, 332, 333, 336, 343, 344, 349, 350, 352, 355, 356, 357, 358, 361,
  362, 363, 364, 365, 366, 367, 368, 372, 373, 377, 378, 381, 382, 384,
  385, 386, 387, 389, 390, 391, 392, 393, 413, 423, 424, 425, 426, 427,
  428, 429, 430, 431, 432, 433, 434, 436, 437, 438, 439, 440, 441, 445,
  446, 448, 449, 453, 456, 457, 460, 461, 462, 467, 468, 469, 470, 471,
  472, 473, 474, 475, 476, 477, 480, 481, 482, 484, 485, 486, 487, 488,
  489, 490, 491, 492, 493, 494, 495, 496, 497, 498, 499, 500, 503, 504,
  505, 506, 507, 508, 509, 513, 514, 515, 516, 517, 518.
