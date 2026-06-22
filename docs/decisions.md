## 2026-06-22 - Kafka over Airbyte for ingestion

**Decision:** Use Kafka for data ingestion instead of Airbyte.
**Alternative considered:** Airbyte.
**Why:** Airbyte is faster to set up, but it abstracts away the
underlying mechanics of streaming and partitioning — the core concepts
this project is meant to demonstrate hands-on.

## 2026-06-22 - Airflow orchestrates Spark, Parquet and BigQuery only

**Decision:** Airflow coordinates the Spark job, the Parquet write, and
the BigQuery load — it does not manage Kafka.
**Alternative considered:** Have Airflow also control the Kafka
ingestion step.
**Why:** Kafka is an always-on streaming system that must keep
listening continuously. Airflow is a scheduler that runs tasks at
fixed intervals or triggers — putting Kafka under its control would
break Kafka's continuous, always-listening behavior.

## 2026-06-22 - Write to Parquet before loading into BigQuery

**Decision:** Spark writes processed data to partitioned Parquet files
before it gets loaded into BigQuery.
**Alternative considered:** Have Spark write directly into BigQuery,
skipping the intermediate storage step.
**Why:** Keeping a Parquet layer in between means the raw processed
data stays available on disk, independent of BigQuery. If a load to
BigQuery fails, or if data needs to be reprocessed later, it can be
re-read from Parquet without re-running Kafka and Spark from scratch.
