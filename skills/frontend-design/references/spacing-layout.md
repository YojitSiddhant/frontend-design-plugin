# Spacing and Layout

## P0

- Use a consistent spacing rhythm and let containers own padding; avoid each child inventing its own margins.
- Use spacing to show which items belong together and where a new section begins.
- Align edges across headers, tabs, content, tables, and panels. Alignment is a stronger structural cue than decoration.
- Choose page width and density from reading mode: focused work, scanning, editing, browsing, or marketing communication.
- Prefer rows, dividers, and surface changes over wrapping every group in a card.
- Keep primary content and actions visible; move secondary work into contextual panels or progressive disclosure.
- Treat density as task-driven: open layouts can support focus, luxury, and storytelling; compact layouts can support comparison, discovery, and operations. Neither sparse nor dense is inherently more professional.
- Use a structured spacing scale to reduce arbitrary decisions, with smaller values for related internals and larger values for groups and page composition. Allow small, deliberate optical corrections when mechanically applying a token creates visible imbalance; do not use this as permission for arbitrary spacing.

## Context

Dense CRM, scheduling, and productivity views can use compact rhythms and persistent landmarks. Commerce and public pages may use open grids and larger imagery. See `dashboards.md` and `websites.md`.

## Semantic whitespace and density hardening

Whitespace is structural communication, not a default premium effect. For every significant gap, identify the relationship it expresses: grouping, hierarchy, rhythm, separation, focus, readability, task boundary, or interaction boundary. Audit repeated giant section spacing, oversized heroes, arbitrary `min-height: 100vh`, fixed-height wrappers, inflated cards, spacer elements, compounded margins/gaps, disconnected headings/copy/actions, and desktop spacing inherited on narrow screens. These are smells, not bans: also check for cramped controls, weak grouping, dense text walls, insufficient touch separation, and poor reading rhythm.

Preserve existing tokens and conventions. For responsive spacing, explicitly review section padding, container insets, grid gaps, card padding, heading spacing, toolbar spacing, and form spacing at relevant widths. A mobile value may step down, remain stable for touch/readability, or increase for grouping; it should not be inherited mechanically. Small optical adjustments are valid when deliberate and token-based.
