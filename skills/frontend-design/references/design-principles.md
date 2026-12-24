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

Classify the current surface before choosing patterns. Useful contexts include marketing/product websites, portfolios, documentation, marketplaces, ecommerce, booking, CRM, admin, analytics, developer tools, enterprise, productivity, document, survey/form, settings/configuration, search/discovery, and operational interfaces. These are decision contexts—not templates—and influence density, navigation, hierarchy, imagery, components, and responsive behavior. Public-surface classes are reasoned in `websites.md`; application classes in `dashboards.md`.

**Goal before component.** Ask what the user is trying to accomplish before asking which component to use. A component is an implementation of a decision, not the decision: choose the pattern for the user goal (find, compare, act on many, complete a transaction, learn, configure), then the components that realize it. Decoration never drives architecture.

**Anti-homogenization.** The same reasoning must produce different results for different products. A portfolio should read as that person's work, a developer tool may stay dense, a luxury site may stay spacious, a creative site may intentionally break conventions. Do not converge every output on one system's aesthetic, including any external design system studied as provenance.

## Attention hierarchy

Emphasis is a budget. Usually one element or group per decision context earns high attention (the primary action or the key fact); supporting elements get medium attention; utilities and metadata should recede. Accent color on many elements at once—active navigation, badges, links, and the primary button all competing—destroys the signal. Put the most important content where reading begins (top-leading edge, adjusted for RTL), and use alignment and indentation to express relationships.

## Composition — building good hierarchy

Avoiding bad patterns is not enough; compose deliberately:

- **Focal point:** decide the one thing each view or section must communicate first, then create it through placement (where reading begins), scale contrast, and surrounding space together—not through color or effects alone.
- **Proportion:** use a small ladder of distinct type and spacing steps so differences read as intentional; adjacent steps that are too close look like mistakes. Weight and size interact—a large light heading and a small bold label can carry different kinds of emphasis.
- **Rhythm:** keep spacing consistent within repeated structures (lists, rows, sections of one kind) and vary it deliberately at real boundaries or for emphasis. Consistency lets users predict; variation must mean something.
- **Alignment and grouping:** share edges across regions, use indentation for subordination, and group by proximity and similarity before adding containers.
- **Color with purpose:** keep running text neutral; reserve accent for primary actions, selection, links, and status. Pair each surface role with its matching foreground role so contrast holds across themes.
- **Motion with purpose:** productive (brief, unobtrusive) motion for frequent task interactions—confirming a change, showing where something went, maintaining continuity; expressive motion only for occasional, meaningful moments. Never put motion on high-frequency actions where it delays work, and provide reduced-motion alternatives.
- **Brand expression** lives in the composition choices above, copy, imagery, and type—applied consistently—rather than in added decoration.

## Existing-system extraction

For an existing product, infer the system from evidence before designing: CSS variables, Tailwind/theme config, token files, component libraries, type/spacing/radius scales, borders, shadows, semantic colors, breakpoints, layout primitives, and shared components. Classify each apparent inconsistency as **intentional** (serves a context, e.g. denser admin type than marketing type), **legacy** (older convention still in use), **local exception** (deliberate one-off), or **accidental** (drift with no reason). Normalize only the accidental; preserve the intentional and local; treat legacy migration as out of scope unless requested.

## Content resilience

Design for real content, not ideal mock data. Check very short and very long values (names, company and project titles), missing or broken images, missing optional metadata, zero/one/hundreds of results, large and negative numbers, localization expansion, RTL, text scaling, validation and network errors, loading and partial loading, permission-restricted, disabled, archived, and deleted resources, and empty dashboards. Layouts should wrap or reflow rather than clip; truncation of essential content needs an accessible way to see the full value. Distinguish "no data yet", "no results for this query", and "data unavailable"—they need different messages and recovery.

## P1 — contextual judgment

Sparse is not automatically premium and dense is not automatically cluttered. Select density, navigation, cards, tables, side panels, imagery, and type scale based on the decisions users must make and the product category. Storytelling, marketplace discovery, service tasks, developer platforms, infrastructure, productivity, and operations need different compositions.

Choose page sections by the visitor's next decision—storytelling, search, discovery, comparison, workflow demonstration, evidence, pricing, technical explanation, proof, purchasing, or support. Do not default to a hero followed by three cards, a feature grid, testimonials, and a CTA.

For anti-pattern reasoning, see `anti-ai-patterns.md`. For component decisions, see `components.md` and `responsive-design.md`.

For semantic token and system-discipline guidance, see `components.md` and `accessibility.md`.

For product and surface context, see `websites.md`, `dashboards.md`, `forms.md`, and `tables.md`.
