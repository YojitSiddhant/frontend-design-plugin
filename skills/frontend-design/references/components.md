# Components

## P0 architecture

- **Tokens** define semantic roles such as surface, text, border, accent, danger, spacing, type, and motion.
- **Accessible primitives** own keyboard behavior, focus, ARIA state, overlays, and baseline interaction states.
- **Shared components** provide stable patterns such as buttons, fields, lists, menus, dialogs, tabs, and feedback.
- **Feature components** compose shared components for a workflow.
- **Domain components** express product concepts such as bookings, records, surveys, documents, or products.

Use meaningful variants for real states or contexts, not arbitrary visual combinations. Reuse the closest existing sibling pattern before creating a new component, and verify it in its real parent and all important states.

shadcn/ui is useful evidence for composability, inspectability, ownership, semantic variables, and accessible primitives—not a universal visual target.
