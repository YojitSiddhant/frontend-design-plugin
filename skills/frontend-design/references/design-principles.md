# Design Principles

## P0 — default reasoning

- Start with the user's task, information hierarchy, and product context. Choose structure before styling.
- Identify the primary user mode before choosing hierarchy: storytelling, browsing, searching, comparing, operating, editing, configuring, learning, or purchasing. Hierarchy must follow the primary task.
- Establish emphasis with typography, alignment, spacing, grouping, and surface contrast before adding color or decoration.
- Give each view one clear primary action; make secondary and destructive actions quieter or contextual.
- Use semantic design tokens and shared accessible primitives. Feature components should compose them rather than recreate behavior.
- Design meaningful states—loading, empty, error, disabled, selected, success, and destructive confirmation—as part of the interface.
- Treat accessibility and responsive behavior as design requirements, not cleanup.
- Let content lead the hierarchy: specific headings, labels, CTA wording, metadata, explanatory copy, and meaningful imagery should come before decorative UI. Do not invent statistics, testimonials, badges, or metrics to fill space.
- Brand personality is a combination of typography, density, spacing, imagery, copy, motion, shape, navigation, composition, and interaction—not a color or visual effect.
- Treat a design system as a way to create decision consistency, not identical visual layouts. Preserve semantic roles, interaction behavior, component states, accessibility, token meaning, terminology, and familiar behavior while allowing contextual differences in density, navigation, composition, and brand expression.
- Prefer intentional variation from product context, content, imagery, composition, density, and interaction needs; constrain arbitrary variation in local values, states, and component behavior.

## P1 — contextual judgment

Sparse is not automatically premium and dense is not automatically cluttered. Select density, navigation, cards, tables, side panels, imagery, and type scale based on the decisions users must make and the product category. Storytelling, marketplace discovery, service tasks, developer platforms, infrastructure, productivity, and operations need different compositions.

Choose page sections by the visitor's next decision—storytelling, search, discovery, comparison, workflow demonstration, evidence, pricing, technical explanation, proof, purchasing, or support. Do not default to a hero followed by three cards, a feature grid, testimonials, and a CTA.

For anti-pattern reasoning, see `anti-ai-patterns.md`. For component decisions, see `components.md` and `responsive-design.md`.

For semantic token and system-discipline guidance, see `components.md` and `accessibility.md`.
