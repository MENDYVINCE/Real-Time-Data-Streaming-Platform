# Real-Time Data Streaming Platform

Distributed event-driven pipeline for real-time data ingestion, processing, and persistence.

## Architecture

**Python → Apache Kafka → Spark Structured Streaming → PostgreSQL**

## Tech Stack

Python · Apache Kafka · Apache Spark · PostgreSQL · Docker

## Key Engineering Areas

- Distributed event streaming and partitioning
- Stateful stream processing and event-time handling
- Data validation and schema enforcement
- Fault tolerance, checkpointing, and recovery
- Idempotent processing and data consistency
- Throughput, latency, and scalability benchmarking

## Project Structure

- `producer/` — Event generation
- `kafka/` — Streaming infrastructure
- `spark/` — Stream processing
- `database/` — Data persistence
- `docker/` — Infrastructure configuration
- `tests/` — Integration and reliability testing
- `docs/` — Architecture and technical documentation

## Status

**In development — Architecture and design phase.**
