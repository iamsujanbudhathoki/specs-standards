# Error Handling and UI States

## Model states explicitly
For each asynchronous feature, determine which states are applicable:
- Initial/loading
- Success with data
- Success with no results
- Recoverable request or validation error
- Permission or authentication error, when defined by the product
- Mutation pending, success, and failure

Do not add meaningless states or invent behavior. Follow the API contract and product requirements.

## Error handling
- Never swallow errors silently.
- Do not catch an error only to return `[]`, `{}`, `null`, or a success-shaped object unless that behavior is explicitly part of a documented contract.
- Preserve useful error details in logs and map errors to user-facing messages using the established error-handling layer.
- Do not expose secrets, stack traces, tokens, or sensitive server details to end users.
- Avoid duplicate error notifications from multiple layers for the same failure.
- Do not retry mutations automatically unless the operation is safe and the retry policy is explicitly defined.
- Do not invent permission-denied or not-found behavior. Follow the real response and product rules.

## Empty versus error
- Empty state means the request succeeded and the authoritative result contains no records.
- Error state means the request failed or the response was invalid.
- Never convert an error into an empty state to simplify rendering.
- Empty-state copy and actions must be relevant to the actual feature. Do not show an action that the user cannot perform.

## Success feedback
- Show success feedback only after confirmed success.
- Do not clear user input or close a form before success unless the product flow explicitly requires it.
- Keep error feedback actionable and specific without claiming facts that are not known.
