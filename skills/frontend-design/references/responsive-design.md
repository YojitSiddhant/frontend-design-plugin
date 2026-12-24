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
- Responsive transformation must preserve important content and task capability. `Hide` requires explicit justification, a genuinely nonessential role, or an accessible equivalent; narrow width alone is not authorization to remove content, actions, filters, or destinations.
- Test long labels, overflow, loading, empty, error, and keyboard states at narrow widths.
- Decide explicitly what remains primary, what navigation transforms, what moves or disappears, what stacks, how grids and tables change, how imagery crops, and how typography, spacing, and touch targets adjust.
- Test more than viewport widths: larger text, longer labels, localization, multiline content, orientation, safe areas where relevant, touch, pointer, and keyboard input.
- Use expanded desktop space for useful parallel work or denser information when the task benefits from it; do not stretch mobile controls to fill a desktop pane.

Responsive choices belong to the product context: storefront browsing, dense CRM work, booking, and document workflows have different priorities.

Reject “desktop layout, proportionally shrunk.” Ask what remains, moves, stacks, scrolls, becomes a drawer or menu, is progressively disclosed, disappears, or must stay immediately accessible. Desktop may support simultaneous work; mobile may require a sequential interaction model.

## Adaptive transformation contract

For each major region, choose from `keep`, `resize`, `reflow`, `reorder`, `stack`, `wrap`, `scroll`, `collapse`, `disclose`, `move`, `condense`, `paginate`, `drawer/sheet`, `menu`, `substitute`, or `hide`. Choose from the task and content—not a breakpoint recipe. `Hide` requires an accessible alternative or a clear nonessential role.

Record the transformation concisely as desktop → intermediate → narrow behavior. Examples: sidebar → collapsible rail → drawer; filter toolbar → condensed controls → filter trigger and sheet; comparison table → selective columns or intentional horizontal scroll → row detail/disclosure. Do not convert every table to cards or every grid to a one-column stack.

Decide by available space (size classes, container width), not by device name or orientation. Keep functionality equivalent across sizes; change how much is visible at once and the interaction model, not what users can do. `transform` (re-architect, e.g. list-detail → single pane with back navigation) and `carousel` are also available, but carousel must not hide essential content or primary actions.

**List-detail continuity:** when space allows both panes, show list and detail together; when it narrows, show one pane and keep the current detail rather than dropping the user back to the list; when it widens again, restore the list with the current item marked. In single-pane mode, back from detail returns to the list. Keep selection and the active record as application state, independent of the current layout. A supporting pane is subordinate to the primary content and may move below it or into disclosure when space is short; height also constrains layout (e.g. short landscape windows rarely support two panes). One navigation model should drive all navigation presentations (bar, rail, drawer) so destinations never differ between widths.

None of these is automatic: table → cards, sidebar → drawer, toolbar → filter sheet, multi-column grid → one column, and dialog → full-screen sheet each need a reason grounded in the task. A compact table, a horizontal filter strip, a collapsible rail, or a two-column narrow grid is often the better answer.

Responsive behavior also depends on available height, pointer/touch/keyboard input, text-size preferences, localization, reduced motion, contrast, resizable windows, performance, and content length. Test between nominal breakpoints and at 320px where applicable; verify long labels, larger text, multiline content, missing metadata, landscape, intentional overflow, focus order, and mobile page length.

## Responsive transformation decision matrix

### Problem

A breakpoint can change dimensions without preserving the user's task, relationships, state, or discoverability. Decide the transformation from the experience that must survive, not from a generic mobile recipe.

### Use when

Any major region changes across available space: navigation, side panels, grids, tables, toolbars, forms, media, or contextual detail.

### Decision factors

First identify the primary task, information and actions that must remain available, context that must remain simultaneous, secondary content that may be disclosed, interaction state that must survive, existing product conventions, available width/height, content length and localization, pointer/touch/keyboard input, overflow, and text expansion.

Then select only the transformations that fit the task: `KEEP`, `RESIZE`, `REFLOW`, `REORDER`, `WRAP`, `STACK`, `SCROLL`, `DISCLOSE`, `COLLAPSE`, `DRAWER`, `SHEET`, `SUBSTITUTE`, `MOVE`, `CONDENSE`, `PAGINATE`, or `HIDE`. `HIDE` requires strong justification and an accessible alternative where the information or action remains needed.

### Transformation record

Record the meaningful behavior as `Desktop → Intermediate width → Narrow/mobile`, or fewer stages when the available space does not create distinct behaviors. State what remains primary, what moves or becomes secondary, what state is preserved, and why the chosen option is preferable to simply shrinking and stacking.

### Verification questions

- Is functionality preserved and important information still discoverable?
- Is selection, expansion, filtering, navigation, or active context preserved?
- Do keyboard and touch interactions remain appropriate?
- Does text expansion avoid clipping and preserve logical reading/focus order?
- Is overflow intentional and usable rather than accidental?

Implementation guidance provides options, not reusable visual templates. Product context, task, content, existing system behavior, and accessibility determine the result.
