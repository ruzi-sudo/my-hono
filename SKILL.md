---
name: my-hono
description: Hono + TypeScript + Zod/OpenAPI + Drizzle ORM + MySQL 后端开发规范，基于 Admin Template 项目的入口、中间件、路由、服务、数据库和错误处理模式。Use when Codex needs to create, modify, review, debug, or organize a Hono backend module, especially when deciding route file boundaries, app registration, Drizzle schema/query/transaction patterns, authentication, validation, or OpenAPI contracts.
---

# My Hono

## Purpose

Use this skill to keep Hono backends modular and consistent with the Admin Template backend conventions. Inspect the existing code before editing. Preserve the response envelope and middleware order unless the task explicitly changes the API contract.

## Core Rules

1. Read the app entry, target route directory, related schemas, database schema files, and shared services before editing.
2. Keep HTTP contract code in the route module and business implementation in its service file.
3. Validate request data with `import * as z from 'zod'` and `sValidator` from `@hono/standard-validator`; read parsed values with `c.req.valid(...)`.
4. Use `@hono/zod-openapi` route definitions when OpenAPI documentation is required. Keep documentation and validation schemas aligned, but do not couple ordinary request validation to the OpenAPI handler.
5. Return the project envelope `{ code, message, data }`.
6. Enforce authentication, authorization, ownership, uniqueness, and protected-record rules on the server. Frontend guards are not security boundaries.
7. Use Drizzle expressions instead of string-built SQL. Use transactions for related writes that must be atomic.
8. Never persist passwords, tokens, secrets, authorization headers, or upstream credentials in logs.
9. Run the narrow server typecheck and an HTTP/database regression check after changes.

## Module Workflow

For a new route module, follow this sequence:

1. Create or update `<module>.schema.ts` for Zod request and response shapes.
2. Create or update `<module>.routes.ts` with `createRoute`, method, path, tags, references to the route-local schema, and response statuses.
3. Implement module-private business logic in `src/routes/<module>/<module>.service.ts`.
4. Implement `<module>.handlers.ts` as a thin HTTP adapter.
5. Register authentication, tenant authentication, and audit middleware in `src/routes/app.route.ts` before mounting the module.
6. Verify success, invalid input, unauthorized access, missing records, permission failures, and cleanup/transaction behavior.

## Target File Structure

Use this structure for future Hono applications and new modules:

```text
src/
├── bootstrap.ts                 # process startup only
├── routes/
│   ├── app.route.ts             # app assembly and middleware order
│   └── <module>/
│       ├── <module>.handlers.ts # HTTP adapter/controller
│       ├── <module>.routes.ts   # OpenAPI route declarations
│       ├── <module>.schema.ts   # route-local Zod input/output schemas
│       └── <module>.service.ts  # module-private business/data logic
├── service/                     # shared cross-route services and infrastructure
├── db/
│   ├── index.ts                 # pooled Drizzle client factory
│   └── schema/                  # mysqlTable definitions
├── middlewares/                 # auth, tenant, logging, errors
└── common/                      # exceptions, validators, OpenAPI helpers
```

This is a target convention for future development. Do not restructure an existing project merely to match it. In the current project, many domains still use `apps/server/src/service/*.service.ts`; leave those files in place and make only scoped changes. When adding a new route-local service, use `src/routes/<module>/<module>.service.ts`. Put only reusable infrastructure or cross-module orchestration in `src/service`.

## Route Layers

Keep the dependency direction:

```text
app.route.ts
  -> <module>.handlers.ts
       -> <module>.service.ts
            -> db/schema + shared src/service
  <- <module>.routes.ts + <module>.schema.ts
```

### Routes

Declare contracts with `createRoute`:

```ts
export const list = createRoute({
  method: 'post',
  path: '/items',
  tags: ['items'],
  request: {
    body: { content: { 'application/json': { schema: ListQuerySchema } } },
  },
  responses: {
    '200': { description: '列表' },
    '400': { description: '参数错误', content: errorContent },
    '401': { description: '未授权', content: errorContent },
  },
});
```

