---
title: "Kafka Fundamentals for Spring Services"
linkTitle: "Kafka fundamentals"
description: "The log, partitions and offsets; replication, ISR and acks; consumer groups, rebalancing and commit semantics; ordering and keys; retention and compaction; exactly-once with transactions — and how each one is configured in Spring for Apache Kafka."
weight: 2
difficulty: intermediate
status: complete
tags: [microservices, kafka, messaging, spring-kafka, event-driven]
keywords: [kafka partitions offsets, consumer group rebalance, acks all min insync replicas, idempotent producer, exactly once kafka transactions, read_committed isolation level, log compaction, kafka consumer lag, spring kafkalistener, retryable topic dead letter, kraft no zookeeper]
lastReviewed: 2026-11-29
prerequisites:
  - /microservices/fundamentals/synchronous-versus-asynchronous-communication
related:
  - /microservices/communication/event-driven-spring-cloud-stream
  - /data-systems/stream-processing
  - /microservices/data-consistency/transactional-outbox
---

## Simple definition

Kafka is a **replicated, append-only log** that consumers read by position. It is not a queue
that deletes on consume: records stay for a configured retention, every consumer group tracks
its own **offset**, and replaying is normal operation rather than recovery.

```mermaid {title="Topic, partitions, offsets and consumer groups"}
flowchart LR
    P["Producer<br/>key = orderId"] -->|"hash(key) mod partitions"| T
    subgraph T["Topic: orders (3 partitions)"]
      direction TB
      P0["p0 ▸ 0 1 2 3 4"]
      P1["p1 ▸ 0 1 2"]
      P2["p2 ▸ 0 1 2 3"]
    end
    P0 --> C1["group: billing<br/>consumer A"]
    P1 --> C1
    P2 --> C2["group: billing<br/>consumer B"]
    P0 --> C3["group: analytics<br/>consumer C"]
    P1 --> C3
    P2 --> C3
```

Three facts the diagram encodes, and they explain most Kafka questions:

1. A **partition** is the unit of parallelism, ordering and storage. Records in a partition are
   ordered; records across partitions are not.
2. Within a group, each partition is assigned to **exactly one** consumer. More consumers than
   partitions means idle consumers; the partition count is the ceiling on a group's parallelism.
3. Different **groups** read the same records independently, each with its own offsets.

## Keys, ordering and partition count

The producer's partitioner hashes the record **key**; a null key spreads records across
partitions. So the key is a design decision, not a label:

- key = `orderId` → every event for one order lands in one partition and is processed in order;
- key = `customerId` → ordering per customer, hotspots if one customer dominates;
- key = `null` → maximum spread, no ordering guarantee at all.

Partition count can be increased but never decreased, and increasing it **breaks key-to-partition
stability**: existing keys rehash, so order across the change is not preserved. Pick a count
with headroom (a few times the expected consumer count) and remember that thousands of partitions
cost broker memory, open files and rebalance time.

## Durability: replication, ISR and acks

Each partition has a leader and followers. The **in-sync replica** set (ISR) is the replicas
caught up with the leader.

| `acks` | Leader waits for | Loses data when |
|---|---|---|
| `0` | nothing | anything at all |
| `1` | its own log write | the leader dies before a follower copies |
| `all` | all in-sync replicas | only if every ISR member is lost |

`acks=all` alone is not enough: with `min.insync.replicas=1` a single surviving replica satisfies
"all". The durable combination is **`replication.factor=3`, `min.insync.replicas=2`,
`acks=all`** — it tolerates one broker loss and refuses writes rather than losing them when two
are gone.

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true     # default since Kafka 3.0: no duplicates from producer retries
        max.in.flight.requests.per.connection: 5
        compression.type: zstd
        linger.ms: 10                # batch for throughput; costs up to 10 ms of latency
