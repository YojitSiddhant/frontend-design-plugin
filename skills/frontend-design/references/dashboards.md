# Dashboards

## P1 — operational interfaces

- Define the user's recurring workflow before selecting a dashboard shell.
- Preserve stable landmarks: navigation, page identity, filters, primary content, and contextual detail.
- Use compact typography, rows, tables, panels, and keyboard actions when users scan and manage many records.
- Keep filters close to the data they affect and make active filters visible and reversible.
- Prefer one primary action and move secondary actions into a contextual menu when a toolbar becomes noisy.
- Use side panels for detail or editing when preserving the list context matters; reserve modals for short confirmations.
- Design empty, loading, error, permission, and no-results states with a clear next action.

## Contextual examples

- CRM: dense records, command access, tables, side panels, and persistent navigation.
- Productivity: stable workspace landmarks, boards/lists, understandable filters, and preserved view state.
- Booking: availability and timezone clarity with progressive configuration.
- Surveys: distinct edit, preview, publish, and response modes.
- Documents: explicit status, recipients, signing actions, and contextual review.

Do not force these patterns onto a simple marketing or commerce page.

## Application classes

- **SaaS application:** repeated use favors stable landmarks, predictable action placement, saved views, and settings structured as label + control groups; permissions must show what is unavailable and why.
- **CRM / admin / commerce admin:** resource management—index (search, filters, sort, bulk actions, status) → record detail (identity, status, primary action, activity/audit history) → edit. Detail pages keep editable content in the primary column and status/summary in a secondary column, with an explicit return path to the index. Keep density operational; do not recreate a host platform's chrome inside an embedded app.
- **Analytics:** the question being answered sets hierarchy—headline KPIs with comparison period and units, then trends, then breakdowns and drill-down. Time range and filters are global context and must stay visible; never present invented numbers. Label axes, limit series, and do not encode meaning only by color.
- **Developer tools:** dense, monospace-friendly, copyable values, logs and status streams, keyboard and command access, and precise technical vocabulary. Whitespace should not reduce visible information.
- **Enterprise:** multi-step and multi-role workflows, auditability, reliability states, and long sessions; prefer explicit save, clear status, and recovery over novelty.

Operational surfaces should be checked for dashboard dilution: excessive card padding, repeated large gaps, unnecessary full-viewport sections, and mobile layouts that stack every control and metric into a long page. Preserve comparison and critical actions through selective disclosure, condensed toolbars, intentional scrolling, reordered KPIs, or drawers where the task supports it. Density should serve scanning and operation, not become a universal compactness rule.

## Dashboard and toolbar adaptation

Before adapting a dashboard, rank KPI importance, chart importance, control frequency, filter availability, primary operational actions, comparison needs, secondary panels, and drilldowns. Preserve the information and actions needed for the recurring task; do not create giant one-column cards merely because a narrow layout has fewer columns.

For a toolbar containing search, filters, sort, view controls, primary or secondary actions, bulk actions, status, or date controls, decide which controls need persistent visibility, which can be condensed or disclosed, whether active filters remain visible and reversible, whether search remains prominent, and whether wrapping would create noise. Options include an inline toolbar, intentional wrapping, split rows, condensed controls, a horizontal strip, a filter trigger, drawer/sheet, menu, or progressive disclosure. These are options, not a universal mobile toolbar. For command toolbars, a single row that moves lower-priority commands into an overflow menu (with text labels) is usually better than unpredictable wrapping; intentional wrapping remains valid for filter or chip rows where every item stays visible; keep the most frequent commands visible, group related ones, and separate destructive or state-changing commands from routine ones.

### Verification questions

- Are primary actions reachable without opening unnecessary layers?
- Can users see that filters are active, inspect them, modify them, and clear/reset them?
- Are bulk actions conditional and understandable?
- Does the transformation preserve comparison, drilldown context, and manageable page length?
- Are controls usable with keyboard, touch, larger text, and long labels?
