# Anti-AI Patterns

## Decision rule

Do not ban a visual treatment because it exists. Ask: does it improve hierarchy, comprehension, interaction, branding, or task completion? If not, remove it and prefer typography, spacing, alignment, rows, dividers, restrained surfaces, or semantic color.

## Common smells

For each smell, first check product context and content purpose. The correct rule is not “never use it”; the rule is “justify the decision.”

- **Card soup / excessive containers:** fragments relationships and makes every datum compete. Use sections, rows, spacing, or a selective surface; cards remain useful for bounded settings, summaries, or products.
- **Excessive pills, badges, and rounded corners:** makes status and actions visually loud and interchangeable. Reserve them for compact status, category, count, or genuinely round controls.
- **Arbitrary gradients, pastel overload, or gradient text:** adds decoration without hierarchy and weakens semantic color. Use brand color or a controlled focal treatment only when it communicates identity or emphasis.
- **Meaningless oversized typography:** consumes space without improving understanding. Scale type to content importance, reading distance, and surface context.
- **Excessive shadows, glows, or glassmorphism:** reduces clarity and implies elevation everywhere. Prefer borders and surface contrast; reserve elevation for floating layers.
- **Icon spam or decorative badges:** increases scanning cost and ambiguity. Use icons for recognizable actions, objects, status, or navigation; label unfamiliar concepts.
- **Centering everything:** weakens reading flow and action alignment. Align to the task, content edges, and surrounding landmarks.
- **Excessive whitespace:** can hide relationships and reduce useful density. Use whitespace to group and prioritize, not to make every screen feel like a landing page.
- **Generic SaaS dashboard composition:** imports a familiar shell without understanding the product. Derive landmarks, navigation, and content structures from the user's workflow.
- **Decorative motion:** distracts when it does not explain a state change. Keep motion short, reversible, and respectful of reduced-motion preferences.
- **Destructive simplification:** removes useful content or functionality to make a redesign look cleaner. Preserve product scope and recommend reductions separately.
- **Decorative background invention / premium beige syndrome:** adds cream, beige, warm-white, pastel, tinted, or gradient page/section surfaces without user, brand, semantic, functional, or accessibility justification. In new light-mode work, use a white canvas by default.
- **Alternating section-color template:** cycles white and tinted bands to manufacture hierarchy. Prefer structural hierarchy; preserve an intentional existing system.

- **Accent everywhere:** active navigation, badges, links, and the primary action all compete in the brand color. Spend high attention on one element per decision context.
- **Behaviorally hollow components:** something that looks like tabs, a menu, a combobox, or a dialog without the keyboard/focus contract (see `accessibility.md`).
- **Tooltip as crutch:** essential explanation hidden in hover-only tooltips.
- **Borrowed-system homogenization:** importing one design system's look (or any famous product's) into an unrelated product, or making every output converge on the same composition.
- **Ideal-data design:** layouts that only work with perfect short content and fully populated data.

These are review prompts, not rigid prohibitions. See `design-principles.md`, `dashboards.md`, and `websites.md` for context-specific exceptions.

## Design-system discipline

AI-looking interfaces often result from independent local decisions: arbitrary radius, spacing, colors, action emphasis, icons, gradients, states, dialogs, and one-off components. Use semantic roles, tokens, component purpose, explicit states, reusable behavior, accessibility, content standards, responsive rules, and controlled extension to remove arbitrary variation while preserving intentional variation from product context.

## Decision prompts

- **Card/container:** What independent object, interaction boundary, grouping, or layer does it represent?
- **Gradient/color:** What brand, semantic, hierarchy, campaign, or conceptual purpose does it serve?
- **Page background:** Is this an intentional existing or explicitly requested surface, or is it merely decorative? If new light mode, why is it not white?
- **Pill/radius:** Is it a meaningful filter, tag, status, toggle, or coherent shape-language decision?
- **Large type:** Does the content deserve dominant emphasis?
- **Shadow/elevation:** What spatial relationship does it communicate?
- **Icon:** Does it improve recognition, or merely fill space?
- **Whitespace:** Does it improve grouping, focus, pacing, or readability?
- **Motion:** What change or spatial relationship does it explain?
- **Badge/statistic:** Does it communicate real status, category, evidence, or value?

If removing the treatment does not reduce meaning or task quality, prefer the simpler structural solution.

## Pre-approval review

- What is the user's primary task, and what must be understood first?
- Why is this content inside a card? Would spacing, alignment, typography, a row, section, or divider work better?
- Why is this color, radius, icon, heading size, whitespace, or animation present?
- Does the statistic or promotional element communicate something real?
- Does this section exist because the product needs it, or because generic AI templates commonly generate it?
- Does the mobile layout structurally adapt?
- Does the result feel specific to this product without imitating another brand?
- Could any decorative element be removed without losing meaning?

## Pill, tag, and radius discipline

Capsule geometry is a semantic component treatment, not a default polish layer. Before using `rounded-full`, identify whether the element is actually a tag, status, compact filter, selected value, removable token, badge/lozenge, or an established product-specific control. Ordinary navigation, headings, metadata, technologies, skills, and buttons should not become pills merely because the shape looks finished.

Distinguish tags, statuses, badges/counts, filters, buttons, navigation, metadata, and plain text. Tags should improve recognition, categorization, or navigation; a wall of tags creates cognitive noise. Audit repeated `rounded-full`, capsule controls, decorative badges, pill-on-card-on-rounded-container nesting, mobile wrapping, and visually indistinguishable filters/actions. Review radius by role rather than rounding every surface. If removing a pill does not reduce meaning or task quality, prefer typography, spacing, alignment, a row, divider, or restrained radius.
