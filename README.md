<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">WisdomTree ETF Catalog & Holdings in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-etf-wisdomtree/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-etf-wisdomtree/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-etf-wisdomtree/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-etf-wisdomtree?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/etf-wisdomtree/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-etf-wisdomtree</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that exposes **WisdomTree** US ETF data as DuckDB tables — the
ETF catalog and a partitioned holdings table.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/etf-wisdomtree/">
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

ATTACH 'wisdomtree' AS wisdomtree (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-etf-wisdomtree'
);

-- The WisdomTree US ETF lineup
SELECT ticker, fund_name, asset_class
FROM wisdomtree.main.products
ORDER BY ticker
LIMIT 5;

-- The top holdings of the WisdomTree U.S. Quality Dividend Growth Fund
SELECT name, ticker, weight_percent
FROM wisdomtree.main.holdings
WHERE fund_ticker = 'DGRW'
ORDER BY weight_percent DESC
LIMIT 5;
```

## Documentation

- **[Orchard: WisdomTree ETF Catalog & Holdings](https://query.farm/products/orchard/connectors/etf-wisdomtree/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/etf-wisdomtree/#catalog): the full list of functions and tables with their arguments and columns.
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

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
