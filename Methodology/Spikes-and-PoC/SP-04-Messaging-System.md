---
title: SP-04-Messaging-System
---
# Spike SP-04: Messaging System

## Objective
Determine which messaging system the Qatu Marketplace backend should use for asynchronous communication, notifications, and event-driven integration, based on the project requirements, team skills, and operational constraints.

## Timebox
Start: 23:20  
End: 23:22  
Duration: 2 Minutes

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. RabbitMQ (message broker, AMQP protocol)
2. Apache Kafka (distributed event streaming platform)
3. Redis Pub/Sub and Redis Streams (in-memory data store with messaging capabilities)
4. Other options (NATS, SQS) were noted but not deeply evaluated due to project constraints and team experience

## Investigation
The project requires a messaging system for notifications, asynchronous communication, and potentially event-driven integration between components. The team has no prior experience with RabbitMQ, Kafka, or Redis Pub/Sub, except one member (Alejandro) who has worked with Redis Pub/Sub and RabbitMQ.

The following criteria were used for comparison:

- Primary use case fit (task queues, event streaming, pub/sub, work queues)
- Throughput and latency characteristics
- Durability and message persistence guarantees
- Routing flexibility and message patterns supported
- Operational complexity and learning curve for the team
- Ecosystem maturity and client library support for JavaScript/TypeScript
- Cost and infrastructure requirements
- Alignment with the project's expected messaging workload

## Findings

### Architecture and Design Center

| Aspect | RabbitMQ | Kafka | Redis Pub/Sub & Streams |
|--------|----------|-------|-------------------------|
| Architecture | Traditional message broker with exchanges, queues, and bindings | Distributed commit log with brokers, partitions, and consumer groups | In-memory data store with pub/sub and stream data structures |
| Primary design | Complex routing and work queues | High-throughput event streaming and replay | Ultra-low latency in-memory messaging |
| Message model | Push-based, per-message acknowledgment | Pull-based, consumer-managed offsets | Push-based (Pub/Sub) or pull-based (Streams) |
| Protocol | AMQP, MQTT, STOMP | Custom binary protocol | Redis protocol (RESP) |

### Performance and Throughput

| Metric | RabbitMQ | Kafka | Redis |
|--------|----------|-------|-------|
| Throughput | ~50,000 msg/s (moderate) | 1M+ msg/s (extremely high) | 115,000+ msg/s (high) |
| Latency | ~1-5ms | ~5-15ms | ~1ms (Pub/Sub), ~1ms (Streams) |
| Durability | Per-message (persistent) | Strong (configurable retention) | Configurable (AOF/RDB), weakest durability |
| Ordering | Per-queue | Per-partition (strong) | Per-stream |

Sources: RabbitMQ achieves approximately 50,000 msg/s with 1-5ms latency. Kafka reaches 1M+ msg/s with 5-15ms latency and strong durability guarantees. Redis achieves 115,638 msg/s in benchmarks, with sub-millisecond latency but weaker durability guarantees. 

### Feature Comparison

| Feature | RabbitMQ | Kafka | Redis |
|---------|----------|-------|-------|
| Replay/retention | Limited (2) | Strong (5) | Moderate (3) |
| Native priority queues | Yes (unique feature) | No | No |
| Complex routing | Strong (topic, fanout, header exchanges) | Limited | Limited |
| Multiple independent consumer groups | Supported | Strongly supported | Supported (Streams) |
| Per-key ordering | Supported | Strongly supported | Supported |
| Operability for small team | Moderate (3) | Low (2) | High (5) |
| Native delay/scheduling | Yes | No | No |

Source: The broker comparison matrix scores RabbitMQ highest on native priority and delay/scheduling, Kafka highest on replay/retention and throughput, and Redis highest on operability for small teams. 

### Use Case Fit for Qatu Marketplace

**RabbitMQ:**
- Complex routing (topic/fanout/header exchanges)
- Per-message priority
- RPC-style request/reply
- Moderate throughput
- Battle-tested traditional broker
- Classic fit for task/work queues with rich routing
- Best for: Traditional message queuing, microservices communication, RPC patterns, and IoT messaging use cases

