---
title: "Service Boundaries and Domain-Driven Decomposition"
linkTitle: "Service boundaries"
description: "How to decide where one service ends and the next begins: bounded contexts and aggregates, the autonomy test, change coupling, data ownership and team topology — plus the boundary smells that produce a distributed monolith and how to fix them."
weight: 2
difficulty: intermediate
status: complete
tags: [microservices, ddd, boundaries, decomposition, architecture]
keywords: [microservice boundaries, how to split a monolith, bounded context vs microservice, distributed monolith, entity service anti-pattern, decompose by business capability, anticorruption layer, strangler fig, spring modulith, conway's law]
lastReviewed: 2026-11-29
prerequisites:
  - /microservices/fundamentals/microservices-vs-modular-monolith
related:
  - /domain-driven-design/strategic/bounded-context
  - /domain-driven-design/fundamentals
  - /microservices/data-consistency/saga-pattern
---

## Simple definition

A service boundary is where **three things coincide**:

1. a unit of **independent deployment** — it can ship without coordinating a release;
2. a unit of **data ownership** — it is the only writer of its tables;
3. a unit of **team ownership** — one team decides its backlog.

If a candidate boundary fails any of the three, it is a package, not a service.

## The problem

Splitting by the wrong seam produces a **distributed monolith**: all the operational cost of
microservices and none of the independence. The symptoms are specific and measurable — a
feature needs three repositories changed and released in order, a p99 that is the sum of five
hops, and an outage in any one service taking checkout down.

The decomposition question is therefore not "how small?" but "along which seam does change
*not* propagate?"

## Start from the domain, not the data model

A **bounded context** is a boundary within which one model and one vocabulary are consistent —
see [What Is a Bounded Context?](/domain-driven-design/strategic/bounded-context). It is the
best first approximation of a service boundary, because it is defined by *language*: if "order"
means something different to fulfilment than it does to billing, you have found a seam.

An **aggregate** is the next level down: the consistency boundary inside a context. One
aggregate is updated in one transaction. A service that owns whole aggregates can keep ACID
guarantees locally and only needs a [saga](/microservices/data-consistency/saga-pattern) for
cross-service work. A service that owns *half* an aggregate needs distributed locking, and that
is a design error rather than an infrastructure problem.

```mermaid {title="Context map for a retail order domain"}
flowchart TB
    subgraph S["Sales context"]
      CART["Cart"] --> ORD["Order aggregate<br/>owns: orders, order_lines"]
    end
    subgraph F["Fulfilment context"]
      SHIP["Shipment aggregate<br/>owns: shipments"]
    end
    subgraph B["Billing context"]
      INV["Invoice aggregate<br/>owns: invoices, payments"]
    end
    subgraph C["Catalogue context"]
      PROD["Product aggregate<br/>owns: products, prices"]
    end
    ORD -->|"OrderPlaced event"| SHIP
    ORD -->|"OrderPlaced event"| INV
    PROD -->|"published language:<br/>PriceChanged"| ORD
    SHIP -->|"ShipmentDispatched"| ORD
```

"Order" exists in three contexts and means three things: a basket with prices in sales, a pick
list in fulfilment, a set of billable lines in billing. Each context keeps its own model and
translates at the edge — the **anticorruption layer** — instead of sharing one `Order` class
across services.

## Four tests to apply to a candidate boundary

| Test | Question | Failing answer means |
|---|---|---|
| **Autonomy** | Can it serve its primary use case while every other service is down? | temporal coupling; the seam is in the request path |
| **Change coupling** | In the last six months, how often did a change touch this *and* its neighbour? | the seam cuts through one capability — merge them |
| **Data ownership** | Is it the only writer of its tables, and does it need no other service's tables? | a shared database; no independent schema evolution |
| **Transaction** | Does each use case commit inside one aggregate? | the seam splits an aggregate — move it |

Change coupling is the one people skip and the one with real data behind it. `git log` over the
monolith tells you which packages change together; those belong in one service. Decomposition
by guesswork does not survive the first quarter of feature work.

## Decomposition strategies

- **By business capability** — "payments", "pricing", "fulfilment". Stable, because capabilities
  outlive both org charts and technology.
- **By subdomain** — core, supporting, generic. Invest engineering in core subdomains; buy or
  use off-the-shelf services for generic ones (identity, notifications, invoicing).
- **By volatility or scaling profile** — extract the part that changes weekly from the part that
  changes yearly, or the part that needs 50 instances from the part that needs two.
- **Strangler fig, for an existing system** — put a facade in front of the monolith, route one
  capability at a time to a new service, and keep going until the old code is unreferenced.
  Extract the *read* path first: it is reversible.

> [!KEY] Conway's law is a design constraint, not a joke
> A system's structure follows its organisation's communication structure. Boundaries that cut
> across team lines require a meeting per change. Design the team topology and the service
> topology together, or the org chart will win.

## Boundary smells and their fixes

| Smell | What it looks like | Fix |
|---|---|---|
| **Entity service** | `CustomerService`, `OrderService` exposing CRUD per table | reorganise around use cases; an entity is not a capability |
| **Distributed monolith** | one feature, three coordinated releases | merge the services, or move the seam to where change stops |
| **Shared database** | two services writing the same table | one writer; others read a projection or subscribe to events |
| **Chatty read path** | five sync calls to render one page | a read model built from events, or a gateway composition |
| **Shared domain library** | `common-domain.jar` with entities in it | share only DTOs, contracts and infrastructure — never the domain model |
| **Nanoservices** | a deployment per endpoint | merge; the unit of independence is a capability |
| **God gateway** | the gateway holds business rules and orchestration | gateways route, authenticate and aggregate; logic belongs in a service |

## Start modular, extract later

The cheapest way to find boundaries is to build them **inside one deployable** first, where a
wrong seam is a refactor instead of a migration. A modular monolith with enforced module
boundaries gives you most of the design benefit and none of the distribution cost — see
[Microservices versus Modular Monolith](/microservices/fundamentals/microservices-vs-modular-monolith).

In Spring, that means one package per module with a deliberately small public surface,
module-to-module communication through published application events rather than direct calls, a
separate schema or at least a non-overlapping table set per module, and an automated test that
fails when a module reaches into another's internals. Spring Modulith makes this explicit
(`@ApplicationModule`, module verification tests, event publication registry); ArchUnit rules do
the same job for any layout.

Extract a module into a service when there is a *reason*: independent scaling, independent
release cadence, a separate team, a different compliance boundary, or a different runtime need.
"Microservices" is not a reason.

## Common mistakes

> [!MISTAKE] Splitting by technical layer
> A "repository service" behind an "API service" behind a "BFF" is three deployments that must
> change together for every field added.

> [!MISTAKE] Sizing services by lines of code
> The unit is a capability with an owner. A 40,000-line service with one team and one database is
> healthier than twelve 500-line services with none.

> [!MISTAKE] Sharing the domain model in a library
> Every consumer now recompiles and redeploys when the model changes — the coupling you were
> trying to remove, with a version number on it.

> [!MISTAKE] Starting with the data model
> Tables follow the model, not the other way round. Splitting an ER diagram yields entity
> services.

> [!MISTAKE] Treating one bounded context as one service, always
> A context may be one service or several (for scaling or team reasons). It should never be *part*
> of a service shared with another context.

## Quick check

**What three things must coincide at a service boundary?**
Independent deployment, data ownership and team ownership.

**Why is an aggregate relevant to service design?**
It is the local transaction boundary; a service that owns whole aggregates avoids distributed
transactions.

**What is the autonomy test?**
Whether the service can still serve its primary use case when every dependency is down.

**How do you measure change coupling?**
From version-control history: how often two components change in the same commit or release.

**Name three boundary smells.**
Entity services, a shared database, a shared domain library — also chatty read paths and
coordinated releases.

**What should be shared between services, and what never?**
Contracts, DTOs and infrastructure libraries may be shared; the domain model and the database
never.

## Summary

- Boundaries are about where change stops, not about size.
- Bounded contexts give the seam; aggregates give the transaction boundary inside it.
- Apply the autonomy, change-coupling, data-ownership and transaction tests before splitting.
- Decompose by capability or subdomain; migrate with a strangler fig.
- Build modules first, extract services when there is a concrete reason.

## Related topics

- [What Is a Bounded Context?](/domain-driven-design/strategic/bounded-context)
- [Domain-Driven Design Fundamentals](/domain-driven-design/fundamentals)
- [Microservices versus Modular Monolith](/microservices/fundamentals/microservices-vs-modular-monolith)
- [Saga Pattern: Choreography versus Orchestration](/microservices/data-consistency/saga-pattern)

## References

- Eric Evans, *Domain-Driven Design*, 2003 — bounded contexts, context maps, anticorruption layer.
- Sam Newman, *Monolith to Microservices*, 2019 — strangler fig, decomposition patterns, database splitting.
- Chris Richardson, [Microservice patterns: decomposition](https://microservices.io/patterns/decomposition/decompose-by-business-capability.html).
- Matthew Skelton and Manuel Pais, *Team Topologies*, 2019 — Conway's law applied deliberately.
- Spring, [Spring Modulith reference documentation](https://docs.spring.io/spring-modulith/reference/).
