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
