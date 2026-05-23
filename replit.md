# GTM Wedge Finder powered by Orthogonal

A one-page AI-powered tool where founders enter a product, target customer, geography, and goal — and get back a prioritized first GTM wedge with scoring, target accounts, buyer persona, outbound angle, and a draft email.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/gtm-wedge-finder run dev` — run the frontend (port 20032)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind, shadcn/ui, TanStack Query, react-hook-form
- API: Express 5
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI source of truth
- `artifacts/api-server/src/routes/wedge.ts` — `/api/generate-wedge` route handler
- `artifacts/gtm-wedge-finder/src/pages/home.tsx` — the entire single-page UI
- `lib/api-client-react/src/generated/` — generated React Query hooks
- `lib/api-zod/src/generated/` — generated Zod validation schemas

## Architecture decisions

- **Three-tier fallback**: Primary → Orthogonal API, Fallback 1 → OpenAI, Fallback 2 → hardcoded sample data. Demo never breaks.
- **No database**: This is a stateless demo workflow — no persistence needed.
- **Contract-first**: OpenAPI spec gates codegen which gates the frontend type-safe hooks.
- **API key stays server-side**: `ORTHOGONAL_API_KEY` and `OPENAI_API_KEY` are only read in Express routes, never exposed to the frontend.

## Product

A founder or growth team enters product details and clicks "Find GTM Wedge." The backend calls Orthogonal's API (or falls back to OpenAI, then static sample data). The right panel fills with: recommended wedge, why it wins, 3–5 alternatives considered, a segment scoring table, sample target accounts, buyer persona, outbound angle, draft email, API workflow steps, and a "Why Orthogonal Matters" card.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After any OpenAPI spec change: run `pnpm --filter @workspace/api-spec run codegen` before touching backend or frontend code.
- The Vite JSX transform is automatic — never `import React from "react"` as a namespace; only import named exports like `{ useState, useEffect }`.
- `ErrorType<T>` = `ApiError<T>`. Access the parsed error body via `.data?.error`, not `.error` directly.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