Use explicit response schemas for public/provider APIs. For admin APIs, at minimum document all expected HTTP statuses and keep the response envelope stable.

### Route Schema and Validation

Keep all request-validation schemas in the route module's `<module>.schema.ts`. Do not put request schemas in `app.route.ts`, a global router file, a shared service, or a database schema file. Normalize empty form values before coercion:

```ts
const optionalNumber = z.preprocess(
  value => value === '' || value == null ? undefined : Number(value),
  z.coerce.number().optional(),
);

export const ListQuerySchema = z.object({
  keyword: z.string().optional(),
  status: optionalNumber,
  pageNum: z.coerce.number().positive().int().default(1),
  pageSize: z.coerce.number().positive().int().default(10),
});
```

Use bounds and examples for identifiers and user input. Do not use permissive schemas for security-sensitive fields without a service-level check. Import the schema from the route module in `routes.ts` or `handlers.ts`; do not duplicate the shape inline.

Use `@hono/standard-validator` for request validation:

```ts
import * as z from 'zod';
import { sValidator } from '@hono/standard-validator';

const authorSchema = z.object({
  name: z.string(),
  age: z.number(),
});

app.post('/author', sValidator('json', authorSchema), c => {
  const data = c.req.valid('json');
  return c.json({
    success: true,
    message: `${data.name} is ${data.age}`,
  });
});
```

Use the same pattern for `query`, `param`, `header`, `form`, and `cookie` targets. Place the validator before the handler and consume only `c.req.valid(target)` in the handler. Return validation failures through the application's standard 400 response envelope.

### Handlers

Handlers should read validated data, call the service, and map known errors:

```ts
route.openapi(routes.create, async c => {
  const body = c.req.valid('json');
  try {
    const data = await moduleService.create(body);
    return c.json({ code: 0, message: '操作成功', data });
  } catch (error: any) {
    return c.json(
      { code: error.code || 10001, message: error.message || '创建失败', data: {} },
      error.status || 400,
    );
  }
});
```

Do not call `c.req.json()` when `sValidator` is present. Do not put multi-table business logic in handlers.

## App Entry and Middleware

`bootstrap.ts` should load environment configuration, import the assembled app, start background listeners, and pass `app.fetch` to `@hono/node-server`. Keep feature routes and database queries out of the process entrypoint.

`src/routes/app.route.ts` creates one `OpenAPIHono`, usually calls `basePath('/api')`, then registers middleware and routes in order:

```text
CORS -> request/response log -> public auth routes
     -> protected admin routes
     -> tenant-auth provider routes
     -> 404 -> error handler -> OpenAPI docs
```

Register middleware before the route mount:

```ts
app.use('/items/*', authMiddleware, systemLogMiddleware);
app.route('/', itemRoute);
```

Do not apply the system audit middleware to log-reader/clearer endpoints, or the audit reader can recursively create more logs. Keep public webhooks and provider documentation outside admin JWT middleware only when that trust model is intentional.

## Authentication and Authorization

The project `authMiddleware` reads `Authorization: Bearer <token>`, verifies JWT, checks Redis session presence, and stores the payload in `c.get('user')`. `tenantAuthMiddleware` is a separate trust model for access-key provider requests.

Authentication is not authorization. The service layer must still check roles, permissions, tenant identity, resource ownership, record status, and protected records. Never rely on a disabled frontend button.

Use `ApiException`/`UnauthorizedException` for errors that should flow through the global error handler. If a service throws a plain object, catch it in the handler and map it explicitly; otherwise it may become an incorrect 500 response.

## Response Contract

Use:

```ts
type ApiResult<T> = {
  code: number;
  message: string;
  data: T;
};
```

`code: 0` means success. Existing common codes are `10001` for parameter/business errors, `10002` for authentication/session errors, `10003` for missing records, and `10004` for missing routes. Preserve existing messages when changing an existing API.

