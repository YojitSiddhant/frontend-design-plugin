# Forms

## P0

- Group fields by the user's mental task and sequence them from essential to conditional.
- Every field needs a visible or programmatically associated label, useful help where needed, and an actionable error.
- Preserve entered values and explain validation near the relevant field; do not rely on color alone.
- Make the primary submit action clear and distinguish cancellation, reset, and destructive actions.
- Design loading, success, failure, disabled, permission, and duplicate-submit states.
- Use progressive disclosure for advanced settings and keep related choices together.
- Put a task-first form where the user expects it when the product is a service or transaction. Preserve sequence, context, and actionable feedback rather than treating the form as decorative hero content.
- Use persistent understandable labels, useful help, recovery instructions, and preservation of entered values after failure. Distinguish required, optional, read-only, disabled, and unavailable states.
- Choose controls by selection model: one or many, searchable or bounded, temporary or committed, comparable or direct, frequent or occasional. Verify the choice with larger text, longer labels, keyboard, touch, and mobile layouts.

## Validation and errors

- Validate on submit by default; avoid validating while the user types or on first blur. Once a field has failed, re-validation as the user corrects it is helpful. Always validate on the server as well.
- On a failed submit with errors, show an error summary at the top of the form/main content, move focus to it, and link each item to its field; repeat the same message inline next to the field. Indicate the error in the page title where the product convention supports it.
- Write errors as specific instructions for recovery ("Enter a date in the past"), not blame or generic text ("Invalid input"). Normalize harmless formatting (spaces, dashes) rather than rejecting it.
- Do not use field validation for eligibility, permission, or service-capacity problems; those need their own explanation and route.
- Mark optional fields in words rather than relying on asterisk conventions alone; do not ask for information already provided.
- For long or high-stakes transactions, consider sequencing (one decision per step) and a review step with per-answer change links before final submission. For quick, expert, or repeated editing, a single dense form is often better—choose by task, not by pattern fashion.

See `components.md` for the explicit-save vs immediate-apply decision.

## Context

Booking forms need availability and timezone clarity. Survey flows need progress, preview/publish modes, and completion feedback. Document workflows need explicit recipients, status, and signing actions. These patterns are contextual, not universal.

See `accessibility.md` and `responsive-design.md` for interaction and mobile requirements.
