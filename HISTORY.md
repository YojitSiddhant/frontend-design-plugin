# Frontend Design Plugin History

## Introduction

The Frontend Design Plugin was created to help AI agents produce professional, human-designed-looking frontend work rather than repeating generic AI-generated visual patterns. Its core philosophy is:

> AI-generated frontend code without AI-generated aesthetics.

The project responds to recurring problems such as unnecessary cards, excessive rounded containers, arbitrary gradients, pastel-heavy palettes, oversized typography, excessive pills and badges, pervasive shadows/glows/glass, icon spam, excessive whitespace, and generic SaaS dashboard composition. These treatments are not universally forbidden. The intended lesson is purposeful design instead of arbitrary design.

## Development Sequence

The project developed incrementally:

`Foundation → Phase 1A research → Phase 1A integration → Phase 1B research → Phase 1B integration → Phase 1C research → Phase 1C integration → Phase 1D synthesis → Audit workflow → Design workflow → Implementation workflow → Verification workflow → Final whole-plugin audit → Targeted corrections → Final v1 validation`

Integration happened after each research phase so the knowledge system evolved continuously rather than being assembled only at the end.

## Initial Foundation

The initial repository established a lightweight `SKILL.md`, specialized reference files, workflow files, a README, and a development plan. The architecture intentionally separated routing from detailed knowledge and separated specialized design domains from operational procedures.

## Phase 1A — Open-Source Frontend Repository Research

The eight repositories studied were:

1. Cal.com — scheduling UX, booking flows, forms, and settings.
2. Twenty — CRM patterns, tables, data density, and operational interfaces.
3. Plane — workspace, project, and productivity patterns.
4. Dub — polished modern product and SaaS implementation patterns.
5. shadcn/ui — composable accessible primitives and component ownership; its default aesthetic was not adopted as a universal target.
6. Formbricks — forms, surveys, and configuration workflows.
7. Documenso — document workflows, forms, actions, and multi-step interactions.
8. Vercel Commerce — commerce, storefront, and product presentation patterns.

Major conclusions included hierarchy before decoration, semantic primitives, structural spacing, clear action hierarchy, states as part of design, contextual composition, responsive transformation, accessibility, and reuse through shared systems. Anti-AI conclusions included meaningful grouping instead of card soup, semantic or brand purpose instead of random gradients, role-based shape instead of excessive radius, and semantic icons instead of icon spam. These are contextual rules, not blanket bans.

## Phase 1B — Production Website Research

The ten production references studied were:

1. Apple — premium/editorial focus, controlled hierarchy, and product-led storytelling.
2. Airbnb — search/discovery, browsable listings, imagery, and metadata.
3. Uber — task-first composition and immediate utility.
4. Vercel — technical information architecture and product clarity.
5. Stripe — business value, technical depth, and system communication.
6. Linear — precise, calm, product-led workflow presentation.
7. Zomato — dense local discovery, search, filters, and metadata.
8. Swiggy — high-density marketplace/service discovery organized by task.
9. Notion — document-like surfaces and contextual product examples.
10. GitHub — dense developer-first information architecture and operational density.

The study established that interfaces can be well-designed across radically different densities. Primary user mode must be identified—such as storytelling, browsing, searching, comparing, operating, configuring, learning, or purchasing. Other conclusions included task-driven density, content-led hierarchy, product-specific navigation, purposeful media, semantic color distinctions, valid use of cards for independent objects, structural responsive transformation, clarity as a source of trust, and strong copy as a reducer of decorative UI.

The central lesson was: **context outranks aesthetic preference.**

## Phase 1C — Professional Design-System Research

The four systems studied were:

1. Apple Human Interface Guidelines — clarity, hierarchy, adaptation, accessibility, and platform-aware interaction.
2. Material Design 3 — tokens, semantic roles, adaptive layouts, component/state architecture, and expressive versus functional motion.
3. IBM Carbon Design System — enterprise density, productive typography, action hierarchy, neutral layers, and accessibility.
4. Atlassian Design System — semantic token meaning, spacing/grouping, reusable patterns, content consistency, and collaboration-scale design.

