# Testing and Quality Standards

## Repository checks
Before choosing commands, inspect `package.json` and the repository scripts. Use the actual configured commands for:
- Type checking
- Linting
- Formatting verification
- Unit/component tests
- Integration or end-to-end tests
- Production build

Do not invent script names or claim a command exists without checking.

## Test behavior, not implementation trivia
- Test important user-visible outcomes, domain rules, validation, and error handling.
- Include tests for relevant loading, empty, success, and failure states.
- Test boundary cases that follow from the actual contract.
- Do not write tests that merely preserve incorrect behavior or guessed requirements.
- Prefer accessible queries and realistic user interactions.
- Mock external boundaries when appropriate, but do not introduce mock data into production code.
- Keep test fixtures consistent with canonical schemas and enums.

## Accessibility and responsive quality
- Use labels, semantic controls, keyboard navigation, visible focus, and meaningful accessible names.
- Do not use color alone to convey status.
- Check responsive layouts with long labels, large datasets, empty results, and validation errors.
- Avoid brittle selectors that depend on internal component-library markup.

## Completion criteria
A task is complete only when:
1. The implementation matches the approved requirement.
2. Data fields and behavior match the authoritative contract.
3. No assumption-based fallback or invented behavior was introduced.
4. Types and lint rules are satisfied, where checks are available.
5. Relevant tests pass, or limitations are reported accurately.
6. The change does not introduce unrelated modifications.
7. Any unresolved contract ambiguity is documented.
