---
name: frontend-design
description: Audit, design, implement, and verify professional frontend interfaces and UI/UX improvements. Use for frontend redesigns, dashboards, admin and CRM interfaces, websites, responsive work, component and interface design, visual audits, approved UI implementation, and frontend verification; do not use for unrelated programming tasks.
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
