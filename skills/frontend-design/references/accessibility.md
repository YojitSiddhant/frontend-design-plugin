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
