# Field Survey Management Application - Laboratory 8

Monorepo application providing advanced surveying features, route optimization, field worker tracking, and interactive GIS mapping.

## Tech Stack

- Runtime: Bun
- Server: Hono with Drizzle ORM (bun:sqlite)
- Client: React 19, Vite, TanStack Router, TanStack Query, TanStack Form, MapLibre GL
- Styling: Tailwind CSS v4, shadcn/ui
- Validation: Zod

## Setup and Development

```bash
bun install
bun run db:migrate
bun run db:seed
bun run dev
```
