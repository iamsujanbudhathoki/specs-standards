# Engineering Standards for AI Agents

## Mission
Build maintainable, accessible, type-safe React features that follow the product requirements and the repository's existing architecture. Do not invent requirements, data, API behavior, fields, enums, routes, permissions, or UI states.

## Mandatory workflow
Before changing code:
1. Read this file and the relevant standards under `docs/engineering/standards/`.
2. Inspect the repository: `package.json`, lockfile, TypeScript config, lint/format config, route structure, existing components, API client, schemas/types, and nearby implementations.
3. Identify the exact requirement and trace the relevant data flow from the authoritative contract to the UI.
4. Confirm which libraries and versions are actually installed. Do not assume a TanStack package is present merely because the project uses another TanStack package.
5. Make the smallest complete change consistent with the existing architecture.
6. Run the applicable type checks, lint, tests, and build. Report commands that could not be run and why.

## Source-of-truth hierarchy
Use this order when sources conflict:
1. Explicit, approved product requirements and acceptance criteria.
2. Authoritative backend/API contract, schema, generated client, and domain types.
3. Existing documented architecture and established project conventions.
4. Existing implementation, after verifying it is correct and current.
5. A clarification from the responsible developer/product owner.

Do not resolve conflicts by guessing. Identify the mismatch and ask for clarification or report the blocker.

## Non-negotiable rules
- No invented API fields, alternative response shapes, aliases, enums, permission rules, or undocumented compatibility behavior.
- No mock data, placeholder success states, fake API results, or hardcoded production data unless the task explicitly requests them.
- No fallback logic that conceals missing or invalid required data. Do not use `||`, `??`, ternaries, optional chaining, empty arrays/objects, or default values merely to hide a contract mismatch.
- These operators are not categorically forbidden. Use optional chaining, nullish coalescing, conditional rendering, and defaults when the domain explicitly permits absence and the behavior is documented.
- Validate external data at a trust boundary. Surface invalid required data with a clear, observable error; do not silently coerce it into a plausible value.
- Backend/API contracts are authoritative for server-owned data. Do not duplicate business rules in the UI unless the requirements explicitly call for client-side validation or presentation logic.
- Reuse canonical types, enums, schemas, API clients, and shared components. Do not create competing definitions.
- Do not add dependencies or change architectural patterns without a demonstrated need and approval where required.
- Preserve existing behavior outside the requested scope.
- Do not claim checks passed unless they were actually run and passed.

## Required implementation approach
- Trace data end to end: requirement → API/schema → typed data layer → query/mutation → UI state → user-visible outcome.
- Handle loading, success, empty, and error states when applicable to the actual feature.
- Keep business logic out of presentation components when it can be expressed in a reusable domain/service layer.
- Use semantic HTML, accessible controls, and explicit labels.
- Prefer small, cohesive components and descriptive names over clever abstractions.
- Avoid unrelated refactors, speculative extensibility, and premature abstractions.

## Styling ownership
- Ant Design owns its provided complex components and their interaction behavior.
- Tailwind CSS owns page layout, responsive layout, spacing, alignment, and simple presentation around components.
- Use AntD theme tokens and supported component APIs for AntD internals. Do not fight AntD styles with escalating selector specificity or scattered `!important`.
- Follow `docs/engineering/standards/antd.md` and `tailwind.md`.

## Before finishing
- Verify the change against the requirement and authoritative contract.
- Check for invented fields, fallback masking, duplicated types, hardcoded data, inaccessible controls, and styling conflicts.
- Run available checks and report results honestly.
- Summarize what changed, relevant files, tests/checks, and any unresolved contract questions.
