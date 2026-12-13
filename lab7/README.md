# Field Survey Management Application - Laboratory 7

Monorepo application for field survey management, entrance tracking, and route assignments.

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
