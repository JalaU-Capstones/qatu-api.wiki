---
title: SP-04-Messaging-System
---
# Spike SP-04: Messaging System

## Objective
Determine which messaging system the Qatu Marketplace backend should use for asynchronous communication, notifications, and event-driven integration, based on project requirements, team skills, and operational constraints.

## Timebox
- Start: 2026-10-03 23:15
- End: 2026-10-03 23:22
- Duration: 7 minutes

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Context
The Qatu Marketplace requires a messaging backbone for:
- Order processing and status updates
- Email and in-app notifications
- Asynchronous task execution
- Event-driven communication between microservices or modules

The team has no production experience with the evaluated systems; one member (Alejandro) has worked with Redis Pub/Sub and RabbitMQ.

## Options Considered
1. RabbitMQ — Traditional message broker, AMQP protocol
2. Apache Kafka — Distributed event streaming platform
3. Redis Pub/Sub + Redis Streams — In-memory store with lightweight messaging
4. NATS and AWS SQS — Not deeply evaluated due to constraints

## Investigation and Findings

### Architecture Overview
| Aspect | RabbitMQ | Kafka | Redis |
|---|---|---|---|
| Core model | Exchanges, queues, bindings | Distributed commit log, topics, partitions | Pub/Sub channels + append-only streams |
| Delivery pattern | Push-based | Pull-based, consumer-managed offsets | Push (Pub/Sub) or pull (Streams) |
| Protocol | AMQP, MQTT, STOMP | Custom binary over TCP | RESP |
| Persistence | Per-message durable storage | Retention-based durable log | AOF/RDB; Pub/Sub is ephemeral, Streams is persistent |

### Performance and Durability
| Metric | RabbitMQ | Kafka | Redis |
|---|---|---|---|
| Throughput | ~50,000 messages/sec | 1,000,000+ messages/sec | ~115,000 messages/sec |
| Latency | 1–5 ms | 5–15 ms | <1 ms |
| Ordering guarantee | Per queue | Per partition | Per stream |
| Message durability | High — confirmed persists to disk | Very high — replicated, retained | Moderate — persisted but smaller safety margin |
| Replay capability | Limited — dead-letter, TTL | Full — rewind and reprocess from any offset | Partial — range reads, fixed retention |

### Feature Suitability
| Feature | RabbitMQ | Kafka | Redis |
|---|---|---|---|
| Priority queues | Native, first-class support | No | No |
| Scheduled/delayed messages | Plugin or native | No | No |
| Flexible routing | Topic, fanout, headers, direct exchanges | Key-based partitioning only | Channel names or pattern matching |
| Consumer groups | Supported | Native, designed for parallel consumption | Supported via Streams |
| Built-in management | Yes — web UI included | Requires third-party tools | Redis Insight |
| JavaScript client | amqplib (~1.5M weekly downloads) | KafkaJS (~1M weekly downloads) | ioredis (~2M weekly downloads) |

### Use Case Alignment
**RabbitMQ — Best fit for Qatu Marketplace**
- Designed for work queues, task distribution, and notification routing
- Priority support ensures payment confirmations and critical alerts take precedence
- Exchange types enable clean separation: one exchange for order events, another for user notifications
- Persistence guarantees critical messages survive restarts
- Throughput capacity (~50k msg/s) exceeds realistic marketplace volume
- Learning curve is moderate; concepts map naturally to known patterns

**Kafka — Overkill for current scope**
- Exceptional throughput and replay are valuable for analytics pipelines, not required here
- Cluster management, partition strategy, and offset handling add significant complexity
- No native priority or delay scheduling
- Operational footprint is larger; requires careful design for small team

**Redis — Fast but insufficient durability**
- Pub/Sub is ephemeral: messages vanish if no subscriber is connected
- Streams improve persistence but with weaker guarantees than RabbitMQ or Kafka
- Best for real-time presence or chat, not as the system of record for orders
- Viable only as a secondary layer, not the primary bus

## Recommendation
**Select RabbitMQ as the messaging system for Qatu Marketplace.**

Rationale:
- Matches the project's core needs: work queues, flexible notification routing, message durability
- Native priority and scheduled delivery support evolving marketplace requirements
- Balanced throughput with proven reliability for transactional messages
- Built-in management UI simplifies monitoring and debugging
- Mature Node.js ecosystem with amqplib
- Team member with experience can lead implementation
- Kafka's scale is unnecessary; Redis lacks durability for critical workflows

**Alternative paths:**
- If event sourcing or analytics pipelines are added later, revisit Kafka
- If Redis is already deployed for caching, use Streams for non-critical real-time features

## Decision
**Confirmed: RabbitMQ selected**
- Approved: 2026-10-03
- Implementation plan: Single-node broker for development; consider clustering for production
- Client library: amqplib
- Exchange pattern: Topic exchanges for notifications, work queues for tasks

## References
- ADR-004: Messaging System
- RabbitMQ Documentation https://www.rabbitmq.com/docs
- Apache Kafka Documentation https://kafka.apache.org/documentation/
- Redis Pub/Sub Documentation https://redis.io/docs/latest/develop/interact/pubsub/
- Redis Streams Documentation https://redis.io/docs/latest/develop/data-types/streams/
- Modern Data Tools: Kafka vs RabbitMQ vs Redis (2026)
- PkgPulse: amqplib vs KafkaJS vs Redis Streams (2026)