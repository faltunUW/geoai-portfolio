# GeoAI Portfolio

Twelve small projects, planned to build up from software foundations to a full GeoAI application. They are built one
at a time. Each one gets its own repository, with tests, documentation and a written record of the design decisions
behind it.

**Focus:** Geospatial Data Science and GeoAI, backed by data engineering.
**Home city for the data:** Seattle.
**So far:** 2 finished, 10 planned (updated 29 December 2026).

```
███░░░░░░░░░░░░░░░░░  16%   (2 of 12 projects done)
```

## Projects

| # | Project | Area | Status |
|---|---|---|---|
| 01 | [**pyography**](https://github.com/faltunUW/pyography): Python geospatial utility package | Software foundations · GIS | ✅ Done: [v0.1.0 on PyPI](https://pypi.org/project/pyography/) |
| 02 | [**seattle-permits-etl**](https://github.com/faltunUW/seattle-permits-etl): automated geospatial ETL pipeline | Data engineering · GIS | ✅ Done: [runs every week](https://github.com/faltunUW/seattle-permits-etl/actions/workflows/weekly.yml) |
| 03 | Urban Development Analytics Dashboard | SQL · Analytics · BI | Planned |
| 04 | Geospatial Hotspot Detection | Spatial statistics · ML | Planned |
| 05 | LiDAR-Based Terrain Analysis | 3D geospatial · Remote sensing | Planned |
| 06 | Satellite Image Classification Benchmark | Machine learning · Remote sensing | Planned |
| 07 | Traffic Vision: Finalize and Evaluate | Computer vision · Spatiotemporal analytics | Planned |
| 08 | Machine Learning Prediction API | ML engineering · Deployment | Planned |
| 09 | Route Optimization Engine | Operations research · Graph algorithms | Planned |
| 10 | Traffic Prediction and Optimization Prototype | Time series · Decision science | Planned |
| 11 | Environmental Research AI Assistant | LLM · NLP · RAG | Planned |
| 12 | Integrated GeoAI Analytics Application | Full-stack integration | Planned |

Later projects are planned to reuse earlier ones instead of copying their code. For example, Projects 4, 9 and 12 will
import `pyography`, and the Project 3 dashboard will read the permits table from Project 2.

## 01 · pyography ✅

A small Python package for coordinates, coordinate systems, true distances and GPS tracks. Install it with
`pip install pyography`.

- Six functions that wrap PyProj, Shapely and GeoPandas behind one consistent interface
- 123 tests, run automatically on every push with GitHub Actions
- Distances checked to 1 mm against 100 published reference lines
- An example on Seattle's 94 neighborhoods, with areas within 0.07% of the city's official values

**Links:** [code](https://github.com/faltunUW/pyography) ·
[documentation](https://faltunuw.github.io/pyography/) ·
[PyPI](https://pypi.org/project/pyography/) ·
[example notebook](https://github.com/faltunUW/pyography/blob/main/examples/seattle_demo.ipynb) ·
[tools and skills](https://github.com/faltunUW/pyography/blob/main/docs/SKILLS.md)

![Seattle neighborhoods in UTM zone 10N, with a walk from Broadway to Pike-Market](https://raw.githubusercontent.com/faltunUW/pyography/main/docs/images/seattle_map.png)

## 02 · seattle-permits-etl ✅

A data pipeline that turns Seattle's public building permits (195,088 on 29 December 2026) into clean, checked, map-ready
tables. It's scheduled to run every Monday on GitHub Actions, and keeps its files in a private AWS S3 bucket.

- One command does the whole job: download, clean, map, merge, check and report
- Merges each new download into one final table without creating duplicates, and keeps permits that the city removes
- Matches permits to Seattle's 94 neighborhoods (99% have a match) and flags problems instead of deleting rows
- Six SQL checks in DuckDB. Only a table that passes all of them is published
- Logs in to AWS without a stored password (OIDC), with access to one bucket only
- 121 tests, run automatically on Linux and Windows

**Links:** [code](https://github.com/faltunUW/seattle-permits-etl) ·
[flow chart](https://github.com/faltunUW/seattle-permits-etl/blob/main/docs/pipeline.md) ·
[data dictionary](https://github.com/faltunUW/seattle-permits-etl/blob/main/docs/DATA_DICTIONARY.md) ·
[design decisions](https://github.com/faltunUW/seattle-permits-etl/blob/main/docs/DECISIONS.md)

![Seattle building permits per square mile, by neighborhood](https://raw.githubusercontent.com/faltunUW/seattle-permits-etl/main/docs/images/permits_map.png)

## How each project is documented

Both repositories so far have the same structure, and later ones will follow it:

- `README.md`: what it does, how to run it and how far along it is
- `docs/PLAN.md`: scope, validation criteria and the definition of done
- `docs/DECISIONS.md`: each design choice, why it was made, and what was rejected
- `docs/JOURNAL.md`: the build log, step by step
- `docs/WALKTHROUGH.md`: how the code works, explained part by part
- `docs/TROUBLESHOOTING.md`: errors hit along the way, with causes and fixes

## How these were built

Developed with AI pair-programming (Claude Code); design decisions documented in each project's `docs/`.
