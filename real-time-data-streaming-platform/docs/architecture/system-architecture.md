# System Architecture

## 1. System Overview

An event-driven, distributed data pipeline designed for continuous ingestion, processing, and persistence of high-volume order events.

The system leverages Apache Kafka for event streaming and Apache Spark Structured Streaming for distributed stream processing, with PostgreSQL serving as the persistence layer.

The architecture aims to address scalability, fault tolerance, data consistency, and low-latency processing.

## 2. Architecture Design

### 2.1 Logical Architecture

The platform follows a distributed event-driven architecture in which events flow asynchronously between independent components.

```mermaid
flowchart LR
    A[Python Producer] -->|Order Events| B[Apache Kafka]
    B -->|Event Consumption| C[Spark Structured Streaming]
    C -->|Processed Records| D[(PostgreSQL)]

    E[Docker] -.-> A
    E -.-> B
    E -.-> C
    E -.-> D

### Understand the architecture

Three important concepts:

- **Decoupling:** Python doesn't need to communicate directly with Spark.
- **Asynchronous communication:** Kafka allows producers and consumers to operate independently.
- **Distributed processing:** Spark can distribute processing workloads across multiple executors.

<text color="success" weight="medium" size="sm">Your task</text>

Add Section 2 and its diagram to GitHub.

Once done, we'll examine the **event lifecycle and data flow** in detail.


## 3. Event Lifecycle and Data Flow

### 3.1 Event Production

The Python producer generates structured order events representing customer transactions. Events are serialized into JSON before publication.

### 3.2 Event Ingestion

Apache Kafka receives incoming events and publishes them to designated topics. Events are distributed across partitions to support parallel consumption and scalability.

### 3.3 Stream Processing

Spark Structured Streaming consumes events from Kafka and performs:

- Event deserialization.
- Schema validation.
- Data transformation.
- Data quality checks.
- Duplicate-event handling.

### 3.4 Data Persistence

Processed events are written to PostgreSQL, providing persistent storage for querying, analysis, and downstream applications.

### 3.5 End-to-End Data Flow

Python Producer → Kafka Topic → Spark Structured Streaming → PostgreSQL

