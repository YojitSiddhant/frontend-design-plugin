# Design Workflow

## Purpose

Convert user requirements, audit evidence, existing product language, and frontend constraints into an implementation-ready design direction without writing production code.

## Core rule

**Design from evidence, not aesthetic impulse.** Begin with task, content, hierarchy, existing language, interaction requirements, and constraints—not cards, gradients, shadows, radius, icons, or trends.

## 1. Establish inputs and scope

Use, where available:

- explicit user requirements and provided visuals
- audit findings, preservation constraints, and reuse map
- existing tokens, components, responsive conventions, and interaction patterns
- business, permission, data, and technical constraints

State the design scope: component, section, page, modal, mobile adaptation, workflow, or related screens. Preserve everything outside scope unless a shared dependency must change. If no audit exists, perform the minimum necessary audit using `audit.md` before designing.

## 2. Resolve priorities

Use this order:

1. Explicit user requirements
2. Functional and business requirements
3. Accessibility and interaction correctness
4. Audit preservation constraints
5. Existing product/design-system consistency
6. Information hierarchy and content clarity
7. Responsive behavior
8. Semantic component correctness
9. Product/category conventions
10. Task-appropriate density
11. Brand personality
12. Visual refinement
13. Decoration, novelty, and trends

If explicit requirements conflict, surface the conflict rather than guessing. Inspiration may inform structure or personality but cannot override explicit constraints.

## 3. Write the preservation contract

Before proposing changes, record what remains unchanged: business logic, APIs, permissions, data, routes/pages, meaningful content/sections, brand colors, typography, tokens, component library, navigation, actions, forms, filters/search, workflows, desktop behavior, shared components, spacing language, and interaction patterns. Treat this contract as binding implementation input. A redesign does not authorize deletion, dataset reduction, truncation, or functionality removal; preserve questionable items and make separate recommendations.

For new light-mode work without brand direction, use a white page/canvas by default. For existing products, preserve intentional backgrounds and dark mode. Any new non-white page/large-section surface needs a user, brand, semantic, functional, readability, or strong product-convention reason; try structural hierarchy first. Component surfaces remain semantic and accessibility-led.

## 4. Understand task and context

Identify the user role, primary and secondary tasks, frequency, urgency, decision information, product/surface category, and dominant mode: consuming, browsing, searching, comparing, operating, monitoring, editing, configuring, learning, or purchasing.

Optimize the primary task first. Classify the surface without turning the classification into a template.

## 5. Define content and hierarchy

Determine what belongs together, what must remain visible, what can be reordered or progressively disclosed, what requires comparison or scanning, and what requires explanation.

Specify:

- primary information
- supporting information
- metadata
- primary, secondary, tertiary, navigational, and destructive actions
- optional and progressively disclosed information

Decide what the user should notice first, second, and third. Use position, typography, alignment, spacing, ordering, and surface contrast before decoration.

## 6. Choose density and composition

Select compact, balanced, spacious, or editorial direction from task frequency, information quantity, comparison needs, expertise, viewport, product category, and workflow complexity. Sparse is not automatically premium and dense is not automatically cluttered.

Choose structure from content purpose: storytelling, search, discovery, comparison, workflow demonstration, evidence, pricing, technical explanation, proof, purchasing, or support. Do not default to a generic hero/cards/features/testimonials composition.

## 7. Reuse the existing system

First identify applicable tokens, colors, typography, spacing, radius, primitives, components, variants, state patterns, and responsive conventions. Prefer:

1. Existing component
2. Existing variant
3. Composition of existing primitives
4. New domain-specific component or pattern
5. New primitive only when genuinely necessary

Decide the user goal and pattern before the component (see `components.md` selection criteria). For every major choice, state its semantic role, behavioral contract, interaction purpose, required states, responsive behavior, and accessibility implications. Preserve existing project language unless the audit provides a justified reason to change it.

## 8. Justify boundaries and actions

Before using a card or container, ask whether it represents an independent object, browsable/comparable item, interaction boundary, distinct transaction, grouping relationship, or real elevated layer. Otherwise prefer typography, spacing, alignment, rows, sections, or dividers.

Define action hierarchy per decision context. Use buttons for actions and links for navigation where semantics support it. Use dialogs for focused interruptions, drawers/side panels when context should remain visible, popovers/menus for brief local interaction, and tooltips only for supplementary non-actionable explanation. Avoid unnecessary nested overlays.

## 9. Design forms and data structures

