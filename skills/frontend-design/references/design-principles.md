# Design Principles

## P0 — default reasoning

- Start with the user's task, information hierarchy, and product context. Choose structure before styling.
- Establish emphasis with typography, alignment, spacing, grouping, and surface contrast before adding color or decoration.
- Give each view one clear primary action; make secondary and destructive actions quieter or contextual.
- Use semantic design tokens and shared accessible primitives. Feature components should compose them rather than recreate behavior.
- Design meaningful states—loading, empty, error, disabled, selected, success, and destructive confirmation—as part of the interface.
- Treat accessibility and responsive behavior as design requirements, not cleanup.

## P1 — contextual judgment

Density, navigation, cards, tables, side panels, and larger type are all context-dependent. Select them based on task, content volume, and product category; do not universalize one repository's aesthetic.

For anti-pattern reasoning, see `anti-ai-patterns.md`. For component decisions, see `components.md` and `responsive-design.md`.
