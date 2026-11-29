---
title: "Refactoring Toward Patterns: Worked Examples"
linkTitle: "Refactoring toward patterns"
description: "Patterns are destinations, not starting points. A smell-to-pattern map, two worked refactorings in small safe steps — a type switch into Strategy and telescoping constructors into Builder — the modern Java shortcuts that replace a pattern outright, and how to refactor a pattern back out."
weight: 5
difficulty: intermediate
status: complete
javaVersion: 21
tags: [design-patterns, refactoring, code-smells, yagni]
keywords: [refactoring to patterns, replace conditional with polymorphism, switch to strategy refactoring, telescoping constructor builder, characterization tests, code smell to pattern map, sealed interface instead of visitor, enum with abstract method strategy, remove a design pattern]
lastReviewed: 2026-11-29
prerequisites:
  - /design-patterns/what-are-design-patterns
related:
  - /design-patterns/behavioral/strategy
  - /design-patterns/creational/builder
  - /design-patterns/oo-design-principles
---

## Simple definition

A pattern is a **destination**. Refactoring is the **route**. You reach a pattern because the
code's current shape hurts in a specific, observable way — not because a design document said
"use Strategy here".

> [!KEY] The order that works
> Make it work. Make it right *when a second case arrives*. Patterns applied before the second
> case is real are speculation, and speculation that misses costs more than the duplication it
> was meant to prevent.

## The problem with pattern-first design

Applying a pattern up front commits you to a variation point. If the variation never happens, you
have bought indirection and paid in navigation: a one-line change now spans an interface, a
factory and three implementations. If the variation happens on a *different* axis, the pattern is
in the way and the real change has to work around it.

Refactoring toward patterns inverts the risk. You wait until the code tells you where it varies,
then move in small steps that keep the tests green the whole way.

```mermaid {title="Smell, refactoring, pattern"}
flowchart LR
    S["Smell<br/>observable pain"] --> R["Refactoring<br/>mechanical, test-green steps"] --> P["Pattern<br/>the resulting shape"]
    P -. "pain gone?" .-> S
```

## Smell to pattern map

| Smell you can observe | Refactoring | Destination |
|---|---|---|
| `switch`/`if` chain on a type code, repeated in several places | replace conditional with polymorphism | [Strategy](/design-patterns/behavioral/strategy) or subclasses |
| The same `switch` drives *transitions*, not just behaviour | extract state classes | [State](/design-patterns/behavioral/state) |
| Several constructors, each adding a parameter | introduce builder | [Builder](/design-patterns/creational/builder) |
| `new` of a concrete class chosen by a condition | extract creation into a method/class | [Factory Method](/design-patterns/creational/factory-method) |
| Two or more related families chosen together | group the factories | [Abstract Factory](/design-patterns/creational/abstract-factory) |
| Two methods with the same skeleton and different middles | form template method | [Template Method](/design-patterns/behavioral/template-method) |
| Boolean parameters toggling optional behaviour | wrap instead of flag | [Decorator](/design-patterns/structural/decorator) |
| A caller orchestrates five low-level subsystem calls | introduce a coarse interface | [Facade](/design-patterns/structural/facade) |
| A long `if` deciding *who* handles a request | extract handlers with a successor | [Chain of Responsibility](/design-patterns/behavioral/chain-of-responsibility) |
| Operations over a tree live in `instanceof` chains | externalize the operation | [Visitor](/design-patterns/behavioral/visitor) |
| Uniform treatment of leaves and groups is faked with null checks | introduce composite | [Composite](/design-patterns/structural/composite) |
| Objects all know each other (n² wiring) | introduce a hub | [Mediator](/design-patterns/behavioral/mediator) |
| Class explosion from two independent dimensions | separate abstraction from implementation | [Bridge](/design-patterns/structural/bridge) |
| Expensive object created eagerly, or access needs guarding | introduce a stand-in | [Proxy](/design-patterns/structural/proxy) |
| Millions of near-identical objects | extract intrinsic state | [Flyweight](/design-patterns/structural/flyweight) |
| `null` checks everywhere for "nothing to do" | introduce a do-nothing implementation | Null Object (not GoF) |
| Primitive obsession: `String currency`, `long cents` passed together | extract value object | — (DDD, not GoF) |

