# Tailwind CSS Standards

## Core principles
- Inspect the installed Tailwind version and repository configuration before using version-specific syntax.
- Follow the project's configured theme, breakpoints, design tokens, and class-merging utilities.
- Use Tailwind primarily for layout, spacing, alignment, responsive behavior, and straightforward presentation around components.
- Use AntD APIs/theme tokens for styling AntD component internals.
- Reuse established shared layout components and design tokens. Do not create a competing design system in feature code.

## Class organization
- Keep class names rereadableadable and group related concerns consistently. Follow the repository's existing order if a sorting plugin is configured.
- Prefer semantic, reusable design tokens over repeated arbitrary values.
- Avoid long, duplicated class strings across multiple components. Extract a shared component or a small, meaningful class helper when repetition is real.
- Use the project's existing `cn`, `clsx`, `classnames`, or class-merging utility if present. Do not introduce another utility.
- Do not build complex conditional class logic inline when a named variant or helper would be clearer.
- Avoid contradictory utilities whose result depends on class ordering or merge behavior.
- Do not construct Tailwind class names dynamically from fragments, such as `bg-${color}-500`, when the build scanner cannot detect the final classes. Use explicit class maps with statically visible class names.

## Responsive design
- Start from the content and available space. Use the configured responsive breakpoints to adapt layout intentionally.
- Avoid fixed heights and widths such as `h-[280px] sm:h-[360px] md:h-[420px]` as a default layout strategy. Prefer content-driven sizing, `min-h-*`, `max-w-*`, grid/flex constraints, and responsive width rules when they meet the requirement.
- Fixed dimensions are acceptable when the design genuinely requires them, such as a known icon size, chart viewport, or controlled media ratio. Document or make the reason clear.
- Do not add breakpoints mechanically to every element.
- Prevent overflow with appropriate grid/flex constraints, wrapping, and `min-w-0` where needed. Do not hide overflow merely to conceal a broken layout.
- Check narrow screens, long text, empty states, and realistic data lengths.

## Tokens and arbitrary values
- Prefer configured spacing, colors, typography, radius, shadow, and breakpoint tokens.
- Use arbitrary values only when the value is a real design requirement and no suitable token exists.
- Do not introduce new colors, spacing scales, or radii in isolated components when a project token exists.
- Avoid using color alone to communicate status.
- Keep contrast and focus states accessible.

## Styling boundaries
- Use Tailwind for the container and layout around AntD components.
- Use AntD component props and theme configuration for AntD's own visual and interaction states.
- Do not repeatedly override AntD internals with descendant selectors, arbitrary selectors, or `!important`.
- Do not use inline styles for values that are static and can be represented by a project token or supported class. Inline styles are appropriate for truly runtime-computed values when required.
- Avoid global CSS for one component's isolated styling. Use component-scoped patterns already established by the project.

## Example
Prefer:
```tsx
<div className="grid grid-cols-1 gap-4 md:grid-cols-2">
  <section className="min-w-0">
    <Typography.Title level={3}>Details</Typography.Title>
    <Form>{/* fields defined by the actual domain contract */}</Form>
  </section>
</div>
```

Avoid a fixed-height responsive layout when the content should determine its height:
```tsx
<div className="h-[280px] sm:h-[360px] md:h-[420px]">
  ...
</div>
```

The examples illustrate styling boundaries only. Use the actual component names, fields, and form structure required by the feature.