```

The **idempotent producer** gives each producer a PID and sequence numbers, so a retry after a
network failure does not append a duplicate. It is on by default and should stay on.

> [!VERSION] KRaft, not ZooKeeper
> Kafka 3.3 made KRaft (metadata stored in Kafka itself, managed by a controller quorum)
> production-ready, and **Kafka 4.0 removed ZooKeeper entirely**. New clusters are KRaft only;
> "Kafka needs ZooKeeper" is out of date. Kafka 4.0 also ships the next-generation consumer
> rebalance protocol (KIP-848), which moves assignment to the broker-side group coordinator and
> largely removes the stop-the-world rebalance.

## Consumers: groups, rebalancing and commits

A consumer polls, processes, and **commits an offset** saying "the group has handled up to here".
When membership changes — a new instance, a crash, or a consumer that missed its deadline — the
group **rebalances** and partitions are reassigned.

| Setting | Meaning | Typical failure if wrong |
|---|---|---|
| `max.poll.records` | records per `poll()` | too many ⇒ processing exceeds the deadline |
| `max.poll.interval.ms` | deadline to come back for the next poll | exceeded ⇒ the consumer is evicted mid-batch, and the batch is redelivered |
| `session.timeout.ms` / heartbeats | liveness | too tight ⇒ spurious rebalances |
| `auto.offset.reset` | where a new group starts: `latest` or `earliest` | `latest` silently skips the backlog |
| `partition.assignment.strategy` | `cooperative-sticky` reassigns incrementally | the default `range` assignor pauses the whole group on every change |
| `enable.auto.commit` | commits on a timer, independent of your success | **commits records you have not processed** |

Turn auto-commit off. In Spring that is the default for `@KafkaListener` containers, which commit
after the listener returns normally:

```java
@KafkaListener(topics = "orders", groupId = "billing", concurrency = "3")
public void onOrder(ConsumerRecord<String, OrderPlaced> record, Acknowledgment ack) {
    invoices.createIfAbsent(record.value());   // idempotent: redelivery is expected
    ack.acknowledge();                         // with AckMode.MANUAL_IMMEDIATE
}
```

`concurrency` creates that many consumer threads in the group — cap it at the partition count.

### Delivery semantics

| Semantics | How | Cost |
|---|---|---|
| **At most once** | commit before processing | lost records on a crash |
| **At least once** | commit after processing | duplicates on redelivery — the default, and the right default |
| **Effectively once** | at-least-once delivery + an **idempotent consumer** | a dedupe table or a natural upsert key |
| **Exactly once (within Kafka)** | transactional producer, `read_committed` consumers | 2PC-style coordination, higher latency, Kafka-to-Kafka only |

Kafka transactions cover "consume from Kafka, produce to Kafka, commit offsets" atomically —
which is what Kafka Streams uses. They do **not** make a database write and a Kafka send atomic:
for that you need a [transactional outbox](/microservices/data-consistency/transactional-outbox).
In practice, design the consumer to be idempotent and keep at-least-once; it is simpler and
faster than chasing exactly-once across systems. See
[Idempotency: Safe Retries](/microservices/reliability/idempotency).

```java
@Transactional("kafkaTransactionManager")      // Kafka-only transaction
public void forward(OrderPlaced in) {
    template.send("invoices", in.orderId(), toInvoice(in));
    template.send("audit", in.orderId(), toAudit(in));   // both or neither
}
```

### Error handling without blocking the partition

A failing record cannot simply be skipped — the partition's offset would advance past it — and it
cannot be retried forever, because the partition is blocked while you try. Spring's default
`DefaultErrorHandler` retries with backoff, then hands the record to a recoverer:

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template);       // orders → orders.DLT
    var handler = new DefaultErrorHandler(recoverer, new ExponentialBackOffWithMaxRetries(3));
    handler.addNotRetryableExceptions(ValidationException.class);      // bad data: straight to DLT
    return handler;
}
```

Use `@RetryableTopic` when retries must not block the partition at all: failures are republished
to `orders-retry-0`, `orders-retry-1`, … and finally `orders-dlt`, so the main partition keeps
moving. Classify errors first — transient (retry) versus poison (DLT immediately) — because
retrying a validation error three times just delays the inevitable.

## Retention and compaction

| `cleanup.policy` | Keeps | Use for |
|---|---|---|
| `delete` (default) | everything for `retention.ms` / `retention.bytes` | event streams, audit trails |
| `compact` | the latest record per key, forever; `null` value = tombstone | state topics, changelogs, CDC |
| `compact,delete` | latest per key, within retention | bounded changelogs |

Compaction is what makes a topic usable as a replayable source of current state — a new consumer
reads the whole topic and arrives at the present. It is also why a tombstone (`null` value) is how
you express deletion.

## What to monitor

