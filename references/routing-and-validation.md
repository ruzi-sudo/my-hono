# Routing, Validation, and App Assembly

Load this reference when building or modifying `bootstrap.ts`, `app.route.ts`, `<module>.routes.ts`, `<module>.schema.ts`, or `<module>.handlers.ts`.

## Dependency Direction

Keep HTTP contracts separated from business logic:

```text
app.route.ts
  -> <module>.handlers.ts
       -> <module>.service.ts
            -> db/schema + shared src/service
  <- <module>.routes.ts + <module>.schema.ts
```

## OpenAPI Route Declarations (`<module>.routes.ts`)

Declare contracts with `createRoute` from `@hono/zod-openapi` using RESTful methods and standard HTTP status codes:

```ts
import { createRoute } from '@hono/zod-openapi';
import { CreateItemSchema, ListQuerySchema } from './item.schema';

export const list = createRoute({
  method: 'get',
  path: '/items',
  tags: ['items'],
  request: {
    query: ListQuerySchema,
  },
  responses: {
    '200': { description: 'Paginated list of items' },
    '400': { description: 'Invalid query parameters', content: errorContent },
    '401': { description: 'Unauthorized', content: errorContent },
  },
});

export const create = createRoute({
  method: 'post',
  path: '/items',
  tags: ['items'],
  request: {
    body: { content: { 'application/json': { schema: CreateItemSchema } } },
  },
  responses: {
    '201': { description: 'Item created' },
    '400': { description: 'Invalid input', content: errorContent },
    '401': { description: 'Unauthorized', content: errorContent },
    '409': { description: 'Resource conflict', content: errorContent },
  },
});
```

- Use explicit response schemas for public and provider APIs.
- Document all expected HTTP status codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `500`).
- Reuse schemas imported from `<module>.schema.ts`; do not duplicate shapes inline.

## Route Schemas and Validation (`<module>.schema.ts`)

Keep all request-validation schemas in the route module's `<module>.schema.ts`. Never place request schemas in `app.route.ts`, global router files, shared services, or database schema files.

Normalize empty query/form values before coercion, bound user input, and attach a concrete `.describe(...)` to **every request field and error field (max 50 characters per description)**:

```ts
import * as z from 'zod';

const optionalNumber = z.preprocess(
  value => (value === '' || value == null ? undefined : Number(value)),
  z.coerce.number().optional(),
);

export const ListQuerySchema = z.object({
  q: z.string().trim().max(100).optional().describe('Search keyword'),
  status: optionalNumber.describe('Record status filter'),
  sort: z.string().optional().describe('Sort field and order (e.g. createdAt,desc)'),
  page: z.coerce.number().int().min(1).default(1).describe('Page number, starts at 1'),
  limit: z.coerce.number().int().min(1).max(100).default(20).describe('Items per page (1-100)'),
});

export const CreateAuthorSchema = z.object({
  name: z.string().trim().min(1).max(100).describe('Author display name'),
  age: z.number().int().min(0).max(150).describe('Author age in years'),
});

export const ErrorResponseSchema = z.object({
  error: z
    .object({
      code: z.string().describe('Machine-readable error code'),
      message: z.string().describe('Human-readable error summary'),
      details: z
        .array(
          z.object({
            field: z.string().describe('Request field name that failed validation'),
            message: z.string().describe('Reason the field failed validation'),
          }),
        )
        .optional()
        .describe('Field-level validation error list'),
    })
    .describe('Error payload container'),
  meta: z
    .object({
      timestamp: z.string().describe('ISO 8601 UTC response timestamp'),
      requestId: z.string().describe('Unique request trace identifier'),
    })
    .optional()
    .describe('Optional error metadata'),
});
```

Validate requests at runtime with `@hono/standard-validator`:

```ts
import { sValidator } from '@hono/standard-validator';
import { CreateAuthorSchema } from './authors.schema';

app.post('/authors', sValidator('json', CreateAuthorSchema), async c => {
  const input = c.req.valid('json');
  const author = await authorService.create(input);
  c.header('Location', `/api/v1/authors/${author.id}`);
  return c.json({ data: author }, 201);
});
```

- Apply the same `sValidator(target, schema)` pattern for `query`, `param`, `header`, `form`, and `cookie`.
- Every request field (query, param, body, header) and every error response field MUST carry a concrete, specific description (`.describe(...)` or OpenAPI `description`), strictly **<= 50 characters**. Do not omit field descriptions or write vague/overlong prose.
- Always read validated input via `c.req.valid(target)`. Do not call `c.req.json()` when `sValidator` is attached.
- Return validation failures with HTTP `400` or `422` and structured field-level `error.details`.
- Do not rely on permissive schemas for security-sensitive fields; always validate permissions and ownership in the service layer.

## Thin Handlers (`<module>.handlers.ts`)

Handlers only extract validated data, invoke the service, set response headers (`Location` on `201`), and return standard HTTP status codes. Let typed HTTP exceptions flow to the global error handler:

```ts
import * as itemService from './item.service';
import * as routes from './item.routes';

route.openapi(routes.list, async c => {
  const query = c.req.valid('query');
  const { items, pagination } = await itemService.list(query);
  return c.json({ data: items, pagination }, 200);
});

route.openapi(routes.create, async c => {
  const body = c.req.valid('json');
  const item = await itemService.create(body);
  c.header('Location', `/api/v1/items/${item.id}`);
  return c.json({ data: item }, 201);
});
```

- Keep multi-table business logic and SQL out of handlers.
- Never swallow known business/validation errors or fall back to HTTP `500` or custom `1000+` error codes.

## App Entry and Middleware Order

- `bootstrap.ts`: load environment config, import the assembled `app`, start background listeners, and call `serve({ fetch: app.fetch, port })` from `@hono/node-server`. Keep feature routes and database queries out of the entrypoint.
- `src/routes/app.route.ts`: create one `OpenAPIHono`, set `basePath('/api/v1')` (or `basePath('/api')` if unversioned), and register middleware and routes in order:

```text
CORS -> request/response log -> rate limiting -> public auth routes
     -> protected admin routes
     -> tenant-auth provider routes
     -> 404 handler -> global error handler -> OpenAPI docs
```

Register middleware before mounting each route group:

```ts
app.use('/items/*', authMiddleware, systemLogMiddleware);
app.route('/', itemRoute);
```

- Do not apply audit middleware to log-reader/clearer endpoints (prevents recursive log creation).
- Keep public webhooks and provider documentation outside admin JWT middleware only when that trust boundary is intentional.
