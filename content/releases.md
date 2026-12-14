---
title: "Releases"
description: "What's new in Teal — highlights of recent releases, with links to the full notes and changelog on GitHub."
---

Teal ships often. This page highlights what's new; the full, auto-generated notes
for every version live on [GitHub Releases](https://github.com/go-teal/teal/releases),
and the complete history is in the
[CHANGELOG](https://github.com/go-teal/teal/blob/main/CHANGELOG.md).

Install or upgrade to the latest:

```bash
go install github.com/go-teal/teal/cmd/teal@latest
```

## Drivers & observability

- **Built-in ClickHouse driver** — full first-class `type: clickhouse` driver
  backed by `ClickHouse/clickhouse-go/v2` supporting native TCP and HTTP
  protocols, compression, TLS/custom certificates, connection pooling
  (`pool_max_conns`), MergeTree CTAS/`ORDER BY` SQL adaptation, cross-database
  DataFrames via `Memory` temporary tables, OpenTelemetry `clickhouse.query`
  spans, and a dedicated ClickHouse icon in the Debug UI
  ([v1.6.0](https://github.com/go-teal/teal/releases/tag/v1.6.0))
- **Built-in MySQL driver** — full first-class `type: mysql` driver backed by
  `go-sql-driver/mysql` with `MultiStatements`, connection pooling (`pool_max_conns`),
  TLS/custom certificates, advisory-locked `CreateSchema`, DataFrame round-trips,
  OpenTelemetry `mysql.query` spans, and a dedicated MySQL icon in the Debug UI
  ([v1.5.0](https://github.com/go-teal/teal/releases/tag/v1.5.0))
- **Native OpenTelemetry tracing** — zero-cost no-op until a `TracerProvider` is
  configured; emits `teal.dag` → `teal.asset` → `teal.sql.*` / `teal.test` →
  `pgx.query` / `mysql.query` / `clickhouse.query` spans, with `PushContext` and `TaskContext.Context()`
  for raw Go assets
  ([v1.4.0](https://github.com/go-teal/teal/releases/tag/v1.4.0))
- **Race-free concurrent schema creation** — moved DDL into `DBDriver.CreateSchema`
  with in-process mutex + PostgreSQL `pg_advisory_xact_lock` and savepoints so
  parallel assets on the same stage never collide on first run
  ([v1.3.0](https://github.com/go-teal/teal/releases/tag/v1.3.0))

## Debug UI dashboard

The `teal ui` dashboard gained a set of asset actions and canvas improvements:

- **ClickHouse badge icon** — dedicated ClickHouse icon in the DAG canvas and
  node details panel alongside PostgreSQL, DuckDB, and MySQL
  ([v1.6.0](https://github.com/go-teal/teal/releases/tag/v1.6.0))
- **MySQL badge icon** — dedicated MySQL icon in the DAG canvas and node details
  panel alongside PostgreSQL and DuckDB
  ([v1.5.0](https://github.com/go-teal/teal/releases/tag/v1.5.0))
- **Unconditional Run Select vs Data Preview** — Run Select always executes the
  model's rendered SQL while Data Preview always reads the materialized relation
  ([v1.2.14](https://github.com/go-teal/teal/releases/tag/v1.2.14),
  [v1.2.15](https://github.com/go-teal/teal/releases/tag/v1.2.15))
- **Data Preview** — read a table's contents (`SELECT * FROM`) straight into the
  Data panel, with pagination, independent of the model's transformation SQL
  ([v1.2.10](https://github.com/go-teal/teal/releases/tag/v1.2.10))
- **Drop & Truncate persisted data** — drop the materialized table/view or empty
  a table, right from the asset panel, with a confirmation dialog
  ([v1.2.8](https://github.com/go-teal/teal/releases/tag/v1.2.8))
- **Asset action toolbar & drag-to-pan** — Run Select, Run Mutation, Truncate and
  Delete moved into an icon toolbar under the asset name; pan the DAG canvas by
  holding the mouse button
  ([v1.2.9](https://github.com/go-teal/teal/releases/tag/v1.2.9))
- **Data panel follows the latest write** — select results are no longer hidden
  behind a prior mutation
  ([v1.2.8](https://github.com/go-teal/teal/releases/tag/v1.2.8))
- **"0 records" hint** — an empty Run Select or Data Preview result is flagged in
  yellow instead of the green success message
  ([v1.2.11](https://github.com/go-teal/teal/releases/tag/v1.2.11))

## Correctness & driver fixes

- **`db_sslnmode_env` loading fixed** — env-configured SSL mode is now applied to
  `DBSSLMode` instead of overwriting `DBSSLModeEnv`
  ([v1.5.0](https://github.com/go-teal/teal/releases/tag/v1.5.0))
- **Thread-safe console log writer** — serialized `StoringConsoleWriter` writes
  under `writeMu` to eliminate races across parallel asset goroutines
  ([v1.2.20](https://github.com/go-teal/teal/releases/tag/v1.2.20))
- **PostgreSQL-compatible SQL test wrapper & `SimpleTest`** — aliased test
  subquery, fixed `HAVING count(*) > 0`, and matched wrapped `pgx.ErrNoRows` via
  `errors.Is`
  ([v1.2.18](https://github.com/go-teal/teal/releases/tag/v1.2.18))
- **Long asset paths & `teal version` fallback** — prevented `teal gen` panic on
  asset paths longer than 70 chars and resolved module version via build info when
  installed with `go install`
  ([v1.2.16](https://github.com/go-teal/teal/releases/tag/v1.2.16),
  [v1.2.17](https://github.com/go-teal/teal/releases/tag/v1.2.17))
- **`DBDriver.Rollback` typo fixed** — renamed `Rallback` to `Rollback`
  ([v1.2.12](https://github.com/go-teal/teal/releases/tag/v1.2.12))
- **SQL column order preserved** in select/test data responses via a `columns`
  field ([v1.2.2](https://github.com/go-teal/teal/releases/tag/v1.2.2))
- **Postgres `int4` / `int8`** columns no longer degrade to null in DataFrames
  ([v1.2.3](https://github.com/go-teal/teal/releases/tag/v1.2.3))
- **Preview for non-SELECT models** — select falls back to reading the
  materialized relation for SCD2 / custom scripts
  ([v1.2.4](https://github.com/go-teal/teal/releases/tag/v1.2.4))
- **Correct materialization icons** — the gopher marks raw Go assets only; custom
  materialization is a SQL model
  ([v1.2.6](https://github.com/go-teal/teal/releases/tag/v1.2.6))
- **`teal gen` keeps your Makefile** instead of overwriting it
  ([v1.2.7](https://github.com/go-teal/teal/releases/tag/v1.2.7))
- **Dashboard no longer served stale** — the UI bundle is sent with `no-cache`
  ([v1.2.9](https://github.com/go-teal/teal/releases/tag/v1.2.9))

## Build & maintenance

- **Go 1.26 & security dependency updates** — closed `govulncheck` advisories
  (`otel/trace`, `x/text`), updated `pgx/v5`, `otel`, `gin-contrib/cors`, and
  bumped Go toolchain to 1.26
  ([v1.4.1](https://github.com/go-teal/teal/releases/tag/v1.4.1))
- **CI runs `go test -race`** alongside `go vet` and `go build`
  ([v1.2.19](https://github.com/go-teal/teal/releases/tag/v1.2.19),
  [v1.2.20](https://github.com/go-teal/teal/releases/tag/v1.2.20))
- **Dependencies updated** to their latest versions — gin, pgx/v5, zerolog,
  pongo2/v6 and more ([v1.2.0](https://github.com/go-teal/teal/releases/tag/v1.2.0))
- **Slim default build** — `pkg/ui` is gated behind the `teal_ui` build tag, and
  `teal ui` spawns the project UI process with it
  ([v1.1.1](https://github.com/go-teal/teal/releases/tag/v1.1.1),
  [v1.2.1](https://github.com/go-teal/teal/releases/tag/v1.2.1))
- **PostgreSQL pipelines work out of the box**
  ([v1.1.0](https://github.com/go-teal/teal/releases/tag/v1.1.0))

## All releases

| Version | Highlight |
| --- | --- |
| [v1.6.0](https://github.com/go-teal/teal/releases/tag/v1.6.0) | Built-in ClickHouse driver (native/HTTP, MergeTree CTAS, DataFrame, TLS, OTel tracing, UI icon) |
| [v1.5.0](https://github.com/go-teal/teal/releases/tag/v1.5.0) | Built-in MySQL driver (DataFrame, TLS, OTel tracing, UI icon) & SSL env fix |
| [v1.4.1](https://github.com/go-teal/teal/releases/tag/v1.4.1) | `govulncheck` security updates & Go 1.26 bump |
| [v1.4.0](https://github.com/go-teal/teal/releases/tag/v1.4.0) | Native OpenTelemetry tracing for DAGs, assets, tests, and `pgx` |
| [v1.3.0](https://github.com/go-teal/teal/releases/tag/v1.3.0) | Race-free `DBDriver.CreateSchema` with advisory lock & savepoint |
| [v1.2.20](https://github.com/go-teal/teal/releases/tag/v1.2.20) | Thread-safe `StoringConsoleWriter` & CI race detector |
| [v1.2.19](https://github.com/go-teal/teal/releases/tag/v1.2.19) | Run `go test` in CI & fix `writer_test.go` |
| [v1.2.18](https://github.com/go-teal/teal/releases/tag/v1.2.18) | PostgreSQL-compatible SQL test wrapper & `SimpleTest` `ErrNoRows` fix |
| [v1.2.17](https://github.com/go-teal/teal/releases/tag/v1.2.17) | Fix `teal gen` panic on asset paths longer than 70 chars |
| [v1.2.16](https://github.com/go-teal/teal/releases/tag/v1.2.16) | Resolve `teal version` from Go build info on `go install` |
| [v1.2.15](https://github.com/go-teal/teal/releases/tag/v1.2.15) | Complete removal of `isSingleReadOnlySelect` guard |
| [v1.2.14](https://github.com/go-teal/teal/releases/tag/v1.2.14) | Separate unconditional Run Select and Data Preview behavior |
| [v1.2.13](https://github.com/go-teal/teal/releases/tag/v1.2.13) | Initial `CREATE SCHEMA IF NOT EXISTS` guard |
| [v1.2.12](https://github.com/go-teal/teal/releases/tag/v1.2.12) | Rename `DBDriver.Rallback` typo to `Rollback` |
| [v1.2.11](https://github.com/go-teal/teal/releases/tag/v1.2.11) | "0 records" hint (yellow) |
| [v1.2.10](https://github.com/go-teal/teal/releases/tag/v1.2.10) | Data Preview |
| [v1.2.9](https://github.com/go-teal/teal/releases/tag/v1.2.9) | Action toolbar, drag-to-pan, cache fix |
| [v1.2.8](https://github.com/go-teal/teal/releases/tag/v1.2.8) | Drop / Truncate, Data panel fix |
| [v1.2.7](https://github.com/go-teal/teal/releases/tag/v1.2.7) | `teal gen` keeps existing Makefile |
| [v1.2.6](https://github.com/go-teal/teal/releases/tag/v1.2.6) | Materialization icons |
| [v1.2.5](https://github.com/go-teal/teal/releases/tag/v1.2.5) | Columns in SQL order (UI) |
| [v1.2.4](https://github.com/go-teal/teal/releases/tag/v1.2.4) | Preview for non-SELECT models |
| [v1.2.3](https://github.com/go-teal/teal/releases/tag/v1.2.3) | Postgres int4/int8 fix |
| [v1.2.2](https://github.com/go-teal/teal/releases/tag/v1.2.2) | SQL column order |
| [v1.2.1](https://github.com/go-teal/teal/releases/tag/v1.2.1) | `teal_ui` tag when spawning UI |
| [v1.2.0](https://github.com/go-teal/teal/releases/tag/v1.2.0) | Dependency updates |
| [v1.1.1](https://github.com/go-teal/teal/releases/tag/v1.1.1) | Slim default build (`teal_ui` tag) |
| [v1.1.0](https://github.com/go-teal/teal/releases/tag/v1.1.0) | PostgreSQL out of the box |

For older versions, see the full
[CHANGELOG](https://github.com/go-teal/teal/blob/main/CHANGELOG.md).
