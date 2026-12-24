# Reference Sources

Phase 1A research sources. These are provenance for extracted principles, not templates to copy.

- [Cal.com](https://github.com/calcom/cal.com) — scheduling UX, booking flows, forms, settings, and shared UI. Relevant paths include `packages/ui` and `packages/features`.
- [Twenty](https://github.com/twentyhq/twenty) — explicit design doctrine, semantic tokens, calm dense CRM UI, command workflows, panels, and accessibility. See `DESIGN.md`, `packages/twenty-ui`, and `packages/twenty-front`.
- [Plane](https://github.com/makeplane/plane) — workspace navigation, productivity surfaces, issue views, filters, boards, and editor composition. See `apps/space`, `apps/web`, and `packages/editor`.
- [Dub](https://github.com/dubinc/dub) — polished SaaS application composition, analytics, workspace flows, and separation of product/public surfaces. See `apps/web` and `packages/ui`.
- [shadcn/ui](https://github.com/shadcn-ui/ui) — composability, source ownership, registries, semantic variables, themes, and accessible primitives. See `apps/v4/registry` and `apps/v4/components`; do not treat its default styling as universal.
- [Formbricks](https://github.com/formbricks/formbricks) — survey/form UI, configuration workflows, preview/publish modes, response states, and reusable survey components. See `packages/survey-ui` and `apps/web`.
- [Documenso](https://github.com/documenso/documenso) — document workflows, status/action clarity, accessible Radix-based primitives, and multi-step interactions. See `packages/ui` and `apps/remix/app`.
- [Vercel Commerce](https://github.com/vercel/commerce) — Next.js storefront architecture, product presentation, search, cart, responsive navigation, and consumer browsing patterns. See `app` and `components`.

## Evidence standard

Use repository paths as provenance for principles. Do not copy substantial source code, assets, branding, or complete layouts. Context-specific evidence must not become a universal rule without cross-repository support.

## Phase 1B — Production Website References

These sources provide observed production-design evidence, not templates or brand targets.

- [Apple](https://www.apple.com/) — focused product storytelling, campaign pacing, product imagery, concise copy, and restrained hierarchy.
- [Airbnb](https://www.airbnb.com/) — search-first marketplace composition, listing cards as independent objects, filters, metadata, and discovery footers.
- [Uber](https://www.uber.com/) — task-first service forms, audience-specific paths, direct CTAs, and operational clarity.
- [Vercel](https://vercel.com/) — technical platform taxonomy, product breadth, ecosystem navigation, and high-contrast infrastructure presentation.
- [Stripe](https://stripe.com/) — long-form product education, technical evidence, pricing clarity, customer proof, and developer-oriented navigation.
- [Linear](https://linear.app/) — product-led storytelling, interface previews, workflow vocabulary, compact navigation, and precise visual identity.
- [Zomato](https://www.zomato.com/) — local food discovery, collections, filters, offers, scale evidence, and high-density result metadata.
- [Swiggy](https://www.swiggy.com/) — location-first discovery, multi-service categories, search, grocery taxonomy, and transactional density.
- [Notion](https://www.notion.com/) — contextual product examples, interface-led explanation, approachable collaboration storytelling, and flexible product positioning.
- [GitHub](https://github.com/) — dense ecosystem navigation, developer-oriented taxonomy, capability grouping, and functional credibility.

Brand-specific pacing, colors, gradients, card treatments, navigation taxonomies, and visual identities are evidence for reasoning—not universal rules to reproduce.

## Phase 1C — Professional Design System References

These official sources provide formal guidance and reasoning, not visual templates or brand targets.

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) — clarity, simplicity without indiscriminate minimalism, platform adaptation, typography legibility, accessibility, alignment, progressive disclosure, and content hierarchy.
- [Google Material Design 3](https://m3.material.io/) — semantic foundations, design tokens, adaptive components, interaction states, theming, overlays, and contextual motion. Exact Material aesthetics are not universal defaults.
- [IBM Carbon Design System](https://carbondesignsystem.com/) — enterprise foundations, semantic color and layered surfaces, productive versus expressive typography, spacing systems, action hierarchy, component states, and accessibility.
- [Atlassian Design System](https://atlassian.design/) — decision tokens, spacing and optical adjustment, grids, content quality, inclusive language, accessibility, reusable components, and consistency across complex teamwork products.

The generalizable contribution is the reasoning behind semantic roles, predictable behavior, states, accessibility, and controlled extension. Exact palettes, scales, dimensions, breakpoints, component implementations, and brand conventions remain system-specific.

## Phase 2 — Responsive, spacing, and shape hardening sources

### First-party guidance

- [GitHub Primer foundations](https://primer.style/product/getting-started/foundations/) — responsive experiences adapt to device and user preferences; layout, responsive primitives, labels, and contextual metadata.
- [Atlassian spacing](https://atlassian.design/foundations/spacing/) and [layout primitives](https://atlassian.design/foundations/spacing/primitives) — constrained scales, proximity, hierarchy, rhythm, optical adjustment, and composable layout.
- [IBM Carbon spacing](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) — component versus layout spacing, stack primitives, density, and breakpoint adjustments.
- [Apple HIG layout](https://developer.apple.com/design/human-interface-guidelines/layout) — grouping, alignment, progressive disclosure, available-space adaptation, text-size changes, localization, and preserving functionality across size classes.

## V1.3 — Design-intelligence research (2026-12-24)

Official sources were read for transferable reasoning only; no text, assets, token values, or layouts were copied. Access status is recorded honestly.

- [W3C WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) — **read** (read-me-first, keyboard interface, landmarks, menu/menu button, tabs, disclosure, accordion, combobox, listbox, grid, table, dialog, carousel, breadcrumb): role-created behavioral obligations.
- [GOV.UK Design System](https://design-system.service.gov.uk/) — **read** (validation, error summary/message, question pages, check answers, tabs, accordion, details, task list, pagination, table, warning text, notification banner, layout, spacing; typography page unavailable): when-not-to-use discipline, error recovery, task completion.
- [GitHub Primer](https://primer.style/product/ui-patterns/) — **read** (UI patterns: saving, empty states, notification messaging, loading, forms, degraded experiences, progressive disclosure, navigation, data visualization; responsive, layout; DataTable, ActionMenu, SelectPanel, Tooltip, SegmentedControl).
- [IBM Carbon](https://carbondesignsystem.com/patterns/overview/) — **read** (patterns overview, notifications, empty states, dialogs, Carbon for AI): foundations vs components vs patterns; least-disruptive notification; empty-state kinds.
- [Atlassian Design System](https://atlassian.design/foundations/tokens) — **read** (tokens, elevation, radius, content, component index): tokens as named decisions; role-based elevation and radius.
- [Shopify Polaris / app design](https://shopify.dev/docs/apps/design/layout) — **partially read** (Polaris API overview, app layout, app structure, visual design): admin layout by page type, row actions, status-not-category color. Resource-index and bulk-action pattern pages were not reached.
- [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) — **read via structured data** (layout, alerts, sheets, popovers, feedback, loading, right-to-left, searching); the rendered site was not readable.
- [Microsoft Fluent 2](https://fluent2.microsoft.design/) — **partially read** (design principles, layout, accessibility): platform adaptation, responsive techniques including re-architecture, focus continuity.
- [Adobe Spectrum](https://spectrum.adobe.com/) — **partially read** (attention hierarchy only); other pages were not retrievable.
- [Material Design 3](https://m3.material.io/) — **not readable** in this research (JavaScript-rendered pages returned no content; layout subpaths returned 404). No new Material-derived guidance was added in V1.3; earlier Phase 1C provenance stands.

## V1.3 Phase B — Completed research (2026-12-24)

Documented findings unless marked inferred; no exact values, assets, or code adopted.

- **Material Design 3** — m3.material.io remains unreadable (JS-rendered). Researched via official Android guidance: [adaptive layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive), [window size classes](https://developer.android.com/develop/ui/compose/layouts/adaptive/window-size-classes), [canonical layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts), [adaptive navigation](https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-navigation), [Material 3 in Compose](https://developer.android.com/develop/ui/compose/designsystems/material3); [material-web README](https://github.com/material-components/material-web) (maintenance mode pending new maintainers); [compose-samples](https://github.com/android/compose-samples) (active; several samples obsolete). Used: window-not-device decisions, list-detail continuity, supporting pane, single navigation model, paired color roles. Material motion/state pages not reached.
- **Shopify Polaris** — current guidance is App Home / Polaris web components: [App Home patterns](https://shopify.dev/docs/api/app-home/latest/patterns) (resource-index, details, settings templates; index-table composition), [app layout](https://shopify.dev/docs/apps/design/layout), [app structure](https://shopify.dev/docs/apps/design/app-structure). [Shopify/polaris](https://github.com/Shopify/polaris) React library is archived/legacy. Used: index → detail return path, detail primary/aside structure, selection-replaces-toolbar bulk bar, confirmation for bulk destructive actions, persistent save/discard for dirty forms. Cross-page select-all, validation, and multi-step guidance not documented in pages reached.
- **Adobe Spectrum / React Aria** — [React Aria docs](https://react-aria.adobe.com/) (selection, collections, ComboBox, Table, Toolbar, quality: interactions/i18n/accessibility); [adobe/react-spectrum](https://github.com/adobe/react-spectrum), [spectrum-web-components](https://github.com/adobe/spectrum-web-components) (active). Used: toggle vs replace selection, touch-as-toggle, select-all scope, hover as pointer-only, logical properties for RTL. Spectrum action-bar, density, and platform-scale pages returned 404 (not researched).
- **Microsoft Fluent 2** — [toolbar](https://fluent2.microsoft.design/components/web/react/core/toolbar/usage), [dialog](https://fluent2.microsoft.design/components/web/react/core/dialog/usage), [menu](https://fluent2.microsoft.design/components/web/react/core/menu/usage), [message bar](https://fluent2.microsoft.design/components/web/react/core/messagebar/usage), [motion](https://fluent2.microsoft.design/motion), typography, content design; [microsoft/fluentui](https://github.com/microsoft/fluentui) current (v9). Used: toolbar overflow, menu ordering, recoverable messages, live-region urgency. Data grid page 404; fluentui-web-components repo 404; Storybook JS-only.
- **GOV.UK typography** — [type scale](https://design-system.service.gov.uk/styles/type-scale/) (also repo `src/styles/type-scale/index.md` in [govuk-design-system](https://github.com/alphagov/govuk-design-system)), [headings](https://design-system.service.gov.uk/styles/headings/), [paragraphs](https://design-system.service.gov.uk/styles/paragraphs/), [links](https://design-system.service.gov.uk/styles/links/), [typeface](https://design-system.service.gov.uk/styles/typeface/). Used: heading semantics, one lead paragraph, rhythm, relative units, link conventions.
- **Positive composition** — [Apple HIG layout/typography/color/motion](https://developer.apple.com/design/human-interface-guidelines/) (structured data, partly read), [Atlassian spacing](https://atlassian.design/foundations/spacing) and [typography](https://atlassian.design/foundations/typography), [Carbon typography](https://carbondesignsystem.com/elements/typography/overview/) and [motion](https://carbondesignsystem.com/elements/motion/overview/). Used: focal point via placement/scale/space, step ladders, rhythm, sparing color, productive vs expressive motion. Reading-width range is synthesized (inferred), not taken from one source.

## Phase 2 — Secondary agent-oriented reference

- [Design System Skills](https://github.com/dylantarre/design-system-skills) — implementation reference for spacing, radius, breakpoints, responsive typography, layout primitives, and accessibility. It is not treated as equivalent authority to the first-party sources, and its architecture is not copied.
