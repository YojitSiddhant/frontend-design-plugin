# Audit Workflow

## Purpose

Inspect existing frontend work before proposing changes. The audit is evidence gathering, not redesign or implementation.

## Core rule

**Audit first. Modify nothing.**

During this workflow, do not edit code, change tokens, install dependencies, introduce libraries, replace components, redesign pages, commit, or push. If audit and implementation are requested together, complete this audit internally before any modification.

## 1. Establish scope

State exactly what is being audited: component, section, page, feature, workflow, breakpoint, related screens, or whole frontend. Do not expand scope silently. Inspect adjacent/shared code only when needed to explain the requested surface.

For an existing redesign, distinguish visual redesign from product/content scope change. Build a proportional preservation inventory of relevant routes/pages, sections/content, navigation destinations, actions, forms, filters/search, data-backed UI, workflows, integrations, states, permissions-related UI, and responsive capability. Record intentional canvas/background language and light/dark mode.

Load `design-principles.md` and `anti-ai-patterns.md`, then load only relevant specialized references such as `components.md`, `responsive-design.md`, `typography.md`, `spacing-layout.md`, `navigation.md`, `forms.md`, `tables.md`, `dashboards.md`, `websites.md`, and `accessibility.md`.

## 2. Classify the context

Identify the product/surface context, user role, primary goal, secondary tasks, interaction frequency, expertise, information density, and dominant interaction mode: consuming/storytelling, browsing, searching, comparing, operating, monitoring, editing, configuring, learning, or purchasing.

Use context to judge the interface; do not use it as a template.

## 3. Map implementation ownership

Inspect relevant routes and implementation before making visual judgments. Record the ownership chain across:

- page, route, and layout components
- feature and domain components
- shared components and primitives
- hooks and UI state management
- styling mechanism, utilities, themes, and tokens
- icon, form, table, navigation, overlay, and responsive primitives

Identify whether behavior belongs to a shared primitive before attributing a problem to the page.

## 4. Describe the existing language

Briefly document the current conventions for:

- color roles, surfaces, borders, and semantic states
- typography roles, scale, weight, line height, and density
- spacing rhythm, alignment, grouping, and optical adjustments
- radius and shape language
- elevation, overlays, and floating layers
- buttons, inputs, cards, tables, tabs, navigation, dialogs, drawers, menus, popovers, badges, and tooltips

Reason through `raw values → primitives → semantic roles → components → product composition`. Classify apparent inconsistencies as intentional, legacy, local exception, or accidental (see `design-principles.md`); flag only accidental drift where the existing system already provides an appropriate role; do not replace a working architecture because another system is preferred.

## 5. Audit hierarchy and density

Ask:

- What is understood first, and is that correct for the task?
- Is the primary action obvious without competing secondary actions?
- Are headings, content, metadata, and supporting information ordered clearly?
- Are grouping and progressive disclosure effective?
- Does density support scanning, comparison, frequency, expertise, and workflow complexity?
- Is whitespace helping hierarchy, or hiding relationships?

Do not assume sparse is premium or dense is cluttered.

## 6. Audit structure and visual treatment

Use the relevant references to inspect cards, containers, color, typography, spacing, alignment, shape, elevation, icons, actions, forms, tables, navigation, overlays, and motion.

For every suspected issue, ask what semantic, functional, interaction, grouping, or brand purpose the treatment serves. A card, gradient, pill, shadow, large heading, icon, badge, centered layout, or animation is not a defect merely because it exists.

For containers, ask whether the content is an independent object, independently browsable/comparable, needs an interaction boundary, represents a real layer, or would be clearer as typography, spacing, a row, section, or divider.

## 7. Audit reuse and states

Build a reuse map of applicable tokens, layouts, primitives, components, variants, hooks, responsive patterns, form controls, tables, and overlays.

Before suggesting new UI, check in this order:

1. Existing component
2. Existing variant
3. Composition of existing primitives
4. New domain component or pattern
5. New primitive only if genuinely required

Inspect relevant states: default, hover, focus, active, pressed, selected, checked, disabled, loading, read-only, invalid, success, expanded, collapsed, empty, no-results, permission, partial failure, and recovery. Not every component needs every state.