Major conclusions were that design systems create decision consistency; semantic roles are more durable than arbitrary raw values; token architecture should move from `raw → primitive → semantic → component → composition`; components need defined states and boundaries; reuse should precede extension; actions, overlays, feedback, responsive adaptation, accessibility, typography, and optical spacing require contextual decisions.

The synthesis produced the principle:

> Remove arbitrary variation; preserve intentional variation.

No external design system became the plugin's aesthetic.

## Phase 1D — Unified Synthesis

The unified reasoning sequence became:

1. Understand the product, surface, role, goal, information architecture, and existing system.
2. Identify the interaction mode.
3. Establish information hierarchy.
4. Determine task-appropriate density.
5. Audit the existing design system.
6. Select semantic roles and components.
7. Compose structure before decoration.
8. Define actions, states, feedback, and recovery.
9. Transform responsively.
10. Validate accessibility and anti-AI quality.

The priority model favors user task/usability, accessibility and interaction correctness, existing-system consistency, hierarchy/content, responsive behavior, semantic component correctness, product conventions, density, brand, refinement, then decoration/trends. Contradictions are preserved contextually instead of being forced into one visual answer.

## Reference Knowledge Created

The 13 canonical references are:

```text
accessibility.md
anti-ai-patterns.md
components.md
dashboards.md
design-principles.md
forms.md
navigation.md
reference-sources.md
responsive-design.md
spacing-layout.md
tables.md
typography.md
websites.md
```

Detailed design knowledge belongs in these references rather than being duplicated in the lightweight `SKILL.md` router.

## Workflow Development

### Workflow 1 — Audit

Canonical file: `skills/frontend-design/workflows/audit.md`.

The audit is read-only, evidence-based, and preservation-focused. It establishes scope, classifies context, maps ownership, describes existing language, audits hierarchy/density/structure, identifies reuse and states, checks responsive/accessibility behavior, applies a contextual anti-AI review, classifies severity, and records preservation constraints. It does not implement.

### Workflow 2 — Design

Canonical file: `skills/frontend-design/workflows/design.md`.

Design turns requirements and audit evidence into implementation-ready direction. It prioritizes requirements, creates a preservation contract, establishes task/hierarchy/density, reuses components, justifies boundaries, defines actions, forms, tables, navigation, states, responsive and accessibility behavior, applies the anti-AI gate, and produces an implementation contract. It does not write production code.

### Workflow 3 — Implementation

Canonical file: `skills/frontend-design/workflows/implementation.md`.

Implementation executes the approved contract without redesigning while coding. It preserves behavior, reuses tokens and components, builds structure before polish, implements states and responsive/accessibility requirements, avoids fabricated data and backend/schema expansion, runs focused checks, reviews the diff, and hands off to verification.

### Workflow 4 — Verification

Canonical file: `skills/frontend-design/workflows/verification.md`.

Verification proves frontend correctness beyond compilation. It traces `User requirement → Audit → Design → Implementation → Verification evidence`, checks preservation and regressions, functionality, rendered behavior where available, responsive/mobile behavior, states, accessibility, anti-AI constraints, fabricated data, backend expansion, and proportional technical checks, then issues `PASS`, `PASS WITH NOTES`, or `FAIL`.

## Final Whole-Plugin Audit

A final read-only whole-plugin audit found no P0 issues and initially returned:

> READY WITH TARGETED FIXES

The P1 finding was stale or incomplete routing in `skills/frontend-design/SKILL.md`: placeholder language and no explicit `Audit → Design → Implementation → Verification` lifecycle. The P2 findings were stale project documentation: `README.md` described foundation/future work, and `docs/development-plan.md` remained a TODO placeholder. The approved architecture, references, and workflows passed review.

## Targeted Corrections

Only these files were intentionally corrected:

```text
README.md
docs/development-plan.md
skills/frontend-design/SKILL.md
```

The corrections created an operational lightweight router with audit-first behavior, complete workflow and partial-task routing, reference routing, and cross-cutting principles. They also updated the README architecture/status and replaced the development-plan placeholder with the completed research, workflow, and validation record. No workflow or reference redesign was required.

## Final V1 Validation

The final read-only validation closed all previous findings:

