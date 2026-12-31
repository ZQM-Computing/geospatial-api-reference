# geospatial-api-reference — OGC API – Features with FastAPI and PostGIS

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![GitHub](https://img.shields.io/github/stars/ZQM-Computing/geospatial-api-reference?style=social)

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

## Purpose and scope

A **FastAPI, PostgreSQL, and PostGIS reference implementation for OGC API – Features**. Explore REST endpoints for collections and GeoJSON features, bounding-box and datetime filters, pagination, and a synthetic sample backend. It is intended for developers learning or prototyping standards-based geospatial APIs; passing the documented tests does not by itself establish full OGC conformance, production readiness, or compatibility with every schema.

Backend developers and data engineers learning or prototyping standards-based geospatial APIs.

[![Validate](https://github.com/ZQM-Computing/geospatial-api-reference/actions/workflows/validate.yml/badge.svg)](https://github.com/ZQM-Computing/geospatial-api-reference/actions)

A reference implementation of **OGC API – Features** (the modern successor to WFS) built with **FastAPI** and **PostgreSQL/PostGIS**: serve vector geospatial data as **GeoJSON** over REST — collections, items, `bbox` and `datetime` filtering, and pagination — with the architecture decisions documented, not just the code.

It runs two ways:

- **Sample mode (zero infrastructure):** serves a bundled synthetic GeoJSON dataset from memory. The whole test suite runs in this mode.
- **PostGIS mode:** serves live tables from PostGIS, generating GeoJSON in SQL with `ST_AsGeoJSON` and `to_jsonb`. Switch with one environment variable.

## Status

**Status:** Active, public.

**What this repository is:** A reference implementation of OGC API – Features (the modern successor to WFS) built with FastAPI and PostgreSQL/PostGIS, serving GeoJSON over REST. It runs in a zero-infrastructure sample mode against a bundled synthetic dataset, or against live PostGIS tables.

**What it contributes:** Part of the ZQM Computing public geospatial portfolio. This repository is a reference implementation intended to demonstrate OGC API – Features concepts with sample and PostGIS-backed modes; evaluate its conformance and operational suitability against your own requirements before production use. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Validation scope:** The automated suite exercises the documented routes and filtering behavior against the sample backend. It does not, by itself, establish full OGC conformance, production readiness, deployment status, or behavior under every PostGIS schema and operational environment.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Python 3.11+ (the package metadata allows newer versions; the CI workflow currently tests Python 3.12).
- Install the declared runtime dependencies from `requirements.txt`; install `requirements-dev.txt` for pytest.
- Optional PostGIS mode: Docker Engine and the Compose plugin for the bundled local stack. The Compose database is a disposable loopback-only demo, not a shared or production configuration.

## Quickstart

```bash
git clone https://github.com/ZQM-Computing/geospatial-api-reference.git
cd geospatial-api-reference
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then:

```bash
curl http://localhost:8000/collections
curl "http://localhost:8000/collections/service-sites/items?bbox=-81.15,29.18,-80.95,29.35"
curl http://localhost:8000/collections/parcels/items/parcel-2
```

Interactive OpenAPI docs are at `http://localhost:8000/docs`.

### Full stack with Docker (API + PostGIS)

```bash
docker compose up --build
```

Compose starts PostGIS, loads `sql/schema.sql` (the same synthetic data as the sample file), and starts the API in PostGIS mode on <http://localhost:8000>.

## Examples / Patterns

### Usage

Start the API (see [Quick start](#quickstart)), then call the endpoints
listed under [Endpoints](#endpoints) with any HTTP client. The running
server also serves interactive OpenAPI documentation at `/docs`, which is
the fastest way to explore the available operations.

### Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /` | Landing page with links (OGC Core) |
| `GET /conformance` | Conformance classes this service declares |
| `GET /collections` | All collections with spatial extents |
| `GET /collections/{id}` | One collection's metadata |
| `GET /collections/{id}/items` | GeoJSON FeatureCollection — supports `bbox`, `datetime`, `limit`, `offset` |
| `GET /collections/{id}/items/{featureId}` | One feature as GeoJSON |
| `GET /healthz` | Liveness probe |

`datetime` accepts an instant (`2026-02-01T00:00:00Z`) or an interval (`2026-02-01T00:00:00Z/2026-02-28T23:59:59Z`, `../2026-02-01T00:00:00Z` for open ends), per the OGC standard.

### Architecture

```mermaid
flowchart LR
    A[Client<br/>browser, QGIS, Leaflet, curl] --> B[FastAPI app<br/>OGC routes + validation]
    B --> C{Repository<br/>interface}
    C --> D[Sample backend<br/>bundled GeoJSON]
    C --> E[PostGIS backend<br/>ST_AsGeoJSON + to_jsonb]
    E --> F[(PostgreSQL / PostGIS<br/>one table per collection)]
```

The key architectural separation: **the HTTP layer never touches SQL or files.** Both backends implement the same small repository contract (`list_collections`, `query_items`, `get_item`), so the sample mode runs without a database and the PostGIS-backed mode can be selected without changing the route layer. The PostGIS mode is a reference integration path, not a production deployment claim. In PostGIS mode, geometry is serialized in the database (`ST_AsGeoJSON`) and properties via `to_jsonb(row) - 'geom'` — add a column to a table and it appears in the API's properties automatically.

More on how the endpoints map to the standard — and what's deliberately out of scope (transactions, CQL2, tiles) — in [`docs/ogc-notes.md`](docs/ogc-notes.md).

### Configuration

Environment variables (prefix `GEOAPI_`):

| Variable | Default | Meaning |
| --- | --- | --- |
| `GEOAPI_DATA_BACKEND` | `sample` | `sample` or `postgis` |
| `GEOAPI_DATABASE_URL` | local demo URL | PostgreSQL connection string (PostGIS mode) |
| `GEOAPI_DEFAULT_LIMIT` | `50` | Default page size for items queries |
| `GEOAPI_MAX_LIMIT` | `500` | Hard ceiling on `limit` |

### Repository layout

```text
.
├── app/
│   ├── main.py         # FastAPI app: OGC routes
│   ├── config.py       # pydantic-settings configuration
│   └── repository.py   # sample + PostGIS backends behind one interface
├── data/               # bundled synthetic GeoJSON (sample mode)
├── sql/schema.sql      # PostGIS schema + the same sample data
├── tests/              # pytest suite (no database required)
├── docs/ogc-notes.md   # standard mapping + production checklist
├── Dockerfile
└── docker-compose.yml  # API + PostGIS full stack
```

## Validation

```bash
pip install -r requirements-dev.txt
pytest
```

The suite exercises the landing page, conformance, collections, bbox/datetime filtering, pagination, single-item retrieval, and error cases — all against the sample backend, so it runs in CI with no services.

### Documentation and validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

Collections declare OGC CRS84, with coordinates ordered longitude then latitude. The PostGIS schema uses geometry columns in SRID 4326. The API's `bbox` values and GeoJSON responses follow this geographic coordinate convention; do not interpret them as projected metres. Reproject data explicitly before distance, area, or engineering calculations that require a suitable projected CRS. See [OGC mapping notes](docs/ogc-notes.md) and [schema](sql/schema.sql).

## Data provenance and licensing

All bundled features are synthetic and located around Volusia County only for geographic realism; they do not represent real property, infrastructure, or people. The sample backend is an in-memory fixture, and the Compose database loads the same synthetic records. Do not replace fixtures with real or sensitive data without source-rights, privacy, and operational review. Repository code is MIT-licensed; third-party dependencies and any future input datasets retain their own terms.

All features are synthetic. Coordinates fall around Volusia County, Florida for realism; nothing here represents real property, infrastructure, or people.

## Performance and operational limits

The API caps page size at 500 by default configuration, with a default page size of 50. The sample backend is intended for small reference fixtures. The PostGIS backend is an architectural example, not a tuned production service: connection pooling, rate limiting, response caching/ETags, slow-query monitoring, and large-bbox controls are listed as production follow-up in [OGC notes](docs/ogc-notes.md). No throughput, availability, or scale guarantee is made.

## Security

This reference API does not currently implement authentication or authorization. It is intended for local learning and synthetic data, not direct public exposure. Review [Public API Security Boundaries](docs/SECURITY-BOUNDARIES.md) before deploying or connecting sensitive data.

The sample API is a local reference service and does not provide application authentication. The bundled Compose setup uses PostgreSQL trust authentication inside its disposable container and binds both database and API ports to loopback; never expose or reuse that configuration for shared or production data. Add authentication, authorization, rate limiting, TLS, secrets management, and appropriate data-access controls before serving non-public records. Do not commit credentials or sensitive utility/property data. Report vulnerabilities via [SECURITY.md](SECURITY.md), not a public issue.

## Relationships

- **Companion pattern repository:** [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) documents database-side indexing, joins, tiling, and data-quality patterns. It is not a required runtime dependency.
- **Standards documentation:** [docs/ogc-notes.md](docs/ogc-notes.md) maps the implemented endpoints to OGC API – Features and identifies excluded capabilities, including transactions, CQL2, and tiles.
- **Portfolio index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is a documentation index, not a deployment dependency.

### Companion repository

Database-side patterns — indexing, spatial joins, tiling with `ST_AsMVT`, data quality, partitioning — live in [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook). This repo is the serving layer on top of the same ideas.

### More from this series

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line examples for conversion, reprojection, clipping, and mosaicking
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for ZQM Computing geospatial cookbooks

## Maintenance

Maintained by ZQM Computing. The configured [Validate workflow](.github/workflows/validate.yml) is the source of truth for automated tests on a given commit. The tests primarily use the sample backend and do not establish full OGC conformance or validate every PostGIS schema or operational environment. Re-run the documented tests after changes to API routes, schemas, backends, or dependencies.

### Maintainer

Maintained by [ZQM Computing](https://github.com/ZQM-Computing). Built from production geospatial platform and REST API work by Alex Zelenski, GISP.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions should preserve the reference implementation boundary, synthetic fixtures, and documented exclusions; add tests for changed routes and filtering behavior.

## License

MIT — see [`LICENSE`](LICENSE).

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Geospatial engineering · Scientific computing · Reproducible patterns</em><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
