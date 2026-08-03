# Project Pattern Notes

This reference records the current Admin Template implementation. It is descriptive only: do not migrate the current project structure just because the target skill layout is different.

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

The current repository keeps many domain services in `apps/server/src/service`: `auth`, `billing`, `dashboard`, `menu`, `monitor`, `role`, `tenant`, `upstream`, and `user`. Preserve this during scoped work. The target convention for new applications is `src/routes/<module>/<module>.service.ts` for route-private logic and `src/service` for reusable cross-route services.

## Entrypoint

`bootstrap.ts` imports `@/env`, the assembled `app`, and shared background services, starts the Redis credential expiration listener and upstream-config reload, and calls `serve({ fetch: app.fetch, port })` from `@hono/node-server`.

`env.ts` resolves `dev`, `stg`, or `prod`, loads the nearest `.env.<appEnv>`, and exposes MySQL/Redis configuration. Use the existing loader instead of adding a second environment abstraction.

## App Assembly

`routes/app.route.ts` creates `new OpenAPIHono().basePath('/api')`. It registers CORS, the diagnostic `logMiddleware`, public auth routes, then protected user/role/menu/monitor/dashboard/tenant/upstream/billing routes. Provider-facing Sumsub routes use tenant access-key authentication. It ends with not-found, error handling, and Scalar/OpenAPI setup.

The app registers middleware by path before mounting handler apps. Monitor endpoints intentionally use auth without system audit middleware to avoid recursive system-log creation. Preserve this property when adding monitor APIs.

## Route Files

Current auth routes import schemas and `ErrorResponseSchema`, then define `createRoute` declarations. Current handlers create an `OpenAPIHono` with the shared validation hook and use `route.openapi(routeDefinition, handler)`. This is the current project's legacy implementation, not the preferred validation pattern for new modules. Existing files use the plural `*.schemas.ts`; do not rename them during unrelated work.

For new modules, validate with `@hono/standard-validator` and Zod:

```ts
import * as z from 'zod';
import { sValidator } from '@hono/standard-validator';

// src/routes/author/author.schema.ts

const schema = z.object({
  name: z.string(),
  age: z.number(),
});

app.post('/author', sValidator('json', schema), c => {
  const data = c.req.valid('json');
  return c.json({
    success: true,
    message: `${data.name} is ${data.age}`,
  });
});
```

Keep `createRoute`/OpenAPI definitions when generated API documentation is required. Reuse the same Zod schema in the route declaration where supported, but keep `sValidator` as the runtime request-validation middleware.

The target route-local service is imported like this:

```ts
import * as moduleService from './module.service';
import * as routes from './module.routes';

route.openapi(routes.list, async c => {
  const body = c.req.valid('json');
  const data = await moduleService.list(body);
  return c.json({ code: 0, message: '操作成功', data });
});
```

## Drizzle

`db/index.ts` creates a `mysql2/promise` pool lazily and returns `drizzle(pool, { schema, mode: 'default' })`. `db/schema/index.ts` re-exports every schema module so services import from `@/db/schema`.

Schema modules use `mysqlTable` with typed MySQL columns, defaults, indexes, and unique indexes. Existing join tables such as role-page and user-role have uniqueness indexes but generally do not declare foreign-key cascades. Deletion services therefore remove relationships explicitly.

The repository includes `docker/init.sql` for table creation and seed data. `getDb()` creates the database if missing, but it does not create all tables. Keep table DDL and seed changes deliberate and review deployment behavior.

## Common Database Patterns

List services build a `conditions` array, combine it with `and(...conditions)`, count rows, then query with `orderBy`, `limit`, and `offset`. They map database rows into API DTOs and normalize nullable values.

Create services check unique business fields before insert, hash passwords with `bcryptjs` where relevant, and use `insertId` or `$returningId()`. Update services check existence, validate uniqueness, build a partial update object, and set `updatedAt`. Delete services validate existence and clean all join/cache/detail records.

Use `inArray` for validated batch IDs. Do not build `IN (...)` strings manually. Use a transaction when the database must not be left half-updated; use the existing settlement service as the reference for multi-table atomic operations.

## Error Handling

`common/exception.ts` defines `ApiException`, `UnauthorizedException`, and `ParamsException`. `middlewares/error.ts` maps `ApiException` to `{ code, message, data: {} }`, maps JWT errors to `10002`, and returns a generic 500 for unknown errors.

Several existing handlers catch plain service error objects and map `err.code`, `err.message`, and `err.status`. Follow that pattern if a service uses plain objects, or convert the service to `ApiException` for centralized handling. Never let a known validation/business failure become a generic 500.

## Security and Audit

`authMiddleware` verifies the Bearer JWT and checks that the access token remains online in Redis before setting `c.set('user', payload)`. `tenantAuthMiddleware` handles a different access-key trust boundary. Route middleware is not a replacement for service-level authorization or ownership checks.

`systemLog.ts` records request/response metadata and uses a main system log plus detail rows. It must redact credentials and skip recursive log-reader paths. If parent logs are removed, detail rows must be removed in the same operation.
