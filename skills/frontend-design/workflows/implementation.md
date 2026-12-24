# Implementation Workflow

## Purpose

Convert an approved audit/design contract into production frontend code while preserving user requirements, business behavior, existing design language, accessibility, responsive behavior, and scope.

## Core rule

**Implement the contract. Do not redesign while coding.**

Use the outputs of `audit.md` and `design.md`. Do not reinterpret the task unless implementation evidence proves the approved design cannot work.

## 1. Establish inputs and precedence

Before editing, locate the explicit requirements, audit findings, preservation constraints, reuse map, approved design direction, implementation contract, existing components/tokens, responsive and state rules, accessibility requirements, technical/business constraints, and out-of-scope boundaries. If no design contract exists, perform minimum audit/design reasoning through the approved workflows first.

Resolve conflicts in this order:

1. Explicit user requirements
2. Functional and business correctness
3. Accessibility and interaction correctness
4. Approved preservation constraints
5. Approved design contract
6. Existing product/design-system consistency
7. Existing component architecture
8. Responsive requirements
9. Maintainability
10. Visual refinement
11. Implementation convenience

Implementation convenience never overrides correctness or approved decisions. If two higher-priority requirements conflict, stop and report the conflict.

## 2. Confirm scope and read before editing

List files likely to change, shared dependencies that may require modification, and files protected by scope or preservation constraints. Read every relevant route, component, primitive, hook, style, token, responsive utility, state path, loading/error path, accessibility path, and relevant test before editing.

Do not perform unrelated cleanup, broad refactors, library migrations, architecture changes, or opportunistic renaming.

## 3. Preserve behavior and the existing system

Protect existing API calls, data mapping, permissions, roles, business logic, validation, routing, state transitions, analytics, filtering, sorting, pagination, forms, submissions, confirmations, and loading/error behavior unless the contract explicitly changes them.

Treat the preservation contract as a permission boundary: visual simplification is not permission to delete content, routes, sections, navigation destinations, controls, datasets, workflows, or responsive capability. Preserve content that seems redundant and report a separate recommendation. Do not introduce decorative page/large-section backgrounds in new light mode without documented justification.

Preserve the project’s own semantic tokens, CSS variables, themes, typography, spacing, radius, elevation, colors, breakpoints, utilities, and component variants. Do not import Apple, Material, Carbon, Atlassian, shadcn, or production-site aesthetics.

When tokens exist, follow:

```text
raw values → primitives → semantic roles → component roles → product composition
```

Choose tokens by meaning. Extend the system only when the approved design genuinely needs a missing role, and make the smallest coherent extension.

## 4. Reuse before invention

Search the relevant project scope and use this order:

1. Existing component
2. Existing variant
3. Composition of existing primitives
4. New domain-specific component or pattern
5. New primitive only when genuinely necessary

Create boundaries for reusable, semantic, domain, or interaction responsibility—not merely because a visual block exists. Avoid both monolithic components and meaningless micro-components.

## 5. Implement structure before polish

Implement in this order:

1. Content and DOM order
2. Layout and composition
3. Component reuse/composition
4. Action hierarchy
5. Interaction behavior
6. Component and content states
7. Responsive transformation
8. Accessibility
9. Visual refinement
10. Approved motion

Translate approved hierarchy through content order, position, typography, spacing, alignment, surface contrast, and progressive disclosure. Preserve approved density; do not automatically add padding, enlarge controls, increase whitespace, or increase type.

## 6. Implement boundaries, actions, and workflows

Add cards or containers only when approved or semantically required. Do not add background, border, radius, or shadow wrappers merely to simplify CSS or separate every block.

Implement primary, secondary, tertiary, destructive, and navigational actions per decision context. Preserve button/link semantics, loading/disabled behavior, keyboard behavior, and destructive confirmation. Use the approved overlay type; do not silently replace a drawer with a modal or a popover with a dialog. Implement focus management, close/Escape behavior, viewport-safe scrolling, and appropriate outside interaction.

For forms, preserve values, labels, validation, submission, errors, required/optional, disabled/read-only behavior, and recovery. Implement approved grouping, sequence, selection model, progressive disclosure, mobile behavior, and keyboard interaction.

For tables and data grids, preserve sorting, filtering, selection, row actions, pagination, status, links, and keyboard behavior. Implement approved columns, density, alignment, scrolling, and mobile strategy; do not convert tables to cards merely because responsive work is difficult.

## 7. Implement states and feedback