Two rules make the map usable. **Rule of three**: duplicate once, notice; duplicate twice,
extract. And **choose the axis by what changed last**, not by what might change.

## Worked example 1: a type switch becomes a Strategy

The starting point — a `switch` that has grown a third case, and a sibling `switch` on the same
enum elsewhere in the file:

```java
BigDecimal fee(Payment payment) {
    switch (payment.method()) {
        case CARD:     return payment.amount().multiply(new BigDecimal("0.029")).add(new BigDecimal("0.30"));
        case TRANSFER: return new BigDecimal("0.25");
        case WALLET:   return payment.amount().multiply(new BigDecimal("0.015"));
        default:       throw new IllegalArgumentException(payment.method().toString());
    }
}
```

The pain is concrete: two `switch` statements must be edited together for every new method, the
`default` branch is a runtime failure rather than a compile error, and the fee rules cannot be
unit-tested without constructing a `Payment`.

**Step 1 — characterization tests.** Before changing anything, pin the current behaviour,
including the edge cases you are not sure are intentional:

```java
@ParameterizedTest
@CsvSource({"CARD, 100.00, 3.20", "TRANSFER, 100.00, 0.25", "WALLET, 100.00, 1.50"})
void feeMatchesLegacyBehaviour(PaymentMethod method, BigDecimal amount, BigDecimal expected) { … }
```

**Step 2 — extract each branch into its own method.** Mechanical, test-green, no design decision
yet: `cardFee(...)`, `transferFee(...)`, `walletFee(...)`.

**Step 3 — introduce the interface** the methods already share, and move each body into an
implementation:

```java
public interface FeePolicy {
    BigDecimal fee(Money amount);
    PaymentMethod appliesTo();
}

record CardFeePolicy()     implements FeePolicy { … }
record TransferFeePolicy() implements FeePolicy { … }
record WalletFeePolicy()   implements FeePolicy { … }
```

**Step 4 — replace the switch with a lookup**, built once from the implementations:

```java
public class FeeCalculator {
    private final Map<PaymentMethod, FeePolicy> policies;

    public FeeCalculator(List<FeePolicy> policies) {                   // Spring injects all of them
        this.policies = policies.stream()
                .collect(toMap(FeePolicy::appliesTo, identity()));
    }

    public BigDecimal fee(Payment payment) {
        FeePolicy policy = policies.get(payment.method());
        if (policy == null) throw new UnsupportedPaymentMethodException(payment.method());
        return policy.fee(payment.amount());
    }
}
```

**Step 5 — delete the old switch and run the characterization tests.** They should pass
unchanged; that is the whole point of writing them first.

