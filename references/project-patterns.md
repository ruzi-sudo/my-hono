# Project Pattern Notes (Admin Template)

This reference records the existing Admin Template repository layout. It is descriptive only: do not migrate existing directories just to match the target skill layout. For target coding patterns, see [rest-api-standards.md](rest-api-standards.md), [routing-and-validation.md](routing-and-validation.md), [drizzle-and-transactions.md](drizzle-and-transactions.md), and [auth-errors-and-audit.md](auth-errors-and-audit.md).

## Current Project Map

```text
apps/server/src/
├── bootstrap.ts
├── routes/app.route.ts
├── routes/<module>/<module>.routes.ts
├── routes/<module>/<module>.schema.ts
├── routes/<module>/<module>.handlers.ts
├── service/*.service.ts
├── db/index.ts
├── db/schema/*.ts
├── middlewares/*.ts
└── common/*.ts
```

- Existing domains keep services in `apps/server/src/service`: `auth`, `billing`, `dashboard`, `menu`, `monitor`, `role`, `tenant`, `upstream`, and `user`. Preserve these paths during scoped work.
- Existing schema files in older modules use the plural `*.schemas.ts`; do not rename them during unrelated changes.
- For new modules, prefer `src/routes/<module>/<module>.service.ts` and `<module>.schema.ts`.

## Entrypoint & Environment

- `bootstrap.ts` imports `@/env`, the assembled `app`, and background listeners (Redis credential expiration and upstream-config reload), then starts `@hono/node-server`.
- `env.ts` resolves `dev`, `stg`, or `prod`, loads the nearest `.env.<appEnv>`, and exposes MySQL/Redis configuration. Reuse this loader instead of adding another env abstraction.

## App Assembly & Legacy Route Notes

- `routes/app.route.ts` creates `new OpenAPIHono().basePath('/api')` (or `/api/v1` for versioned routes), registering CORS, diagnostic `logMiddleware`, public auth routes, protected admin routes, tenant-auth Sumsub provider routes, `404` / error handlers, and Scalar/OpenAPI docs.
- Monitor endpoints intentionally use auth without `systemLogMiddleware` to avoid recursive system-log writes. Preserve this when adding monitor APIs.
- Older handlers rely on `OpenAPIHono`'s validation hook rather than `@hono/standard-validator`. For new modules, use `sValidator` + Zod as documented in [routing-and-validation.md](routing-and-validation.md).

## Database & Deployment Notes

- `docker/init.sql` owns initial table DDL and seed/menu data. `getDb()` lazily creates the database if missing, but does **not** run table migrations.
- Existing join tables (`role-page`, `user-role`, etc.) define unique indexes but generally omit foreign-key cascades; deletion services must remove child/join rows explicitly inside a transaction (use the existing settlement service as a multi-table transaction reference).

## Error & Legacy Migration Notes

- Standardize `common/exception.ts` and `middlewares/error.ts` on typed HTTP exceptions and standard `4xx`/`5xx` HTTP status codes as specified in [auth-errors-and-audit.md](auth-errors-and-audit.md).
- When touching legacy services that throw plain error objects or return custom `1000+` numeric error codes, migrate them to typed HTTP exceptions (`400`, `401`, `403`, `404`, `409`, `422`, `500`) instead of propagating `1000+` codes or HTTP `200` errors.