- P1 `SKILL.md` — **CLOSED**.
- P2 README — **CLOSED**.
- P2 development plan — **CLOSED**.

Validation passed for audit-first routing, workflow responsibilities and boundaries, partial routing, reference routing, lightweight-router scope, cross-file consistency, existing-project behavior, new-project behavior, anti-AI reasoning, responsive reasoning, accessibility lifecycle, and business/data safety. No new P0 or P1 issues were found.

## Final Status

# Frontend Design Plugin v1 — READY

## V1.1 — Quality hardening (2026-12-18)

The plugin received a targeted evidence-based hardening pass for semantic whitespace, pill/radius discipline, and adaptive responsive behavior. Existing architecture and lifecycle were preserved. Canonical references now operationalize whitespace inflation detection, semantic capsule tests, role-based radius, adaptive transformations, intermediate-width testing, text/input preference resilience, and contextual density. Audit, Design, Implementation, and Verification now carry explicit quality gates, with responsive/spacing guidance added for websites and dashboards.

Research basis: current first-party guidance from GitHub Primer, Atlassian Design System, IBM Carbon, and Apple Human Interface Guidelines, plus the secondary Design System Skills reference. See `references/reference-sources.md`.

## V1.1 implementation intelligence refinement (2026-12-18)

Added compact, decision-oriented implementation matrices to the existing canonical references for responsive transformations, data-interface adaptation, interaction/state selection, and dashboard toolbar/filter adaptation. No new pattern layer or copied source code was introduced; the existing Audit → Design → Implementation → Verification architecture remains unchanged.

## V1.1.0 — Official version alignment (2026-12-18)

The validated V1.1 state is officially identified as plugin version `1.1.0`, covering semantic whitespace/density hardening, pill/tag/badge/radius discipline, structural responsive reasoning, implementation-intelligence decision matrices, responsive transformation decisions, data-interface adaptation, interaction/state decisions, and dashboard toolbar/filter adaptation.

## Phase 2A–2B — Claude Plugin Packaging

The v1 engine was audited against Anthropic's current Claude plugin and skill specifications, then given the minimum installable-plugin packaging. The existing references and workflows remain unchanged. The package now uses a Claude plugin manifest, `1.0.0` metadata, and explicit skill frontmatter for automatic discovery while preserving the lightweight router and automatic model invocation. The plugin remains knowledge/skill-only without commands, agents, hooks, MCP servers, connectors, scripts, credentials, or network capabilities.

Affected files:

```text
.claude-plugin/plugin.json
skills/frontend-design/SKILL.md
```

The manifest passed `claude plugin validate`. Distributable ZIP creation and cross-surface upload/runtime testing remain Phase 2C work.

## Major Architectural Decisions

1. The plugin teaches design reasoning, not a fixed aesthetic.
2. Existing projects are audited before redesign.
3. Knowledge and operational workflows remain separate.
4. `SKILL.md` remains lightweight and router-oriented.
5. Reuse precedes invention.
6. Semantic roles precede arbitrary values.
7. Responsive design means structural transformation.
8. Accessibility is lifecycle-wide.
9. States are part of design.
10. Business and data behavior are protected during frontend work.
11. Anti-AI means purposeful design, not minimalism.
12. Verification requires evidence beyond compilation.

## Source Provenance

### Open-source repositories

Cal.com, Twenty, Plane, Dub, shadcn/ui, Formbricks, Documenso, and Vercel Commerce.

### Production websites

Apple, Airbnb, Uber, Vercel, Stripe, Linear, Zomato, Swiggy, Notion, and GitHub.

### Professional design systems

Apple Human Interface Guidelines, Material Design 3, IBM Carbon Design System, and Atlassian Design System.

These sources were studied for transferable principles. The plugin does not copy proprietary branding, layouts, exact token systems, or exact aesthetics. Canonical detailed provenance remains in `skills/frontend-design/references/reference-sources.md`.

## Future Change Policy

Before materially changing the plugin:

