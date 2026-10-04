---
title: ADR-004-Messaging-System
---
# ADR-004: Messaging System

## Status
**Accepted**

## Date
2026-10-03

## Context
The Qatu Marketplace requires an asynchronous messaging layer to decouple components, process orders in the background, distribute notifications, and enable future event-driven features. The team evaluated RabbitMQ, Apache Kafka, and Redis-based messaging. No member has deep production experience in these systems beyond one team member having used RabbitMQ and Redis Pub/Sub. The project has a short timeline and limited operational capacity.

## Decision
**Use RabbitMQ as the primary messaging and event bus.**

### Rationale
| Factor | Justification |
|---|---|
| Core fit | RabbitMQ is designed for work queues, task distribution, and service-to-service communication — exactly the marketplace's needs. |
| Durability | Messages are persisted to disk by default when marked persistent; critical order events and notifications are not lost on restart. |
| Routing flexibility | Topic, fanout, and header exchanges allow logical separation: order events, seller alerts, system notifications can follow different routes without coupling publishers and subscribers. |
| Priority support | RabbitMQ alone offers native message priority, ensuring high-priority events (payment confirmations, fraud alerts) are processed before marketing or maintenance messages. |
| Complexity balance | More capable than Redis for durability; far simpler to operate than Kafka. Built-in management UI provides visibility immediately. |
| Ecosystem | amqplib is the standard Node.js client, widely documented and used. Learning resources are abundant. |
| Team enablement | One member has working RabbitMQ experience and can guide implementation. |
| Scope appropriateness | Kafka's extreme throughput and replay capability are unnecessary for this project's scale and introduce operational risk. Redis lacks the persistence guarantees required for order processing. |

## Consequences

### Positive
- Reliable delivery ensures notifications and tasks are not lost
- Rich routing model supports clean architecture evolution
- Priority and delayed message plugins enable user experience improvements
- Management UI simplifies debugging and monitoring
- Standard AMQP protocol means future migration or integration is straightforward
- Open source, self-hostable, no vendor lock-in

### Tradeoffs and Mitigations
| Challenge | Mitigation |
|---|---|
| New concepts (exchanges, bindings, acknowledgments) to learn | Start with direct and topic exchanges; add patterns incrementally; follow official Node.js tutorials |
| Additional service to run | Containerize RabbitMQ with Docker Compose for development; use managed service (CloudAMQP, Render) in production |
| Single-node risk in development | Document cluster setup as a production readiness step; replication is built-in |
| Message ordering semantics differ from simple queues | Design consumers to be idempotent; include event IDs in payloads |

### Alternatives Rejected
| Alternative | Reason |
|---|---|
| Apache Kafka | Excessive throughput; steep learning curve; complex cluster operations; no priority queues; overkill for current requirements |
| Redis Pub/Sub | Ephemeral — messages vanish if no subscriber is listening; unacceptable for order processing and notifications |
| Redis Streams | Improved persistence but weaker guarantees than RabbitMQ; no routing exchanges; limited operational tooling; acceptable only for secondary real-time features |
| NATS, AWS SQS | Outside project constraints; no team familiarity; no managed deployment path confirmed |

## Implementation Notes
- Add RabbitMQ service to `docker-compose.yml` with management UI exposed on port 15672
- Use `amqplib` as the client library
- Establish standard patterns:
  - One topic exchange for domain events (`qatu.events`)
  - Dedicated queues per consumer service
  - Explicit acknowledgment (`ack()`) on success; negative acknowledgment (`nack()`) with requeue on transient error
  - Dead-letter queue for permanently failed messages
- Environment variables: `RABBITMQ_URL`, `RABBITMQ_EXCHANGE`, retry/backoff configuration
- Include connection error handling and reconnection logic
- Document exchange and queue naming conventions in the architecture guide

## Team
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## References
- Spike SP-04: Messaging System
- RabbitMQ Documentation https://www.rabbitmq.com/docs
- Apache Kafka Documentation https://kafka.apache.org/documentation/
- Redis Pub/Sub Documentation https://redis.io/docs/latest/develop/interact/pubsub/
- Redis Streams Documentation https://redis.io/docs/latest/develop/data-types/streams/