**Kafka:**
- High-throughput event streaming
- Replayability
- Multiple independent consumer groups
- Strict per-key ordering
- Log/CDC/analytics pipelines
- Overkill for a simple work queue; perfect when the queue is the data backbone
- Best for: High-throughput event streaming, real-time data pipelines, and log aggregation at enterprise scale

**Redis Pub/Sub & Streams:**
- You already run Redis
- Sub-millisecond latency
- Modest durability needs
- Simple consumer groups
- Low operational appetite
- Great for ephemeral or near-real-time work
- Risky as the durable system of record
- Best for: In-memory caching, real-time data structures, low-latency pub/sub, and lightweight message brokering

### Operational Complexity

| Factor | RabbitMQ | Kafka | Redis |
|--------|----------|-------|-------|
| Learning curve | Moderate | Steep (ZooKeeper dependency, partition management) | Low (simple commands, rich client libraries) |
| Infrastructure | Single broker or cluster | Multi-broker cluster with ZooKeeper/KRaft | Single instance or cluster |
| Management UI | Built-in management UI | Requires third-party tools | Redis Insight GUI |
| Client libraries for JS/TS | amqplib (~1.5M weekly downloads) | KafkaJS (~1M weekly downloads) | ioredis (~2M weekly downloads) |

Source: Kafka has a steeper learning curve with complex cluster setup, ZooKeeper dependency, and partition management. RabbitMQ is lightweight and user-friendly with built-in management UI. Redis is extremely easy to set up and use with simple commands and rich client libraries. [reference:9][reference:10]

## Recommendation
RabbitMQ is recommended as the messaging system for Qatu Marketplace. This recommendation is based on the following:

1. **Use case fit:** The Qatu Marketplace requires notifications, asynchronous communication, and potentially task queues (e.g., order processing, email notifications). RabbitMQ is designed for exactly these use cases with its rich routing capabilities and work queue support.

2. **Complex routing:** RabbitMQ supports topic, fanout, and header exchanges, which allows flexible message routing patterns that may be needed for different notification types and event handling.

3. **Native priority queues:** RabbitMQ is the only option among the three with native priority queue support, which is useful for prioritizing critical notifications (e.g., payment confirmations over marketing messages).

4. **Moderate throughput is sufficient:** The expected message volume for a marketplace capstone project is well within RabbitMQ's throughput capabilities (~50,000 msg/s). Kafka's 1M+ msg/s throughput is overkill and adds unnecessary complexity.

5. **Team learning curve:** While the team has no prior experience with RabbitMQ, it is the balanced middle option with a moderate learning curve. Kafka's steep learning curve and complex cluster setup present a higher risk for a short, intensive project. Redis Pub/Sub is simpler but lacks durability guarantees, which are important for order processing and notifications.

6. **Durability:** RabbitMQ provides per-message persistence, ensuring that messages are not lost if the broker restarts. This is important for order-related events. Redis Pub/Sub offers no persistence, and Redis Streams' durability is the weakest fit for critical tasks.

7. **Ecosystem:** The amqplib client library for Node.js is mature and widely used, with ~1.5M weekly downloads. The team member with RabbitMQ experience can mentor others.

**Alternative consideration:** If the team later decides to prioritize horizontal scalability and event replay for analytics, Kafka could be reconsidered. If the team already has Redis infrastructure and wants to minimize operational overhead for simple pub/sub, Redis Streams could be a lightweight alternative. However, for the current project scope and requirements, RabbitMQ is the stronger architectural fit.

This recommendation is preliminary and must be confirmed by the team during the spike session.

## Decision
TBD

## Date
2026-10-03

## References
- ADR-004: Messaging System
- RabbitMQ official documentation: https://www.rabbitmq.com/docs
- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Redis Pub/Sub documentation: https://redis.io/docs/latest/develop/interact/pubsub/
- Redis Streams documentation: https://redis.io/docs/latest/develop/data-types/streams/
- Modern Data Tools: Kafka vs RabbitMQ vs Redis (2026)
- PkgPulse: amqplib vs KafkaJS vs Redis Streams (2026)
- Distributed System Docs: Broker Comparison