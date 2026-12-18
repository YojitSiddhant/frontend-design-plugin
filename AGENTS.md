# Required Reading Before Any Change

Before modifying this repository, every Codex, Claude, or other AI agent MUST read:

1. `AGENTS.md`
2. `HISTORY.md`
3. `GIT-HISTORY.md`
4. `skills/frontend-design/SKILL.md`

Then read the relevant workflow and reference files for the requested task. Do not begin modifications before understanding those files.

Future Codex, Claude, and other AI agents must read all four files before making material repository changes.

## Project Identity

This repository contains the **Frontend Design Plugin**. Its core philosophy is:

> AI-generated frontend code without AI-generated aesthetics.

It is a frontend design reasoning system for professional, context-sensitive work. It is not a UI template library, component library, design-system clone, shadcn skin, or clone of Vercel, Linear, Apple, or Material. It does not impose a rigid minimalism rulebook.

## V1 Status

**Frontend Design Plugin v1 — READY**

V1 has completed Phase 1A, 1B, 1C, and 1D research/synthesis; the Audit, Design, Implementation, and Verification workflows; the whole-plugin audit; targeted corrections; and final read-only validation. Do not casually reopen the completed architecture. Future changes must be evidence-driven and scoped.

## Architecture

The plugin has two layers:

- **Knowledge/reference layer:** `skills/frontend-design/references/` contains specialized design reasoning.
- **Operational workflow layer:** `skills/frontend-design/workflows/` contains the canonical lifecycle:

  `Audit → Design → Implementation → Verification`

The main router is `skills/frontend-design/SKILL.md`.

## Workflow Responsibilities

- **Audit** — `workflows/audit.md`: understand current reality, gather evidence, establish scope, identify problems and valid patterns, and define preservation and reuse constraints. Audit does not implement.
- **Design** — `workflows/design.md`: consume requirements and audit evidence, determine the solution, define hierarchy, density, components, interactions, states, responsive/accessibility behavior, and produce the implementation contract. Design does not write production code.
- **Implementation** — `workflows/implementation.md`: execute the approved contract, preserve behavior, reuse the existing system, implement states/responsive/accessibility requirements, avoid drift, and run focused checks. Do not casually redesign while coding.
- **Verification** — `workflows/verification.md`: verify requirements, preservation, functionality, rendered behavior where possible, responsive/accessibility behavior, states, regressions, and anti-AI constraints, then issue an evidence-based verdict. A passing build is not proof of frontend correctness.

## Routing

- Existing UI redesign: `Audit → Design → Implementation → Verification`.
- Audit-only request: `Audit → STOP`.
- Design-only request: use necessary audit evidence, then `Design → STOP`.
- Approved audit/design: `Implementation → Verification`, without restarting unnecessarily.
- Verification request: `Verification`, using previous requirements and contracts where available.
- New project: minimum contextual audit/reasoning, then `Design → Implementation → Verification`.

Do not skip required reasoning or default a new project to generic SaaS composition.

## Binding Principles

- Put the user, product, task, content, and information architecture before styling; use hierarchy before decoration.
- For existing products, inspect before redesigning, preserve what works, fix actual problems, and avoid unrelated redesign.
- Reuse before invention: existing component → existing variant → existing primitive composition → new domain component → new primitive only when genuinely necessary.
- Choose tokens and components by semantic meaning, not visual coincidence.
- Contextual density matters: sparse is not automatically premium and dense is not automatically cluttered.
- Responsive design is structural transformation, not desktop shrinkage; reason about priority, stacking, reordering, disclosure, navigation, and interaction modes.
- Accessibility and states belong throughout `Audit → Design → Implementation → Verification`, not only in final QA.
- Protect APIs, schemas, collections, authentication, authorization, permissions, business rules, and production data. Frontend work is not permission for casual backend expansion.

## Anti-AI Principle

> Remove arbitrary variation; preserve intentional variation.

Do not mechanically ban cards, gradients, pills, shadows, large typography, whitespace, centered composition, or animation. Ask what purpose each treatment serves in its product, task, semantics, hierarchy, interaction, brand, and content context. Avoid unjustified card soup, nested containers, excessive pills, random gradients, pastel overload, meaningless giant type, pervasive shadows/glows/glass, icon spam, fake metrics, generic SaaS layouts, excessive whitespace, and decorative motion.

## Preservation and Evidence

For existing applications, explicitly identify what remains unchanged: behavior, desktop/mobile behavior, colors, typography, spacing, navigation, business logic, APIs, permissions, data, forms, tables, component behavior, and user constraints. Do not silently override explicit requirements.

Distinguish verified facts, inferences, runtime/manual verification needs, and unverified claims. Never fabricate visual correctness, accessibility compliance, test results, runtime behavior, business data, API fields, or metrics.

External sources provide transferable principles, not templates. Use `skills/frontend-design/references/reference-sources.md` for canonical provenance; do not copy proprietary branding, layouts, token systems, or exact aesthetics.

## Change Discipline

Before any material change:

1. Read `AGENTS.md`.
2. Read `HISTORY.md`.
3. Read `GIT-HISTORY.md`.
4. Read `skills/frontend-design/SKILL.md`.
5. Read relevant workflow and reference files.
6. Inspect current Git status and history where relevant.
7. Audit the problem and identify why current guidance is insufficient.
8. Make the smallest coherent change in the canonical home of the rule.
9. Check downstream workflow implications and contradictions.
10. Verify the result, run `git diff --check`, and report exact files changed.

Do not perform broad cleanup or rewrite approved architecture because another style is preferred.

When a future material change affects architecture, the knowledge base, workflows, or research foundation, update `HISTORY.md` with the date, change, reason, affected files, and source/research basis where applicable. Do not record trivial typo or formatting changes; `HISTORY.md` is curated architectural history, not a raw Git log.

Update `GIT-HISTORY.md` when a material change is actually committed, or when branch, release, tag, version, or deployment evidence materially changes. Keep Git evidence distinct from architectural history and do not turn either file into a raw changelog.

## Canonical File Map

- `README.md` — public project overview.
- `AGENTS.md` — permanent instructions for AI agents.
- `HISTORY.md` — curated project, research, and architectural history.
- `GIT-HISTORY.md` — curated Git evolution and material commit, release, and deployment history.
- `docs/development-plan.md` — development phases and project status.
- `skills/frontend-design/SKILL.md` — main skill/router.
- `skills/frontend-design/references/` — canonical specialized design knowledge.
- `skills/frontend-design/workflows/audit.md` — audit procedure.
- `skills/frontend-design/workflows/design.md` — design procedure.
- `skills/frontend-design/workflows/implementation.md` — implementation procedure.
- `skills/frontend-design/workflows/verification.md` — verification procedure.
