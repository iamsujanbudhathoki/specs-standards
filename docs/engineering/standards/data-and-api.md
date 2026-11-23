# Data and API Contract Standards

## Contract first
- Inspect the authoritative backend schema, OpenAPI definition, generated client, API implementation, or approved contract before writing frontend data logic.
- Trace the exact endpoint, request shape, response shape, nullability, enums, pagination model, and error format.
- The frontend must use canonical field names and types. Do not create aliases for guessed field names or support undocumented response variants.
- If backend code and documentation disagree, identify the mismatch. Do not silently pick whichever is easier.
- If no authoritative contract can be found, stop the affected implementation and request clarification rather than inventing one.

## Data flow
- Keep network access in the established API/service layer.
- Use the existing API client, authentication mechanism, and error normalization pattern.
- Parse or validate untrusted responses at the appropriate boundary when the project requires runtime validation.
- Keep server-owned state in the established server-state layer, such as TanStack Query when installed.
- Map API data to view models only when a deliberate presentation boundary requires it. Keep the mapping explicit and typed.
- Avoid fetching the same data independently in multiple places when the existing architecture provides a shared query or data layer.

## No assumption-based fallbacks
Do not hide missing data or contract errors using patterns such as:
```ts
const messages = response.messages || response.results || response.chats || [];
const title = record.title || record.name || "Untitled";
const items = apiData ?? [];
```
These examples are incorrect when the contract requires one canonical field and a missing field indicates invalid data.

Instead, type and validate the actual contract, then handle valid states explicitly:
```ts
type MessageResponse = {
  messages: Message[];
};

function readMessages(response: MessageResponse): Message[] {
  return response.messages;
}
```
This compile-time example assumes the response has already been validated or is provided by a trusted, correctly typed API client. TypeScript types alone do not validate arbitrary JSON at runtime.

## Important nuance
`||`, `??`, `?.`, and ternaries are valid language features—not banned syntax. Use them when optionality is explicitly part of the domain contract and the resulting behavior is intentional. Do not use them to guess alternate fields, mask malformed responses, invent a default business value, or suppress errors.

## Defaults and normalization
- Use defaults only when specified by product requirements or the domain contract.
- Do not silently convert invalid values into valid-looking values.
- Do not normalize enum strings, dates, identifiers, or units unless the contract defines the normalization.
- Do not treat an API failure as an empty successful response.
- Keep dates, time zones, currency, units, and numeric precision consistent with the contract.

## Mutations
- Send the exact documented request shape.
- Do not send frontend-only fields to the API unless the contract expects them.
- Do not claim success until the operation succeeds.
- Handle validation and server errors using the actual error contract.
- Refresh or update affected server state using the established cache strategy.
