# Pando development

## Setup
- **Prerequisites:** Rust (stable), a Postgres database, and [sqlx-cli](https://crates.io/crates/sqlx-cli) (`cargo install sqlx-cli`).
- **Env vars:** copy `.env.example` to `.env` and fill in `HOST_URL`, `DATABASE_URL`, `PUBLIC_BASE_URL` (`http://localhost:3000` locally), `ADMIN_PASSPHRASE` (typed to authorize clients), the rate-limit values (`RATE_LIMIT_WINDOW_SECS`, `RATE_LIMIT_REGISTER_MAX`, `RATE_LIMIT_TOKEN_MAX`, `RATE_LIMIT_AUTHORIZE_MAX`, `PASSPHRASE_FAILURE_MAX`, `PASSPHRASE_LOCKOUT_SECS`) and `LOG_FORMAT`.
- **Run it:** `sqlx migrate run`, then `cargo run`.
- **Connect Claude Code** and sign in with the passphrase: `claude mcp add --transport http pando http://localhost:3000/mcp`, then `claude mcp login pando`.
- **Checks:** the commands in `AGENTS.md` § Build and test.

## Workflow
- **Tracker:** Pando's own tasks, not GitHub issues. PR bodies open with `Refs: <task title>`, because task ids aren't stable.
- **Commit scopes:** the feature area, such as `oauth`, `audit`, `tasks`, `rate-limit`, `logging`, `health`.

## Testing
- No test needs a database: integration tests in `tests/` drive the router directly.

## Conventions
- **Errors:** input problems return `Ok(error_result(".."))`, so the model can read and fix them. Infrastructure failures return `Err(db_error("context", error))`.
- **Error messages:** lowercase, no trailing punctuation, name the thing (`slug 'x' does not exist`).
- **Writes:** every mutating tool runs through `begin_as(pool, &parts, actor)` and `commit`, which set the actor the audit trigger requires.
- **SQL:** hand-written string literals with `sqlx::query`, `query_as` or `query_scalar` and `.bind()`. No compile-time `query!` macros (builds need no database), no ORM.
- **Optional filters** use `($n::type IS NULL OR col = $n)`, so one query serves every combination.
- **Race-free rules:** a check on state that can change goes in the UPDATE's WHERE (`status <> 'done'`). When nothing matches, read afterwards only to explain why (missing, or already done).
- **Constraint violations** (unique, foreign key) map to readable errors by constraint name; anything else is a `db_error`.
- **Exact-row targeting:** memory updates and deletes match the subject with `IS NOT DISTINCT FROM`, so a missing subject matches only the global entry.
- **Control flow:** explicit `match` and `let ... else` in handlers; let-chains for optional fields.
- **Enums:** closed value sets derive Serialize, Deserialize, JsonSchema and sqlx::Type, with `rename_all = "snake_case"` matching the database CHECK.
- **Tool groups:** one `#[tool_router]` per group (subject, memory, task, audit), combined into `PandoTools`.
- **Tool fns** take `Parameters<..>` and `Extension<Parts>` (the bearer middleware puts `AuthenticatedClient` in the extensions) and return `CallToolResult::structured`.
- **Tools:** one params struct per tool, `<Entity><Action>Params`; responses serialize row structs. Reuse `validate_key` for slugs and keys.
- **Names:** full words (`transaction`, `error`, `body`); singular module names.
- **Secrets** are compared with `subtle::ConstantTimeEq`.
- **In-memory state** (sessions, rate limits) must survive being reset by a deploy. The pool is small; keep transactions short.
- **`/authorize`** is `static/authorize.html`, compiled in with `include_str!`.

## Operations
**Environments.** A Neon project on the free plan, with two long-lived branches: `production`, the root branch, used by the deployed server; and `development`, the local `.env` target, safe to experiment on.

**Deploys.**
- GitHub Actions runs fmt, clippy (warnings are errors) and tests on every PR and push to `main`. A push to `main` then deploys to Fly.io.
- After any change to a tool's parameters, reconnect every client so it picks up the new schema.
- Pointing the server at a different Neon branch invalidates every token, since tokens live in the old branch's tables. Every client has to re-authorize.
- To deploy your own, start from `fly.toml` and set the secrets with `fly secrets`.

**Migrations.**
- sqlx files in `migrations/`, each with a down file, applied with `sqlx migrate run`. Never hand-write DDL through Neon's SQL tools: it skips sqlx's bookkeeping and only looks equivalent.
- Development: migrate and revert (`sqlx migrate revert`) freely. Production: only with the owner's explicit go-ahead.
- When code and schema depend on each other, ship them in the order that never breaks a live write. Code that sets the actor ships before any trigger change that depends on it; the reverse order refuses every write.

**Config.**
- Secrets are Fly secrets: the database URL, the admin passphrase and the rate-limit thresholds. Never write their values anywhere.
- Non-secret settings (public URL, bind address, log format) are in `fly.toml`.
- `LOG_FORMAT` is `json` (production) or `text` (the default when unset); any other value stops startup. Pando and `tower_http` log at `info`, other crates at `warn`; `RUST_LOG` overrides.

**Production debugging.**
- A suspended Neon compute adds about a second to a session's first call.
- The server connects to the database at startup on purpose: a bad database URL fails the deploy loudly instead of passing health checks and surfacing later as apparent auth errors. The cost is one short wake per deploy.
- Database errors inside tools are logged by rmcp without the request id, because tool calls run outside the request span.
- **403 after a successful login** means the allowed-hosts check: rmcp accepts only loopback Host headers by default, so a public deploy without its host added returns 403 on `/mcp` after OAuth succeeds, which looks like a wrong passphrase.

**Direct SQL.** Only when the owner explicitly asks for it.
- Run `SET pando.actor = '<who>'` first; the audit trigger refuses writes without it.
- The tool-layer rules (kebab-case keys, done is terminal, no upserts, no no-ops) aren't enforced by the database. Check them by hand.
- `TRUNCATE` isn't recorded in the audit log.
- An urgent audit purge: `DELETE FROM audit_log WHERE entity = $1 AND entity_key = $2`.
