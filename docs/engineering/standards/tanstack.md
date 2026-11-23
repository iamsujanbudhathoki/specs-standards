# TanStack Ecosystem Standards

## First rule: verify the installed packages
“TanStack ecosystem” does not identify one specific set of libraries. Inspect `package.json`, the lockfile, current imports, and installed versions before using TanStack Query, Router, Table, Form, Virtual, or any other package. Do not add a package just because it is listed in this document.

Use the API and conventions for the version actually installed. Do not copy examples from a different major version without checking compatibility.

## TanStack Query (when installed)
- Use the established shared `QueryClient`, query-key conventions, and API client.
- Query keys must uniquely and deterministically represent all inputs that affect the returned data.
- Centralize reusable query-key factories where the repository already uses or benefits from them.
- Keep query functions focused on retrieving and validating the requested data.
- Do not duplicate server state in component state without a clear reason.
- Model loading, error, empty, and success states explicitly.
- Invalidate or update the correct queries after mutations based on the actual data dependencies.
- Do not optimistically update unless rollback and reconciliation behavior are deliberately implemented and appropriate.
- Do not set arbitrary `staleTime`, retry counts, refetch intervals, or cache defaults without a documented product/performance reason.
- Do not swallow query errors or turn failures into successful empty results.
- Keep authentication, tenant, and permission boundaries correct in query keys and API requests where required by the real contract.

## TanStack Router (when installed)
- Follow the existing route-tree, route-file, and route-registration conventions.
- Use typed route parameters, search parameters, and navigation APIs supported by the installed version.
- Validate search parameters at the route boundary when they are user-controlled or external.
- Do not duplicate route state in component state if the URL is the intended source of truth.
- Do not invent routes, access rules, parameter names, or redirect behavior.
- Follow existing route-level loading and error handling conventions.

## TanStack Table (when installed)
- Use the existing table abstraction if the project has one.
- Define columns with canonical domain fields and stable row identifiers.
- Keep sorting, filtering, pagination, and selection behavior aligned with the API and product requirements.
- Do not add sorting or filtering merely because the library supports it.
- Decide explicitly whether each operation is server-side or client-side based on the data contract and dataset behavior.
- Do not create a second table implementation for the same use case without a concrete reason.

## TanStack Form (when installed)
- Follow the installed version's field, validation, submission, and error conventions.
- Reuse canonical schemas and validation rules where applicable.
- Do not duplicate server validation rules with divergent client rules.
- Map server validation errors to the correct fields using the actual API error contract.
- Prevent duplicate submission through the form's supported state and behavior, not ad hoc timing logic.

## General
- Use TanStack libraries for the problems they are actually responsible for; do not force every concern into one library.
- Keep query, routing, table, and form concerns separated.
- Follow the repository's existing abstractions. Introduce a shared wrapper only when it creates consistent, meaningful behavior—not just another layer.
