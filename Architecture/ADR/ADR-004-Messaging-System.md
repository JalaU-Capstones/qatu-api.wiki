---
title: ADR-004-Messaging-System
---
# ADR-004: Messaging System

## Status
Proposed

## Date
2026-10-03

## Context
The Qatu Marketplace project requires a messaging system for asynchronous communication, notifications, and potentially event-driven integration between components. The project constraints allow a free choice of messaging system. The team considered RabbitMQ, Apache Kafka, and Redis Pub/Sub/Streams. No team member has prior production experience with these systems, except one member who has worked with Redis Pub/Sub and RabbitMQ. A spike (SP-04) was conducted to evaluate the options against criteria including use case fit, throughput, latency, durability, routing flexibility, operational complexity, and ecosystem maturity.

## Decision
TBD. Based on the spike findings, RabbitMQ is the preliminary recommendation, pending team confirmation.

## Consequences

### If RabbitMQ is chosen:
- Rich routing capabilities (topic, fanout, header exchanges) support flexible notification and event handling patterns.
- Native priority queues allow critical messages to be processed before lower-priority ones.
- Per-message persistence ensures messages are not lost on broker restart.
- Moderate throughput (~50,000 msg/s) is more than sufficient for the project's expected message volume.
- Moderate learning curve; the team must learn AMQP concepts (exchanges, queues, bindings) and the amqplib client library.
- Requires running a RabbitMQ broker instance, which adds operational overhead compared to Redis (if already using Redis).
- The team member with RabbitMQ experience can mentor others.
- The system is not designed for extreme-scale event streaming or replay, but this is not a project requirement.

### If Kafka is chosen:
- Extremely high throughput (1M+ msg/s) and strong durability with configurable retention.
- Strong per-partition ordering and replay capabilities.
- Multiple independent consumer groups can read the same event stream.
- Steep learning curve with complex cluster setup, ZooKeeper dependency, and partition management.
- Overkill for the project's expected message volume and use cases.
- Higher operational complexity than RabbitMQ for a small team.
- Better suited for large-scale event streaming and analytics pipelines, which are not current project requirements.

### If Redis Pub/Sub or Streams is chosen:
- Sub-millisecond latency and extremely simple setup if Redis is already in use.
- Very low learning curve with simple commands and rich client libraries.
- Redis Pub/Sub offers no message persistence; messages are lost if no subscriber is connected.
- Redis Streams provide configurable durability (AOF/RDB) but weaker than RabbitMQ or Kafka.
- Not recommended as a durable system of record for critical order processing and notifications.
- Could be considered for lightweight, ephemeral notifications if the team already operates Redis.

## Alternatives Considered
- Apache Kafka
- Redis Pub/Sub
- Redis Streams
- NATS (noted but not deeply evaluated)
- AWS SQS (not applicable due to infrastructure constraints)

## References
- Spike SP-04: Messaging System
- RabbitMQ official documentation: https://www.rabbitmq.com/docs
- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Redis Pub/Sub documentation: https://redis.io/docs/latest/develop/interact/pubsub/
- Redis Streams documentation: https://redis.io/docs/latest/develop/data-types/streams/
- Modern Data Tools: Kafka vs RabbitMQ vs Redis (2026)
- PkgPulse: amqplib vs KafkaJS vs Redis Streams (2026)
- Distributed System Docs: Broker Comparison