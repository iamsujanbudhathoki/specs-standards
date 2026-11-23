# React and TypeScript Standards

## Component design
- Use function components and the repository's established export convention.
- Give components one clear responsibility. Split a component when its logic, state, or rendering becomes difficult to reason about—not merely to reduce line count.
- Keep domain/business rules outside reusable presentation components where practical.
- Prefer composition and explicit props over implicit global dependencies.
- Do not create abstractions used only once unless they materially clarify the code or are required by the architecture.
- Keep component state as close as practical to the components that own it. Lift state only when multiple consumers genuinely need the same source of truth.
- Do not mirror props or query data into local state without a defined synchronization requirement.

## TypeScript
- Preserve strict typing. Do not use `any` to bypass a type error.
- Use `unknown` at genuinely untrusted boundaries and narrow it before use.
- Prefer existing domain types and generated API types. Do not independently redefine a server-owned type.
- Use discriminated unions for genuinely distinct states and variants.
- Avoid type assertions (`as`) unless there is a specific, verified reason the compiler cannot express. Explain non-obvious assertions.
- Do not use non-null assertions (`!`) to silence uncertainty. Establish and validate the invariant instead.
- Avoid duplicate string literals for domain values. Reuse the canonical enum or constant when one exists.
- Do not add a generic type, utility type, or abstraction that makes the implementation harder to understand than the concrete model.

## Naming and readability
- Use descriptive names based on domain meaning: `selectedPublication`, not `data2`.
- Components and types: `PascalCase`. Variables and functions: `camelCase`. Constants: follow the repository's established convention.
- Boolean names should read as predicates, such as `isLoading`, `hasPermission`, or `canSubmit`.
- Event handlers should describe the event or action, such as `handleSubmit` or `handleSelectionChange`.
- Avoid unnecessary abbreviations, vague names, misleading names, and excessively generic names such as `handleData`.
- Keep formatting consistent with the project's formatter. Do not manually fight automated formatting.

## Hooks and effects
- Follow the Rules of Hooks.
- Do not use effects to calculate values that can be derived during render.
- Do not use effects to synchronize two pieces of React state when one can be derived from the other.
- Use effects for synchronization with external systems, subscriptions, or imperative APIs—not as a default response to every state change.
- Declare dependencies correctly. Do not suppress dependency lint rules just to make an effect run a preferred number of times.
- Do not move side effects into render or memoization callbacks.
- Use `useMemo` and `useCallback` when there is a measured or clear referential-stability/performance reason, or when required by an API contract. Do not apply them mechanically.

## State and rendering
- Keep one authoritative source of truth for each piece of state.
- Do not use array indexes as keys when items have stable identifiers.
- Render actual data from the selected record or API response. Never replace missing data with unrelated or static content.
- Distinguish an explicitly empty value from a missing or invalid value according to the domain contract.
- Do not use conditional expressions to quietly substitute a different business value when required data is absent.
- Use semantic HTML and keyboard-accessible interaction patterns.

## Imports and modules
- Follow existing aliases, barrel-export conventions, and module boundaries.
- Avoid circular dependencies and importing internal implementation details from unrelated features.
- Do not create duplicate API clients, duplicate design tokens, or parallel shared-component systems.
