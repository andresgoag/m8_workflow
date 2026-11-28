---
name: coding-guidelines
description: Mandatory coding guidelines all code must follow: self-documenting code without comments, top-level imports, Docker Compose for system-level setup, database queries and schema changes, transactions, and business logic kept separate from the layer that exposes it. Apply them whenever designing, writing or reviewing code.
---

# General

- Don't write comments or docstrings instead always write self-documenting code with clear names and no abbreviations
- Avoid unnecessary blank lines
- When a failing test is found during an implementation, confirm with the user the correct resolution, unless the fix is obvious or the failure is the expected result of a behavior change the request specifies
- Imports must always be at top module level. Lazy loading is a sign of code smell and must be avoided
- When reviewing code, suggest a simpler or better alternative when one exists (a simpler algorithm, a better data structure, a clearer boundary or a more fitting library or framework feature), stating the current approach, the alternative and why it is better. Leave out style preferences

# Docker Compose rules

- When a project has a compose file, use its services for anything that would otherwise need system-level setup on the host: global package installs or running services like databases. Project-local environments on the host (e.g. a Python virtualenv, `node_modules`) are fine when faster.
- Before starting the environment, make sure the host ports it publishes are free. If not, pick free ones, using the repo's way of changing ports if it has one, otherwise a `docker-compose.override.yml` that is git-ignored. Update the local configuration that connects to those services from the host (e.g. `.env` files) to use the new ports.
- Remove stale containers, volumes and networks: anything a standard `docker compose up` would no longer use. Keep volumes the stack uses so their data (e.g. a seeded database) survives for the user to inspect.
- When done, tear down the environment without removing its volumes.

# Database Queries

- Filter, join, aggregate, sort, deduplicate and paginate at the database query level, not in application code.
- Never query inside a loop (N+1): use a join, an `IN (...)` query or the ORM's eager loading.
- Prefer the ORM's query API; use raw SQL only when the ORM can't express the query or produces a clearly worse one.
- Process data in application code only when the database can't do it: data from different databases or external APIs, logic with no reasonable SQL equivalent, or a trivial operation on rows already loaded. Keep that processing in one clearly named function.

# Database Schema Changes

- Add an index only when a new or changed query needs it: the table is large or will grow without bound, the query runs often (request paths, frequent jobs), and it filters, joins or sorts on columns selective enough for an index to avoid a full scan. Check that no existing index already serves the query, including a composite index whose leading columns match. Leave small tables, rarely run queries and low-selectivity columns (booleans, status columns with few values) unindexed, since every index slows down writes.
- Migrations must not hold long locks on large tables: create indexes concurrently, add columns without a default that rewrites the table, and run backfills in batches outside the schema migration.
- Enforce data invariants with database constraints (NOT NULL, UNIQUE, CHECK, foreign keys), not only in application code.
- Wrap writes that must succeed or fail together in a single transaction.

# Business logic and reuse

- Keep business logic in its own module, separate from the layer that exposes it (HTTP views, async jobs, CLI commands, event handlers). That layer only translates input, calls the business logic and formats the output, so the same logic can be exposed another way without changes.
- Once the design is settled and before writing code, search the repository for existing implementations of the logic it needs (services, queries, validators, helpers) and reuse them, adjusting the design if needed.
- If the logic exists but is embedded in a view or job, extract it into the business layer and call it from both places instead of duplicating it.
