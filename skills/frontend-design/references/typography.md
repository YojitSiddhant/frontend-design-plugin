# Typography

## P0

- Establish a small, deliberate type scale with clear roles for title, section, body, metadata, label, and action text.
- Use weight, size, line height, and muted color together; do not make every hierarchy change a font-size jump.
- Keep supporting information close to its subject when it helps scanning; avoid stacking low-value labels into visual noise.
- Use readable line lengths and line heights for prose; use tighter typography only where users scan dense operational data.
- Use shared typography primitives and tokens rather than local arbitrary values.
- Use semantic type roles such as expressive/communication, productive/operational, heading, body, label, metadata, and supporting text rather than arbitrary font sizes.
- Design for text expansion: longer labels, multiline content, localization, and accessibility text scaling should reflow without clipping or destroying hierarchy.

## Reading and semantics

- Keep heading semantics independent of visual size: use real heading levels in order (one page-level heading, no skipped levels) and style them to fit the surface; do not create headings with bold paragraph text, and do not reorder levels to balance visuals.
- Base body text on a comfortable reading size for the context; use smaller body text sparingly for genuinely secondary content. A lead/intro paragraph is usually used once per page or long-form section; repeated lead styling dilutes emphasis.
- Long-form reading needs a constrained line length (roughly 45–80 characters) and looser line height; tight leading is only for short, constrained labels, never multi-line prose.
- Align line heights to a consistent vertical rhythm, and size type in relative units so zoom and user text preferences work.
- Links: distinguish links by more than color (underline by default in running text; context-only styling such as navigation may drop it); write link text that names the destination; keep visited styling where revisiting matters; announce links that open new tabs. Keep punctuation outside link text.
- Write headings, labels, and buttons in a consistent case (sentence case is the safe default) and avoid all caps for running text.

## Context

Operational interfaces may use compact type and several gray steps (Twenty documents a 13px-root, dense workspace system). Marketing and commerce can use larger type and more whitespace when it supports communication or product discovery. Neither scale is universal.

Typography should carry hierarchy before color, cards, or decoration.

Large type is justified when a focused proposition deserves attention; compact type is justified when users scan metadata, filters, listings, or technical detail. Do not use oversized headings to compensate for vague content.

Marketing and operational interfaces may legitimately use different type density while remaining part of one product system.
