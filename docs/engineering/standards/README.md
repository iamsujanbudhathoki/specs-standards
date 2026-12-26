# Engineering Standards Index

Read `AGENTS.md` first. Then read the standards relevant to the task.

| File | Purpose |
|---|---|
| `react-typescript.md` | React component design, TypeScript, hooks, state, naming |
| `tanstack.md` | Rules for TanStack libraries actually installed in this repository |
| `antd.md` | Ant Design component selection, forms, tables, theme, styling |
| `tailwind.md` | Utility-class conventions, responsive design, tokens, class composition |
| `frontend-design-system.md` | Design system audit, centralized tokens, typography, visual quality |
| `frontend-design-system-audit-directive.md` | Agent Director directive for comprehensive frontend design system transformation and audit |
| `data-and-api.md` | API contracts, schemas, query/mutation data flow, validation |
| `errors-and-states.md` | Loading, empty, error, success, and user feedback |
| `testing-and-quality.md` | Tests, lint, type checks, accessibility, completion criteria |
| `code-review-checklist.md` | Final review checklist for humans and AI agents |

## How to use these standards
- Treat `AGENTS.md` as mandatory global policy.
- Read only the relevant detailed standards for the current task, plus shared API/error/testing guidance where applicable.
- Existing repository configuration and installed library versions are authoritative for implementation details.
- If a standard conflicts with the actual product contract or repository architecture, do not silently improvise. Report the conflict and resolve the documentation.
- Update standards when an approved architectural decision changes. Do not create a new rule merely to justify a one-off implementation.
