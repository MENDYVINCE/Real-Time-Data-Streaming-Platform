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
```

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

## 4. Event Schema and Serialization

### 4.1 Event Structure

Order events follow a predefined schema to ensure consistency across the data pipeline.

Each event contains:

| Field | Data Type | Description |
|---|---|---|
| `order_id` | Integer | Unique order identifier |
| `customer_id` | Integer | Customer identifier |
| `product_id` | Integer | Product identifier |
| `quantity` | Integer | Number of items ordered |
| `unit_price` | Decimal | Price per item |
| `status` | String | Current order status |
| `timestamp` | ISO 8601 String | Event creation timestamp in UTC |

### 4.2 JSON Serialization

The Python producer generates order events as Python dictionaries and serializes them into JSON before publishing them to Kafka.

JSON provides a standardized format for exchanging structured data between independent components.

### 4.3 Schema Validation

Incoming events must follow the expected schema.

Validation ensures that required fields are present and values conform to their expected data types before further processing.

## 5. Kafka Topic Design

### 5.1 Topic Structure

The platform uses an Apache Kafka topic named `orders` to organize incoming order events.

The Python producer publishes order events to this topic, while Spark Structured Streaming consumes them.

### 5.2 Partitions

The `orders` topic is divided into partitions to support parallel consumption and improve processing scalability.

Kafka preserves event ordering within individual partitions.

### 5.3 Offsets

Each event receives an offset representing its position within a partition.

Combined with appropriate checkpointing and recovery configurations, offsets help consumers resume processing after interruptions.

### 5.4 Consumer Groups

Consumer groups allow multiple consumers to process events from different partitions in parallel.

Within a consumer group, each partition is assigned to at most one consumer at a time.

Spark Structured Streaming manages Kafka consumption through its own integration and checkpointing mechanism; its execution should not be assumed to behave exactly like a conventional Kafka consumer group.

## 6. Spark Structured Streaming Design

### 6.1 Processing Engine

Apache Spark Structured Streaming serves as the stream-processing engine of the platform.

It consumes order events from the Kafka `orders` topic and performs distributed data processing.

### 6.2 Streaming DataFrames

The application uses Spark Structured Streaming DataFrames to represent continuously arriving order events.

The Kafka source is read using Spark's `readStream` interface.

### 6.3 Processing Model

The platform uses Spark Structured Streaming's micro-batch processing model.

Incoming events are collected into small batches and processed repeatedly as new data becomes available.

### 6.4 Data Transformations

The processing pipeline performs:

- JSON deserialization.
- Schema validation.
- Data type enforcement.
- Data transformation.
- Data quality checks.
- Duplicate-event handling.

### 6.5 Checkpointing and Recovery

Spark checkpointing maintains streaming progress and recovery information.

Checkpointing supports the restoration of streaming queries after failures.

### 6.6 Output Mode

The platform initially adopts the Append output mode to write newly processed order records to the downstream persistence layer.

The output mode will be validated against the streaming operations and sink requirements during implementation.

### 6.7 Distributed Execution

Spark uses a Driver to coordinate application execution and Executors to perform processing tasks.

A Cluster Manager allocates computing resources when a cluster deployment is used.