For forms, define sequence, grouping, labels, help, selection model, required/optional/read-only/disabled behavior, validation, recovery, progressive disclosure, text expansion, mobile layout, and keyboard behavior.

For data, choose table, data grid, list, grouped rows, cards, or another structure based on comparison, scanning, selection, filtering, sorting, status, and row-action needs. Do not replace a useful table with cards for fashion.

## 10. Define states, feedback, and interaction

Design relevant component states: default, hover, focus, active, pressed, selected, checked, disabled, loading, read-only, invalid, success, expanded, and collapsed.

Design page/content states: loading, first use, empty, no results, no permission, unavailable, partial failure, full failure, retry, success, long content, and text expansion. Check content resilience against real, not ideal, data (see `design-principles.md`).

Choose feedback by severity and persistence: inline validation, inline/section message, banner, toast, dialog, or progress. Preserve user input after failure and provide recovery where possible.

## 11. Define responsive and accessible behavior

Do not shrink desktop into mobile. For each relevant viewport and content condition specify what remains, moves, stacks, wraps, scrolls, hides, becomes progressive disclosure, becomes a drawer/menu, or becomes sequential. Preserve the primary task.

Consider mobile, tablet, desktop, landscape, touch, pointer, keyboard, text scaling, localization, long content, reflow, and desktop parallel workflows where relevant.

Design accessibility in now: semantic structure, labels, focus, keyboard interaction, contrast, non-color cues, accessible names, text scaling, reflow, reduced motion, touch targets, error recovery, and status communication. If the design cannot be made accessible without changing its structure, change the design.

## 12. Apply the anti-AI gate

For every significant visual treatment ask:

- What boundary does this card/container justify?
- What purpose does this color or gradient serve?
- What semantic role does this pill or radius express?
- Why does this content deserve large typography?
- What spatial relationship does this elevation communicate?
- Does this icon improve recognition?
- Does this badge or statistic communicate real status or evidence?
- What grouping, focus, or readability purpose does this whitespace serve?
- What change does this motion explain?
- Does centered composition serve the content?

If no meaningful answer exists, remove or simplify it. Preserve intentional variation from product context, content, imagery, density, brand, and interaction needs. Do not ban these treatments mechanically.

## 13. Select a direction

Choose the strongest direction supported by the requirements, audit, product context, and existing language. Do not generate variants automatically. Offer alternatives only when requested or when evidence leaves a genuinely material decision unresolved.

Record concise reasoning for significant decisions, such as table versus cards, drawer versus dialog, preserving colors, mobile transformation, component reuse, new-component justification, or compact density. Do not document every pixel choice.

## Design output contract

Produce an implementation-ready design brief:

### Design scope
What is changing and what is excluded.

### Requirements and preservation contract
User requirements, constraints, and what must remain unchanged.

### Context and primary task
Product/surface, user role, dominant mode, and task priority.

### Information hierarchy and content structure
What appears first, what supports it, what is metadata, and what is disclosed.

### Density and composition direction
Why the chosen density and section structure fit the task.

### Component and token plan
Existing tokens/components to reuse, compositions to build, and any justified new component.

### Actions, interactions, and feedback
Action hierarchy, overlays, states, validation, loading, empty, error, success, and recovery behavior.

### Responsive behavior
Viewport-specific structural transformations and content priorities.

### Accessibility requirements
Semantic, keyboard, focus, contrast, text, reflow, motion, and input requirements.

### Anti-AI constraints
Treatments removed, constrained, or retained with justification.

### Decision record
Only significant design decisions and their reasons.

### Implementation contract
Change, preserve, reuse, structure, interaction, states, responsive rules, accessibility requirements, anti-AI constraints, and out-of-scope boundaries.

## Completion test

Before approving the design, confirm that it solves the user’s request, respects the audit, preserves valid existing design, makes the primary task clear, establishes hierarchy and density, reuses components, justifies new components and boundaries, defines actions and states, specifies responsive and accessible behavior, rejects arbitrary decoration, allows product-specific variation, and gives implementation precise boundaries.

Do not write production code. Small pseudo-structure is allowed only to clarify composition. Detailed implementation belongs in `implementation.md`.

Record task-driven density, section rhythm, grouping, internal versus external spacing, token reuse, and meaningful desktop/mobile spacing differences. Record radius roles and the semantic justification for tags, statuses, filters, badges, or capsules. For each major region, record desktop → intermediate → narrow transformation and why content is kept, reordered, disclosed, scrolled, substituted, or hidden.
