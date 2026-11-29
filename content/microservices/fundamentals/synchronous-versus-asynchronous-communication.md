---
title: "Synchronous versus Asynchronous Communication"
linkTitle: "Sync vs async"
description: "Why a chain of synchronous calls multiplies failure and adds latency, when request–response is still the right choice, how to make every remote call safe with timeouts, retries and circuit breakers, and how events, read models and async request–reply remove temporal coupling."
weight: 3
difficulty: intermediate
status: complete
tags: [microservices, communication, resilience, messaging, spring-cloud]
keywords: [synchronous vs asynchronous microservices, temporal coupling, availability multiplication, tail latency amplification, restclient timeout spring, async request reply, event driven read model, retry idempotency, spring cloud openfeign, webclient vs restclient]
lastReviewed: 2026-11-29
prerequisites:
  - /microservices/fundamentals/service-boundaries
related:
  - /microservices/reliability/circuit-breakers-and-resilience4j
  - /microservices/communication/event-driven-spring-cloud-stream
  - /comparisons/rest-graphql-grpc
---

## Simple definition

- **Synchronous**: the caller waits for the callee's answer. Both must be up **at the same
  moment** — that is *temporal coupling*.
- **Asynchronous**: the caller hands a message to a broker and continues. The callee processes
  it whenever it can, and the broker holds the message meanwhile.

The distinction is about *waiting*, not about threads. A reactive, non-blocking HTTP call is
still synchronous communication: the business operation cannot finish until the answer arrives.

## The problem: failure and latency compose

```mermaid {title="A synchronous chain versus an event-driven flow"}
sequenceDiagram
    autonumber
    participant U as Client
    participant O as Order
    participant I as Inventory
    participant P as Pricing
    U->>O: POST /orders
    O->>I: GET /stock  (blocks)
    I->>P: GET /price   (blocks)
    P-->>I: 200
    I-->>O: 200
    O-->>U: 201
    Note over U,P: availability = product of all four · latency = sum of all hops
```

```mermaid {title="The same flow with events"}
sequenceDiagram
    autonumber
    participant U as Client
    participant O as Order
    participant B as Broker
    participant I as Inventory
    U->>O: POST /orders
    O->>O: commit order + outbox row
    O-->>U: 201 Accepted
    O->>B: OrderPlaced
    B->>I: OrderPlaced
    I->>B: StockReserved
    Note over U,I: Order stays available when Inventory is down — the broker buffers
```

Two arithmetic facts drive most design decisions here:

- **Availability multiplies.** Five sequential dependencies at 99.9% each give 99.5% — about
  3.6 hours of downtime a month that no single service is responsible for.
- **Latency adds, and tails amplify.** If each hop has a p99 of 100 ms, the chain's p99 is far
  worse than 100 ms, because a slow hop anywhere is slow for the whole request. Fan-out makes
  it worse: with ten parallel calls, the chance that *at least one* is in its p99 is about 10%.

Asynchronous messaging does not make the work faster. It makes the *caller* independent of the
callee's current state, converts an outage into a backlog, and absorbs traffic spikes in the
broker instead of in thread pools.

## Choosing per interaction, not per architecture

| Choose synchronous when | Choose asynchronous when |
|---|---|
| The caller needs the answer to continue (authorize a payment, validate a token) | The caller only needs the fact recorded (order placed, email queued) |
| A human is waiting and the answer must be current | Work is slow: transcoding, reports, third-party calls |
| The call is a query with no side effects | One event has many interested consumers |
| Strong read-your-writes consistency is required | Traffic is spiky and the consumer should be shielded |
| The interaction is simple and failure handling is local | Producer and consumer release independently |

A useful rule: **commands that must be confirmed now are synchronous; facts that have already
happened are asynchronous.** "Reserve this seat, I am waiting" is a call. "OrderPlaced" is an
event.

## Making synchronous calls survivable

Every remote call needs four things. Missing any one of them turns a dependency's bad day into
your outage.

```yaml
# Spring Boot: one place for every HTTP client's timeouts
spring:
  http:
    client:
      connect-timeout: 500ms      # 1. always set BOTH timeouts
      read-timeout: 2s
```

```java
@Bean
RestClient inventoryClient(RestClient.Builder builder) {   // builder already carries the settings
    return builder.baseUrl("http://inventory").build();
}

@Retry(name = "inventory")                                 // 2. bounded retries, with jitter
@CircuitBreaker(name = "inventory", fallbackMethod = "assumeUnavailable")   // 3. stop calling a sick dependency
@Bulkhead(name = "inventory")                              // 4. cap concurrent calls
public StockLevel stock(Sku sku) {
    return client.get().uri("/stock/{s}", sku).retrieve().body(StockLevel.class);
}
```

- **Timeouts.** A client with no read timeout waits as long as the server is willing to hold the
  socket, and the thread is gone until then. Set the read timeout below the caller's own budget.
- **Retries.** Retry only idempotent operations, with exponential backoff **and jitter**, with a
  small cap, and never on a `4xx` other than `429`. A retry storm is self-inflicted load
  amplification. For non-idempotent work, send an
  [idempotency key](/microservices/reliability/idempotency).
- **Circuit breaker and bulkhead.** See
  [Circuit Breakers and Resilience4j](/microservices/reliability/circuit-breakers-and-resilience4j).
- **A budget.** Decide the end-to-end deadline at the edge, and give each hop less than what
  remains. Propagate it; a retry that outlives the client's own timeout is pure waste.

> [!MISTAKE] Retrying without a budget or a key
> Three retries at three levels of a call chain is 27 attempts. Retry at **one** level, and make
> the operation idempotent so a retried write cannot double-charge.

