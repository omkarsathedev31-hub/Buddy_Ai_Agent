# Cloudflare migration status

## Branch safety
This work is isolated on `cloudflare/d1-migration`, based on `main`. No changes have been made to `main`, no production database has been modified, and no existing data has been copied or deleted.

## Confirmed root causes
- The current server starts an Express application from `server.ts`; production uses Express static hosting plus an SPA fallback.
- The API handlers are Express routes in `server/app.ts`. The signup handler is `POST /api/auth/register`; the source route exists.
- Persistence is implemented by `server/db.ts` using synchronous `node:sqlite` `DatabaseSync`, filesystem paths, and startup-time schema creation.
- Password/session and other backend modules call the synchronous SQLite interface. This is not a Cloudflare D1 adapter.
- There was no Wrangler config or Cloudflare Worker entry point in the inspected repository.
- Therefore deploying the Vite static output as a Pages/Workers static-assets project does not deploy the Express API. A request to the signup endpoint can be handled by the static host rather than the Express route, explaining the observed 405.
- The D1 error for `password_resets` occurred because the table was not created in that D1 database before an index was attempted.

## Added in this branch
- `migrations/0001_initial.sql` creates the schema defined in the existing SQLite initializer, including `password_resets`, and creates indexes only after their tables exist.

## Important: not yet a deployable Cloudflare backend
The SQL migration alone does not convert the application. The current backend imports Express, `node:sqlite`, Node filesystem/path APIs, and synchronous database helpers. A real Cloudflare migration must port all route handlers and their dependencies to the Workers request model and asynchronous D1 statements. Authentication must preserve verification of existing password hashes and session semantics; do not reset user passwords or replace the hash algorithm without a compatibility plan.

## Safe next steps
1. Review the complete migration diff and verify it against the deployed D1 schema before applying it.
2. Back up/export any existing production data before schema or data operations.
3. Inventory every query in `server/app.ts`, `server/auth.ts`, `server/permissions.ts`, and related modules, then port them to async D1 APIs.
4. Add a Worker entry point and Wrangler config with a D1 binding; route `/api/*` to the Worker and static assets to the frontend.
5. Port Gemini calls to Workers-compatible APIs and bind secrets through Cloudflare Worker secrets, never commit keys.
6. Add integration tests for health, register, duplicate register, login, session restore, logout, password reset, role authorization, and core senior/caregiver features.
7. Deploy to a preview environment, test with a disposable D1 database, and only then plan a reviewed production data migration.

## D1 commands (after reviewing the schema and setting the database ID in Wrangler)
```sh
npx wrangler d1 migrations list buddy-ai-agent-db --remote
npx wrangler d1 migrations apply buddy-ai-agent-db --remote
```

Do not run these against production until a backup exists and the target database has been positively identified. The migration is additive (`CREATE TABLE/INDEX IF NOT EXISTS`) but still needs review against any existing schema.
