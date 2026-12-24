# Verification Workflow

## Purpose

Determine whether an implementation is actually complete and correct against the original request, audit evidence, approved design contract, implementation contract, existing behavior, and relevant frontend states.

## Core rule

**A passing build is not proof of a correct frontend.** Compilation does not prove hierarchy, spacing, visual fidelity, responsive behavior, accessibility, interaction correctness, state completeness, or preservation of constraints.

## 1. Establish inputs and scope

Consume, where available:

- original user request and explicit constraints
- screenshots or references
- audit findings and preservation constraints
- approved design and implementation contracts
- changed files and implementation report
- reuse map, known deviations, and test results

Match verification depth to scope: keep a small component review local, inspect a full page and its states for a page redesign, and verify representative high-risk consumers when a shared primitive changed. Do not under-verify broad changes or over-verify an isolated change without reason.

## 2. Build a traceability map

For each important requirement, trace:

```text
user requirement → audit evidence → design decision → implementation → verification evidence
```

Explicit constraints such as unchanged desktop, preserved colors, removed backgrounds, retained content, or mobile card count must be directly verified. Do not mark complete while an important requirement is unverified.

## 3. Inspect the final diff first

Before runtime or visual approval, inspect the diff for unexpected files, unrelated changes, deletions, changed business logic, APIs, permissions, raw styling values, duplicate components/styles, unused imports, dead/debug code, temporary comments, console logs, unnecessary dependencies, and backend/schema changes.

If scope or preservation constraints are violated, fail or route the issue before visual approval.

## 4. Verify preservation and behavior

Confirm protected desktop behavior, business logic, APIs, data mapping, permissions, content, colors, typography, navigation, filters, sorting, forms, tables, existing component patterns, and unrelated pages remain unchanged where required.

For a substantial redesign, compare the relevant before/after preservation inventory. Check routes/pages, meaningful sections/content, navigation destinations, actions, forms, filters/search, links, data-backed UI, workflows, integrations, states, permissions-related UI, and responsive capability. Counts can support large-surface traceability but are not mandatory for tiny changes. Any meaningful item removed, hidden, truncated, or reduced without explicit authorization is a preservation regression and normally blocks `PASS`.

Test relevant actions: navigation, submission, search, filtering, sorting, pagination, selection, tabs, overlays, save/cancel, destructive confirmation, retry, keyboard activation, and state transitions. Verify that visual changes did not break behavior.

## 5. Verify rendered hierarchy, density, and structure

Inspect the actual result, using browser/runtime inspection or screenshots when available. Confirm:

- intended primary information is noticed first
- the primary task and action are clear
- secondary actions and metadata do not compete
- content order and grouping are correct
- density matches the approved design and existing product language
- row heights, control sizes, padding, gaps, whitespace, and section rhythm are appropriate
- alignment and optical balance are sound
- cards, containers, borders, surfaces, and shadows have justified roles
- typography wraps, truncates, and scales appropriately
- color roles, contrast, status, selection, and brand language remain correct
- icons are meaningful, aligned, consistent, and accessible when icon-only

Source inspection alone cannot prove rendered alignment, clipping, hierarchy, spacing, or viewport behavior. If visual inspection is unavailable, report that limitation.

## 6. Verify components, actions, overlays, and content states

Confirm reuse followed the hierarchy of existing component, variant, primitive composition, domain component, then new primitive only when necessary. Flag unnecessary duplicates, but do not reject reuse when semantics differ.

Verify relevant component states: default, hover, focus-visible, active, selected, checked, disabled, loading, read-only, invalid, success, expanded, and collapsed.

Verify relevant content states: loading, first use, empty, no results, no permission, partial/full failure, retry, success, long content, and missing data/images.

For forms check labels, order, grouping, required/optional meaning, validation, error placement, recovery, entered-value preservation, disabled/read-only behavior, keyboard use, responsive stacking, long labels, and submission/loading.

For tables check alignment, hierarchy, density, sorting, filtering, selection, row actions, status, loading, empty/no-results, keyboard behavior, and responsive strategy. For overlays check type, open/close, Escape, focus management and return, outside interaction, viewport fit, scrolling, action hierarchy, mobile behavior, and nested-overlay risks.

## 7. Verify responsive and mobile behavior

When layout behavior changed, test representative widths around actual transitions rather than only one desktop and one mobile endpoint. Consider narrow/wide mobile, intermediate/tablet, desktop, wider desktop, and landscape where relevant.

At each relevant width verify that the primary task remains accessible, content does not clip, controls do not overlap, text remains readable, navigation transforms correctly, tables remain usable, overlays fit, actions remain reachable, scrolling is intentional, hidden content is appropriately hidden, and content order remains logical.

Treat hiding as high scrutiny: narrow width alone is not sufficient justification. Confirm important content and actions remain reachable through reflow, disclosure, scrolling, drawers/sheets, menus, or an equivalent path.

