# Layouts

Establish screen structure before adding visual polish. Build on [Catalyst base components](components.md) and follow the [Tailwind conventions](styling.md).

## Shells and pages

- Start with the appropriate Catalyst shell from `components/base/`: sidebar, stacked navigation, or authentication layout.
- Compose application shells in a shared category such as `components/layouts/`. Do not customize the base files without explicit user direction.
- Use Next.js `layout.js` files for persistent shells shared by routes. Keep page-specific UI in `components/pages/<page-name>/` and assemble it from the route's `page.js`.
- Give pages a clear title, an optional supporting description, primary actions, and content sections in a consistent order.
- Reuse established shell widths, section spacing, and action placement. Document concrete shared values as the first real screens establish them.

## Responsive structure

- Start with the mobile layout. Add Tailwind breakpoints when content needs more room, rather than targeting individual devices.
- Use flexbox and grid for primary layout. Reserve absolute positioning for elements that genuinely need to overlay or anchor to another element.
- Use a consistent spacing scale and content width. Avoid fixed heights that clip normal content.
- Keep DOM order meaningful for reading and keyboard navigation, even when the visual layout changes.
- Address long titles, translated or expanded labels, empty content, and table overflow during the wireframe stage.
- Keep navigation and primary actions usable on small screens. Use the responsive behavior provided by the Catalyst shells where possible.

## Validation

Check a narrow mobile viewport and a wide desktop viewport, plus any breakpoint where the layout changes materially. Confirm there is no unintended horizontal scrolling, overlapping content, or unreachable action. Include representative loading, empty, and error states where the screen needs them.