Paginated responses use `{ list, total, pageSize, currentPage }`. Map nullable database values in the service instead of exposing inconsistent `null` values. Do not use raw database rows as the long-term public contract.

## Drizzle and MySQL

`src/db/index.ts` owns the lazy MySQL pool and Drizzle client:

```ts
import mysql from 'mysql2/promise';
import { drizzle } from 'drizzle-orm/mysql2';
import * as schema from '@/db/schema';

const pool = mysql.createPool({ ...env.db, waitForConnections: true });
export function getDb() {
  return drizzle(pool, { schema, mode: 'default' });
}
```

The current project lazily creates the database if absent. That does not create tables. Table definitions and seed/menu data are initialized by `docker/init.sql`; do not assume a `mysqlTable` definition is a migration. Review and apply schema changes deliberately.

Put related tables in `src/db/schema/<domain>.ts`, then re-export them from `src/db/schema/index.ts`:

```ts
export const widgets = mysqlTable('widget', {
  id: int('id').primaryKey().autoincrement(),
  name: varchar('name', { length: 128 }).notNull(),
  status: tinyint('status').default(1),
  createdAt: datetime('created_at', { mode: 'date' }).default(new Date()),
}, table => ({
  nameIdx: index('idx_widget_name').on(table.name),
}));
```

Use `uniqueIndex` for business uniqueness and indexes for frequent filters/joins. Existing tables historically have few database foreign keys, so services must perform explicit cleanup. Check deployment SQL before adding or changing constraints.

Use Drizzle operators and parameterized expressions:

```ts
const where = conditions.length ? and(...conditions) : undefined;
const [{ count: total }] = await db
  .select({ count: count() })
  .from(widgets)
  .where(where);

const rows = await db
  .select()
  .from(widgets)
  .where(where)
  .orderBy(desc(widgets.id))
  .limit(pageSize)
  .offset((pageNum - 1) * pageSize);
```

Prefer `eq`, `and`, `or`, `like`, `inArray`, `gte`, `lte`, `isNull`, `isNotNull`, `asc`, `desc`, and `count`. Select only fields needed by the API when sensitive columns exist.

Check target existence before update/delete and return `10003` for missing records. Treat an empty batch ID list as a no-op. Use `$inferInsert` for inserts and the MySQL driver's `$returningId()` or `insertId` consistently.

## Transactions and External Side Effects

Use `db.transaction(async tx => { ... })` when multiple database writes must be atomic, and use `tx` for every query inside the callback. Keep Redis, remote API, email, and webhook effects outside the transaction or make them retry-safe; database commit and external effects are not automatically atomic.

For money, wallet, settlement, or idempotent provider operations, combine transactions with unique business keys and consistency checks.

## Logging and Audit

Request/response audit middleware may write a main log row and a detail row. Redact `password`, `token`, `secret`, `authorization`, `apiKey`, access keys, and refresh/access tokens before persistence. Do not expose raw upstream credentials in detail endpoints.

Audit writes may be best-effort, but business mutations must not silently swallow errors. When deleting or clearing a parent log row, delete its detail rows too.

## Verification Checklist

- [ ] Read `app.route.ts`, target route files, schema files, shared services, and initialization SQL.
- [ ] Decide whether the service is route-local or shared before creating a file.
- [ ] Add bounded Zod schemas to the route-local `<module>.schema.ts` and reference them from the route declaration.
- [ ] Keep handlers thin and map known business errors.
- [ ] Register auth/tenant/audit middleware in the correct order.
- [ ] Add Drizzle indexes/unique constraints for real query and business rules.
- [ ] Validate existence, authorization, ownership, and protected-record rules server-side.
- [ ] Use transactions for related writes and explicit cleanup where foreign keys are absent.
- [ ] Redact sensitive logs and avoid recursive audit routes.
- [ ] Run `pnpm --filter @admin-template/server typecheck` and `git diff --check`.
- [ ] Run HTTP regression checks and verify database side effects.
