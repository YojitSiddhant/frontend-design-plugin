# Accessibility

## P0 — component quality

- Use semantic HTML and programmatically associated labels, descriptions, and errors.
- Make all actions keyboard reachable with logical order, visible `:focus-visible` treatment, and appropriate target sizes.
- Manage focus when dialogs, popovers, drawers, menus, and panels open or close; provide an obvious escape/close path.
- Expose expanded, selected, checked, pressed, disabled, loading, and invalid states through semantics as well as visuals.
- Never communicate meaning through color alone; pair status with text, shape, icon, or position.
- Respect `prefers-reduced-motion`; motion should explain state changes and remain optional.
- Keep contrast, text resizing, zoom, long labels, errors, and overflow in the design review.

Accessibility belongs in primitives and component APIs, not as a final visual pass. Test real compositions, not only isolated stories.

Search, filters, date pickers, menus, drawers, and responsive navigation need the same keyboard, focus, labeling, and state discipline as forms and dialogs.