1. Read `AGENTS.md`.
2. Read `HISTORY.md`.
3. Read `skills/frontend-design/SKILL.md`.
4. Read relevant canonical references and workflows.
5. Audit before modifying.
6. Preserve the existing architecture unless evidence justifies change.
7. Modify the canonical home of a rule.
8. Avoid duplication.
9. Verify downstream workflow effects.
10. Update `HISTORY.md` for material changes.

History is curated and should evolve with meaningful architectural, research, or workflow changes. It is not a raw Git log and should not record trivial formatting changes.

## V1.2.0 — Preservation and background safety upgrade (2026-12-21)

Strengthened the existing Audit → Design → Implementation → Verification architecture with a proportional content & feature preservation contract, an explicit visual-redesign versus product-scope boundary, responsive reachability requirements, and before/after verification that treats unauthorized meaningful deletion as a regression. Added a white light-mode canvas default for new work, restrictions on invented decorative page/large-section backgrounds, and exceptions for explicit user direction, existing brand language, dark mode, semantic component surfaces, and accessibility.

## V1.3 — Design-intelligence upgrade (2026-12-24)

Researched official guidance from the WAI-ARIA Authoring Practices Guide, GOV.UK Design System, GitHub Primer, IBM Carbon, Atlassian, Shopify app design/Polaris (partial), Apple HIG (structured data), Fluent 2 (partial), and Spectrum (partial); Material Design 3 was not readable. Compared findings against V1.2 and integrated only genuine gaps into existing canonical references—no new files and no architecture change:

- `design-principles.md`: goal-before-component, anti-homogenization, attention hierarchy, existing-system classification (intentional/legacy/local exception/accidental), content resilience.
- `components.md`: component-selection criteria, feedback/message selection, loading, empty/degraded-state kinds, saving model.
- `accessibility.md`: role behavioral contracts, measurable baselines, RTL mirroring.
- `forms.md`, `tables.md`, `navigation.md`, `responsive-design.md`: validation/error recovery, data-interface decisions, navigation semantics, size-class reasoning and non-automatic transformations.
- `websites.md`, `dashboards.md`: public-surface and application-class reasoning.
- `anti-ai-patterns.md`: accent-everywhere, behaviorally hollow components, tooltip crutch, borrowed-system homogenization, ideal-data design.
- Workflows: one-line lifecycle hooks referencing the new canonical rules. V1.2 preservation and background rules unchanged. Provenance and access status in `references/reference-sources.md`.

### V1.3 Phase B (2026-12-24)

Completed research Phase A could not reach: Material Design 3 via official Android adaptive-layout guidance, current Shopify App Home/Polaris patterns, React Aria (Spectrum's behavioral layer), Fluent 2 component usage pages, and GOV.UK typography; plus positive composition guidance from Apple, Atlassian, and Carbon. Integrated into existing references only: positive composition (`design-principles.md`), reading/link semantics (`typography.md`), list-detail continuity (`responsive-design.md`), toolbar overflow and detail-page structure (`dashboards.md`), menu ordering, recoverable messages, and persistent unsaved state (`components.md`), selection models and select-all scope (`tables.md`), live-region urgency and hover-as-enhancement (`accessibility.md`). No new files, no architecture or workflow change. Provenance and access gaps in `references/reference-sources.md`.

## V1.3 — Activation and continuity refinement (2026-12-24)

Broadened the `SKILL.md` description so automatic discovery covers everyday UI work (component edits, CSS/Tailwind, spacing, color, UI bugs, responsive fixes, features with UI, follow-up tweaks) with explicit exclusions for backend-only, database, API, infrastructure, deployment, Git, and docs-only tasks. Added two short router sections: proportional execution (small change / section or feature / full lifecycle) and continuity with user-direction precedence. No references, workflows, or architecture changed; no hooks, agents, or scripts added. Activation remains model-driven by the skill description and cannot be guaranteed.

## V1.3.0 — Official version alignment (2026-12-24)

The validated V1.3 state—Phase A and Phase B design intelligence plus continuous design governance—is officially plugin version `1.3.0`. Finalization made small contextual clarifications (toolbar wrapping, destructive menu ordering, lead paragraphs, touch selection), added a marketplace description, and refreshed README and development-plan status. Validation was static rule inspection and scenario reasoning; no formal live frontend or visual benchmark was performed.
