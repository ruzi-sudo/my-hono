# Authentication, Error Handling, and Audit Logging

Load this reference when implementing authentication/authorization, HTTP exception classes, global error middleware, or audit logging.

## Authentication and Authorization

- **User sessions (`authMiddleware`)**: Reads `Authorization: Bearer <token>`, verifies JWT, checks Redis session presence, and stores the payload via `c.set('user', payload)`.
- **Provider / service requests (`tenantAuthMiddleware`)**: Authenticates `X-API-Key` or tenant access-key headers on a separate trust boundary.
- **Transport security**: Always enforce HTTPS in production.
- **Server-side authorization**: Authentication is not authorization. Services must still enforce role/permission checks, tenant isolation, resource ownership, record status, and protected-record guards. Never rely on disabled frontend controls.
- **Status mapping**:
  - Missing, invalid, or expired credentials/session -> `401 Unauthorized` (`UNAUTHORIZED`)
  - Authenticated caller lacking permission or ownership -> `403 Forbidden` (`FORBIDDEN`)

## Typed HTTP Exceptions and Global Error Middleware

Define typed HTTP exceptions in `src/common/exception.ts` and map them centrally in `src/middlewares/error.ts`:

| Exception Class | HTTP Status | `error.code` |
|---|---|---|
| `BadRequestException` | `400` | `BAD_REQUEST` |
| `UnauthorizedException` | `401` | `UNAUTHORIZED` |
| `ForbiddenException` | `403` | `FORBIDDEN` |
| `NotFoundException` | `404` | `NOT_FOUND` |
| `ConflictException` | `409` | `CONFLICT` |
| `ValidationException` | `422` | `VALIDATION_ERROR` |
| `TooManyRequestsException` | `429` | `TOO_MANY_REQUESTS` |
| `ServiceUnavailableException` | `503` | `SERVICE_UNAVAILABLE` |

Global error handler rules:

1. Map known `ApiException` subclasses to their HTTP status code and `{ error: { code, message, details? } }`. Do not add `meta` or other unrequested metadata/config fields unless explicitly required.
2. Map JWT/session verification failures to HTTP `401` (`UNAUTHORIZED`).
3. Map unmatched routes in `app.notFound(...)` to HTTP `404` (`NOT_FOUND`).
4. Map unknown/unhandled errors to HTTP `500` (`INTERNAL_ERROR`) with a safe generic message — never leak stack traces, SQL queries, or secrets to clients.
5. **Never return HTTP `200` for errors, and never emit arbitrary numeric error codes `>= 1000`.**
6. **English-only error payloads**: Write all `error.message`, `error.details[].message`, and fallback error responses in English unless explicitly required otherwise — never return Chinese text.

## Audit Logging and Redaction

- Request/response audit middleware (`systemLogMiddleware`) may record a parent log row and detail row.
- **Mandatory redaction**: Strip or mask `password`, `token`, `secret`, `authorization`, `apiKey`, access keys, and access/refresh tokens before persisting logs. Never return raw upstream credentials in log detail endpoints.
- **No recursive auditing**: Do not attach `systemLogMiddleware` to monitor/log-reader or log-clearer routes.
- **Failure semantics & cleanup**: Audit writes may be best-effort so logging outages do not corrupt business writes, but business mutations must never silently swallow errors. When deleting or clearing parent log rows, delete their detail rows in the same operation/transaction.
