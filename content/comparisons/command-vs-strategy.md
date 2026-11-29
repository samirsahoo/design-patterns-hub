---
title: "Command versus Strategy"
linkTitle: "Command vs Strategy"
description: "Two patterns with identical class diagrams and opposite intents: Strategy plugs in how one step is done, Command turns a whole request into a storable object you can queue, log, retry and undo. The deciding questions, with Java and Spring examples."
weight: 6
difficulty: intermediate
status: complete
javaVersion: 21
tags: [design-patterns, comparisons, command, strategy]
keywords: [command vs strategy pattern, difference between command and strategy, request as an object, undo pattern java, runnable command pattern, comparator strategy, cqrs command handler, functional interface pattern]
lastReviewed: 2026-11-29
prerequisites:
  - /design-patterns/behavioral/command
related:
  - /design-patterns/behavioral/strategy
  - /comparisons/strategy-state-template-method
  - /design-patterns/behavioral/chain-of-responsibility
---

## Simple definition

Both patterns are "an interface with one method and several implementations". The difference is
what the object *is*:

- **Strategy** — *how* to perform one step. The context owns a strategy and calls it immediately,
  passing the data each time. Swapping the strategy changes behaviour; nothing is stored.
- **Command** — *what* to do, including its arguments, packaged as an object. Because the request
  is an object, it can be put in a queue, written to a log, retried, scheduled, sent across the
  wire, or undone.

> [!KEY] The one-line test
> Does the object **carry its own arguments** and could it be executed later by someone who knows
> nothing about the caller? That is a Command. Does it receive arguments on every call from a
> context that invokes it right now? That is a Strategy.

## Side by side

```mermaid {title="Same shape, different role"}
classDiagram
    class PriceContext {
        -DiscountPolicy policy
        +total(Cart cart) Money
    }
    class DiscountPolicy {
        <<interface>>
        +apply(Money subtotal) Money
    }
    PriceContext --> DiscountPolicy : one slot, called now
    DiscountPolicy <|.. PercentageOff
    DiscountPolicy <|.. NoDiscount

    class CommandBus {
        -Queue~Command~ pending
        +submit(Command c)
        +undoLast()
    }
    class Command {
        <<interface>>
        +execute()
        +undo()
    }
    CommandBus --> Command : a queue, called later
    Command <|.. CancelOrder
    Command <|.. RefundPayment
```

| | Strategy | Command |
|---|---|---|
| Models | an algorithm or policy | a request or an action |
| Arguments | passed in at call time | captured inside the object |
| Lifetime | usually stateless and shared | one instance per invocation |
| Held as | one field on the context | a queue, list, history or log |
| Executed | immediately, by the context | later, by an invoker that knows only `execute()` |
| Typical extras | none | `undo()`, `canExecute()`, an id, a timestamp, serialization |
| Reason to exist | vary one step without touching the caller | decouple *who asks* from *who performs*, and make the request first-class |
| GoF intent | "Define a family of algorithms … make them interchangeable" | "Encapsulate a request as an object" |

## Strategy in practice

```java
public interface DiscountPolicy {
    Money apply(Money subtotal);                       // data arrives per call
}

record PercentageOff(BigDecimal rate) implements DiscountPolicy {
    public Money apply(Money subtotal) { return subtotal.minus(subtotal.times(rate)); }
}

final class PriceCalculator {
    private final DiscountPolicy policy;               // one slot, injected
    PriceCalculator(DiscountPolicy policy) { this.policy = policy; }

    Money total(Cart cart) { return policy.apply(cart.subtotal()); }   // called now
}
```

Spring is full of these: `PasswordEncoder`, `Comparator`, `MessageConverter`,
`SQLExceptionTranslator`, `RowMapper`, `TaskExecutor`, Resilience4j's backoff policies. Each is a
pluggable *how*, chosen by configuration, invoked immediately.

## Command in practice

```java
public interface Command {
    void execute();
    default void undo() { throw new UnsupportedOperationException(); }
}

final class CancelOrder implements Command {           // arguments captured at construction
    private final OrderId orderId;
    private final String reason;
    private final OrderService service;
    private OrderStatus previous;                      // memento for undo

    CancelOrder(OrderId orderId, String reason, OrderService service) { … }

    @Override public void execute() {
        previous = service.statusOf(orderId);
        service.cancel(orderId, reason);
    }
    @Override public void undo() { service.restore(orderId, previous); }
}

// The invoker knows nothing about cancelling orders:
history.push(command);
command.execute();
```

That last point is the payoff. A toolbar button, a scheduler, a retry loop and a message consumer
can all drive `Command` objects without knowing what any of them do. The same property gives you
an audit log for free — the command *is* the record of what was requested.

