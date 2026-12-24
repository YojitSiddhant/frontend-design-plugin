# Accessibility

## P0 — component quality

- Use semantic HTML and programmatically associated labels, descriptions, and errors.
- Make all actions keyboard reachable with logical order, visible `:focus-visible` treatment, and appropriate target sizes.
- Manage focus when dialogs, popovers, drawers, menus, and panels open or close; provide an obvious escape/close path.
- Expose expanded, selected, checked, pressed, disabled, loading, and invalid states through semantics as well as visuals.
- Never communicate meaning through color alone; pair status with text, shape, icon, or position.
- Respect `prefers-reduced-motion`; motion should explain state changes and remain optional.
- Keep contrast, text resizing, zoom, long labels, errors, and overflow in the design review.

Accessibility belongs in foundations, tokens, primitives, components, content, responsive behavior, interaction, and review—not as a final visual pass. Test real compositions, not only isolated stories.

Search, filters, date pickers, menus, drawers, and responsive navigation need the same keyboard, focus, labeling, and state discipline as forms and dialogs.

## P0 architecture requirements

- Support semantic structure, readable contrast, keyboard and multiple input methods, visible focus, accessible labels, text alternatives, non-color cues, text scaling, reflow, reduced motion, inclusive language, predictable navigation, and actionable errors/recovery.
- Test content changes as well as viewport changes: larger text, longer labels, localization, multiline controls, and expanded content must not cause clipping or loss of meaning.
- Keep platform-specific APIs contextual. Apply the underlying principle—adaptable text, safe content boundaries, and user control—without importing platform conventions into every web project.

## Behavioral contracts

A role is a promise: assigning it creates keyboard and focus obligations; it does not provide them. A component that looks right can still be behaviorally wrong. Prefer native elements (`button`, `a`, `select`, `input`, `table`, `dialog`, `details`, landmarks) and add ARIA only where native semantics cannot express the need—no ARIA is better than incorrect ARIA.

- **Composite widgets** (tablist, menu, listbox, grid, toolbar, radio group): one Tab stop; arrow keys move within; Home/End for longer sets; type-ahead for long lists. Use roving `tabindex` or `aria-activedescendant` consistently.
- **Focus is not selection.** Let selection follow focus only when the change is instant; if switching loads data or navigates, require Enter/Space (manual tab activation).
- **Menus:** the `menu` role is for application-style command menus with arrow-key behavior. Ordinary site navigation is a list of links inside `nav`, not a menu. A menu button exposes expanded state, opens on Enter/Space/Arrow, closes on Escape, and returns focus to its trigger.
- **Combobox:** focus stays in the input; arrows move through options; Escape dismisses without changing the value; Enter commits.
- **Table vs grid:** a native table is static and each interactive element in it is its own tab stop; use grid semantics only when cells are navigable/editable and you implement the full keyboard model.
- **Disclosure/accordion:** a real button with expanded state controls each region; accordion headers keep normal Tab order and heading semantics.
- **Dialog:** accessible name from its visible title; focus moves in, Tab is contained for modal dialogs, Escape closes, focus returns to the opener. Use alert dialog for urgent confirmations.
- **Carousel:** previous/next controls, a pause control for auto-rotation, and rotation stops on hover or focus.
- **Breadcrumb:** `nav` with an ordered list of links; current page marked with `aria-current="page"`.
- **Landmarks:** one `main`; label repeated landmark types distinctly.
- **Disabled:** use native disabled when the control is self-evident; keep it discoverable (`aria-disabled`, focusable) when users need to learn why it is unavailable, and explain the reason.
- Never leave focus on `body` after closing an overlay or deleting the focused item; avoid positive `tabindex`; keyboard shortcuts supplement, never replace, keyboard navigation.

## Measurable baselines

Text contrast 4.5:1 (3:1 for large text); non-text UI and meaningful graphic marks 3:1; content reflows at 320 CSS px without two-dimensional scrolling (except intentional data/code regions); text resizes to 200% without clipping; touch targets at least 24×24 CSS px, with roughly 44px preferred for primary touch controls. Announce dynamic results (loading completion, filter counts, errors) through live regions or focus moves, without announcing every skeleton; urgent errors and warnings may interrupt, while info and success should be announced politely. Hover styles are pointer-only enhancements—no essential information or action may depend on hover.

**RTL:** mirror layout, directional icons, and back/next navigation; do not mirror logos, media, clocks, checkmarks, or digit order within numbers.

## Interaction implementation checks

When using a dialog, drawer, sheet, menu, popover, or disclosure, specify intentional focus entry, logical reading order, an accessible name, keyboard containment where appropriate, Escape/close behavior, focus return, and background interaction control. Preserve these behaviors when the interaction transforms across widths; do not infer accessibility from the visual container alone.

For loading, empty, no-results, permission, error, retry, success, and disabled states, communicate the actual condition semantically and provide the appropriate recovery or next action. Verify state announcements, focus placement after updates, keyboard and touch access, text expansion, and reflow in the real composition. Mark runtime or specialist checks as needing manual verification when source inspection cannot prove them.
