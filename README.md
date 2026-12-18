# Frontend Design Plugin

## Objective

A frontend-design reasoning skill/plugin for producing professional, context-sensitive React and Next.js frontend work without generic AI-generated aesthetics.

## Core philosophy

**AI-generated frontend code without AI-generated aesthetics.** The plugin prioritizes user tasks, hierarchy, reuse, accessibility, responsive transformation, and purposeful visual decisions over formulaic styling.

## Architecture

The plugin has a knowledge/reference layer and an operational workflow layer:

- `skills/frontend-design/SKILL.md` — lightweight skill entry point and router.
- `skills/frontend-design/references/` — specialized guidance for principles, anti-AI reasoning, typography, spacing, responsive design, components, dashboards, websites, forms, tables, navigation, accessibility, and research provenance.
- `skills/frontend-design/workflows/` — the four operational stages: `Audit → Design → Implementation → Verification`.
- `docs/` — project development documentation.

For existing products, the process inspects and preserves valid context, behavior, and design language before redesigning. New products establish foundations contextually rather than using generic templates.

## Research foundation

Completed research and synthesis:

- **Phase 1A** — open-source frontend repository research.
- **Phase 1B** — production website study.
- **Phase 1C** — professional design-system study.
- **Phase 1D** — internal synthesis of the preceding research.

The plugin uses this research as guidance and does not copy external products or systems.

## Current status

**v1 candidate — knowledge and workflow architecture complete; final validation pending.**
