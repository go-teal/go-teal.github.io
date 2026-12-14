# {{ .Site.Title }}

> {{ .Description | default .Site.Params.description }}

Teal is an open-source Go-based ETL tool that compiles SQL models into concurrent Go DAG pipelines (goroutines + channels), combining ideas from dbt, Dagster, and Airflow without Python runtime overhead.

## Key Features

- **Compiled Go concurrency**: each asset runs in its own goroutine coordinated by channels.
- **Built-in database drivers**: DuckDB, PostgreSQL (`pgxpool`), MySQL (`go-sql-driver/mysql`), and ClickHouse (`clickhouse-go/v2`), plus `RegisterConnectionFactory` for custom drivers and cross-database DataFrame references.
- **SQL-first templating**: pongo2/v6 (Django/Jinja2-compatible) with `Ref()`, `this()`, `TaskID`, `TaskUUID`, and `ENV()`.
- **Built-in SQL testing**: constraint-violation queries automatically wrapped for DuckDB, PostgreSQL, MySQL, and ClickHouse.
- **OpenTelemetry tracing**: native span hierarchy (`teal.dag`, `teal.asset`, `teal.sql.*`, `teal.test`, `pgx.query`, `mysql.query`, `clickhouse.query`), zero-cost no-op by default.
- **Debug UI (`teal ui`)**: interactive DAG graph, Run Select, Data Preview, Drop/Truncate, test results, and real-time logs with hot-reload.

## Quick Example

```bash
go install github.com/go-teal/teal/cmd/teal@latest
mkdir my_project && cd my_project
teal init
teal gen
go mod tidy
teal ui
```

## Links

- Quick Start: {{ "/quickstart/" | absURL }}
- Documentation: {{ "/docs/" | absURL }}
- API Reference: {{ "/api/" | absURL }}
- Releases: {{ "/releases/" | absURL }}
- GitHub: {{ .Site.Params.github }}
