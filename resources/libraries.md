# Component Libraries

A neutral index of component library categories and representative options.
Listings here are references, not endorsements. Check the licence and current
version of any option before use.

## Classification

- Category: resources.

When to use:

- Choosing a starting point for primitives instead of building every control.
- Comparing styled sets against unstyled, accessible building blocks.

When to avoid:

- Treating a listing as a quality guarantee; evaluate accessibility and state
  coverage against `catalog/states.md` first.

## Elements and components

| Option | Category | Notes |
| --- | --- | --- |
| Radix UI | Unstyled accessible primitives | Dialogs, menus, popovers, and form controls with keyboard and focus behaviour included; styling is supplied by the project. |
| Headless UI | Unstyled accessible components | Interactive components for common interface patterns, designed to be styled by the project. |
| shadcn/ui | Copy-in component set | Components copied into the project codebase and owned there; built on unstyled primitives and utility styling. |
| beUI | Copy-in component set | Animated components installed through the shadcn registry or copied as source and owned in the project; the free core is MIT-licensed, with a paid Pro tier for extra components. The December 2026 line adds 48 interface sounds with a sound prop on buttons, menus, selects, sliders and micro-interactions — off by default, with volume and mute controls — plus 22 micro-interaction controls, agent-interface components such as prompt input, tool approval and voice orb, and a React Native set. Keyboard focus and reduced-motion support are included. Check the current version and Pro terms before adopting. |
| UI SDK | Unstyled agent-operable behaviour library | Headless behaviours for React, Vue, Svelte, Solid, and plain web components, in beta at 0.1.0-beta.1 (November 2026); components expose structured tools so an automated agent can read and operate them, in addition to the usual focus, keyboard, and role behaviour. Check the current version and beta terms before adopting. |
| Effect UI | Frontend library with headless component kit | A frontend library built on the Elm Architecture: each component is self-contained, with its own state, messages, update logic, and view, and side effects are handled as values rather than callbacks. The same components target web and terminal hosts. The headless kit covers 41 components (dialog, menu, form controls, navigation, and feedback). In public preview since November 2026, not yet published to the package registry, under the MIT licence; check the current version and preview terms before adopting. |
| human-kit | Unstyled accessible primitives | Headless components for Svelte 5 with no styles of their own: semantics, keyboard operation, focus control and floating-panel placement are supplied, and the project writes the design, with state shown through data attributes. The set covers form controls, pickers, menus, dialogs, tables, trees, lists and selection controls, with opt-in virtualisation for long lists and tables, and a preview chart set with keyboard navigation and accessible names. Current line 1.9.4 (December 2026), under the MIT licence, free to use. Check the current version and preview terms before adopting. |
| gluestack-ui and Patterns | Copy-in component set and screen catalog | A universal component library for React Native and web, free and open source under the MIT licence, with 40+ copy-paste components. Patterns, live since November 2026, is a catalog of 100 complete mobile app screens — authentication, onboarding, commerce, travel, finance, health, media and more — each delivered as a copy-paste prompt so a coding agent builds the finished screen, with real layout, motion and both colour modes, in React Native, SwiftUI, Jetpack Compose, Flutter, Kotlin Multiplatform or React for mobile web; each screen lists the library components that can stand in for its parts. Free screens are free to use; the rest need a paid plan. Check the current version and terms before adopting. |
| Knowns UI | Copy-in component set | A kit of components, blocks and templates for products built around automated agents: live agent views with approvals, cited answers and thinking states, chat, full app screens, marketing sections and animated backgrounds. Pieces install as source through the registry command and are owned in the project, built for React 19 and styled with Tailwind v4 and theme tokens; the free tier is MIT-licensed and needs no account or key, while a paid Pro tier adds heavier agent views, richer layouts and adapters. Current line 0.11.0 (December 2026), with 167 components, 257 blocks and 31 templates, in its tenth release since early access in November 2026. Check the current version and Pro terms before adopting. |
| Rift DS | Styled component set | An open-source React component set under the MIT licence, built for products with automated agents and for coding agents: a three-tier token architecture with complete theme presets that restyle the whole set with one attribute, and machine-readable surfaces — a public endpoint serving each component's props, per-component contracts as plain text and JSON schema, tokens in the standard token format, and installable agent skills — so a coding agent reads the same contracts the package ships. Components install from the package, as single components through the registry command, or by cloning the source; a matching design kit covers every component's states. Current line 1.38.0 (December 2026). Check the current version before adopting. |
| Grounded UI | Styled component set | A design system launched 7 December 2026, built so a coding agent builds every screen from the same fixed system instead of guessing: tokens in six collections (primitives, semantic with light and dark modes, dimension, typography, motion and component size), 23 base components in a free Core under the MIT licence, and a short rules file plus one written guide per component telling the agent to build every screen inside the app shell, use tokens only, and never hand-build parts; components bind only to semantic tokens so light and dark stay in step, and only valid property combinations exist, with a use-when note on every component. A free Lite kit covers 14 essential components with light and dark modes; the full kit is a paid one-time purchase. Check the current version and licence terms before adopting. |
| OpenBridge | Styled component set | An open-source design system for maritime and industrial workplaces: standardised bridge and workplace components, a design toolkit, front-end code libraries and a dedicated icon set, built to reduce operator error across multi-vendor environments and aligned with maritime standards for bridge equipment and class notations; supports augmented-reality displays and remote operation setups. Check the current version and licence terms before adopting. |
| MUI | Styled component set | A comprehensive styled set for application interfaces with dense data components. The current direction pairs a stable unstyled-primitives layer — focus, keyboard, and role behaviour without styling — with token-based theming; new form controls such as a number field are built on those primitives, and the advanced data line adds grid-chart integration and server-side pivoting. Compare with the headless behaviour primitive pattern in `../catalog/primitives.md`. |
| Mantine | Styled component set | A broad set including form, date, and notification components with theming support. |
| Ant Design | Styled component set | A mature set with dense tables, trees, and forms suited to administration interfaces. |
| Carbon | Styled component set | A mature styled set with a token system and dense data components. The current major line (v11) renames tokens to match the current design kit, mirrors every component for right-to-left layouts, replaces the light prop with a layer system, and adds a chat set (message log, message, day divider, button), a label component that marks content produced by an automated system and opens an explanation on activation, and feedback and navigation components such as empty state, stepper, splitter, countdown, and table of contents. The date picker now ships a built-in calendar with keyboard navigation by day and week. Check the current version and its migration notes before adopting; a new major line may drop support for the previous one. |
| Chakra UI | Styled component set | Accessible components with style properties and a theming system. The current line (v3.38.0, November 2026) adds a Command component for searchable command menus, alongside FloatingPanel and DateInput from earlier in 2026. Check the current version before adopting. |
| Astryx | Styled component set | An open-source styled set under the MIT licence: 150+ accessible components built on React 19, seven ready-made themes with dark mode, ready-to-ship templates, and a CLI; themes are plain custom-property overrides and components are composed from exported building blocks. Currently in beta, so check the current version and beta terms before adopting. |
| daisyUI | Utility-class component themes | Semantic component classes added to utility styling, with built-in themes and no scripting dependency. |
| Flowbite | Utility-class component set | Components for several frameworks built on utility styling. |
| Bootstrap | Styled framework set | A long-standing responsive grid and component set for plain markup and server-rendered pages. |
| Web Awesome | Web-component library | A current web-components set succeeding an earlier one: dozens of components, multiple colour palettes, native element styles, cascade layers, and server-side rendering support, with commercial additions such as combobox, file input, date picker, video, sparklines, charts, and a data grid on the way. |
| Accessible Components Library | Accessibility-documented component set | A small v1.0.0 set (accordion, breadcrumbs, dialog, disclosure, pagination, tabs, text input, textarea) where each component ships with documented accessibility requirements mapped to WCAG 2.2 success criteria at levels A, AA, and AAA, plus working examples, test scenarios, assistive-technology compatibility notes, and usability recommendations the standard does not cover, such as high-contrast theme behaviour. Requirements are grouped into ten themes (adaptability, animation and movement, assistive technologies and semantics, colour and contrast, consistency and predictability, images and media, input assistance, keyboard, navigation, pointer and touch). Test it in your product before relying on it; it is a reference, not a production-ready design system. |
| Maz-UI | Styled Vue component set | A Vue set whose current major line ships logical direction by default: every directional prop, slot, and style hook uses `start`/`end` instead of `left`/`right`, so layouts mirror correctly under right-to-left settings without per-component fixes. The same line overhauls theming on a perceptually uniform colour scale with honest token names and per-component token overrides. Check the current version and its migration notes before adopting; a new major line may drop support for the previous one. |
| GOV.UK Frontend | Public-service design system | A design system for form-heavy public services; new components ship under lifecycle statuses such as "Trial" while usage guidance is gathered before they become established. The current line (v6.6.0, October 2026) refines established components such as character count. Check the current version before adopting. |
| Material Design 3 Expressive | Styled component set | The expressive layer of Material Design 3 for Compose: 14 new or updated components (toolbars, split button, button groups, floating action button menu, loading indicator, wavy progress indicators), a token-driven motion scheme based on spring physics, a 35-shape library with built-in shape morphing, and larger sizes with stronger colour and shape contrast. The expressive theme, wavy progress indicators, and motion scheme graduated from experimental during the 1.5.0 alpha series; the stable Compose Material 3 line is 1.5.0, released with Compose 1.13 on 18 November 2026. The same release makes FlexBox and Grid stable for adaptive layouts, adds progressive blur with a gradient blur radius and backdrop blur for frosted-glass effects, and adds polygon shape morphing; the previous Material line, legacy text-field APIs, and the ConstraintLayout toolkit are deprecated. Use where an expressive, motion-led feel is the product direction and reduced-motion preferences are honoured; use classic Material 3 where a calmer baseline, web delivery, or stable-only APIs are required — the current guidance positions Compose as the implementation route. Check the current version and migration notes before adopting. |
| Industrial Experience | Industrial design system | An industrial design system whose current major line (v6.0.0, November 2026) aligns components on shared design-language tokens, adds a List component for scannable vertical item layouts and an Info page component for page-level informational states, and unifies status names, colours, and icons across components, with a square information icon so status recognition does not rely on colour alone. Check the current version and its migration notes before adopting. |
| ArtisanPack UI | Styled component set | A design system (1.0, November 2026) shared by Livewire, React, and Vue component libraries, with one markup, one API, and one set of styles; tokens rebuilt on the W3C Design Tokens format with theme and density modes, and upgrade tools supplied for the breaking changes in the companion major releases. Check the current version and its migration notes before adopting. |

