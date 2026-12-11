# REST API Standards for Hono

This reference defines the RESTful API conventions for Hono backends: resource modeling, HTTP methods, query parameters, standard HTTP status codes, response/error formats, versioning, security headers, and OpenAPI documentation.

## Resource Naming & HTTP Methods

Use plural nouns for collections, avoid verbs in URLs, and limit nesting to at most 2 levels.

```http
# Good Resource Names (Nouns, Plural)
GET    /api/v1/users              # List users (paginated collection)
GET    /api/v1/users/123          # Get a single user
POST   /api/v1/users              # Create a user (201 Created + Location)
PUT    /api/v1/users/123          # Replace user completely
PATCH  /api/v1/users/123          # Partial update user
DELETE /api/v1/users/123          # Delete user (204 No Content or 200 OK)

# Nested Sub-Resources (max 2 levels)
GET    /api/v1/users/123/orders       # List user's orders
POST   /api/v1/users/123/orders       # Create order for user
GET    /api/v1/users/123/orders/456   # Get specific order

# Bad Resource Names (Verbs, Inconsistent)
GET    /api/getUsers
POST   /api/createProduct
GET    /api/user/123              # Inconsistent singular/plural
```

## Query Parameters

Use standard query parameters on `GET` collection endpoints:

```http
# Filtering
GET /api/v1/products?category=electronics&inStock=true

# Sorting (validate field against an explicit allowlist)
GET /api/v1/users?sort=lastName,asc

# Pagination (always cap limit, e.g., max 100)
GET /api/v1/users?page=2&limit=20

# Field Selection
GET /api/v1/users?fields=id,email,firstName

# Search
GET /api/v1/products?q=laptop

# Combined
GET /api/v1/orders?status=pending&customer=123&sort=createdAt,desc&page=1&limit=50
```

## HTTP Status Codes

Always use standard RESTful HTTP status codes. **Never return HTTP `200` for errors, and never invent custom numeric error codes `>= 1000` (such as `10001`-`10004`).**

```text
Success:
200 OK                    - Successful GET, PUT, PATCH, or DELETE with body
201 Created               - Successful POST (resource created; include Location header)
204 No Content            - Successful DELETE or action with no response body

Client Errors:
400 Bad Request           - Malformed request syntax or invalid parameters
401 Unauthorized          - Missing, invalid, or expired authentication
403 Forbidden             - Authenticated but lacking permission / ownership
404 Not Found             - Resource or route does not exist
409 Conflict              - Resource conflict (e.g., duplicate email / unique key)
422 Unprocessable Entity  - Semantic or schema validation errors
429 Too Many Requests     - Rate limit exceeded

Server Errors:
500 Internal Server Error - Unexpected server error
503 Service Unavailable   - Temporary or upstream unavailability
```

## Response Formats

Use ISO 8601 UTC timestamps (`2025-01-15T10:30:00Z`). Never expose raw database rows, internal-only columns, or sensitive credentials. **Language**: Unless explicitly requested otherwise, all API response payloads, status/error messages, validation details, and schema descriptions MUST be in English — never return Chinese text.

### Single Resource (`200 OK` / `201 Created`)

```json
{
  "data": {
    "id": "123",
    "email": "user@example.com",
    "firstName": "John",
    "createdAt": "2025-01-15T10:30:00Z"
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "version": "1.0"
  }
}
```

For `201 Created`, also return the `Location` header (e.g., `Location: /api/v1/users/123`).

### Collection with Pagination (`200 OK`)

Return items directly in `data` (do not nest `{ data: { list: [] } }`):

```json
{
  "data": [
    { "id": "1", "name": "Product 1" },
    { "id": "2", "name": "Product 2" }
  ],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 145,
    "totalPages": 8,
    "hasNext": true,
    "hasPrev": true
  },
  "links": {
    "self": "/api/v1/products?page=2&limit=20",
    "first": "/api/v1/products?page=1&limit=20",
    "prev": "/api/v1/products?page=1&limit=20",
    "next": "/api/v1/products?page=3&limit=20",
    "last": "/api/v1/products?page=8&limit=20"
  }
}
```

### Error Response (`4xx` / `5xx`)

