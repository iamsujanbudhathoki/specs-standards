# Ant Design (AntD) Standards

## Component ownership
- Check the installed AntD version and use APIs supported by that version.
- Prefer AntD components for complex, interactive controls that AntD already provides: forms, inputs, selects, date pickers, tables, modals, drawers, notifications, dropdowns, and similar components.
- Reuse project-level wrappers and shared components when they exist.
- Do not replace an existing shared component with raw AntD primitives without a concrete requirement.
- Do not use AntD for simple structural markup when semantic HTML and Tailwind are clearer.

## Forms
- Follow the project's established form pattern. Do not mix AntD Form state with another form library for the same form unless the architecture explicitly supports it.
- Give each field a canonical name matching the domain/API contract.
- Keep validation messages meaningful and tied to actual rules.
- Do not invent required fields, validation rules, defaults, or enum options.
- Use initial values only when defined by the product requirement or domain contract.
- Distinguish create-form defaults from edit-form values. Edit forms should reflect the selected record's actual values.
- Map server-side validation errors to their corresponding fields using the real response contract.
- Disable or otherwise prevent duplicate submissions based on the actual submission state.

## Tables
- Use stable row keys from the domain's canonical identifier.
- Display actual returned values; do not invent placeholder rows or silently substitute another field.
- Add sorting, filtering, pagination, selection, and actions only when required.
- Keep server-side and client-side table operations consistent with the API and dataset.
- Use the repository's shared table conventions for loading, empty, and error states.
- Keep column render functions small; extract complex cell behavior into named components.

## Modals and drawers
- Use a consistent project convention for visibility, form reset, submission, and closing behavior.
- Do not reset user input unexpectedly when a modal rerenders.
- Define what happens to unsaved changes according to product requirements.
- Keep primary and secondary actions clearly named. Avoid ambiguous labels such as “OK” when the action can be named precisely.
- Avoid nested modals unless the product flow requires them.

## Theme and styling
- Use AntD theme tokens and supported component props/configuration for AntD-owned visual details.
- Keep global AntD theme configuration centralized.
- Do not scatter one-off overrides across feature files.
- Avoid selectors that depend on AntD's internal DOM structure.
- Do not use `!important` to cover up unclear style ownership.
- Do not style the same property in competing ways with Tailwind, inline styles, AntD props, and CSS overrides. Choose the appropriate owner.
- Tailwind is appropriate for the layout around an AntD component; use AntD's own APIs for the component's internal behavior and supported styling.

## Feedback and accessibility
- Use notifications, messages, alerts, and inline errors according to the established project pattern.
- Do not show success feedback before the server confirms success.
- Ensure labels, validation errors, keyboard interaction, focus behavior, and destructive-action confirmation are appropriate.
- Do not create custom controls when an accessible AntD or native equivalent already meets the requirement.
