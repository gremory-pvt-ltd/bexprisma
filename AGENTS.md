# Project Setup

This project uses **pnpm** as the package manager.

## Database

When making schema changes during active development:
1. Run `pnpm prisma migrate dev --name <descriptive-name>` to create a migration
2. Run `npx prisma generate` to update the client

## API Documentation

When an API endpoint is added, removed, or updated, the corresponding documentation file in the `docs/` folder must be updated to reflect the change.

## Prisma Schema

Do not add extra `@@index` directives to the schema when updating models. Only use existing indexes.

## Prisma Migrations

All schema migrations must be performed using `pnpm prisma migrate dev --name <descriptive-name>`. If the migration fails or requires user interaction/approval, stop execution and ask the user to perform the action themselves. Never modify migration files manually or attempt workarounds for failed migrations.

## Time Handling

Always use UTC for all time-related functionality. JavaScript `Date` methods default to the system's local timezone, so you must explicitly use UTC methods:

- **Use**: `getUTCFullYear()`, `getUTCMonth()`, `getUTCDate()`, `getUTCHours()`, `getUTCMinutes()`, `getUTCSeconds()`, `toISOString()`, `toUTCString()`, `getTime()`
- **Never use**: `getFullYear()`, `getMonth()`, `getDate()`, `getHours()`, `getMinutes()`, `getSeconds()`, `toString()`, `toLocaleString()` — these use local/server timezone and produce inconsistent results across environments.

For current time, use `new Date()` but always extract values via UTC methods (e.g., `new Date().toISOString()`) or compare using `getTime()`. Never assume the server timezone is UTC.
