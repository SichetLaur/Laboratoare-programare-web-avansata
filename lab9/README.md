# Field Survey Management Application - Laboratory 9

Comprehensive field surveying platform featuring real-time state synchronization, full route assignments workflow, and responsive UI components.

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
