# Navigation

## P0

- Navigation should reflect the product's information architecture and recurring tasks.
- Keep location, current selection, and available next actions clear without relying on color alone.
- Complex applications benefit from stable landmarks, consistent page headers, and contextual detail surfaces.
- Group related destinations by meaning; do not turn every feature into a top-level item.
- Use menus, search, command access, or progressive disclosure when the destination set is large.
- Provide keyboard access, visible focus, sensible ordering, and an accessible mobile transformation.
- Let navigation reflect product categories, user roles, service paths, discovery needs, technical taxonomy, and local context. Do not default to a sidebar, mega menu, centered navbar, or hamburger-only mobile structure.
- On mobile, preserve access to the primary task rather than merely collapsing every link.

## Context

Workspaces and CRMs may need persistent side navigation and command menus. Commerce needs discovery, search, categories, and cart access. Booking and document products should organize around their workflows. Avoid importing an application sidebar into unrelated pages.

## Search and discovery

Search-heavy products need clear query entry, relevant location or scope, categories, nearby filters, result count or scope, meaningful metadata, sorting where useful, progressive disclosure, no-result states, and mobile prioritization. Do not design a discovery interface like a marketing landing page.

Select navigation components by hierarchy and context: use tabs for related views, breadcrumbs for hierarchical location, menus for choices/actions, and drawers or side navigation for larger structures. Preserve equivalent behavior across features without forcing identical layouts.

Navigation is links, not application menus: site and app navigation belongs in a labeled `nav` with links and a current-location indicator (`aria-current`). Tabs that change the URL are navigation; tabs that only switch panels are in-page controls. When a sidebar or local navigation transforms on narrow screens, never remove the path back to the parent level. Give search a prominent, consistent location in search-heavy products, show its scope, and keep the query visible with results.

Documentation and technical content need persistent section navigation, an in-page outline or anchors for long pages, search, and stable deep links; reading width and code legibility outrank decorative chrome.

Do not universalize a sidebar, top nav, bottom nav, mega menu, hamburger menu, or tabs. Choose the mechanism from information architecture, recurring tasks, product depth, user roles, surface type, and viewport.
