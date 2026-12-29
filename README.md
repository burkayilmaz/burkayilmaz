# Hi, I'm Burkay Yılmaz 👋

**Junior Software & Data Engineer** based in Ankara, Türkiye — I build Python backends, REST APIs and reliable batch/streaming data pipelines.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-burkayilmaz-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/burkayilmaz)
[![Email](https://img.shields.io/badge/Email-uysal.burkay@gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:uysal.burkay@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-burkayilmaz-181717?logo=github&logoColor=white)](https://github.com/burkayilmaz)

## About me

- **Junior Data Engineer** at MKB Techs (Aug 2026–present); previously **Junior Software Engineer** at MKB Techs (May–Jul 2026) and Junior Data Engineer at **Medoc Teknoloji**.
- 14+ years of F&B operations leadership — I bring real bar/restaurant domain context into the software and data products I build.
- I like software that is **idempotent, tested and observable**: clean API contracts, data-quality checks, dead-letter queues and CI on every push.

## Tech I work with

- **Languages:** `Python` · `SQL` · `JavaScript (Node.js)` · `C#`
- **Backend:** `Django` · `ASP.NET Core` · `REST APIs` · `microservices` · `event-driven architecture`
- **Data:** `PySpark` · `Apache Spark` · `Apache Airflow` · `dbt` · `Apache Kafka` · `DuckDB` · `PostgreSQL` · `Parquet` · `SQLite`
- **Cloud & tooling:** `Docker` · `GitHub Actions` · `pytest` · `Microsoft Azure` · `GCP / BigQuery` · `Databricks`

## Data engineering projects

### 1. [airflow-retail-pipeline](https://github.com/burkayilmaz/airflow-retail-pipeline)
**End-to-end retail ELT with Apache Airflow, dbt and DuckDB**

Public API → dated raw JSON snapshots → transactional DuckDB loader → dbt staging/marts → daily Airflow DAG.

- Idempotent per-date loads, atomic snapshot writes, retry/backoff extraction, payload validation with quarantine and SCD Type 2 price history via dbt snapshot
- 6 dbt marts with 49 dbt tests and 60 pytest tests; Airflow + PostgreSQL metadata DB via Docker Compose, Streamlit dashboard, Slack/email failure alerts, optional S3 + BigQuery/Snowflake profile; GitHub Actions CI

### 2. [pyspark-fnb-analytics](https://github.com/burkayilmaz/pyspark-fnb-analytics)
**PySpark medallion lakehouse for multi-venue F&B analytics**

CSV POS exports → bronze → silver (cleaned, deduplicated, quarantined, partitioned) → gold marts, with a deterministic 50k-order synthetic generator.

- Window-function analytics: menu engineering (Star / Plowhorse / Puzzle / Dog), customer RFM, hourly demand, 7-day rolling revenue; optional Delta Lake tables with MERGE refresh and time travel
- 23 pytest tests (17 core + 6 Delta Lake) including a full Spark integration test, Ruff and GitHub Actions CI

### 3. [kafka-fnb-streaming](https://github.com/burkayilmaz/kafka-fnb-streaming)
**Event-driven POS streaming with Kafka, DLQ and an idempotent PostgreSQL sink**

Kafka (KRaft) producer/consumer → validation → dead-letter queue with diagnostic headers → transactional PostgreSQL sink.

- At-least-once delivery + idempotent upserts (`event_id` / `order_id`) = effectively-once; manual offset commits after success
- Graceful shutdown, audit tables (`ops.event_log`, `ops.dead_letters`), Decimal money validation
- 47 unit tests + 2 real Kafka/PostgreSQL integration tests covering DLQ, replay CLI and full-replay idempotency; Docker Compose and CI

## Software & side projects

- [cost-web-scraper](https://github.com/burkayilmaz/cost-web-scraper) — **BarCost**: Node.js REST API + scraper that pulls alcohol prices from 3 Turkish supermarket chains and computes per-cl and cocktail costs (7 endpoints, 9 spirit categories, manual override fallback).
- [tavern-ledger](https://github.com/burkayilmaz/tavern-ledger) — **Tavern Ledger**: data-driven text RPG in Python — deterministic engine, two content packs, SQLite save slots with schema migrations, local leaderboard, Rich CLI and 99 tests.
- [youtube-automation](https://github.com/burkayilmaz/youtube-automation) — Python automation pipeline for short-form video: topic selection, script, TTS, images and FFmpeg rendering.
- **Centra** *(private)* — multi-tenant restaurant POS & inventory SaaS in C# / ASP.NET Core / PostgreSQL: row-level tenant isolation, append-only stock ledger, recipe costing, offline-first sync and WPF/Blazor clients.

## Currently

- Building production data pipelines at MKB Techs
- Deepening backend and data skills through hands-on public projects
- Open to **Junior Software Engineer / Backend (Python, Django, C#/.NET, Node.js)** and **Junior Data Engineer / Analytics Engineer** roles (remote, GMT+3 / Europe-friendly)