### The Spring toolbox for synchronous calls

| Tool | Use |
|---|---|
| `RestClient` | the default for new blocking code (Spring Framework 6.1+) |
| `WebClient` | reactive or streaming calls; also fine in blocking code via `block()` on the edge |
| `@HttpExchange` interface clients | declarative HTTP clients without an extra dependency |
| Spring Cloud OpenFeign | existing Feign code; in maintenance mode, prefer interface clients |
| gRPC | high-volume internal calls needing a schema and streaming — see [REST vs GraphQL vs gRPC vs Messaging](/comparisons/rest-graphql-grpc) |
| `RestTemplate` | maintenance only |

Client-side load balancing and service names (`http://inventory`) come from
[service discovery](/microservices/fundamentals/service-discovery); edge routing from the
[API gateway](/microservices/fundamentals/api-gateway).

## Removing the call instead of hardening it

The strongest fix for a chatty read path is to stop making the call:

- **Replicate the data you need.** Subscribe to the owner's events and keep a local read model
  with just the fields you use. The data is eventually consistent and always available —
  [CQRS and Event Sourcing](/microservices/data-consistency/cqrs-and-event-sourcing).
- **Publish reliably.** A state change and its event must commit together, which means a
  [transactional outbox](/microservices/data-consistency/transactional-outbox), not a
  `send()` after `commit()`.
- **Compose at the edge.** Let the gateway or a BFF fan out in parallel and assemble, so one
  slow dependency degrades one widget rather than the page.
- **Cache with an explicit staleness contract.** "Prices may be up to 60 seconds old" is a
  design decision; an accidental cache is not.

### Async request–reply

Sometimes a reply is needed but waiting is not. Send a command with a `correlationId` and a
`replyTo` destination, and have the consumer publish the result; the caller either polls a
status resource or is pushed to over SSE or WebSocket. The HTTP surface becomes
`202 Accepted` + `Location: /jobs/{id}`. This keeps the long operation off the request thread
without pretending it is a query.

> [!TRADEOFF] What asynchrony costs
> Eventual consistency in the UI, a broker to operate, correlation IDs to trace, duplicate
> deliveries to deduplicate, schema versioning for events
> ([encoding and schema evolution](/data-systems/encoding-and-schema-evolution)), and debugging
> that spans logs rather than one stack trace. Distributed tracing is not optional —
> see [Observability with Micrometer and OpenTelemetry](/microservices/operations/observability-micrometer-opentelemetry).

## Common mistakes

> [!MISTAKE] A synchronous chain inside a user request
> Each added hop lowers availability and raises the tail. Keep the request path one or two hops
> deep; move the rest behind events.

> [!MISTAKE] Using the broker as an RPC transport
> Send a message, block for a reply on a temporary queue, and you have all of messaging's
> complexity with all of RPC's coupling.

> [!MISTAKE] Events that are really commands
> `SendInvoiceEmail` published as an "event" means the publisher knows and controls the
> consumer. Name events in the past tense, about facts the publisher owns.

> [!MISTAKE] Fire-and-forget without an outbox
> If the broker send happens after the commit, a crash in between loses the event silently; if
> it happens before, a rollback publishes a lie.

> [!MISTAKE] No consumer idempotency
> At-least-once delivery is the norm. A consumer that is not idempotent will double-apply on
> redelivery.

## Quick check

**What does "temporal coupling" mean?**
Both parties must be available at the same moment for the interaction to succeed.

**Why does a chain of five 99.9% services not give 99.9%?**
Availability multiplies: 0.999⁵ ≈ 99.5%.

**Name the four things every synchronous remote call needs.**
A timeout, bounded retries with jitter on idempotent operations, a circuit breaker or bulkhead,
and an end-to-end deadline budget.

**When is asynchronous messaging the wrong choice?**
When the caller cannot continue without the answer and a human is waiting for a current result.

**How do you remove a read-path call entirely?**
Subscribe to the owner's events and maintain a local read model, published via a transactional
outbox.

**What does async request–reply look like over HTTP?**
`202 Accepted` with a `Location` for a status resource, correlation by id, and the result pushed
or polled later.

## Summary

- Synchronous calls couple availability and add latency; asynchronous messaging converts
  outages into backlogs.
- Confirmed commands are synchronous; facts that happened are events.
- Every remote call needs a timeout, bounded jittered retries, a breaker and a deadline budget.
- Replace chatty reads with event-fed read models published through an outbox.
- Asynchrony's price is eventual consistency, deduplication, schema versioning and tracing.

## Related topics

- [Circuit Breakers and Resilience4j](/microservices/reliability/circuit-breakers-and-resilience4j)
- [Idempotency: Safe Retries](/microservices/reliability/idempotency)
- [Event-Driven Microservices with Spring Cloud Stream](/microservices/communication/event-driven-spring-cloud-stream)
- [Transactional Outbox and Idempotent Inbox](/microservices/data-consistency/transactional-outbox)

## References

- Sam Newman, *Building Microservices*, 2nd edition, 2021 — chapter 4 on communication styles.
- Chris Richardson, [Microservice patterns: communication style](https://microservices.io/patterns/communication-style/messaging.html).
- Jeffrey Dean and Luiz André Barroso, [The Tail at Scale](https://research.google/pubs/pub40801/), CACM 2013.
- Microsoft, [Asynchronous Request-Reply pattern](https://learn.microsoft.com/azure/architecture/patterns/async-request-reply).
- Spring Framework reference, [REST clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html).
