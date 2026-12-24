# Components

## P0 architecture

- **Tokens** define semantic roles such as surface, text, border, accent, danger, spacing, type, and motion.
- **Accessible primitives** own keyboard behavior, focus, ARIA state, overlays, and baseline interaction states.
- **Shared components** provide stable patterns such as buttons, fields, lists, menus, dialogs, tabs, and feedback.
- **Feature components** compose shared components for a workflow.
- **Domain components** express product concepts such as bookings, records, surveys, documents, or products.

Use meaningful variants for real states or contexts, not arbitrary visual combinations. Reuse the closest existing sibling pattern before creating a new component, and verify it in its real parent and all important states.

## Semantic token reasoning

Use the conceptual order:

```text
raw values → primitives → semantic tokens → component roles → product composition
```

Choose tokens by meaning, not because a raw value happens to look similar. Preserve and understand an existing project's token system before proposing changes; do not impose another system's names or values.

## Reuse and extension order

Prefer, in order:

1. Existing component
2. Existing variant
3. Composition of existing primitives
4. New domain-specific pattern or component
5. New primitive only when the semantic need is genuinely missing

A new component is justified when the required role is missing, the pattern recurs or has a clear domain boundary, accessibility and states can be defined, responsive behavior is understood, and it will not create a one-off visual fork.

## Component-selection questions

Before choosing a component, determine whether the user is reading, choosing, acting, editing, navigating, comparing, or monitoring; whether selection is single or multiple; whether comparison is needed; whether content is temporary; whether context must remain visible; how constrained the space is; which input methods and mobile states matter; and whether an existing semantic role already fits.

## States and overlays

For relevant components, account for default, hover, focus, active, pressed, selected, checked, disabled, loading, read-only, invalid, success, expanded, and collapsed states. Not every component needs every state, but required states must be explicit and must not rely on color alone.

Choose overlays by interruption and context: dialogs pause a focused or consequential task; drawers and side panels preserve parent context for substantial secondary work; popovers and menus support brief local interactions; tooltips provide supplementary, non-actionable explanation. Avoid unnecessary nested overlays.

Choose feedback by severity: inline validation for local field problems, inline or section messages for local information, banners for broader conditions, toasts for transient confirmation, dialogs for important interruptions, progress for meaningful duration, and empty/error states for missing content or recovery.

## Action hierarchy

Use one primary action per relevant decision context—not necessarily one primary button for an entire complex page. A page, dialog, drawer, side panel, or workflow section may each have a distinct primary action. Keep secondary actions lower-emphasis, style only destructive intent as destructive, use links for navigation and buttons for actions, and label actions by the result they produce. Icon-only actions need recognizable symbols and accessible names.

## Boundaries and shape

Before creating a card or container, ask whether the content is an independent object, needs its own interaction boundary, is browsed or compared independently, or represents a real elevated layer. If not, prefer hierarchy, spacing, rows, sections, or dividers.

Use a coherent product shape language. Different components may have different radii; pills should usually communicate a compact filter, category, status, or toggle role. Do not round every container automatically. Elevation belongs primarily to menus, popovers, dialogs, drawers, and other genuinely floating layers.

Component boundaries should represent reusable behavior, semantic responsibility, domain responsibility, or interaction responsibility—not only the fact that a section looks visually separate. Avoid both giant monolithic components and micro-components with no meaningful responsibility.

shadcn/ui is useful evidence for composability, inspectability, ownership, semantic variables, and accessible primitives—not a universal visual target.

## Component selection criteria

Decide from user goal and behavior, not appearance. Each choice below carries behavioral obligations defined in `accessibility.md`.

