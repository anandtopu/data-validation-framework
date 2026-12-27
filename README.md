# dvf: Data Validation Framework

**Configuration-driven data and schema validation for data migrations and data engineering.**

[![CI](https://github.com/anandtopu/data-validation-framework/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anandtopu/data-validation-framework/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/anandtopu/data-validation-framework)](https://github.com/anandtopu/data-validation-framework/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Docs](https://github.com/anandtopu/data-validation-framework/actions/workflows/docs.yml/badge.svg)](docs/)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anandtopu/data-validation-framework/badge)](https://scorecard.dev/viewer/?uri=github.com/anandtopu/data-validation-framework)

`dvf` validates schemas and data quality, reconciles source and target datasets at scale, and produces detailed, auditable reports. It is built for migration projects (SAP, on-premise databases to cloud warehouses, SQL to NoSQL) and for data engineering pipelines (PySpark, Databricks, Parquet, Avro, JSON, CSV).

> **Project status: 1.0 release candidate (all four phases built).**
> dvf checks and compares data in files and lakehouse tables, relational databases, MongoDB, and Spark, scales to large tables with bucketed checksums and parallel execution, explains every failure, covers the migration checklist (MIG-01 to MIG-14), validates DataFrames inside pipelines, and runs in CI, containers, and orchestrators.
> It is published on PyPI as **`dvf-framework`** (the import package and the command are `dvf`). The first release has not been published yet.
> See [ARCHITECTURE.md](ARCHITECTURE.md), the [ROADMAP](ROADMAP.md), and [BUILD_PROMPT.md](BUILD_PROMPT.md) for the full specification.

## What works today

| Command | What it does |
|---|---|
| `dvf init <dir> --example` | Creates a runnable local project with synthetic data and seeded discrepancies |
| `dvf run <file>` | Runs schema checks, comparisons, and data quality checks, and writes reports |
| `dvf compare <source> <target> -k <key>` | Compares two datasets without a configuration file |
| `dvf run <file> --resume <run_id>` | Continues an interrupted or killed run from its checkpoints |
| `dvf explain <file>` | Shows the plan and the SQL each step would run, without running it |
| `dvf trace <file> --table <t> --key <k>` | Follows one record through every normalization step on both sides |
| `dvf debug <run_id> [check]`, `dvf rerun <run_id>`, `dvf history <file>` | Drills into an earlier run, reruns what failed, lists runs |
| `dvf discover`, `dvf import-mapping`, `dvf import-contract` | Generates a configuration from two databases' metadata, a source-to-target mapping sheet, or an ODCS v3 contract |
| `dvf profile <file>`, `dvf suggest <file>` | Profiles columns, and proposes checks with the evidence for each |
| `dvf baseline capture <file>`, `dvf history compare <a> <b>` | Captures pre-migration metrics; compares two rehearsal runs |
| `dvf plan <file>`, `dvf schema-diff <file>`, `dvf waivers list <file>` | Shows the plan, compares schemas without running checks, lists waivers with their expiry |
| `dvf plugin new <kind> <name>`, `dvf config migrate <file>` | Scaffolds a plugin package with tests; upgrades a configuration to the current version |
| `dvf notify test <file>`, `dvf dbt import <manifest>` | Sends a test notification; generates a configuration from a dbt manifest |
| `dvf report --from results.json -f html -o <dir>` | Re-renders reports from a results document, without touching data |
| `dvf connections test <file>` | Opens every connection and runs a trivial query |
| `dvf validate-config <file>` | Validates a configuration, reporting errors with file, line, and column |
| `dvf config show <file>` | Prints the fully resolved configuration, with secrets redacted |
| `dvf schema config` / `dvf schema results` | Exports JSON Schemas for IDE autocomplete and integrations |
| `dvf plugins list` | Lists components: `ready`, `beta` (implemented, not yet verified against a live system), or `declared` (planned) |

| Area | Ready |
|---|---|
| Connectors | `duckdb`, `sqlite`, `files` (CSV, TSV, Parquet, JSON, NDJSON, ORC, Avro, Excel, fixed width, XML, Delta Lake, Iceberg), `postgres`, `mssql`, `oracle`, `mysql`, `mongodb`, `spark` (each with its pip extra, for example `pip install 'dvf-framework[mssql]'`); beta: `snowflake`, `bigquery`, `redshift`, `databricks`, `cassandra`, `dynamodb`, `cosmos`, `sap_hana`, `sap_rfc` |
| Engines | `auto`, `pushdown` (diff inside one database), `duckdb` (local, spills to disk, memory limit), `polars` (`dvf-framework[polars]`), `spark` (`dvf-framework[spark]`); full diffs fetch values only for rows that differ |
| Schema checks | Object existence, column presence, type compatibility, length and precision, nullability, constraints (SCH-01 to SCH-06), contract conformance (SCH-12), document schemas (SCH-13) |
| Data quality checks | `not_null`, `not_blank`, `null_ratio`, `unique`, `regex`, `allowed_values`, `range`, `length`, `referential_integrity`, `custom_sql`, `expression`, `row_count_range`, `freshness`; file checks (`file_exists`, `file_checksum`, `control_totals`, `bad_records`, and more) |
| Migration checks | MIG-01 to MIG-14: scope reconciliation, delta windows and CDC, idempotency, SCD Type 2, deletes, key maps, audit columns, cutover sign-off, in-flight windows, character sets, DST edge cases, sentinel substitutions, business parity, baselines |
| Comparisons | `row_count` (grouped too), `aggregate` control totals, `profile`, `row_hash`, `hash_bucket` and `bisect` (checksum search that moves only differing rows), `full_diff` with mismatch classification and fix hints, `nested` (embedded arrays against child tables); partitions |
| SAP | Normalizers `sap_alpha`, `sap_matnr_length`, `sap_dats`, `sap_tims`, `sap_bool`, `sap_curr`, `sap_quan`, `sap_numc`, `sap_spras`; DDIC schemas; business object templates |
| In-pipeline | `dvf.validate_dataframe(df, checks, on_fail="quarantine")` for pandas, Polars, Arrow, and Spark, with `foreachBatch` support |
| Execution | Parallel tables with per-connection caps, checkpoints and resume, retries, waivers, run history with baselines and trends |
| Reports | Self-contained HTML, canonical JSON, JUnit XML, Markdown, Excel (`dvf-framework[excel]`), cutover sign-off; extracts and repro files per failed check; result sinks (DuckDB, SQLite, PostgreSQL, Delta, beta Snowflake) |
| Integrations | GitHub Action, GitLab, Azure DevOps, and Jenkins templates; Airflow, Dagster, Prefect, Databricks, AWS Glue, and dbt; Slack, Teams, email, and webhook notifications; OpenLineage and OpenTelemetry; Docker images |
| Security | Secret providers (Vault, keyring, AWS, Azure, Google Cloud, Databricks), PII detection and masking, strict privacy mode, read-only sessions |

Exit codes: `0` passed, `1` validation failures (at or above `--fail-on`, or below `--min-score`), `2` execution errors or an interrupted run, `3` configuration errors.

## Quickstart

Requires Python 3.11 or later. Once the first release is on PyPI:

```bash
pip install dvf-framework
```

```bash
dvf init demo --example
```

```bash
dvf run demo/dvf.yaml
```

Add extras for your systems, for example `pip install 'dvf-framework[postgres,mssql]'`, or use the container images (`ghcr.io/anandtopu/dvf:latest`, slim, and `ghcr.io/anandtopu/dvf:latest-full`); see [docs/installation.md](docs/installation.md). From a source checkout, run `uv sync` and prefix the commands with `uv run`.

The run finds the seeded defects (exit code 1) and writes `report.html`, `results.json`, `junit.xml`, and `summary.md` under `demo/reports/`. Each mismatched column is classified, for example as `whitespace_only`, `numeric_rounding`, or `timezone_shift`, with a suggested fix.

## Configuration at a glance

```yaml
# yaml-language-server: $schema=../../schemas/config.schema.json
version: 1
project:
  name: local-files-demo

connections:
  landing: { type: files, path: ./data/landing, format: csv }
  curated: { type: files, path: ./data/curated, format: parquet }

suites:
  - name: customers
    source: landing
    target: curated
    tables:
      - name: customers
        source: { path: customers.csv }
        target: { path: customers.parquet }
        keys: [customer_id]
        comparison: { strategies: [row_count, aggregate, row_hash] }
        checks:
          - { type: not_null, columns: [customer_id, email] }
          - { type: unique, columns: [customer_id] }
          - { type: regex, column: email, pattern: "^[^@]+@[^@]+$", mostly: 0.99 }
```

Configuration supports YAML, JSON, TOML, `.properties`, and `.ini`, with:

- `extends:` for shared fragments
- environment profiles (`--profile uat`)
- `DVF__SECTION__KEY` environment overrides and `--set path=value`
- `${env:NAME}`, `${var:name}`, and `${secret:provider:reference}` interpolation
- defaults inherited from project to suite to table

See [docs/configuration.md](docs/configuration.md). To start from existing systems instead of writing configuration by hand:

```bash
uv run dvf discover --source duckdb:///legacy.duckdb --target ./curated -o dvf.yaml
```

```bash
uv run dvf suggest dvf.yaml -o checks.yaml
```

## In a pipeline

```python
import dvf

valid, quarantine, result = dvf.validate_dataframe(
    df,
    checks=[
        {"type": "not_null", "columns": ["order_id"]},
        {"type": "range", "column": "amount", "min": 0},
    ],
    on_fail="quarantine",
)
```

`quarantine` holds the failing rows with a `dvf_reasons` column. See [docs/pipelines.md](docs/pipelines.md).

## Extending dvf

Everything is a plugin, including the built-ins. Register a custom check in a local `plugins/` folder:

```python
from dvf.plugins import Check, CheckConfig, Dimension, register_check


@register_check("acme.vat_number_valid")
class VatNumberValid(Check):
    """VAT numbers must be valid for their country."""

    dimension = Dimension.VALIDITY

    class Config(CheckConfig):
        column: str
        country_column: str | None = None
```

Or publish it as a package with an entry point in the `dvf.checks` group. See [docs/plugins.md](docs/plugins.md).

## Development

```bash
uv sync --all-groups
```

```bash
uv run nox
```

The default `nox` sessions run lint, type checks, and tests. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Related projects

- [synthgen](https://github.com/anandtopu/synthgen-synthic-data): synthetic data for Databricks pipelines
- [MetricMesh](https://github.com/anandtopu/metricmesh): time-series anomaly detection
