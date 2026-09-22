# Data Platform Portfolio

A build log of end-to-end data engineering projects, each in a different business domain,
ordered by increasing architectural complexity. Built and maintained by
[**Federico Vita**](https://github.com/fedevita) — Data Engineer, 7+ years on enterprise
data systems.

> **Status:** work in progress. Two projects are built; the rest are the planned roadmap.
> Nothing below is listed as finished unless it links to a repository.

---

## Built

### Atlas — Logistics Intelligence Batch Pipeline
**Domain:** supply chain & logistics · **Architecture:** batch ETL, orchestrated

Consolidates shipment and delivery data to compute operational metrics — delivery lead
time, hub efficiency, SLA compliance. Dagster orchestration, containerised environment,
Superset dashboards, synthetic data generator, documented architecture.

`Python` · `Dagster` · `Docker` · `Superset` · `batch ETL` · `incremental processing` · `partitioned storage`

### Aurora — Lakehouse Platform for Order Lifecycle Analytics
**Domain:** e-commerce · **Architecture:** lakehouse (raw → curated → analytics)

Consolidates orders, payments, shipments and customers into a single analytical platform.
Spark pipeline, layered storage, containerised environment, synthetic data generator.

`Python` · `PySpark` · `lakehouse` · `Docker` · `layered architecture`

---

## Roadmap

Planned projects, not yet built — listed to show the intended progression, not as
completed work.

| Project | Domain | Architecture | Focus |
|---------|--------|--------------|-------|
| **Nova** | aviation | dimensional warehouse | star schema, fact/dimension modeling |
| **Sentinel** | connected vehicles | data quality platform | validation rules, data contracts, quarantine patterns |
| **Orion** | travel & booking | cloud analytics pipeline | storage/compute separation, modularisation |
| **Nebula** | aerospace | streaming pipeline | event-driven processing, stateful transformations |
| **Helios** | renewable energy | Kappa architecture | replayable event log, materialised views |
| **Aegis** | industrial systems | ML data pipeline | feature engineering, training/inference datasets |
| **Hermes** | enterprise AI | AI-native access layer | MCP server, structured dataset exposure to agents |

---

## Engineering principles

Reproducible pipelines · deterministic transformations · explicit data contracts and
validation · modular design · business-driven architecture.

**Core stack:** Python · SQL · PySpark · Parquet · DuckDB / PostgreSQL · Dagster · FastAPI · scikit-learn

---

See also: [**11 completed data engineering projects**](https://github.com/profession-ai-data-engineering-master)
— public, documented, MIT-licensed.
