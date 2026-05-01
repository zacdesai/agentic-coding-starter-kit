## Cursor Cloud specific instructions

### Services

| Service | How to start | Notes |
|---------|-------------|-------|
| PostgreSQL 16 | `pg_ctlcluster 16 main start` | Installed via apt (not Docker — Docker Hub rate limits apply in Cloud VMs). DB: `postgres_dev`, user: `dev_user`, password: `dev_password`. |
| Next.js dev server | `pnpm run dev` (port 3000) | Uses Turbopack. Do **not** start the dev server yourself per project rules — ask the user. |

### Gotchas

- **Docker Hub rate limits**: The `docker-compose.yml` uses `pgvector/pgvector:pg18` but Docker Hub unauthenticated pulls are frequently rate-limited in Cloud VMs. PostgreSQL is installed directly via `apt` instead. The pgvector extension is not available in this setup, but the app does not currently use vector features.
- **pnpm build scripts warning**: `pnpm install` will warn about ignored build scripts for `esbuild`, `sharp`, `msw`, `unrs-resolver`. These packages include pre-built binaries that work without running their install scripts, so the warning is safe to ignore.
- **Database creation on first run**: After starting PostgreSQL, create the dev user and database if they don't exist:
  ```bash
  su - postgres -c "psql -c \"CREATE USER dev_user WITH PASSWORD 'dev_password' SUPERUSER;\"" 2>/dev/null
  su - postgres -c "psql -c \"CREATE DATABASE postgres_dev OWNER dev_user;\"" 2>/dev/null
  ```
- **Schema push**: Use `pnpm run db:push` (idempotent) to sync schema to the database. `pnpm run db:migrate` requires migration files in `drizzle/` which may not exist on a fresh checkout.
- **Environment file**: Copy `env.example` to `.env` if `.env` doesn't exist. The defaults in `env.example` match the local PostgreSQL credentials above.
- **Lint & typecheck**: Always run `pnpm run lint && pnpm run typecheck` after changes (per project rules in CLAUDE.md).
- **Email verification / password reset**: URLs are logged to the dev server terminal console — no SMTP service is needed.
- **OpenRouter API key**: Optional; only needed for the `/chat` feature. The rest of the app works without it.
