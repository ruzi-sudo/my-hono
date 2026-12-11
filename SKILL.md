---
name: my-hono
description: Hono + TypeScript + Zod/OpenAPI + Drizzle ORM + MySQL 后端开发规范，基于 RESTful API 最佳实践（标准 HTTP 状态码、资源命名、响应格式）与模块化分层模式。Use when Codex needs to create, modify, review, debug, or organize a Hono backend module, especially when deciding route file boundaries, RESTful endpoint design, HTTP status codes, app registration, Drizzle schema/query/transaction patterns, authentication, validation, or OpenAPI contracts.
---

# My Hono

## Purpose

Keep Hono backends modular, RESTful, and consistent. Inspect existing project code before editing, and load only the reference guides relevant to your current task.

## Core Rules

1. Read `app.route.ts`, target route files, schemas, DB schemas, and shared services before editing.
2. Keep HTTP contracts in route modules and business logic in services (`routes/<module>/<module>.service.ts` for route-private logic; `src/service/` for shared cross-route logic).
3. Design RESTful routes with plural nouns, standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), and at most 2 levels of nesting. Avoid verbs in URLs.
4. Validate requests with `import * as z from 'zod'` and `sValidator` from `@hono/standard-validator`; read parsed values only via `c.req.valid(...)`. Keep `@hono/zod-openapi` route declarations aligned with schemas, and give every request field and error field a concrete description (`.describe(...)` / OpenAPI `description`) of at most 50 characters.
5. Use standard HTTP status codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`, `503`) and minimal RESTful payloads (`{ data }`, `{ data, pagination }`, `{ error: { code, message, details? } }`). **Never return HTTP `200` for errors, never use arbitrary custom numeric error codes `>= 1000` (such as `10001`-`10004`), and do not add `meta` or other unrequested metadata/config fields to responses unless explicitly required.** Unless explicitly required otherwise, all API responses, error messages, and error details must be in English — never return Chinese.
6. Enforce authentication (`401`), authorization/ownership (`403`), existence (`404`), uniqueness (`409`), and protected-record rules on the server.
7. Use Drizzle parameterized expressions instead of string-built SQL, and use `db.transaction` for atomic multi-table writes.
8. Never log or expose passwords, tokens, secrets, authorization headers, or upstream credentials.
9. Run the narrow server typecheck, `git diff --check`, and HTTP/DB regression checks after changes.

## Target File Structure

```text
src/
├── bootstrap.ts                 # process startup only
├── routes/
│   ├── app.route.ts             # app assembly and middleware order
│   └── <module>/
│       ├── <module>.handlers.ts # thin HTTP adapter
│       ├── <module>.routes.ts   # OpenAPI route declarations
│       ├── <module>.schema.ts   # route-local Zod input/output schemas
│       └── <module>.service.ts  # module-private business/data logic
├── service/                     # shared cross-route services & infrastructure
├── db/
│   ├── index.ts                 # lazy MySQL pool & Drizzle client
│   └── schema/                  # mysqlTable definitions
├── middlewares/                 # auth, tenant, logging, errors
└── common/                      # typed HTTP exceptions, validators, OpenAPI helpers
```

> Do not restructure an existing project solely to match this layout. For legacy Admin Template layout notes, read [project-patterns.md](references/project-patterns.md).

## Module Workflow

1. Define bounded Zod schemas in `<module>.schema.ts`.
2. Declare RESTful OpenAPI contracts and HTTP statuses in `<module>.routes.ts`.
3. Implement business/data logic in `<module>.service.ts` (or shared `src/service/`).
4. Implement thin adapters in `<module>.handlers.ts`.
5. Register auth, tenant, rate-limit, and audit middleware in `app.route.ts` before mounting.
6. Verify success (`200`/`201`/`204`), client errors (`400`/`401`/`403`/`404`/`409`/`422`), and DB transactions/cleanup.

## Reference Guides (Load On Demand)

| Reference | When to Load |
|---|---|
| [rest-api-standards.md](references/rest-api-standards.md) | Designing endpoints, resource naming, query params, HTTP status codes, pagination/error JSON formats, versioning, rate-limit headers, or Hono REST examples |
| [routing-and-validation.md](references/routing-and-validation.md) | Authoring `bootstrap.ts`, `app.route.ts`, `*.routes.ts`, `*.schema.ts`, `*.handlers.ts`, `sValidator`, OpenAPI routes, or middleware registration order |
| [drizzle-and-transactions.md](references/drizzle-and-transactions.md) | Writing Drizzle `mysqlTable` schemas, indexes, parameterized queries, pagination counts, `404`/`409` checks, `db.transaction`, or explicit deletion cleanup |
| [auth-errors-and-audit.md](references/auth-errors-and-audit.md) | Implementing JWT/API-key auth, server-side authorization, typed HTTP exceptions, global error middleware, or audit log redaction |
| [project-patterns.md](references/project-patterns.md) | Working inside the existing Admin Template repository (legacy `apps/server/src/service`, `*.schemas.ts`, `docker/init.sql`, and scoped migration rules) |

## Verification Checklist

- [ ] Read `app.route.ts`, target route/schema/service files, and initialization SQL before editing.
- [ ] Endpoints use plural nouns, semantic HTTP methods, and standard HTTP status codes (no `1000+` codes, no HTTP `200` errors).
- [ ] Responses use minimal `{ data }`, `{ data, pagination }`, or `{ error: { code, message, details? } }` (no `meta` or unrequested config fields) with ISO 8601 timestamps; all response messages and error details are in English (no Chinese unless explicitly requested).
- [ ] Validation uses route-local Zod schemas + `sValidator`; every request field and error field has a concrete description (<= 50 chars); handlers stay thin and let typed HTTP exceptions flow to the error middleware.
- [ ] Middleware order is preserved; audit middleware skips recursive log-reader/clearer routes and redacts secrets.
- [ ] Existence (`404`), conflicts (`409`), permissions (`403`), transactions, and explicit join/detail cleanup are enforced server-side.
- [ ] Run `pnpm --filter @admin-template/server typecheck`, `git diff --check`, and HTTP/DB regression checks.
