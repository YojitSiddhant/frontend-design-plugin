# Design Principles

## Unified reasoning model

Reason before styling. Move through this sequence, adapting it to the task:

1. Understand the product, surface, user role, goal, information architecture, existing design language, components, tokens, and technical constraints.
2. Identify the dominant interaction mode: storytelling/consuming, browsing, searching, comparing, operating, monitoring, editing, configuring, learning, or purchasing.
3. Establish information hierarchy: what must be understood first, what supports it, what is metadata, what can be disclosed progressively, and what must not compete.
4. Choose density from task frequency, information quantity, comparison needs, expertise, device, viewport, product category, and workflow complexity.
5. Understand the existing design system before inventing styling.
6. Select semantic roles and components, then compose the interface.
7. Define action hierarchy, interaction states, feedback, and recovery.
8. Transform the design across viewports, content sizes, and input methods.
9. Validate accessibility and run the anti-AI review.

This sequence is a reasoning aid, not a rigid checklist or visual template.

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
- Preserve the governing philosophy: **remove arbitrary variation; preserve intentional variation**.

## Priority and conflict model

When guidance conflicts, prioritize:

1. User task and usability
2. Accessibility and interaction correctness
3. Existing product/design-system consistency
4. Information hierarchy and content clarity
5. Responsive behavior
6. Semantic component correctness
7. Product/category conventions
8. Task-appropriate density
9. Brand personality
10. Visual refinement
11. Decoration, novelty, and trends

Visual novelty must not override task clarity, accessibility, interaction correctness, or product consistency.

## Existing versus new projects

For an existing project, audit first, preserve its tokens and component language, reuse established patterns, and minimize unrelated redesign. A visual redesign changes presentation; it does not authorize a product or content-scope change. Preserve routes, pages, meaningful sections/content, navigation destinations, actions, data, workflows, integrations, states, permissions-related UI, and mobile/desktop capability unless the user explicitly authorizes removal or reduction.

### Content & feature preservation contract

Before a substantial existing-product redesign, inventory the relevant surface proportionally: routes/pages, sections and content blocks, navigation destinations, forms, CTAs/links, interactive controls, filters/search, tables, data-backed UI, workflows, integrations, states, permissions, and responsive-specific capability. A small component change needs only a local inventory; a whole portfolio or dashboard needs the relevant product surface.

Record this as a binding contract. Restyling, regrouping, reordering, disclosure, and presentation-only consolidation are allowed when behavior and information remain reachable. Deletion, truncation, dataset reduction, hiding essential content, or removing functionality is out of scope by default. If removal seems beneficial, preserve it and make a separate recommendation clearly labeled as such. Visual simplification must never silently become product simplification.

For new light-mode work without an established brand direction, use `#ffffff` (or the semantic true-white canvas token) as the page/canvas default. For an existing product, preserve an intentional established canvas/background system unless the user requests a change.

Non-white page or large-section surfaces require a real justification: explicit user direction, existing brand/design language, an existing semantic token, dark mode, functional state, product convention, media/readability need, or hierarchy that structure cannot solve. “Premium,” “modern,” “warm,” or “visual interest” alone is insufficient. Prefer typography, spacing, alignment, grouping, borders, dividers, composition, and whitespace before inventing decorative surfaces. This does not prohibit semantic component surfaces such as inputs, code, tables, overlays, charts, status states, or media containers, and accessibility outranks the default.

## Product and surface context

Classify the current surface before choosing patterns. Useful contexts include marketing/product websites, marketplaces, ecommerce, booking, CRM, admin, analytics, productivity, document, survey/form, settings/configuration, search/discovery, and operational interfaces. These are decision contexts—not templates—and influence density, navigation, hierarchy, imagery, components, and responsive behavior.

## P1 — contextual judgment

Sparse is not automatically premium and dense is not automatically cluttered. Select density, navigation, cards, tables, side panels, imagery, and type scale based on the decisions users must make and the product category. Storytelling, marketplace discovery, service tasks, developer platforms, infrastructure, productivity, and operations need different compositions.

Choose page sections by the visitor's next decision—storytelling, search, discovery, comparison, workflow demonstration, evidence, pricing, technical explanation, proof, purchasing, or support. Do not default to a hero followed by three cards, a feature grid, testimonials, and a CTA.

For anti-pattern reasoning, see `anti-ai-patterns.md`. For component decisions, see `components.md` and `responsive-design.md`.

For semantic token and system-discipline guidance, see `components.md` and `accessibility.md`.

For product and surface context, see `websites.md`, `dashboards.md`, `forms.md`, and `tables.md`.
