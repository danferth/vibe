# Components

Build interfaces using Catalyst as the starting point, establish functional wireframes, and progressively add styling. See [layouts](layouts.md) and [styling](styling.md) for the related conventions.

## Base components

`components/base/` contains the supplied Catalyst primitives and layout components, including their existing Next.js integrations. Use these as the foundation for application UI.

**Do not alter base components unless the user explicitly instructs you to.** A request to build a feature, fix a page, or change styling does not by itself authorize editing the base. Prefer supported props, variants, and composition. If a requirement truly needs a base change, explain the specific change and obtain explicit direction before editing it; continue any independent work meanwhile.

Do not put application-specific components in `components/base/`. When a base change is explicitly requested, keep it focused and check its effect on existing consumers.

## Folder organization

All new application components must be categorized into folders. Do not add loose component files directly to `components/`.

| Component scope | Location | Example |
| --- | --- | --- |
| Catalyst foundation | `components/base/` | `button.jsx` |
| Shared application category | `components/<category>/` | `components/navigation/app-navigation.jsx` |
| Specific page | `components/pages/<page-name>/` | `components/pages/dashboard/summary-panel.jsx` |

Use descriptive categories such as `navigation`, `forms`, or `projects`. Reuse an existing category when it fits. Avoid a miscellaneous folder that hides responsibility.

Page-specific components belong in their page's folder under `components/pages/`, rather than in `app/` or a shared category. Use `home` for the root page. For nested pages, mirror meaningful route segments, for example `components/pages/settings/profile/`. Keep distinct page variants in distinct folders when needed.

These paths illustrate future organization; create folders when a real component needs them. If a page component becomes useful across pages, move it into the appropriate shared category and update its imports.

Use PascalCase for component names and kebab-case for filenames. Import across folders using `@/`, for example:

```jsx
import { Button } from '@/components/base/button'
import { SummaryPanel } from '@/components/pages/dashboard/summary-panel'
```

Relative sibling imports inside the Catalyst base may remain as supplied.

## Choosing and composing components

1. Reuse an existing application component when it meets the requirement.
2. Use the appropriate Catalyst base component.
3. Compose base components into a component in the appropriate application folder.
4. Create a custom primitive only when the existing components cannot reasonably meet the requirement; place it in a descriptive application category.

Prefer Catalyst props and variants before adding overrides. Keep shared presentation and behavior in composed components, with explicit props for meaningful differences. Extract components for a clear responsibility or useful reuse; do not extract every wrapper or build abstractions for hypothetical future needs.

Keep route files focused on assembling screens and obtaining data. Use Server Components by default, adding `'use client'` where state, event handlers, or browser APIs require it. Use the base `Link` for application navigation and Heroicons for interface icons.

## Development stages

1. **Structure:** create a functional wireframe with realistic labels and representative content. Establish hierarchy, layout, and primary actions using Catalyst's default appearance.
2. **Behavior:** implement navigation, forms, validation, and relevant loading, empty, and error states. Make the screen work on small and large viewports.
3. **Styling:** progressively apply shared spacing, typography, colors, and emphasis using Tailwind and supported component props.
4. **Refinement:** check alignment, content edge cases, focus states, and subtle interactions.

Accessibility belongs to every stage. Use semantic elements, visible labels, accessible names for icon-only controls, and keyboard-operable interactions. Preserve the behavior provided by Catalyst and Headless UI.

Match the requested scope: stop at the wireframe stage for a wireframe request; proceed through the stages for a complete screen request. These stages do not introduce mandatory approval checkpoints.