- **Consumer lag** per group and partition: the single best health signal. Alert on *trend*, not
  on an absolute number.
- **Rebalance rate**: frequent rebalances usually mean processing is exceeding
  `max.poll.interval.ms`.
- **Under-replicated and offline partitions**: durability is at risk right now.
- **DLT volume**: a rising dead-letter rate is a data-contract problem, not an infrastructure one.

Micrometer exposes the Kafka client metrics automatically in Spring Boot — see
[Observability with Micrometer and OpenTelemetry](/microservices/operations/observability-micrometer-opentelemetry).

## Common mistakes

> [!MISTAKE] Assuming global ordering
> Ordering exists **per partition only**. If a use case needs order, key by the entity whose
> order matters, and accept that this caps parallelism.

> [!MISTAKE] Leaving auto-commit on
> Offsets advance on a timer whether or not your code succeeded, which silently loses records.

> [!MISTAKE] Slow processing inside the poll loop
> Exceeding `max.poll.interval.ms` evicts the consumer, rebalances the group and redelivers the
> batch — repeatedly. Reduce `max.poll.records`, or hand the work to a bounded executor and
> commit only what completed.

> [!MISTAKE] `acks=all` with `min.insync.replicas=1`
> One replica satisfies "all". Set `min.insync.replicas=2` with `replication.factor=3`.

> [!MISTAKE] Publishing after the database commit
> A crash between the two loses the event. Use an outbox.

> [!MISTAKE] Treating a topic as a database
> You can replay a log; you cannot query it by arbitrary predicate. Build a read model.

> [!MISTAKE] Sharing one group id across different purposes
> Two unrelated consumers in the same group split the partitions and each see only part of the
> stream. One group per logical consumer.

## Quick check

**What is the unit of ordering and parallelism in Kafka?**
The partition. Order holds within a partition only, and one partition goes to one consumer per
group.

**Why is `acks=all` insufficient on its own?**
It means "all *in-sync* replicas"; with `min.insync.replicas=1` that can be a single replica.

**What does the idempotent producer prevent?**
Duplicate appends caused by the producer's own retries.

**Why is auto-commit dangerous?**
It commits offsets on a timer regardless of whether processing succeeded.

**What triggers a rebalance, and what is the usual avoidable cause?**
Group membership change; most often a consumer exceeding `max.poll.interval.ms` because a batch
took too long.

**Do Kafka transactions give exactly-once between a database and Kafka?**
No — only Kafka-to-Kafka. Combine at-least-once delivery with an idempotent consumer, and use an
outbox for the database side.

**What is log compaction for?**
Keeping the latest value per key indefinitely, so the topic is a replayable snapshot of current
state; `null` is a tombstone.

## Summary

- A topic is a partitioned log; partitions give ordering, parallelism and the consumer ceiling.
- Keys decide partition placement, and therefore ordering and hotspots.
- `replication.factor=3`, `min.insync.replicas=2`, `acks=all` plus the idempotent producer is the
  durable baseline.
- Commit after processing, keep batches inside the poll deadline, and classify errors into retry
  versus dead letter.
- Prefer at-least-once with idempotent consumers; reserve Kafka transactions for Kafka-to-Kafka
  flows.

## Related topics

- [Event-Driven Microservices with Spring Cloud Stream](/microservices/communication/event-driven-spring-cloud-stream)
- [Stream Processing](/data-systems/stream-processing)
- [Transactional Outbox and Idempotent Inbox](/microservices/data-consistency/transactional-outbox)
- [Synchronous versus Asynchronous Communication](/microservices/fundamentals/synchronous-versus-asynchronous-communication)

## References

- Apache Kafka, [Documentation: design and configuration](https://kafka.apache.org/documentation/).
- Apache Kafka, [Kafka 4.0 release notes](https://kafka.apache.org/blog) — ZooKeeper removal, KRaft-only clusters.
- Gwen Shapira, Todd Palino, Rajini Sivaram, Krit Petty, *Kafka: The Definitive Guide*, 2nd edition, 2021.
- Spring, [Spring for Apache Kafka reference](https://docs.spring.io/spring-kafka/reference/) — containers, ack modes, error handlers, `@RetryableTopic`, transactions.
- Martin Kleppmann, *Designing Data-Intensive Applications*, 2017 — chapter 11 on logs and stream processing.
