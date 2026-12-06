# cdc-modelling

This repository contains the scripts and configuration for streaming data from PostgreSQL to Databricks.

## Architecture Overview

| Layer | Technology |
|---|---|
| **Source** | PostgreSQL |
| **Ingestion** | Kafka JDBC Connector |
| **Processing & Destination** | Spark Structured Streaming on Databricks |

## Project Structure

```
├── /scripts   # Databricks Spark streaming scripts
└── /config    # Kafka JDBC connector configurations
```

## Setup & Prerequisites

1. **PostgreSQL** — Ensure logical replication is enabled if capturing change data.
2. **Kafka Connect** — Deploy the JDBC source connector configured for your PostgreSQL instance.
3. **Databricks** — Import the Spark streaming notebooks/scripts to consume from the Kafka topics.

## Usage

Run the Spark streaming job on Databricks to continuously ingest records from the Kafka topic into Delta tables. </supplemental_material/>
Keep in mind that I'm an assistant powered by AI and may make mistakes. Always verify important details.