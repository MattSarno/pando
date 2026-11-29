# Pando
A shared memory and task MCP server for AI assistants: Rust (Axum, rmcp, sqlx), Postgres on Neon, one Fly.io machine.

## Rules to enforce
- Every mutating tool writes through `begin_as` and `commit`. Detail: `docs/development.md` § Conventions
- `/health` never touches the database. Detail: `docs/design.md` § Constraints
- Never log headers, query strings or tool payloads. Detail: `docs/design.md` § Security
- The allowed-hosts check stays on. Detail: `docs/design.md` § Security
- No secret values or rate-limit thresholds in code or docs. Detail: `docs/development.md` § Operations
- Schema changes are sqlx migrations with a down file, and production migrates only with the owner's OK. Detail: `docs/development.md` § Operations

## Where to look
- Add or change a tool → `docs/design.md` § Tool contract
- Touch the audit trigger → `docs/design.md` § Audit trail, then `docs/development.md` § Operations (ship order)

## Layout
- `src/main.rs`: config, tracing, the pool, serve.
- `src/app/routes.rs`: the router.
- `src/app/mcp/`: the MCP tools, one file per group, plus the write helpers, validation and tool errors.
- `src/app/web/`: health, rate limiting, and the OAuth endpoints and bearer middleware.
- `migrations/`: sqlx up/down pairs.
- `static/`: the `/authorize` page.
- `tests/`: integration tests.
- `docs/`: design and development docs.

## Build and test
    cargo fmt --check
    cargo clippy --all-targets -- -D warnings
    cargo test
