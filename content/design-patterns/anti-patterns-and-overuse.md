---
title: "Anti-Patterns and Pattern Overuse"
linkTitle: "Anti-patterns & overuse"
description: "The recurring solutions that look right and cost more than they save: god objects, singletons as global state, service locator, anemic models, speculative generality — plus the overuse tax of a pattern per class, and the Spring and architecture versions of the same mistakes."
weight: 6
difficulty: intermediate
status: complete
javaVersion: 21
tags: [design-patterns, anti-patterns, yagni, code-quality]
keywords: [design anti-patterns java, god object, singleton global state, service locator anti-pattern, anemic domain model, speculative generality, yagni, over-engineering patterns, interface per class impl, distributed monolith]
lastReviewed: 2026-11-29
prerequisites:
  - /design-patterns/what-are-design-patterns
related:
  - /design-patterns/solid-principles
  - /design-patterns/refactoring-toward-patterns
  - /microservices/fundamentals/service-boundaries
---

## Simple definition

An **anti-pattern** is a recurring solution that *looks* like good design, is reached for
repeatedly, and costs more than it saves. The qualifier matters: bad code is just bad code. An
anti-pattern is bad code with a plausible justification, which is why it survives review.

**Pattern overuse** is the second failure mode and the more common one among people who have just
learned the catalogue: every pattern is correctly implemented, and the system is still worse than
the version without them.

## The indirection budget

Every pattern buys a **variation point** and charges **navigation cost**. The charge is real and
measurable: how many files must a competent newcomer open to follow one request?

| Pattern | Buys | Becomes a tax when |
|---|---|---|
| Strategy | swap an algorithm at runtime | there is one implementation, and no second is planned |
| Factory | hide the concrete class | the concrete class is the only one and always will be |
| Decorator | compose optional behaviour | the chain is fixed at startup and never varies |
| Observer | decouple publisher from subscribers | there is exactly one subscriber and the call is synchronous anyway |
| Facade | simplify a subsystem | the "subsystem" is one class, so the facade is a redirect |
| Abstract Factory | swap whole families | there is one family, and the second is hypothetical |
| Mediator | stop n² wiring | there are three objects |
| Repository over an ORM | isolate persistence | it exposes `Criteria` or returns entities, so nothing is isolated |

> [!KEY] The question that settles most arguments
> "What is the **second** implementation, and when does it ship?" A concrete answer justifies the
> indirection. "We might need it" does not — that is speculative generality, and
> [refactoring toward the pattern](/design-patterns/refactoring-toward-patterns) later is cheaper
> than guessing now.

## Classic design anti-patterns

| Anti-pattern | What it looks like | Why it is reached for | Fix |
|---|---|---|---|
| **God object / blob** | one class with 3,000 lines and 40 dependencies | adding to an existing class is always the smallest diff | split by responsibility, then by use case |
| **Singleton as global state** | `Config.getInstance().setX(...)` | "there is only one" | inject it; one *instance* is a lifecycle decision, not a reason for a global |
| **Service locator** | `Locator.get(FooService.class)` inside the class | avoids touching constructors | constructor injection: dependencies become visible and testable |
| **Anemic domain model** | entities of getters and setters, all rules in `*Service` | mirrors the database | move invariants into the aggregate — see [DDD fundamentals](/domain-driven-design/fundamentals) |
| **Speculative generality** | abstract bases, hooks and config for cases that never came | "future-proofing" | delete the unused axis; YAGNI |
| **Primitive obsession** | `(String currency, long cents)` threaded through 20 signatures | records felt like ceremony | extract a value object (`Money`) |
| **Poltergeist** | classes that exist only to call the next class | a layer diagram was taken literally | inline them |
| **Golden hammer** | the last project's architecture, again | familiarity | decide from this system's constraints |
| **Lava flow** | dead code and config nobody dares delete | no owner, no tests | characterization tests, then delete |
| **Big ball of mud** | no boundary survives; everything imports everything | boundaries were never enforced | enforce them in the build (module checks, ArchUnit) |
| **Shotgun surgery by layer** | one field added ⇒ seven files edited | layering by technical kind, not by feature | organise by feature, layer inside it |

Two of these deserve nuance. An **anemic model is a legitimate choice** for a CRUD service with
no invariants — the anti-pattern is calling it domain-driven. And a **singleton instance** is
fine; the anti-pattern is the static accessor plus mutable state, which hides dependencies and
breaks test isolation. See [Singleton](/design-patterns/creational/singleton).

## Overuse in Spring applications

| Habit | Cost | Better |
|---|---|---|
| `interface FooService` + `FooServiceImpl`, always | one extra file per class and a false promise of substitutability | add the interface when a second implementation or a port boundary exists |
| `@Autowired` on fields | hidden dependencies, no immutability, needs a container to construct | constructor injection — see [dependency injection](/spring/core/dependency-injection) |
| `@Transactional` on controllers | a transaction open across HTTP serialization | annotate the application service |
| `@Component` on everything, including value objects | the container owns objects that should be `new`-ed | beans are for collaborators; data is data |
| A custom `BeanPostProcessor` for a one-off tweak | runs for every bean, breaks ordering, hard to debug | a `@Bean` method or an explicit decorator |
| Wrapping Spring Data in a hand-written repository layer | two layers, same methods, neither isolating anything | use the repository directly, or define a real port in the domain |
| Events for a call that must happen now | the "decoupling" is a hidden synchronous call with worse stack traces | call the method |
| Reflection or SpEL where a method would do | unreadable and unverifiable at compile time | plain code |