Java and Spring equivalents: `Runnable` and `Callable` submitted to an `ExecutorService`, a
Spring Batch `Tasklet`, a message payload plus its handler, and a CQRS **command** with its
handler — see [CQRS and Event Sourcing](/microservices/data-consistency/cqrs-and-event-sourcing).

## Deciding questions

1. **Is there an `undo`, a history, or a replay?** Only Command can answer yes.
2. **Does the object need to survive the call stack** — a queue, a database row, a Kafka record?
   Command.
3. **Does the context hold exactly one of them and call it on every operation?** Strategy.
4. **Would two instances of the same class with different constructor arguments be two different
   requests?** Command. **Two different algorithms?** Strategy.
5. **Who chooses the implementation?** Configuration or the context chooses a Strategy; the
   *caller* creates a Command.

## Lambdas blur the code, not the intent

```java
DiscountPolicy tenPercent = subtotal -> subtotal.times(new BigDecimal("0.9"));  // Strategy
Runnable cancelThisOrder  = () -> orderService.cancel(orderId, "customer");     // Command
```

Both are one-method lambdas. The first takes the data as a parameter; the second has the data
baked in and takes none. That difference *is* the pattern distinction, and it survives the
syntax: a `Runnable` captured with its arguments is a Command whether or not anyone named it one.

## They compose

- A Command's `execute()` may delegate to a Strategy for one step — "refund this payment
  (command) using the gateway's retry policy (strategy)".
- A [Chain of Responsibility](/design-patterns/behavioral/chain-of-responsibility) passes Commands
  along handlers.
- Command plus [Memento](/design-patterns/behavioral/memento) gives undo without exposing internal
  state.
- A queue of Commands processed by a worker pool is the Active Object / producer–consumer shape —
  see [Concurrency Design Patterns](/java/advanced/concurrency-design-patterns).

## Common mistakes

> [!MISTAKE] Adding `undo()` to a Strategy
> Undo implies a recorded request. If you need it, the object is a Command; give it the data and
> the history that undo requires.

> [!MISTAKE] A Command with no captured state
> `interface PricingCommand { Money run(Cart cart); }` is a Strategy with the wrong name. The
> argument list gives it away.

> [!MISTAKE] Capturing mutable objects in a queued Command
> The command executes later, by which time the captured entity has changed. Capture identifiers
> and immutable values, and re-read inside `execute()`.

> [!MISTAKE] Using Command to swap an algorithm
> A queue, an invoker and a history for something whose only requirement is "use a different
> calculation" is three abstractions too many.

> [!MISTAKE] Naming the interface after the pattern
> `DiscountStrategy`/`CancelOrderCommand` is tolerable; `StrategyImpl2` is not. Prefer the domain
> word — `DiscountPolicy`, `CancelOrder`.

## Quick check

**Both patterns have one method and many implementations. What differs?**
Intent: Strategy varies *how* a step is done and is called immediately with data; Command packages
*what* to do, with its arguments, for execution later.

**Which one can support undo, and why?**
Command — it owns the request and its parameters, so it can record and reverse the effect.

**Where does the data come from in each?**
Strategy receives it per call; a Command captures it at construction.

**How is a Strategy usually held, and how is a Command?**
A Strategy in a single field on its context; Commands in a queue, list or history.

**Is `Runnable` submitted to an executor a Strategy or a Command?**
A Command: the work and its arguments are captured, and the executor invokes it later knowing
nothing about it.

**Can one object be both?**
Not usefully. A Command may *use* a Strategy for one of its steps; mixing the roles in one type
means the name no longer predicts how it is held or invoked.

## Summary

- Identical class diagrams, opposite questions: Strategy answers "how", Command answers "what".
- Strategy is stateless, shared, one per context slot, called immediately with data.
- Command captures its arguments and can be queued, logged, scheduled, retried and undone.
- Lambdas hide the difference in syntax: look at whether the data is a parameter or captured.
- Compose them — a Command may delegate a step to a Strategy.

## Related topics

- [Command Pattern](/design-patterns/behavioral/command)
- [Strategy Pattern](/design-patterns/behavioral/strategy)
- [Strategy vs State vs Template Method](/comparisons/strategy-state-template-method)
- [Memento Pattern](/design-patterns/behavioral/memento)

## References

- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, 1994 — Command (p. 233) and Strategy (p. 315); see the "Related Patterns" notes in both.
- Eric Freeman and Elisabeth Robson, *Head First Design Patterns*, 2nd edition, 2021 — the remote-control Command example and the duck-behaviour Strategy example.
- Spring Framework API, [`PasswordEncoder`](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/crypto/password/PasswordEncoder.html) — a Strategy; [`Tasklet`](https://docs.spring.io/spring-batch/reference/) — a Command.
