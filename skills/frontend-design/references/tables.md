# Tables

## P1 — use when comparison matters

- Use a table when users compare attributes across multiple records; use a list or detail view when scanning individual items or taking one action at a time.
- Keep column names, values, row actions, sorting, filtering, selection, and pagination understandable as one system.
- Align numeric and comparable values consistently; keep primary identity visually distinct from metadata.
- Use row hover and selection states deliberately, and make keyboard/focus behavior clear.
- Provide loading, empty, no-results, error, permission, and overflow states.
- On narrow screens, prioritize columns, transform to stacked records, or provide a deliberate horizontal strategy; do not let a table become accidental clipping.
- Use tables or data grids when comparison, sorting, filtering, row selection, row actions, or status monitoring is central. Consider an alternate mobile presentation when those relationships cannot survive narrow space.

Dense tables are appropriate in CRM, analytics, and operational products, not automatically in marketing or simple consumer flows.

Discovery products may need result grids or listing cards instead when users browse independent visual objects; choose the structure from the decision users must make.

## Data-interface decisions

- **Identity and alignment:** make the primary identifier the row header; right-align numeric values; use a caption or visible title and header scope. Never use a table for layout.
- **Sorting:** indicate the current sort column and direction; keep one sensible default.
- **Row actions:** keep the most frequent action visible, group the rest in a row menu, place destructive actions last, and avoid primary-emphasis buttons inside rows.
- **Status:** at most one severity signal per row; use color for status, not category (categories use neutral text or tags), and always pair color with text.
- **Bulk actions:** appear only when items are selected, state the selection count, and allow clearing; consider whether selection persists across pages and filters, and say so. "Select all" must state its scope—visible page or every matching record, including unloaded ones—and bulk actions must act on exactly that scope.
- **Selection model:** decide between checkbox-style toggle selection (clicking adds/removes; suits touch and bulk work) and replace selection (click selects one, modifiers extend; suits desktop file-like lists). On touch, where modifier keys are unavailable, toggle behavior is usually the safer default. When rows both open a record and are selectable, keep those two gestures distinct (e.g. checkbox vs row link).
- **Hover-revealed actions** need an equivalent path for touch and keyboard (visible on focus, a row menu, or always-visible on touch).
- **Filters and search:** keep active filters visible and individually removable, show result counts, and differentiate no-results from no-data (see `components.md`).
- **Density:** offer or choose row density by task; operational tables may stay compact. Keep a list-detail split or side panel when users inspect records without losing their place.
- **Semantics:** static data uses a native table; adopt grid behavior only for cell-level interaction (see `accessibility.md`).

## Data-interface adaptation matrix

### Problem

Responsive data work can preserve the box shape while destroying comparison, state ownership, or operational actions. First classify the task as comparison, scanning, monitoring, editing, selection, investigation, or individual-record review.

### Transformation options

Choose among retaining the table, intentional horizontal scroll, selective priority columns, condensed metadata, expandable rows, a secondary detail view, an alternate list, or a separate record view. Preserve a table relationship when simultaneous comparison is central; do not convert to cards automatically. Use an alternate composition only when the original relationships cannot remain usable at the available width.

### Preserve state ownership

Any visual transformation must preserve applicable sorting, filtering, selection, expansion, pagination, row actions, status, active record, search, and bulk actions. The responsive representation may change; data and interaction ownership should not silently change with it.

### Verification questions

- Can users still compare the attributes required by the task?
- Are primary identity, status, actions, and selection discoverable?
- Is scrolling deliberate, bounded, and keyboard/touch usable?
- Do loading, empty, no-results, permission, error, and retry states remain distinct?
- Are long values, wrapping, localization, and larger text handled without clipping?
