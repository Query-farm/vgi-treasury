<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-treasury</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-treasury/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-treasury/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-treasury/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-treasury?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/treasury/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-treasury</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Query public US Treasury Fiscal Data from DuckDB through a Python VGI worker.
Exact decimal amounts, source units and complete original records are retained.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/treasury/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'treasury' AS treasury (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-treasury@v0.2.0 vgi-treasury-worker'
);

-- Look up the Fiscal Data endpoint behind debt_to_penny in the worker's
-- curated dataset catalog (no network request)
SELECT dataset, endpoint
FROM treasury.main.datasets()
WHERE dataset = 'debt_to_penny';

-- Discover fiscal datasets
SELECT dataset, endpoint, amount_units
FROM treasury.main.datasets()
ORDER BY dataset;

-- Inspect endpoint fields
SELECT field_name, source_type, source_format
FROM treasury.main.fields('v2/accounting/od/debt_to_penny')
ORDER BY field_name;
```

## Documentation

- **[Orchard: vgi-treasury](https://query.farm/products/orchard/connectors/treasury/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/treasury/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

### Discover endpoints and field names

```sql
SELECT dataset, endpoint FROM treasury.main.datasets() ORDER BY dataset;
SELECT field_name, label, source_type FROM treasury.main.fields('v2/accounting/od/debt_to_penny') ORDER BY field_name;
```

`datasets()` lists this worker's curated typed endpoints. Find additional routes
in the [Fiscal Data directory](https://fiscaldata.treasury.gov/datasets/), then
pass their relative endpoint to `fields()` and `records()`. Use `field_name`, not
the display label, in `filters_json` and `sort_fields`; these are specific to the
selected endpoint. The default sort fields must exist there; choose alternatives
with a stable tie-breaker when they do not.