What was bought: a new payment method is one new class and no edits to existing code
([open/closed](/design-patterns/solid-principles#o--openclosed-principle)), each rule is unit
testable in isolation, and the second `switch` can now be removed the same way. What was paid:
four files instead of one, and a lookup that fails at runtime if a policy is missing.

> [!TRADEOFF] When the switch should stay
> With two stable cases, no second `switch`, and no test pressure, the `switch` *is* the better
> code. In modern Java a `switch` over a **sealed** interface is even checked for exhaustiveness
> at compile time, which removes the `default`-branch objection entirely — see
> [modern Java features](/java/fundamentals/modern-java-features).

## Worked example 2: telescoping constructors become a Builder

```java
public Order(CustomerId customer) { this(customer, List.of(), null, false); }
public Order(CustomerId customer, List<Line> lines) { this(customer, lines, null, false); }
public Order(CustomerId customer, List<Line> lines, Coupon coupon) { this(customer, lines, coupon, false); }
public Order(CustomerId customer, List<Line> lines, Coupon coupon, boolean gift) { … }
```

The smell is not the number of constructors; it is that callers write
`new Order(id, lines, null, false)` and nobody can read what `false` means. Steps:

1. pin behaviour with tests over the existing constructors;
2. make the widest constructor the only real one and mark the others `@Deprecated`;
3. add a static `builder()` that sets defaults and calls that constructor;
4. migrate callers, one at a time, each a separate commit;
5. delete the deprecated constructors.

```java
Order order = Order.builder(customerId)
        .addLine(line)
        .coupon(coupon)
        .gift()                       // named, so the call site reads correctly
        .build();                     // validate invariants once, here
```

For four or fewer fields with no optional combinations, a `record` plus a `with…` method is
smaller than a builder and should be preferred — the destination pattern is sometimes "no
pattern".

## Modern Java replaces some destinations

| Classic pattern | Modern Java alternative | When the alternative wins |
|---|---|---|
| Strategy with stateless implementations | a functional interface and lambdas, or an `enum` with an abstract method | the set of strategies is closed and small |
| Visitor over a type hierarchy | `sealed` interface + exhaustive `switch` with record patterns | you own the hierarchy and want compile-time completeness |
| Builder | `record` + `with…` methods, or a compact canonical constructor | few fields, no staged construction |
| Singleton | a container-managed singleton bean, or an `enum` | you have a container, or need no lazy init |
| Iterator | `Iterable` plus `Stream` | traversal is read-only and linear |
| Command for simple deferral | `Runnable`/`Supplier` and a method reference | no undo, no logging, no serialization |

Reaching for the alternative is not "skipping the pattern": the *intent* is the same, and the
pattern vocabulary is still how you describe it in review.

## Refactoring a pattern back out

Patterns expire. A Strategy with one implementation left after a feature was deleted is pure
indirection; inline it. A Facade in front of a subsystem that is now one class is a redirect;
remove it. The same discipline applies in reverse — characterization tests, small steps, one
commit each — and the trigger is the same kind of observation: *the pattern's variation point has
had no new case in two years, and every change still touches every layer.*

## Common mistakes

> [!MISTAKE] Refactoring without tests
> Without characterization tests you are rewriting, not refactoring, and "it still compiles" is
> not evidence. Write the tests against current behaviour, bugs included, then change the shape.

> [!MISTAKE] Introducing an abstraction for one implementation
> `FeePolicy` with a single `CardFeePolicy` is a file you now have to open for every change.
> Wait for the second case.

> [!MISTAKE] Big-bang refactoring
> A branch that reshapes the design for three weeks cannot be reviewed and will not merge
> cleanly. Each step above is a separate commit that keeps the build green.

> [!MISTAKE] Naming classes after patterns
> `OrderStrategyFactoryImpl` says how the code is built, not what it does. Name it
> `FeePolicy`, `CardFeePolicy`.

> [!MISTAKE] Treating the map above as a lookup table
> A smell suggests a direction; it does not dictate the destination. Two services with the same
> smell can end in different patterns depending on which axis actually varies.

## Quick check

**Why prefer refactoring toward a pattern over designing it in up front?**
Because the variation point is known only after the second real case; applied early it is a guess
with a maintenance cost.

**What is a characterization test?**
A test that pins current behaviour — including quirks — so a refactoring can be verified to change
structure and not behaviour.

**Give the five steps from a type switch to a Strategy.**
Characterization tests; extract each branch to a method; introduce the interface and move bodies
into implementations; replace the switch with a map lookup; delete the switch.

**When should a `switch` stay a `switch`?**
When the cases are few and stable, it appears once, and — especially — when it is exhaustive over
a sealed type and checked by the compiler.

**Which modern Java feature most often replaces Visitor?**
A sealed interface with an exhaustive `switch` using record patterns.

**What is the signal to remove a pattern?**
Its variation point has stopped varying, and it now adds navigation cost without buying anything.

## Summary

- Patterns are destinations reached by refactoring, not starting points.
- Let the smell pick the direction, and the rule of three pick the moment.
- Characterization tests first; then small, green, individually committable steps.
- Modern Java supplies lighter alternatives to several classic destinations.
- Removing a pattern that no longer pays is the same discipline, run backwards.

## Related topics

- [What Are Design Patterns?](/design-patterns/what-are-design-patterns)
- [OO Design Principles Behind the Patterns](/design-patterns/oo-design-principles)
- [Strategy Pattern](/design-patterns/behavioral/strategy)
- [Builder Pattern](/design-patterns/creational/builder)

## References

- Joshua Kerievsky, *Refactoring to Patterns*, 2004.
- Martin Fowler, *Refactoring: Improving the Design of Existing Code*, 2nd edition, 2018 — the smell catalogue and the mechanics of each refactoring.
- Michael Feathers, *Working Effectively with Legacy Code*, 2004 — characterization tests and seams.
- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, 1994.
