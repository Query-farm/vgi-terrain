<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Terrain visibility and viewsheds</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-terrain/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-terrain/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-terrain/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-terrain?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/terrain/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-terrain</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A Python VGI worker for terrain line-of-sight analysis in SQL. `visibility` checks sightlines
between source and target points over a DEM, returning visibility, minimum clearance, the worst
obstruction and a 3D sightline, and `dem_cells` returns per-cell elevation, slope and aspect, so
a viewshed is an ordinary join against your own tables.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/terrain/">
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

ATTACH 'terrain' AS terrain (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-terrain@v0.3.0 vgi-terrain-worker'
);

-- Inspect the two tower heights
SELECT pair_id, source_height_m
FROM terrain.main.ridge_tower_pairs
ORDER BY pair_id;

-- A tall tower clears the ridge; a low tower is blocked
SELECT pair_id, visible, status
FROM terrain.main.visibility((SELECT * FROM terrain.main.ridge_tower_pairs))
ORDER BY pair_id;

-- Locate what blocks each blocked pair: snap the visibility obstruction
-- point to the nearest dem_cells cell centre (the 2 m tower's line passes
-- 28 m under the 30 m ridge crest cell 60)
SELECT v.pair_id, round(v.min_clearance_m, 2) AS min_clearance_m, c.cell_id,
  c.x, c.y, c.elevation_m
FROM terrain.main.visibility(
  (SELECT * FROM terrain.main.ridge_tower_pairs)
) AS v
CROSS JOIN terrain.main.dem_cells('demo://ridge.tif') AS c
WHERE v.status = 'blocked'
QUALIFY row_number() OVER (
  PARTITION BY v.pair_id ORDER BY (
    c.x - v.obstruction_x
  ) ^ 2 + (c.y - v.obstruction_y) ^ 2,
  c.cell_id
) = 1
ORDER BY v.pair_id;
```

## Documentation

- **[Orchard: Terrain visibility and viewsheds](https://query.farm/products/orchard/connectors/terrain/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/terrain/#catalog): the full list of functions and tables with their arguments and columns.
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
