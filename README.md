# Frontend Design Plugin

## Objective

A frontend-design reasoning skill/plugin for Claude that produces professional, context-sensitive frontend work without generic AI-generated aesthetics.

## Core philosophy

**AI-generated frontend code without AI-generated aesthetics.** The plugin prioritizes user tasks, hierarchy, reuse, accessibility, responsive transformation, and purposeful visual decisions over formulaic styling. Its rules are contextual judgments, not a fixed aesthetic: **remove arbitrary variation; preserve intentional variation.**

## What it covers

Websites, landing pages, portfolios, corporate and creative sites, web applications, dashboards, admin/CRM tools, analytics, ecommerce, marketplaces, documentation, developer tools, and enterprise interfaces—from new builds and redesigns to everyday changes: components, sections, layout, CSS/Tailwind styling, typography, spacing, color, navigation, forms, tables, dialogs and drawers, responsive/mobile fixes, accessibility, UI bugs, and features that include UI.

It is framework-independent: guidance applies to React, Next.js, Vue, Angular, Svelte, plain HTML/CSS, and other environments, and it does not require any component library.

## Installation

From a local clone:

```sh
claude plugin marketplace add /path/to/frontend-design-plugin
claude plugin install frontend-design@frontend-design-local
```

## Usage and discovery

The plugin provides one skill, `frontend-design`. Claude selects it automatically when a request matches its description—frontend creation, modification, styling, fixing, or verification of visible UI—so you normally do not need to name it. Discovery is model-driven and cannot be guaranteed; you can always ask Claude to use the frontend-design skill explicitly. Backend-only, database, API-only, infrastructure, deployment, Git, and docs-only tasks are outside its scope; in mixed tasks it applies to the frontend portion.

Once applied in a conversation, it keeps guiding later frontend changes ("change this button", "fix mobile") by treating earlier decisions as the established system. Work is proportional: small changes get focused inspection and verification; substantial redesigns and new frontends get the full lifecycle. Explicit user direction takes priority over the plugin's aesthetic defaults, within accessibility, functionality, and data-safety limits.

## Design preservation

For existing products, the plugin inspects before redesigning, reuses existing tokens and components, and treats a redesign as a presentation change—not permission to delete content, features, navigation, or data. Intentional brand language, dark mode, and established backgrounds are preserved; new light-mode work defaults to a white canvas unless there is a reason otherwise.

## Architecture

The plugin is knowledge/skill-only (no agents, hooks, MCP servers, or scripts), with a knowledge/reference layer and an operational workflow layer:

- `skills/frontend-design/SKILL.md` — lightweight skill entry point and router.
- `skills/frontend-design/references/` — specialized guidance for principles, composition, anti-AI reasoning, typography, spacing, responsive design, components, dashboards, websites, forms, tables, navigation, accessibility, and research provenance.
- `skills/frontend-design/workflows/` — the four operational stages: `Audit → Design → Implementation → Verification`.
- `docs/` — project development documentation.

## Research foundation

Completed research and synthesis:

- **Phase 1A** — open-source frontend repository research.
- **Phase 1B** — production website study.
- **Phase 1C** — professional design-system study.
- **Phase 1D** — internal synthesis of the preceding research.
- **V1.3** — official design-system and accessibility guidance (including WAI-ARIA APG, GOV.UK, Primer, Carbon, Atlassian, Polaris, Material/Android adaptive guidance, React Aria, Fluent 2, and Apple HIG), some sources only partially accessible; see `references/reference-sources.md`.

The plugin uses this research as transferable principles and does not copy external products or systems. It is not affiliated with or endorsed by any researched organization.

## Validation

Releases are validated by `claude plugin validate`, static rule inspection, and scenario-based reasoning. No formal live frontend or visual benchmark has been performed.

## Current status

**v1.3.0** — V1.3 design intelligence and continuous design governance complete.
