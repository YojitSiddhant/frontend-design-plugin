# Responsive Design

## Core principle

Responsive design is content prioritization and structural transformation, not simply shrinking desktop UI.

## P0

- Identify the primary task and preserve it at every viewport.
- Transform navigation into a drawer, menu, or compact control when persistent desktop navigation no longer fits.
- Reprioritize table columns, rows, filters, and actions; use an alternate mobile composition when comparison cannot survive narrow width.
- Stack and resize form controls while preserving labels, errors, action order, and touch targets.
- Make dialogs and side panels viewport-aware, with usable scrolling and clear close/focus behavior.
- Adjust typography and spacing selectively; do not uniformly compress everything.
- Hide, move, or progressively disclose secondary information only after identifying its role.
- Test long labels, overflow, loading, empty, error, and keyboard states at narrow widths.
- Decide explicitly what remains primary, what navigation transforms, what moves or disappears, what stacks, how grids and tables change, how imagery crops, and how typography, spacing, and touch targets adjust.
- Test more than viewport widths: larger text, longer labels, localization, multiline content, orientation, safe areas where relevant, touch, pointer, and keyboard input.
- Use expanded desktop space for useful parallel work or denser information when the task benefits from it; do not stretch mobile controls to fill a desktop pane.

Responsive choices belong to the product context: storefront browsing, dense CRM work, booking, and document workflows have different priorities.

Reject “desktop layout, proportionally shrunk.” Ask what remains, moves, stacks, scrolls, becomes a drawer or menu, is progressively disclosed, disappears, or must stay immediately accessible. Desktop may support simultaneous work; mobile may require a sequential interaction model.

## Adaptive transformation contract

For each major region, choose from `keep`, `resize`, `reflow`, `reorder`, `stack`, `wrap`, `scroll`, `collapse`, `disclose`, `move`, `condense`, `paginate`, `drawer/sheet`, `menu`, `substitute`, or `hide`. Choose from the task and content—not a breakpoint recipe. `Hide` requires an accessible alternative or a clear nonessential role.

Record the transformation concisely as desktop → intermediate → narrow behavior. Examples: sidebar → collapsible rail → drawer; filter toolbar → condensed controls → filter trigger and sheet; comparison table → selective columns or intentional horizontal scroll → row detail/disclosure. Do not convert every table to cards or every grid to a one-column stack.

Responsive behavior also depends on available height, pointer/touch/keyboard input, text-size preferences, localization, reduced motion, contrast, resizable windows, performance, and content length. Test between nominal breakpoints and at 320px where applicable; verify long labels, larger text, multiline content, missing metadata, landscape, intentional overflow, focus order, and mobile page length.
