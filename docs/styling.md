# Styling

Use Tailwind CSS v4 for styling. Start with Catalyst defaults and progressively add styling after the screen's structure and behavior are established. Follow the [component rules](components.md), including the restriction on base edits.

## Canonical utilities

Prefer the standard utility for a value already represented by Tailwind's scale or the project theme. Use current Tailwind v4 syntax rather than deprecated aliases.

| Prefer | Avoid when equivalent |
| --- | --- |
| `p-4` | `p-[16px]` |
| `gap-6` | `gap-[24px]` |
| `shrink-0` | `flex-shrink-0` |
| `bg-black/50` | Separate background-opacity utilities |
| Theme color utilities | Repeated arbitrary hex colors |

The spacing examples assume the default scale. Use arbitrary values when the requirement cannot reasonably be expressed with an existing utility or theme value. Promote recurring design values into theme tokens instead of copying them across screens.

## Shared design choices

- Use Inter as the default sans font and the existing monospace stack for code.
- Use Heroicons consistently. Choose icon size and solid or outline style to suit the surrounding Catalyst component.
- Prefer supported Catalyst variants and props before adding application-level Tailwind classes. Do not edit the base to style an individual page.
- Put recurring patterns into categorized application components. Put shared design tokens in `app/globals.css` using Tailwind's theme configuration.
- Keep global CSS for Tailwind imports, theme tokens, and genuinely global behavior. Prefer utilities over inline styles and custom selectors; use those escape hatches when the requirement warrants them, such as dynamic runtime values.
- Use the installed `clsx` package for conditional classes. Avoid conflicting utilities and routine use of `!important`.
- Group classes consistently: layout and positioning, size and spacing, typography, surfaces and borders, then interactive states and responsive overrides.
- Do not introduce another styling library or formatting tool without a concrete project need.

## States and accessibility

Preserve visible keyboard focus, readable contrast, disabled states, and accessible interaction feedback. Support reduced motion for added animation. Follow the existing system-preference dark-mode approach and check both light and dark appearances when changing colors or surfaces.

## Current integration

Tailwind runs through `@tailwindcss/turbopack` in `next.config.mjs` and is imported by `app/globals.css`. The default dev and build scripts use Turbopack. Inter is self-hosted through `@fontsource-variable/inter`, with `cv11` enabled in the sans font theme settings.
