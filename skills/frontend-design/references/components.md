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

## Interaction and state decision matrix

Choose an interaction pattern from interruption, context, content amount, persistence, and task continuity. Use inline disclosure when the related content belongs in the current flow; a popover or menu for brief local choice/action; a dialog for a focused consequential interruption; a drawer or side panel when background context should remain available during substantial secondary work; and navigation or a separate view when the state needs durable location or deep-linking. On narrow screens, reassess available space and comparison needs rather than converting every dialog to a sheet or every panel to a drawer.

Keep state ownership explicit across the visual choice. Loading means pending work; empty means no relevant data; no-results means a query/filter found nothing; permission means access is unavailable; error means an operation failed; retry is recovery; success confirms completion; disabled means the action is unavailable. Do not collapse these into one generic state component.

For each selected pattern, define relevant default, selected/expanded, disabled, loading, error, success, and recovery states, plus what persists when the pattern moves or transforms. Common AI failures include generic modal use, hiding recovery in a toast, losing active state in disclosure, and inventing a new component where an existing primitive already owns the behavior.