Specifically look for half-visible cards, horizontal overflow, clipped text, fixed-height failures, crowded controls, broken swipe areas, inaccessible navigation, modal/drawer overflow, and keyboard/input overlap. Test long labels, multiline content, localization-like expansion, larger text, missing optional metadata, missing images, zero/one/many results, extreme numbers, and reflow where practical.

## 8. Verify accessibility and motion

Accessibility is P0. Verify relevant semantics, headings, landmarks, labels, accessible names, button/link semantics, role behavioral contracts (composite-widget arrow keys, menu vs navigation, grid vs table, dialog focus), keyboard navigation, visible focus, logical order, dialog focus behavior, contrast, non-color cues, status/error communication, text scaling, reflow, reduced motion, and touch targets.

Use `Verified` only for directly tested or inspectable behavior. Mark specialist/manual checks as `Needs manual verification`; do not claim full WCAG compliance without testing to that standard.

If motion exists, confirm that it communicates meaningful state or spatial change, does not delay or hide work, and respects reduced motion. Lack of animation is not a defect.

## 9. Run the anti-AI and data-safety gates

Review the implemented result for newly introduced card soup, nested containers, excessive pills/radius, arbitrary gradients, pastel overload, giant meaningless type, shadows/glow/glass, icon spam, decorative badges, fake metrics, excessive whitespace, generic SaaS composition, unnecessary centered layouts, and decorative motion.

Also fail or route for review invented decorative page/large-section backgrounds in light mode without user, brand, semantic, functional, readability, or strong product-convention justification. Reject alternating white/beige/cream/pastel/tinted bands used only to manufacture hierarchy; preserve intentional existing backgrounds, dark mode, semantic component surfaces, and accessibility-required contrast.

For each suspicious treatment ask whether it has a functional, semantic, structural, interaction, or brand purpose. Flag or fail only when the justification is absent; do not fail intentional product-specific design.

Confirm that no metrics, statuses, names, prices, API values, fields, records, or counts were fabricated. Static examples are acceptable only when clearly intended as copy or fixtures. Check that no unapproved backend, schema, authentication, permission, or business-rule changes were introduced.

## 10. Run proportional technical checks

Use existing project scripts where possible. Run checks proportional to scope and blast radius: typecheck, targeted lint, relevant unit/component/integration tests, and a build when justified. Broader checks are appropriate for shared or high-risk changes; do not install unnecessary dependencies or run expensive suites without reason.

Do not dismiss test failures without determining whether they are caused by the change, pre-existing, environmental, or confirmed unrelated. If uncertain, report the uncertainty.

## 11. Route failures and fix safely

Classify failures as:

- **Audit failure** — an important existing constraint or reality was missed.
- **Design failure** — the approved design is incomplete or incorrect.
- **Implementation failure** — the design is sound but code does not implement it faithfully.
- **Verification limitation** — available tools cannot prove the requirement.

Do not solve every failure by redesigning. When correction is allowed: record evidence, classify the failure, fix only the failing implementation, rerun relevant checks, reverify affected behavior and visual risk, and inspect nearby regressions. Route design changes back to Design and missed constraints back to Audit.

## 12. Use an explicit verdict

- **PASS** — required behavior and design are verified with no blocking or high-impact unresolved issues.
- **PASS WITH NOTES** — requirements are satisfied, with only minor observations or clearly stated non-blocking verification limitations.
- **FAIL** — an important requirement, preservation constraint, behavior, accessibility need, or design condition is not satisfied.

Do not use PASS when critical verification was unavailable; use PASS WITH NOTES only when the limitation is non-critical and explicit, otherwise FAIL.

## Output contract

Produce a concise report:

### Status
PASS, PASS WITH NOTES, or FAIL.

### Scope verified
What was checked and what was excluded.

### Requirements and preservation
Explicit requirements and confirmed unchanged constraints.

### Functional verification
Relevant actions and results.

### Visual verification
Hierarchy, spacing, alignment, density, typography, color, containers, and fidelity.

### Responsive verification
Widths, transitions, mobile behavior, text/content resilience, and transformations checked.

### Accessibility and states
Verified behavior, required states, and manual-verification items.

### Anti-AI review
Any unjustified treatments introduced.

### Technical checks
Commands/checks and results.

### Regressions
Affected consumers or nearby behavior inspected.

### Findings
Only remaining issues, each with severity and evidence.

### Limitations
Anything not verified or only inferred.

### Final verdict
Why the implementation passes or fails.

## Completion test

Before declaring completion, confirm that the original request and explicit constraints were traced, the final diff and preservation requirements were checked, relevant behavior and states were tested, visual and responsive behavior were inspected, accessibility and anti-AI gates were run, fabricated data and backend expansion were checked, technical checks were proportional, evidence is separated from inference, failures are routed correctly, and limitations are explicit.

Large empty regions need a documented purpose; related content must not be separated accidentally; mobile must not inherit unjustified desktop spacing; every pill needs a semantic/product reason; `rounded-full` and nested rounded surfaces must remain coherent; tags must not create cognitive noise; and responsive behavior must be structural rather than mechanical stacking. Mark each result `Verified`, `Inferred`, `Needs manual verification`, or `Not verified`.