Pair the standard HTTP status code with a structured JSON error body:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      { "field": "email", "message": "Email format is invalid" },
      { "field": "age", "message": "Must be at least 18" }
    ]
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "requestId": "abc-123-def"
  }
}
```

Standard `error.code` values by HTTP status:

| HTTP Status | `error.code` |
|---|---|
| `400` | `BAD_REQUEST` |
| `401` | `UNAUTHORIZED` |
| `403` | `FORBIDDEN` |
| `404` | `NOT_FOUND` |
| `409` | `CONFLICT` |
| `422` | `VALIDATION_ERROR` |
| `429` | `TOO_MANY_REQUESTS` |
| `500` | `INTERNAL_ERROR` |
| `503` | `SERVICE_UNAVAILABLE` |

### Field Description Rule (Request & Error Schemas)

- **Mandatory concrete descriptions**: Every request field (`query`, `param`, `body`, `header`) and every error response field (`error.*`, `error.details[].*`, `meta.*`) MUST define a concrete field explanation via Zod `.describe(...)` / OpenAPI `description`.
- **Length limit**: Each field description must be concise and **must not exceed 50 characters**.

| Error Field | Description (<= 50 chars) |
|---|---|
| `error` | Error payload container |
| `error.code` | Machine-readable error code |
| `error.message` | Human-readable error summary |
| `error.details` | Field-level validation error list |
| `error.details[].field` | Request field name that failed validation |
| `error.details[].message` | Reason the field failed validation |
| `meta.timestamp` | ISO 8601 UTC response timestamp |
| `meta.requestId` | Unique request trace identifier |

## Versioning, Security & Rate Limiting

- **API Versioning**: Prefer URL path versioning (`/api/v1/users`, `/api/v2/users`). Avoid query-parameter versioning (`?version=1`). Never break backward compatibility without a new version.
- **Authentication**:
  - User sessions: `Authorization: Bearer <jwt>`
  - Service / provider clients: `X-API-Key: <key>`
  - Production traffic: always enforce HTTPS.
- **Rate Limiting Headers**:

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 995
X-RateLimit-Reset: 1642262400
```

When exceeded, return `429 Too Many Requests` with `error.code = "TOO_MANY_REQUESTS"`.

## Hono Reference Example

```ts
import { Hono } from 'hono';
import * as z from 'zod';
import { sValidator } from '@hono/standard-validator';

const app = new Hono().basePath('/api/v1');

const ListUsersQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1).describe('Page number, starts at 1'),
  limit: z.coerce.number().int().min(1).max(100).default(20).describe('Items per page (1-100)'),
});

const CreateUserSchema = z.object({
  email: z.email().describe('User email address'),
  firstName: z.string().trim().min(1).max(80).describe('User first name'),
  lastName: z.string().trim().min(1).max(80).describe('User last name'),
});

app.get('/users', sValidator('query', ListUsersQuerySchema), async c => {
  const { page, limit } = c.req.valid('query');
  const { items, total } = await userService.list({ page, limit });
  const totalPages = Math.ceil(total / limit);

  return c.json(
    {
      data: items,
      pagination: {
        page,
        limit,
        total,
        totalPages,
        hasNext: page < totalPages,
        hasPrev: page > 1,
      },
    },
    200,
  );
});

app.get('/users/:id', async c => {
  const user = await userService.findById(c.req.param('id'));
  if (!user) {
    return c.json(
      { error: { code: 'NOT_FOUND', message: 'User not found' } },
      404,
    );
  }
  return c.json({ data: user }, 200);
});

app.post('/users', sValidator('json', CreateUserSchema), async c => {
  const input = c.req.valid('json');
  const user = await userService.create(input); // throws ConflictException (409) on duplicate email
  c.header('Location', `/api/v1/users/${user.id}`);
  return c.json({ data: user }, 201);
});

app.delete('/users/:id', async c => {
  await userService.remove(c.req.param('id')); // throws NotFoundException (404) if absent
  return c.body(null, 204);
});
```

## Quick Checklist

- **DO**: Use plural nouns; return accurate HTTP status codes (`200`/`201`/`204`/`4xx`/`5xx`); write all API responses, error messages, and error details in English; paginate collections; support filtering & sorting; version breaking changes; document with OpenAPI; describe every request & error field concisely (`<= 50` chars); use HTTPS; implement rate limiting; return clear error messages; use ISO 8601 timestamps.
- **DON'T**: Put verbs in URLs; return `200` for errors; use `1000+` custom numeric error codes; return Chinese in API responses or error details (unless explicitly requested); omit request/error field descriptions or exceed 50 characters; nest resources beyond 2 levels; expose internal IDs unnecessarily or leak sensitive data; skip authentication/authorization.