## Overuse at the architecture level

| Anti-pattern | Symptom | Reference |
|---|---|---|
| **Distributed monolith** | one feature, three coordinated releases | [service boundaries](/microservices/fundamentals/service-boundaries) |
| **Shared database between services** | a schema change needs a cross-team release train | one writer per table; others project or subscribe |
| **Microservices by default** | more deployments than developers | [microservices versus modular monolith](/microservices/fundamentals/microservices-vs-modular-monolith) |
| **God gateway** | business rules in the edge router | gateways route, authenticate, aggregate |
| **Event-driven everything** | debugging requires reconstructing a timeline from six logs | [sync versus async](/microservices/fundamentals/synchronous-versus-asynchronous-communication) |
| **Entity services** | `CustomerService` exposing CRUD per table | organise by capability |

The architecture versions are the expensive ones, because the unit of mistake is a deployment
topology rather than a class.

## Detecting overuse

```mermaid {title="Is this abstraction earning its keep?"}
flowchart TD
    A{"Name a second implementation<br/>that ships this quarter"} -->|"can't"| B{"Does it isolate an<br/>external system or framework?"}
    A -->|"yes"| KEEP["Keep the abstraction"]
    B -->|yes| KEEP
    B -->|no| C{"Does any test need<br/>to substitute it?"}
    C -->|yes| KEEP
    C -->|no| DROP["Inline it"]
```

Concrete signals, all cheap to check:

- **Find usages returns one.** One implementation, one caller, one test.
- **The class name ends in a pattern name** and the domain word is missing.
- **A one-line behaviour change touches five files**, none of which contain business rules.
- **The stack trace is twenty frames of your own indirection** before anything interesting.
- **Nobody can explain the variation point** without saying "in case".

## When "over-engineered" is the wrong critique

Abstractions that look like overhead and are not:

- a **port** at a system boundary, so the domain does not depend on a vendor SDK —
  [hexagonal architecture](/hexagonal-architecture/layered-vs-hexagonal);
- an interface at a **module** boundary, where the point is the restriction, not substitution;
- a seam that exists so an **untestable** dependency (clock, random, network) can be substituted;
- a pattern that encodes a **regulatory** or audit requirement, such as command objects that must
  be logged.

The distinction is who the abstraction serves. Serving a *known* constraint is engineering.
Serving an imagined future is speculation.

## Common mistakes

> [!MISTAKE] Treating the catalogue as a checklist
> A review comment of "this should be a Strategy" is incomplete until it names the variation and
> its second case.

> [!MISTAKE] Fixing an anti-pattern with a bigger pattern
> A god object split into a god object plus an abstract factory hierarchy is worse. Split by
> responsibility first; add patterns only where variation is real.

> [!MISTAKE] Keeping a dead abstraction out of politeness
> If the second implementation never arrived, delete the interface. Code is not owed tenure.

> [!MISTAKE] Calling every disagreement over-engineering
> Ports, module boundaries and test seams look identical to speculative generality from the
> outside. Ask what constraint it serves before removing it.

> [!MISTAKE] Measuring design quality by pattern count
> The useful measures are files touched per change, time to first green test and time for a
> newcomer to trace a request.

## Quick check

**What distinguishes an anti-pattern from plain bad code?**
It is recurring and has a plausible justification, which is why it passes review.

**What does every pattern cost?**
Navigation: more files, more indirection between a call and the code that does the work.

**The one question to ask before adding an abstraction?**
What is the second implementation, and when does it ship?

**Why is a static singleton accessor worse than a singleton bean?**
It hides the dependency, prevents substitution in tests and usually carries mutable global state.

**When is an anemic model acceptable?**
In a CRUD service with no invariants — as long as it is not described as domain-driven design.

**Name three abstractions that look like overhead but are not.**
A port at an external boundary, an interface enforcing a module boundary, and a seam for an
untestable dependency such as a clock.

## Summary

- Anti-patterns are plausible-looking recurring mistakes; overuse is the correct use of patterns
  in the wrong places.
- Every pattern buys variation and charges navigation — require a named second case.
- The Spring versions are interface-per-class, field injection and container-managed data; the
  architecture versions are distributed monoliths and shared databases.
- Detect overuse by counting implementations, callers and files touched per change.
- Ports, module boundaries and test seams are not over-engineering: they serve known constraints.

## Related topics

- [SOLID Principles Explained](/design-patterns/solid-principles)
- [Refactoring Toward Patterns: Worked Examples](/design-patterns/refactoring-toward-patterns)
- [Singleton Pattern](/design-patterns/creational/singleton)
- [Service Boundaries and Domain-Driven Decomposition](/microservices/fundamentals/service-boundaries)

## References

- William Brown, Raphael Malveau, Hays McCormick, Thomas Mowbray, *AntiPatterns*, 1998.
- Martin Fowler, [Anemic Domain Model](https://martinfowler.com/bliki/AnemicDomainModel.html) and [Yagni](https://martinfowler.com/bliki/Yagni.html).
- Martin Fowler, [Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html) — service locator versus injection.
- Brian Foote and Joseph Yoder, [Big Ball of Mud](http://www.laputan.org/mud/), 1997.
- Joshua Bloch, *Effective Java*, 3rd edition — items 1, 5 and 18 on factories, injection and inheritance.
