# Phase 0 — Research: Job Aggregator SPA

## Decisions Required

1. Frontend framework: choose between React, Svelte, or Vue. (Decision: React + Vite + TypeScript)
2. Backend framework: choose between Fastify and Express. (Decision: Fastify)
3. MongoDB access layer: Mongoose vs native driver. (Decision: Mongoose for schema convenience)
4. Monorepo tooling: `npm` workspaces (per request). Consider `pnpm` for speed (alternative).
5. Testing stack: Vitest (frontend) and Jest (backend) + Playwright for E2E. Consider unified Vitest for both.
6. Observability: Sentry (errors) + Prometheus-compatible metrics (or cloud provider equivalents).

## Decisions & Rationale

-   Decision: React + Vite + TypeScript

    -   Rationale: Vite + React is a well-supported, fast dev experience with wide community support and many component libraries. TypeScript improves DX for a monorepo.
    -   Alternatives: Svelte (smaller bundles, fewer dependencies), Vue (mature ecosystem). Rejected because team familiarity often favors React and broad ecosystem tooling (Playwright, Storybook, testing libs).

-   Decision: Fastify for backend

    -   Rationale: Lightweight, very fast routing, good TypeScript support. Fastify's plugin system and schema-based serialization fit a small API service.
    -   Alternative: Express — ubiquitous and familiar; acceptable if team prefers it.

-   Decision: Mongoose for MongoDB

    -   Rationale: Provides schema, validation, and useful helpers for queries which speeds development for an evolving data model.
    -   Alternative: MongoDB native driver for minimal runtime and fewer abstractions.

-   Decision: npm workspaces

    -   Rationale: The user requested an npm monorepo. `pnpm` has advantages (disk space, speed), but `npm` avoids introducing new package manager constraints.

-   Decision: Vitest + Jest + Playwright

    -   Rationale: Vitest for frontend fast unit tests; Jest for backend familiarity; Playwright for robust cross-browser E2E tests. Optionally unify around Vitest for both frontend and backend in future.

-   Decision: Observability: Start with structured logs + metrics; add Sentry for error tracking if desired.

## Implementation Notes / Best Practices

-   Use environment variables for configuration (`.env` + 12-factor). Keep secrets out of repo.
-   Build small, testable modules in `packages/shared` for type sharing (e.g., `JobListing` types).
-   For MongoDB, index fields used for filtering (tech tags, seniority, salary range) to optimize queries.
-   Implement server-side pagination or cursor-based incremental loading for large result sets.

## Tasks (phase 0)

-   Lock choices in `plan.md` and document in `research.md` (this file) — DONE.
-   Create `data-model.md` with JobListing schema (Phase 1).
-   Author contracts (OpenAPI) for `GET /api/jobs` and `GET /api/jobs/:id` (Phase 1).

## Alternatives Considered

-   Svelte: smaller bundles and simpler reactivity model; lower ecosystem momentum for some libraries.
-   Express: simpler for tiny apps; less performant serialization than Fastify.

## Decision Summary

-   React + Vite + TypeScript (frontend)
-   Node (18+) + Fastify (backend)
-   MongoDB + Mongoose (storage)
-   npm workspaces (monorepo)
-   Vitest/Jest + Playwright (testing)
-   Docker + 12-factor app patterns for deployment