Implement all relevant approved component states: default, hover, focus-visible, active, selected, checked, disabled, loading, read-only, invalid, success, expanded, and collapsed.

Implement relevant content states: loading, first use, empty, no results, no permission, partial/full failure, retry, success, long content, and missing data/images. Reuse existing state components. Match feedback to severity and persistence; do not place critical persistent information in a toast or use a dialog for minor validation.

## 8. Implement responsive behavior

Follow the approved transformation rules; do not implement “desktop, proportionally shrunk.” Explicitly implement stacking, reordering, hiding secondary information, progressive disclosure, navigation transformation, scrolling, drawer/menu changes, mobile sequencing, desktop parallel work, touch targets, and content reflow as required.

Preserve the primary task at each relevant viewport. Treat “desktop unchanged” as binding. Do not alter desktop behavior merely to simplify mobile implementation, and do not force desktop interaction onto mobile when structural transformation is approved.

Test long names, long labels, localization expansion, multiline content, larger text, empty values, and optional metadata. Avoid fragile fixed heights and do not truncate essential information without accessible recovery.

## 9. Implement accessibility and motion

Accessibility is P0. Use semantic elements, correct button/link semantics, labels, accessible names, heading structure, landmarks, keyboard interaction, visible focus, logical order, dialog focus management, non-color cues, existing contrast-compatible tokens, status/error communication, reduced-motion support, touch targets, reflow, and text scaling. Prefer native elements and existing accessible primitives; any custom role must implement its full keyboard/focus contract (see `accessibility.md`).

Implement motion only when approved or clearly needed to explain state or spatial change. Do not add animation as polish by default; respect reduced motion and avoid delaying or obscuring work.

Reuse the existing icon library, keep sizing and visual language consistent, and give icon-only controls accessible names. Do not add decorative icon spam.

## 10. Apply implementation gates

During coding, reject accidental introduction of unnecessary cards, nested containers, arbitrary gradients, pastel accents, excessive radius, pills everywhere, arbitrary shadows/glow/glass, icon boxes, decorative badges, meaningless metrics, giant headings, excessive whitespace, generic SaaS structures, or unnecessary motion.

For every new treatment ask: **Was this required by the approved design or existing product language?** If not, remove it or document a justified exception. Compare adjacent UI to prevent style drift.

Do not fabricate metrics, labels presented as real data, user information, statuses, API fields, or database fields. Do not change backend APIs, schemas, authentication, permissions, or business rules by default.

## 11. Handle constraints and test proportionally

If a minor implementation detail differs, choose the smallest solution consistent with the contract. If a shared primitive, accessibility issue, business rule, missing data, or responsive limitation requires a material design change, stop and report it rather than silently redesigning or expanding scope.

Run focused checks proportional to the change: typecheck, targeted lint, relevant unit/component/integration tests, or a build when justified. Do not run every expensive check for a tiny change, but do not skip meaningful tests for changed behavior.

## 12. Review the diff and hand off

Inspect the final diff for accidental deletions, unrelated changes, duplicated styles/components, unused imports, dead/debug code, new raw values, broken responsive rules, missing states, changed business behavior, accidental copy changes, temporary comments, and console logs. Keep the diff proportional and clean.

Build success proves compilation, not visual hierarchy, responsive quality, accessibility, or interaction correctness. Remaining uncertainty belongs to `verification.md`.

## Output contract

Report concisely:

### Implemented
What changed.

### Files changed
Exact files.

### Reused
Existing components, tokens, variants, hooks, and patterns.

### New
Any new component, token, or pattern and why it was necessary.

### Preserved
Important behavior and design intentionally left unchanged.

### Responsive
Structural transformations implemented.

### Accessibility
Relevant behavior implemented.

### States
Component and content states implemented.

### Tests/checks
Commands or checks run and their results.

### Deviations
Any deviation from the design contract and its reason.

### Verification handoff
What `verification.md` must specifically inspect.

## Completion test

Before handoff, confirm that the approved contract and user constraints were implemented, business behavior and scope were preserved, reuse preceded invention, semantic tokens were used, states/responsive/accessibility requirements exist, the anti-AI gate passed, focused checks ran, the diff was reviewed, and all remaining uncertainty is explicit for verification.

Inspect arbitrary large spacing, unnecessary `min-h-screen` or fixed heights, duplicated gaps, repeated `rounded-full`, and missed token reuse. Confirm the approved transformation is real at intermediate widths: navigation, filters, tables, toolbars, cards, typography, overflow, touch behavior, and functional parity adapt as specified.