- **Button vs link vs menu button:** links navigate to a location (they can be opened, shared, and go in history); buttons change state or submit. A menu button opens a list of commands; it cannot display a current value, so do not use it as a value picker.
- **Choosing a value:** 2–4 short mutually exclusive options that apply immediately → segmented control or radio group; a bounded list where options need not be visible → native select; a large or searchable set where typing narrows choices → combobox/autocomplete; multiple selection from a visible list → checkbox group or listbox; selection with search, many items, and commit/cancel → a selection panel. Options containing their own controls need a grid, not a listbox.
- **Switching content:** tabs for parallel, separate sections viewed one at a time, where the first is the most relevant—not for sequential steps or content users must compare. Tabs that change the URL are navigation; tabs that only switch panels are panels; do not mix them. Segmented control for switching a view, sort, or filter of the same content. Disclosure for one optional region; accordion for several related sections when there is evidence users need only some. Before hiding content in tabs, accordions, or details, test simpler options: better headings, splitting pages, anchors, or a table of contents. Never hide content most users need.
- **Overlays:** dialog for a short, user-initiated, focused task or required decision; alert dialog only for critical, ideally irreversible consequences (not for undoable actions or pure information); drawer/side panel when parent context must stay visible; sheet for a scoped task on compact screens; popover for small temporary content on wide layouts (use a sheet in compact space); tooltip only as supplementary text on focusable elements—never essential information, never the only explanation of a disabled control (touch has no hover). Do not nest modals, put full pages or bulk-action tables inside dialogs, or show more than one popover at a time.
- **Collections:** table for comparing attributes across records; grid (interactive) when cells are editable or many controls would create excessive tab stops; list for scanning one item at a time; cards for independent, visually browsed objects; timeline for chronological events. Pagination when users need mostly the first pages, location, or shareable position; "load more" for exploratory browsing that should keep position; infinite scroll only for feed-like consumption with no footer dependency. Carousel only for browsing peers of equal priority with visible controls—never to hide essential content or primary actions.
- **Menus:** for actions or navigation, not for collecting values. Order items by frequency (most used first) and usually place destructive items last, unless an existing product convention differs; group with separators, and avoid deep submenu nesting.
- **Navigation structure:** see `navigation.md`.

## Feedback and message selection

Separate message **status** (info, success, warning, critical, unavailable) from **type**, then choose the least disruptive type that still reaches the user:

- Inline message: field- or control-level feedback, adjacent to its subject.
- Section message: condition affecting one region; messages about dialog content go inside the dialog.
- Banner: product- or page-wide condition not caused by the current input; usually one at a time, never for validation errors.
- Toast: brief, non-critical confirmation of something the user just did; critical or actionable information must not depend on a timed toast.
- Dialog: only when the user must decide before continuing.

Error and warning messages must offer a way to recover (action or link); an unresolved error dismissed by the user should not silently disappear for good. Keep messages short and link to detail rather than truncating them. Show success feedback when the result is not otherwise visible; skip it when the outcome is self-evident. Warn only about unexpected, irreversible loss—not consequences the user deliberately chose; prefer undo over confirmation for recoverable actions.

**Loading:** show content or placeholders as early as possible and let users keep working. As a heuristic, avoid indicators for near-instant work, use indeterminate indicators for short waits, determinate progress when duration is known or long, and background processing for very long tasks. Skeletons suit large content regions; spinners suit small, local work.

**Empty states** come in kinds: no data yet (explain what appears here and the first action), no results (show the query/filters and how to broaden or clear them), and unavailable/error/permission (say why and what to do; never disguise lost or failed data as "empty"). Replace the region that would hold the data, give one primary next action, and avoid dead ends. **Degraded states:** keep the page usable, show failure where the content would be, keep core controls, and explain unavailable critical actions.

**Saving model:** prefer explicit save for text and multi-field forms; immediate apply is appropriate for single toggles, segmented controls, and single selects. Do not mix both in one form without clear signaling. Make unsaved state visible persistently (a save/discard affordance) on long or high-value edits, preserve input after failure, and warn before discarding unsaved changes.

## Interaction and state decision matrix

Choose an interaction pattern from interruption, context, content amount, persistence, and task continuity. Use inline disclosure when the related content belongs in the current flow; a popover or menu for brief local choice/action; a dialog for a focused consequential interruption; a drawer or side panel when background context should remain available during substantial secondary work; and navigation or a separate view when the state needs durable location or deep-linking. On narrow screens, reassess available space and comparison needs rather than converting every dialog to a sheet or every panel to a drawer.

Keep state ownership explicit across the visual choice. Loading means pending work; empty means no relevant data; no-results means a query/filter found nothing; permission means access is unavailable; error means an operation failed; retry is recovery; success confirms completion; disabled means the action is unavailable. Do not collapse these into one generic state component.

For each selected pattern, define relevant default, selected/expanded, disabled, loading, error, success, and recovery states, plus what persists when the pattern moves or transforms. Common AI failures include generic modal use, hiding recovery in a toast, losing active state in disclosure, and inventing a new component where an existing primitive already owns the behavior.