## 8. Audit responsive behavior and accessibility

Audit structural transformation, not just whether the layout fits. At relevant viewports and content conditions, record what remains, moves, stacks, scrolls, hides, becomes progressive disclosure, or becomes a drawer/menu. Consider mobile, tablet, desktop, orientation, text scaling, localization, long labels, touch, pointer, keyboard, and desktop parallel work where relevant.

Accessibility is P0. Inspect semantics, landmarks, behavioral contracts of custom widgets (see `accessibility.md`), labels, accessible names, keyboard access, focus visibility/order/management, contrast, non-color cues, text alternatives, text scaling, reflow, reduced motion, touch targets, errors, status, and disabled states. Separate source-confirmed findings from issues requiring runtime or manual verification; never claim compliance from source inspection alone.

## 9. Run the anti-AI review

Check for card soup, nested containers, excessive pills/radius, arbitrary gradients, pastel overload, unjustified giant type, shadows/glows/glass, icon spam, decorative badges or metrics, centered-everything, excessive whitespace, generic SaaS composition, repeated feature sections, copied dashboard structures, and decorative motion.

Only flag a treatment when its functional, semantic, structural, interaction, or brand justification is absent. See `anti-ai-patterns.md`; do not repeat its full knowledge base here.

## 10. Classify findings

Use one category:

- **Functional defect** — behavior does not work.
- **Responsive defect** — structure or interaction fails under relevant conditions.
- **Accessibility defect** — access, semantics, focus, contrast, or communication is materially impaired.
- **Consistency defect** — equivalent elements differ without reason.
- **Hierarchy defect** — emphasis conflicts with task or content importance.
- **Usability defect** — the task is unnecessarily difficult.
- **Design-system defect** — tokens, components, states, or ownership are misused or duplicated.
- **Anti-AI aesthetic smell** — treatment is arbitrary, generic, or decorative without justification.
- **Enhancement** — worthwhile improvement that is not a defect.

Assign severity only when warranted:

- **P0 Blocking** — prevents completion, creates serious accessibility/destructive risk, or is materially broken.
- **P1 High** — significant normal-use, responsive, accessibility, or usability problem.
- **P2 Medium** — clear inconsistency, hierarchy, maintainability, or design-quality issue.
- **P3 Low** — polish or limited-impact enhancement.

## 11. Preserve and bound the next phase

Explicitly record what should not change: valid brand language, token architecture, component patterns, navigation, density, tables, cards, business logic, permissions, and behavior outside scope.

Keep visual/interface findings separate from business logic. Do not recommend changing APIs, data models, permissions, or database behavior unless the frontend task genuinely requires it and evidence supports that conclusion.

End with the exact recommended scope for later design/implementation work. Do not prescribe replacement code or an implementation plan.

## Output contract

Produce a compact, implementation-ready report:

### Audit scope
What was inspected and what was intentionally excluded.

### Context and existing design language
Product/surface, user/task mode, implementation ownership, and current conventions.

### What is working
Patterns and behavior to preserve.

### Findings
For each meaningful finding: severity, category, evidence/location, confirmed or runtime-verification-needed status, problem, why it matters, and recommended direction.

### Reuse opportunities
Existing tokens, components, variants, primitives, hooks, layouts, and patterns.

### Responsive and accessibility findings
Only relevant confirmed or verification-needed findings.

### Anti-AI review
Only genuine unjustified treatments.

### Preservation constraints
What later work must not change.

### Recommended implementation scope
Exact next-phase boundaries, without replacement code.

## Completion test

Before finishing, confirm that the audit understood the task, stayed within scope, inspected ownership and existing conventions, identified reuse, considered states/responsiveness/accessibility, distinguished intentional design from defects, used evidence, named preservation constraints, avoided implementation, and is concise enough to act on.

Also inspect unjustified large gaps, hero/min-height/fixed-height use, card inflation, compounded spacing, semantic proximity, mobile spacing inheritance, and page-length impact. Inspect `rounded-full`, tag/chip/badge proliferation, semantic role, radius hierarchy, nested rounded surfaces, and mobile wrapping. Record responsive transformations—not just breakpoints—for navigation, tables, filters, toolbars, typography, overflow, touch, text scaling, and functional parity.