## Layout and responsive rules

- Prefer options that expose every state in `catalog/states.md`.
- Check target sizes, focus behaviour, and text scaling before visual fit.
- Record the chosen option, version, and licence in the project that uses it,
  not in this file.

## States

| State | Appearance | Behaviour |
| --- | --- | --- |
| Default | A library entry at rest, with full contrast and a clear label. | Ready for input or selection. |
| Hover | Pointer-only highlight: subtle background or border change. | No change on touch devices; hover never carries essential information alone. |
| Active | Pressed or selected appearance while interaction is in progress. | Feedback appears within 100 ms of input. |
| Disabled | Reduced contrast, no pointer response, still readable. | Explain why it is unavailable nearby when the reason is not obvious. |
| Loading | Skeleton blocks or a progress indicator replace live content. | Keep layout dimensions stable so content does not shift. |
| Empty | A category with no verified option stays listed as a gap rather than being filled with an unchecked entry. | Offer one clear next action and, where relevant, a reset for filters. |
| Error | A broken or superseded reference is corrected or removed at the next review. | Keep entered data, place the message next to the problem, and offer a retry. |

## Pre-publish checklist

The canonical publishing checklist lives in `../CONTRIBUTING.md`; the checks below are specific to this file.

- [ ] Every listing points at a real, maintained library; external links are allowed in this file only.
- [ ] Entries are grouped by use case with one-line descriptions.
- [ ] All seven states appear by name: default, hover, active, disabled, loading, empty, error.
