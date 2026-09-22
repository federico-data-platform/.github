# Data Platform Portfolio

End-to-end data engineering projects, each in a different business domain, ordered by
increasing architectural complexity. Built by
[Federico Vita](https://github.com/fedevita), data engineer.

> This is an active line of work, not a finished catalogue. Two projects exist and are
> still being built. The rest is the intended progression. Repositories stay private until
> the projects are ready.

## In progress

### Atlas, logistics intelligence batch pipeline

Supply chain and logistics. Batch ETL, orchestrated.

Consolidates shipment and delivery data to compute operational metrics: delivery lead
time, hub efficiency, SLA compliance. Dagster orchestration over a raw, silver and gold
layering, with a quarantine path for rows that fail validation. Ships with a synthetic
data generator that deliberately injects broken data, a containerised local stack and
Superset dashboards.

`Python`, `Dagster`, `DuckDB`, `MinIO`, `Superset`, `Docker`

### Aurora, lakehouse for order lifecycle analytics

E-commerce. Lakehouse, bronze to silver to gold.

Consolidates orders, payments, shipments and customers into one analytical platform.
Spark pipeline with explicit validation rules per table and a quarantine path. The
synthetic data generator uses SDV to keep realistic distributions, with a customer pool
that grows deterministically over time.

`Python`, `PySpark`, `SDV`, `MinIO`, `Docker`

## Planned

Not built yet. Listed to show the intended progression, not as completed work.

| Project | Domain | Architecture | Focus |
|---------|--------|--------------|-------|
| **Nova** | aviation | dimensional warehouse | star schema, fact and dimension modeling |
| **Sentinel** | connected vehicles | data quality platform | validation rules, data contracts, quarantine patterns |
| **Orion** | travel and booking | cloud analytics pipeline | storage and compute separation, modularisation |
| **Nebula** | aerospace | streaming pipeline | event-driven processing, stateful transformations |
| **Helios** | renewable energy | Kappa architecture | replayable event log, materialised views |
| **Aegis** | industrial systems | ML data pipeline | feature engineering, training and inference datasets |
| **Hermes** | enterprise AI | AI-native access layer | MCP server, exposing structured datasets to agents |

## How these are built

Reproducible pipelines, deterministic transformations, explicit data contracts and
validation, modular design, architecture driven by the business case rather than by the
tooling.

Common stack: Python, SQL, PySpark, Parquet, DuckDB, PostgreSQL, Dagster, FastAPI,
scikit-learn.

## Elsewhere

[Eleven completed data engineering projects](https://github.com/profession-ai-data-engineering-master),
public, documented and MIT licensed.
