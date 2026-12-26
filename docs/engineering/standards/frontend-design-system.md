# Frontend Design System & Visual Quality Improvement

Act as a **Senior Product Designer and Frontend Design Systems Engineer**. Your task is to audit and improve the existing frontend to establish a cohesive, modern, polished, and future-ready product experience.

The objective is to make the application feel like a thoughtfully designed, professionally engineered software product—not an AI-generated collection of disconnected UI components.

## 1. Establish a Centralized Design System

Currently, the frontend uses arbitrary hex codes, inconsistent colors, and independently defined styling across components.

Eliminate this inconsistency.

- Establish a centralized color palette and design token architecture.
- Define all colors in one authoritative location using the existing Tailwind CSS architecture.
- Use semantic tokens such as primary, background, surface, foreground, secondary-foreground, muted-foreground, border, success, warning, destructive, and informational.
- Eliminate arbitrary hex, RGB, and HSL values from individual components.
- Never introduce new colors without defining and approving their corresponding design tokens.
- Ensure all components consume the centralized design tokens.

## 2. Typography & Visual Hierarchy

Establish a deliberate and consistent typography system.

- Define font families, sizes, weights, line heights, and hierarchy.
- Avoid excessive gray text and unnecessarily muted content.
- Use strong, readable foreground colors for primary content.
- Use secondary and muted text only when the information hierarchy justifies it.
- Maintain consistent heading, body, label, caption, and metadata styles.
- Avoid excessive uppercase text, unnecessary letter spacing, and inconsistent font weights.

Typography should communicate hierarchy, not merely decorate the interface.

## 3. Modern Visual Language

The application should feel modern, sophisticated, minimal, and future-ready.

Prioritize:
- Clean and intentional layouts.
- Strong visual hierarchy.
- Thoughtful whitespace.
- Consistent alignment and spacing.
- Restrained and purposeful use of color.
- Subtle, meaningful borders and shadows.
- Consistent corner radii.
- Clear information density.
- Functional visual emphasis.

Avoid:
- Generic AI-generated dashboard aesthetics.
- Excessive rounded cards and pill-shaped elements.
- Unnecessary gradients and decorative effects.
- Random accent colors.
- Excessive shadows and borders.
- Arbitrary icons and decorative elements.
- Excessive gray text.
- Oversized headings and unnecessarily large UI elements.
- Repeated cards and containers where simpler layouts would work better.

Every visual element must have a functional or communicative purpose.

## 4. Component Consistency

Audit and standardize all reusable UI components.

This includes:
- Buttons and actions.
- Form inputs and selectors.
- Cards and containers.
- Tables and data grids.
- Dialogs and modals.
- Navigation and sidebars.
- Tabs and dropdowns.
- Badges and status indicators.
- Tooltips and notifications.

Each component must have consistent dimensions, spacing, typography, colors, borders, and interaction states.

Reuse existing components instead of independently recreating their styling.

## 5. Interaction & State Design

Ensure that every interactive element has carefully designed states:

- Default.
- Hover.
- Focus.
- Active.
- Disabled.
- Loading.
- Error.
- Success.

Interactions should feel responsive, predictable, and polished.

Use subtle transitions and animations only when they improve usability. Avoid unnecessary motion and decorative animation.

## 6. Responsive & Future-Ready Architecture

Ensure the design system can scale as the product grows.

- Support different screen sizes.
- Maintain consistent layouts across application modules.
- Make design tokens extensible.
- Support future themes, including dark mode, where appropriate.
- Avoid component-specific styling decisions that create future maintenance problems.
- Maintain accessibility and sufficient color contrast.

## 7. Implementation Requirements

Do not just create a design document or suggest improvements.

Actually inspect and improve the existing frontend.

1. Audit the existing styling architecture and identify inconsistencies.
2. Inspect the existing Tailwind configuration and component library before making changes.
3. Establish centralized design tokens.
4. Refactor existing components to consume those tokens.
5. Remove arbitrary color definitions and inconsistent styling.
6. Standardize typography, spacing, borders, radii, and interaction states.
7. Apply the system consistently across existing screens.
8. Verify that existing functionality and business logic remain unchanged.

Do not introduce unnecessary dependencies or rebuild working components without a reason.

Do not blindly replace the existing visual identity. Preserve the product's established branding and recognizable design language while improving its execution.

## 8. Non-Negotiable Design Principles

- Consistency over improvisation.
- Clarity over decoration.
- Functionality over visual gimmicks.
- Intentional design over generic templates.
- Readability over unnecessary minimalism.
- Reusability over duplicated styling.
- Design decisions must have a reason.

**Final quality standard:**

The result should look like a mature, premium software product designed by an experienced product design team.

It should be visually coherent across every screen, easy to maintain, accessible, scalable, and ready for future product expansion.

Do not settle for merely making the UI look different. Make it genuinely better.
