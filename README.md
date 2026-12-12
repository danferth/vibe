# vibe
Vibe coded trial

From the repository root, run `pnpm install` and `pnpm dev`.
Open http://localhost:3000 to view the site.

Run `pnpm lint` to check the source and `pnpm build` to create a production build.

## UI setup

- Tailwind CSS v4 runs through `@tailwindcss/turbopack` in `next.config.mjs` and is imported in `app/globals.css`. The default Next.js dev and build commands use Turbopack.
- Catalyst's JavaScript components live in `components/base/`, with Headless UI, Motion, and clsx installed. The shared `Link` component uses `next/link` for client-side navigation. Base components should only be altered when explicitly requested.
- Inter Variable is self-hosted through `@fontsource-variable/inter`, imported in the root layout, and configured as Tailwind's default sans font with the `cv11` feature enabled. No Google Fonts request is needed during builds or at runtime.
- Heroicons are available from `@heroicons/react/16/solid`, `@heroicons/react/20/solid`, `@heroicons/react/24/solid`, and `@heroicons/react/24/outline`.

For example:

```jsx
import { Button } from '@/components/base/button'
import { PlusIcon } from '@heroicons/react/16/solid'

export function CreateButton() {
  return <Button><PlusIcon />Create</Button>
}
```

## Project conventions

- [Agent rules](AGENTS.md)
- [Components and development stages](docs/components.md)
- [Layouts and responsive structure](docs/layouts.md)
- [Tailwind styling conventions](docs/styling.md)
