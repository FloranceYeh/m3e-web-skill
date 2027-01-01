---
name: m3e-web
description: 'Design and implement Material 3 Expressive interfaces for the web. Use M3E (matraic/m3e) Web Components as the primary component implementation, with React bindings where useful; adapt the same design guidance to other web frameworks. Covers M3 Expressive tokens, components, responsive layouts, theming, motion, and accessibility. Use when: "M3 Expressive web", "M3E", "Material 3 Expressive website", or a web UI specifically using m3e.'
user-invokable: true
argument-hint: "[component|theme|layout|scaffold|audit] [description or URL]"
---
# Material 3 Expressive for Web

Use this skill to design, implement, or review web interfaces following Material 3 Expressive (M3E). Apply Google's design guidance to web platform conventions and use [M3E](https://github.com/matraic/m3e) as the preferred component library. M3E is an independent project, not a Google product; its API coverage is not the same thing as official design guidance.

## Source of Truth

Keep two questions separate:

1. **What should the interface do and look like?** Follow the current [Material Design updates](https://m3.material.io/blog/whats-new-at-io26), the [M3 Expressive introduction](https://m3.material.io/blog/whats-new-at-io25), and the relevant official pages linked from `references/expressive-guidelines.md`.
2. **What can the chosen package render and how is it configured?** Follow the current [M3E documentation](https://matraic.github.io/m3e) and `references/m3e-web-components.md`.

Do not describe an M3E implementation detail as an official Google requirement. When the design calls for a pattern M3E does not provide, compose it from available M3E components and semantic HTML/CSS, or explain the gap. Check the installed package version and current docs before relying on an API, token, component, or prop; do not assume repository `main` matches the user's installed version.

## Workflow

**Keep scrolling inside the main content area.** At every breakpoint, size the app shell to the viewport and keep the app bar and persistent navigation outside the scrolling content. Long content should scroll within `main` or its individual panes while the document stays stationary.

1. Identify the target framework, package version, screen classes, and interaction requirements. If the project already has a stack, follow it.
2. Think in a component tree, like Flutter's widget composition: build each screen by composing reusable M3E components and layout primitives, with semantic HTML for content and structure. Prefer available M3E layout components (such as `content-pane`, `split-pane`, and `expansion-panel`) over hand-built CSS layouts; verify the installed version's API and responsive behavior. Read `references/web-layout-and-accessibility.md` for responsive shells, panes, and interaction considerations.
3. Use M3E Web Components by default. Use `@m3e/react` bindings in React projects when they fit the installed version, or `@m3e/web` directly. **Use custom CSS only for layout** (placement, spacing between elements, sizing, scrolling, and responsive arrangement). Choose appearance through `m3e-theme` and documented component options such as `variant`. Preserve M3E styling and browser defaults for native controls, including inputs slotted into `m3e-form-field`. Do not add borders, backgrounds, shadows, or custom hover, pressed, focus, ripple, or transition effects to controls or their wrappers.
4. Apply semantic system color, typography, shape, elevation, and motion tokens. Prefer the M3E theme APIs and tokens supported by the installed version. Read `references/expressive-guidelines.md` for normative design guidance and `references/m3e-web-components.md` for library setup and component coverage.
5. Preserve native keyboard behavior, focus visibility, reduced-motion preferences, contrast, and touch target requirements. Avoid replacing semantic controls with decorative custom elements.
6. Validate the actual target breakpoints, theme modes, interaction states, keyboard flow, and reduced-motion mode. For an audit, use the checklists in the references.

## Decision Tree

| Need | Start here |
|---|---|
| New app shell or responsive navigation | `references/navigation-patterns.md` + `references/web-layout-and-accessibility.md` |
| Forms, field selection, validation, or submission | `references/forms.md` |
| One component | `references/component-catalog.md` for the M3E 2.18.0 inventory. Check installed-version APIs using `references/m3e-web-components.md`. |
| Brand theme, dark mode, contrast or content-derived color | `references/theming-and-dynamic-color.md` |
| Type, shape, elevation or motion treatment | `references/typography-and-shape.md` + `references/expressive-guidelines.md` |
| Audit an existing screen or repo | Compliance Review below + `references/web-layout-and-accessibility.md` audit |

## Design Tokens

Treat the following as semantic Material role names. `m3e-theme` supplies the tokens supported by the installed version to nested theme-aware components.

| Token family | Roles / scales | Primary use |
|---|---|---|
| Color | `primary`, `on-primary`, `primary-container`, `on-primary-container`; equivalent `secondary`, `tertiary`, and `error` pairs | Actions, selection, semantic status |
| Surface | `surface`, `surface-dim`, `surface-bright`, `surface-container-lowest/low/default/high/highest`, `on-surface`, `on-surface-variant` | Page and nested surface hierarchy |
| Other color | `outline`, `outline-variant`, inverse roles, fixed accent roles | Boundaries, separators, contrast surfaces, stable accents |
| Typography | Display / Headline / Title / Body / Label, Large / Medium / Small | Content hierarchy, controls, metadata |
| Shape | none, extra-small, small, medium, large, large-increased, extra-large, extra-large-increased, extra-extra-large, full | Component and container geometry |
| Elevation | levels 0–5, expressed by tonal surfaces and selective shadow | Layering and overlap |
| Motion | standard or expressive spring scheme; transition behavior and reduced-motion fallback | State changes, feedback, spatial continuity |
| Density | M3E theme accepts `-3` through `+1`; components clamp to their supported range | Compactness where the interface supports it; verify the component size's effective range |

Do not assume that every Material role is emitted by every M3E version or that a system role name equals a CSS custom property. Use the exact names documented by the current theme/component API. Details and examples: `references/theming-and-dynamic-color.md` and `references/typography-and-shape.md`.

## Component Quick Reference

| Material pattern | M3E module family | Key selection |
|---|---|---|
| Buttons / button group / split button | `button`, `button-group`, `split-button` | Filled, tonal, elevated, outlined, text; `loading-indicator` support; confirm group selection behavior |
| FAB / FAB menu / icon button | `fab`, `fab-menu`, `icon-button` | Screen-level primary action; `icon-button` supports `loading-indicator`; icon-only controls need names |
| Cards / dialog / bottom sheet / carousel | `card`, `dialog`, `bottom-sheet`, `carousel` | Content grouping, focused interruption, supplemental task (`bottom-sheet` configurable hide threshold), browsable media/content |
| Checkbox / radio / switch / slider | `checkbox`, `radio-group`, `switch`, `slider` | Match control to independent, exclusive, immediate, or approximate choice |
| Media playback timeline | `seekbar` | Seek through audio or video and show buffered progress |
| Text / number / date / option fields | `text-field`, `textarea`, `number-field`, `date-field`, `dropdown`, `combobox` | Integrated fields with labels, validation, native form association, and expressive appearance; also includes `masked field` and `secret` (verify exact subpath/tag in installed docs) |
| Field composition and helpers | `form-field`, `select`, `option`, `autocomplete`, `autofill`, `textarea-autosize`, `date-input`, `datepicker`, `calendar`, `timepicker` | Compose specialized fields and integrate existing controls; `option` icons in selects/chips, `calendar` accessible range/special-date descriptions |
| Chips | `chips` | Assist, filter, input, suggestion |
| Navigation / commands / overflow | `app-bar`, `nav-bar`, `nav-rail`, `nav-menu`, `drawer-container`, `menu`, `search`, `tabs`, `breadcrumb`, `slide-group`, `paginator`, `toc` | Destination navigation, contextual commands, related views, hierarchy, or overflowing content |
| List / tree / progress / feedback | `list`, `tree`, `progress-indicator`, `loading-indicator`, `skeleton`, `badge`, `callout`, `snackbar`, `tooltip`, `avatar` | Scanning (`list` explicit line counts & button parts), hierarchy, status, transient feedback, identity |
| Responsive layout primitives | `content-pane`, `split-pane`, `expansion-panel`, `toolbar`, `stepper`, `swipe-reveal` | Panes, resizing, progressive disclosure, task flows, contextual actions |
| Typography / graphics | `heading`, `icon`, `shape`, `divider` | Semantic headings, iconography, decorative shapes, separation |
| Theme / localization | `theme`, `@m3e/i18n` | Configure supported palette, scheme, contrast, density, motion, and locale/bidi context |
| Gesture utilities | `gestures` | Optional recognizers for specialized pointer/touch interactions; not a substitute for accessible controls |

This table reflects `@m3e/web@2.18.0` (released 2026-12-30, checked on 2026-12-31). Verify exact exports and APIs against the installed package version.

## Platform Boundary

This skill covers browser-based interfaces only: HTML, CSS, JavaScript/TypeScript, Web Components, React, and other web frameworks. Do not route to Compose or Flutter APIs. On the web, use CSS pixels and responsive/container queries; do not present Android window APIs or device-only dynamic wallpaper color as web capabilities.

## Anti-Patterns

- Use a component's outlined variant for an outline and `m3e-divider` for a separator. Hand-drawn borders around components or their wrappers bypass the theme.
- Do not mix Material 2 patterns, Material Web (`md-*` tags), and M3E (`m3e-*` tags) in one implementation without a clear compatibility reason.
- Do not assert parity with official M3 Expressive from a library name or marketing description; verify the actual component and version.
- Do not use color alone for selected, error, focus, or disabled state.
- Do not add generic shadows, nested cards, large corner radii, or expressive motion as decoration without a hierarchy or interaction purpose.
- Do not use a switch for a choice that requires a separate submit step, or tabs for unrelated app destinations.
- Do not hide essential actions behind hover, omit labels from navigation without an accessible name, or use placeholder text as the only form label.
- Do not use the HTML `title` attribute to provide tooltip behavior; use the documented M3E tooltip component instead. Keep essential information visible and ensure controls still have accessible names.
- Do not stretch text-heavy content across wide windows or let fixed navigation obscure content.
- Do not remove focus indicators, keyboard behavior, or reduced-motion support when customizing components.
- Do not default to custom CSS Grid/Flex layouts or bespoke wrappers before checking for an M3E layout component; treat custom layout CSS as a deliberate fallback, not the starting point.

## Compliance Review

When asked to audit a screen or application, inspect design intent and implementation separately. Read `references/expressive-guidelines.md` and the relevant token/component/layout references. Cover color and theme roles, typography, shape, elevation/surfaces, component choice and states, layout/adaptivity, navigation, motion, accessibility, and framework/library integration. For each finding, include severity, file/component or viewport, observed behavior, expected behavior/source, user impact, and a concrete correction. Separate confirmed mismatches from library/version uncertainties. Lead with blocking issues, then warnings and passes. Do not assign a numerical compliance score unless the user asks for one and the rubric is explicit.

For source audits, inspect imports, theme boundaries, custom-element usage, raw color/shape overrides, responsive CSS, interaction state wiring, and forms/events. For live pages, use available browser tools to inspect computed styles, keyboard/focus behavior, theme variants, and responsive states at the target widths. If only source is available, state that visual/runtime behavior was not verified. Report:

```markdown
## Findings
- [Critical|High|Medium|Low] `path:line` or component / viewport — behavior, impact, and fix.

## Coverage
- Color/theme: pass | findings
- Typography/shape/elevation: pass | findings
- Components/interactions: pass | findings
- Layout/navigation: pass | findings
- Motion/accessibility: pass | findings

## Verification Limits
- What was inspected and which runtime states could not be exercised.
```

Severity guide: Critical blocks a primary task or causes serious accessibility/data-loss risk; High breaks a core flow or key viewport; Medium causes a material inconsistency or friction; Low is a localized polish/spec mismatch. Cite official design pages for normative expectations and M3E docs for library behavior.

## Quick Routing

| Task | Reference |
|---|---|
| Expressive principles, typography, shape, elevation, motion | `references/expressive-guidelines.md`, `references/typography-and-shape.md` |
| Color roles, theme generation, dark mode, dynamic/content color | `references/theming-and-dynamic-color.md` |
| Install/import M3E, package choice, component inventory, API examples | `references/m3e-web-components.md`, `references/component-catalog.md` |
| Navigation selection, bars, rail, drawer, tabs, app bar | `references/navigation-patterns.md` |
| Breakpoints, canonical layouts, panes, accessibility and audit | `references/web-layout-and-accessibility.md` |

For component-specific requirements, prefer the official component page for design intent and the matching M3E documentation page for API details. Examples in this skill are illustrative; compile and test against the project's installed versions.
