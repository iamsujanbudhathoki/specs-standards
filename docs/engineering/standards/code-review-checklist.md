# AI and Human Code Review Checklist

## Requirements and contracts
- [ ] Does the implementation satisfy the actual requirement and acceptance criteria?
- [ ] Were the relevant backend/API contracts inspected?
- [ ] Are field names, types, enums, nullability, permissions, and request/response shapes canonical?
- [ ] Is any ambiguity or contract mismatch reported rather than guessed?

## Assumptions and data integrity
- [ ] Is there any invented data, placeholder behavior, undocumented compatibility branch, or hardcoded production value?
- [ ] Is `||`, `??`, `?.`, a ternary, or a default being used to conceal invalid/missing required data?
- [ ] Are API errors kept distinct from valid empty results?
- [ ] Are types backed by real contracts? Has TypeScript-only validation been mistaken for runtime validation?
- [ ] Is the same domain type or rule defined in multiple places?

## React and TanStack
- [ ] Are components cohesive and hooks used correctly?
- [ ] Is derived state calculated rather than duplicated?
- [ ] Are effects necessary and correctly subscribed?
- [ ] Are installed TanStack packages and versions verified?
- [ ] Are query keys, mutations, cache updates, route state, and table behavior consistent with the established architecture?

## AntD and Tailwind
- [ ] Are existing shared components reused?
- [ ] Does AntD own complex component behavior and internal styling?
- [ ] Does Tailwind own layout and surrounding presentation?
- [ ] Are theme tokens and configured breakpoints used?
- [ ] Are arbitrary fixed dimensions justified by a real design requirement?
- [ ] Are conflicting classes, `!important`, and brittle AntD internal selectors avoided?
- [ ] Is the result responsive and accessible?

## Verification
- [ ] Were relevant type checks, lint, tests, and build run where available?
- [ ] Are the reported results accurate?
- [ ] Are errors observable and user feedback truthful?
- [ ] Are unrelated refactors and dependencies avoided?
- [ ] Are remaining blockers or unknowns clearly documented?
