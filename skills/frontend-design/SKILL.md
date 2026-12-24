---
name: frontend-design
description: Design intelligence for any change to visible UI or user interaction. Use whenever creating, modifying, styling, fixing, or verifying frontend UI — websites, web apps, landing pages, portfolios, dashboards, admin/CRM, ecommerce, docs; components, sections, layout, CSS/Tailwind, typography, spacing, color, navigation, forms, tables, dialogs/drawers, responsive/mobile, accessibility, UI bugs, design-system work, features with UI, and follow-up tweaks to earlier UI work — even when the skill is not named. Not for backend-only, database, API-only, infrastructure, deployment, Git, or docs-only tasks.
---

# Frontend Design Skill

The primary frontend-design skill and operational router for producing professional, context-sensitive frontend work: **AI-generated frontend code without AI-generated aesthetics.** It supports existing and new websites, dashboards, CRM/admin tools, marketplaces, ecommerce, booking, forms, settings, analytics, productivity, document, search/discovery, and operational interfaces without imposing one visual style.

## Operating model

For existing work, **inspect before redesigning**. Establish the product context, user task, design language, tokens, components, spacing, typography, color, responsive behavior, states, business constraints, and preservation requirements before making design decisions. For new work, establish foundations contextually rather than applying a generic template.

## Workflow routing

Use the lifecycle **Audit → Design → Implementation → Verification**:

- **Audit** — use `workflows/audit.md` to inspect reality, gather evidence, identify valid patterns and actual problems, define preservation constraints and reuse opportunities, and scope responsive/accessibility work. Audit does not implement.
- **Design** — use `workflows/design.md` to consume requirements and audit evidence, establish task and hierarchy, determine density, select components, define interactions, states, responsive behavior, accessibility, and anti-AI decisions, then produce the implementation contract. Design does not write production code.
- **Implementation** — use `workflows/implementation.md` to execute the approved contract, preserve behavior, reuse tokens/components, implement structure, states, responsive transformations, accessibility, and focused technical checks, then hand off to verification. Do not casually redesign while coding.
- **Verification** — use `workflows/verification.md` to trace requirements through the result and verify preservation, functionality, rendered UI where possible, responsive behavior, states, accessibility, anti-AI constraints, regressions, and proportional technical checks. Issue `PASS`, `PASS WITH NOTES`, or `FAIL`.

Route proportionally: audit first for existing UI redesign; audit and stop for an audit-only request; use audit reasoning plus design and stop for design direction; use implementation with valid prior contracts for implementation requests, followed by verification where appropriate; and use verification directly when an existing implementation is being checked. Do not repeat valid prior-stage work or skip required reasoning. New projects need only the contextual audit/reasoning necessary to establish foundations before Design → Implementation → Verification.

## Proportional execution

Match process to the size of the change; do not force a full audit for a minor adjustment.

- **Small change** (one control, style, spacing, copy, or bug): inspect the affected component and its immediate context, load only the relevant reference, preserve everything around it, implement, and verify the change focused at relevant widths and states.
- **Section or feature:** audit the affected surface, apply the relevant references, preserve surrounding functionality, and verify states, responsiveness, and accessibility for that scope.
- **Substantial redesign or new frontend:** run the full lifecycle with the preservation contract where applicable.

For mixed tasks, apply this skill only to the frontend scope.

## Continuity and user direction

Once this skill has guided frontend work in a conversation, keep applying it to every later frontend change there—"change this button", "reduce the whitespace", "add a section", "fix mobile"—without the user re-invoking it. Treat earlier decisions (tokens, components, type, spacing, density, color, responsive behavior) as the established system: reuse them, stay consistent, preserve unrelated content and functionality, keep accessibility and responsive behavior intact, avoid introducing anti-AI patterns, and verify proportionally.

Explicit user direction wins over the plugin's aesthetic defaults: follow a requested visual treatment while keeping accessibility, functionality, and data safety. When the user changes an earlier decision, adopt it and keep the result coherent around it. Do not redesign unrelated areas or expand a small request into a redesign; suggest broader improvements separately.

## Binding principles

- Put the user task before decoration and hierarchy before styling.
- Preserve valid existing behavior and design language; reuse existing components and tokens before inventing new ones.
- A redesign changes presentation, not product scope: establish a proportional content/feature preservation contract before substantial existing-product work, and treat unauthorized deletion as a verification failure.
- In new light-mode work, use a white page canvas by default; preserve intentional existing backgrounds, dark mode, semantic component surfaces, and accessibility requirements.
- Make semantic decisions and use contextual density; sparse is not automatically premium and dense is not automatically cluttered.
- Treat responsive behavior as structural transformation, not shrink-only behavior.
- Treat accessibility, states, feedback, and recovery as part of design throughout the lifecycle.
- Reject unjustified treatments rather than banning cards, gradients, pills, large type, whitespace, shadows, centered layouts, or motion. **Remove arbitrary variation; preserve intentional variation.**
- Do not casually alter APIs, permissions, authentication, schemas, business logic, or production data.

## Reference routing

Consult only the relevant specialized references: `design-principles.md` and `anti-ai-patterns.md` for decisions; `typography.md`, `spacing-layout.md`, `responsive-design.md`, `components.md`, and `accessibility.md` for foundations; `dashboards.md`, `websites.md`, `forms.md`, `tables.md`, and `navigation.md` for product surfaces; and `reference-sources.md` for research provenance. Detailed guidance remains in those references and in the workflows.

When requirements conflict with preservation, accessibility, business safety, or an approved prior-stage contract, surface the conflict and stop at the appropriate workflow boundary rather than silently expanding scope.
