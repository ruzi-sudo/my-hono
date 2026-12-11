# Drizzle ORM, MySQL, and Transactions

Load this reference when defining database tables, writing queries/pagination, handling uniqueness conflicts, or implementing atomic multi-table writes.

## Database Client (`src/db/index.ts`)

`src/db/index.ts` owns the lazy `mysql2/promise` pool and Drizzle instance:

```ts
import mysql from 'mysql2/promise';
import { drizzle } from 'drizzle-orm/mysql2';
import * as schema from '@/db/schema';

const pool = mysql.createPool({ ...env.db, waitForConnections: true });

export function getDb() {
  return drizzle(pool, { schema, mode: 'default' });
}
```

- Creating the database lazily does **not** create tables. Review and apply DDL changes deliberately (e.g., via migrations or `docker/init.sql`).

## Schema Definitions (`src/db/schema/<domain>.ts`)

Group related tables by domain and re-export all tables from `src/db/schema/index.ts`:

```ts
import { datetime, index, int, mysqlTable, tinyint, varchar } from 'drizzle-orm/mysql-core';

export const widgets = mysqlTable(
  'widget',
  {
    id: int('id').primaryKey().autoincrement(),
    name: varchar('name', { length: 128 }).notNull(),
    status: tinyint('status').default(1),
    createdAt: datetime('created_at', { mode: 'date' }).default(new Date()),
  },
  table => ({
    nameIdx: index('idx_widget_name').on(table.name),
  }),
);
```

- Add `uniqueIndex` for business uniqueness rules and `index` for frequent filter/join columns.
- Check deployment SQL before modifying constraints. Where foreign-key cascades are absent, perform explicit cleanup in services.

## Querying, Pagination, and Mutations

Use Drizzle operators (`eq`, `and`, `or`, `like`, `inArray`, `gte`, `lte`, `isNull`, `isNotNull`, `asc`, `desc`, `count`) instead of string-built SQL:

```ts
const where = conditions.length ? and(...conditions) : undefined;

const [{ count: total }] = await db
  .select({ count: count() })
  .from(widgets)
  .where(where);

const rows = await db
  .select({
    id: widgets.id,
    name: widgets.name,
    status: widgets.status,
    createdAt: widgets.createdAt,
  })
  .from(widgets)
  .where(where)
  .orderBy(desc(widgets.id))
  .limit(limit)
  .offset((page - 1) * limit);

const totalPages = Math.ceil(total / limit);
```

- **DTO mapping**: Select only required columns when sensitive fields exist, map nullable values consistently, and serialize dates as ISO 8601 UTC strings. Do not expose raw database rows as the public API contract.
- **Create**: Check unique business keys or catch unique-constraint errors and throw `ConflictException` (`409 CONFLICT`). Hash passwords with `bcryptjs`. Use `$inferInsert` and `$returningId()` / `insertId` consistently.
- **Update & Delete**: Check target existence first and throw `NotFoundException` (`404 NOT_FOUND`) when missing. Build partial update objects explicitly and set `updatedAt`.
- **Batch operations**: Validate IDs and use `inArray` (never string-built `IN (...)`). Treat an empty batch ID list as a safe no-op.
- **Dynamic sorting**: Allowlist sortable columns before passing to `orderBy`.

## Transactions and External Side Effects

Use `db.transaction(async tx => { ... })` whenever multiple writes must be atomic, and use `tx` for every query inside the callback:

```ts
await db.transaction(async tx => {
  await tx.delete(userRoles).where(eq(userRoles.userId, userId));
  await tx.delete(users).where(eq(users.id, userId));
});
```

- Keep Redis, remote HTTP APIs, email, and webhook side effects **outside** the database transaction (or design them to be idempotent/retry-safe), because DB commits and external I/O are not atomic together.
- For money, wallet, settlement, or idempotent provider operations, combine transactions with unique business keys and consistency checks.
