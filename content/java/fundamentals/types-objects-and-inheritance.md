---
title: "Types, Objects, Inheritance and Composition"
linkTitle: "Types & inheritance"
description: "Primitive versus reference types, autoboxing and the integer cache, pass-by-value semantics, field and constructor initialization order, encapsulation, dynamic dispatch, overriding versus overloading, abstract classes versus interfaces with default methods, and why composition usually beats inheritance."
weight: 3
difficulty: beginner
status: complete
javaVersion: 21
tags: [java, oop, inheritance, composition, polymorphism]
keywords: [primitive vs reference types java, autoboxing integer cache, java pass by value, initialization order java, overriding vs overloading, dynamic dispatch java, abstract class vs interface, default methods, composition over inheritance, liskov substitution principle]
lastReviewed: 2026-11-29
prerequisites:
  - /java/fundamentals/jvm-jre-and-jdk
related:
  - /java/fundamentals/modern-java-features
  - /design-patterns/solid-principles
  - /design-patterns/structural/decorator
---

## Simple definition

Java has two kinds of values — **primitives**, which *are* the data, and **references**,
which *point at* objects on the heap. Objects get their behaviour from a class, which may
inherit from one superclass and implement many interfaces. Which implementation actually
runs is decided **at runtime** by the object's class, not by the variable's declared type.

## Primitive and reference types

| | Primitives | References |
|---|---|---|
| Values | `byte` 8, `short` 16, `int` 32, `long` 64, `float` 32, `double` 64, `char` 16, `boolean` | pointer to a heap object, or `null` |
| Default | `0`, `0.0`, `'\u0000'`, `false` | `null` |
| Stored | inline in the frame or the enclosing object | the *reference* is inline; the object is on the heap |
| Equality | `==` compares the value | `==` compares identity; `equals` compares content |
| Generics | not allowed as type arguments before Valhalla | required (`List<Integer>`) |

**Autoboxing** converts between the two automatically, and it has a trap:

```java
Integer a = 127, b = 127;      // Integer.valueOf: cached range -128..127
Integer c = 128, d = 128;      // new objects
System.out.println(a == b);    // true  — same cached instance
System.out.println(c == d);    // false — different instances
System.out.println(c.equals(d)); // true
```

Compare boxed numbers with `equals`, or unbox deliberately (`c.intValue() == d.intValue()`).
Autoboxing in a hot loop also allocates: `long sum = 0;` costs nothing, `Long sum = 0L;`
allocates once per addition.

## Java is pass-by-value, always

The *value* of a reference variable is the reference. Passing it copies the reference, so
callee and caller share the object, but reassigning the parameter has no effect outside:

```java
void rename(Customer c) { c.setName("new");      }  // caller sees the change
void swap(Customer c)   { c = new Customer("x"); }  // caller sees nothing
```

"Pass by reference" would let `swap` change the caller's variable. Java has no such mode.

## Classes, constructors and initialization order

```java
public class Order {
    private static final Logger log = LoggerFactory.getLogger(Order.class); // 1. static, once
    private final List<Line> lines = new ArrayList<>();                     // 3. instance init
    private final OrderId id;

    public Order(OrderId id) {
        // implicit super(); runs first (2.)
        this.id = Objects.requireNonNull(id);                               // 4. constructor body
    }
}
```

Order of events on `new Order(...)`:

1. the class is initialized once — static fields and `static { }` blocks, top to bottom;
2. `super(...)` runs, completely, before any of this class's instance state is set;
3. instance field initializers and instance `{ }` blocks run, top to bottom;
4. the constructor body runs.

Two rules follow. `final` fields must be assigned exactly once, by the time the constructor
finishes. And a constructor must never call an overridable method: the subclass override runs
while the subclass's own fields are still `null`.

> [!VERSION] Flexible constructor bodies (Java 25)
> Statements that do not touch `this` may now appear **before** `super(...)`, so arguments can
> be validated without a static helper. The ordering rules above are otherwise unchanged.

## Encapsulation

Keep fields `private` and expose behaviour, not state. Accessors are not the goal — a class
whose entire public surface is getters and setters has no invariants and no reason to be a
class. Prefer:

- `private final` fields plus constructor validation, so an instance is never invalid;
- methods named for the domain operation (`order.cancel(reason)`, not `order.setStatus(...)`);
- `record` for data that genuinely *is* just data — see [modern Java features](/java/fundamentals/modern-java-features);
- defensive copies of mutable components in and out (`List.copyOf(lines)`).

`protected` fields are not encapsulation: they are public to everyone willing to subclass.

## Polymorphism: overriding versus overloading

```java
class Payment      { String describe() { return "payment"; } }
class CardPayment extends Payment {
    @Override String describe() { return "card"; }     // overriding: runtime, by object class
}

void log(Object o)  { }
void log(String s)  { }                                 // overloading: compile time, by static type
```

| | Overriding | Overloading |
|---|---|---|
| Resolved | at runtime, by the object's class | at compile time, by the declared argument types |
| Signature | identical (covariant return allowed) | must differ in parameter types |
| Applies to | instance methods | any methods, including constructors |

`static`, `private` and `final` methods are not overridden — a `static` method with the same
signature in a subclass **hides** it, and which one runs depends on the static type. Fields are
never polymorphic: they are hidden, not overridden. Always write `@Override`; it turns a
mistyped signature into a compile error instead of a silent new method.

Dynamic dispatch is implemented with a per-class method table, so a virtual call is an indirect
jump. When a call site only ever sees one receiver type, C2 inlines it and the cost disappears —
see [JVM, JRE and JDK](/java/fundamentals/jvm-jre-and-jdk#interpreter-jit-and-ahead-of-time-work).

## Abstract classes versus interfaces

```mermaid {title="Choosing between an abstract class and an interface"}
flowchart TD
    Q1{"Need shared mutable<br/>state or a constructor?"} -->|yes| AC["Abstract class"]
    Q1 -->|no| Q2{"Will one type need<br/>several of these roles?"}
    Q2 -->|yes| I["Interface"]
    Q2 -->|no| Q3{"Is the shared part an<br/>algorithm skeleton?"}
    Q3 -->|yes| AC2["Abstract class<br/>Template Method"]
    Q3 -->|no| I2["Interface<br/>+ default methods"]
```

| | Abstract class | Interface |
|---|---|---|
| Instance state | yes | no (only `static final` constants) |
| Constructors | yes | no |
| How many per class | one | many |
| Method bodies | any | `default`, `static`, `private` |
| Access modifiers | all | members are implicitly `public` |

Since Java 8 an interface can carry `default` methods, which exist to **evolve** a published
interface without breaking implementors (`Collection.stream`, `Iterable.forEach`). They are not
a way to share state. If a class inherits the same default method from two interfaces, the
compiler forces a choice: override it and call `Interface.super.method()`.

Use an interface for the *role* a collaborator plays — that is what makes
[dependency injection](/spring/core/dependency-injection) and test doubles possible. Use an
abstract class when subclasses must share an algorithm skeleton, as in
[Template Method](/design-patterns/behavioral/template-method).

## Inheritance versus composition

Inheritance couples a subclass to its superclass's **implementation**, not just its contract.
The classic failure:

```java
class CountingList<E> extends ArrayList<E> {
    int added;
    @Override public boolean add(E e)                  { added++; return super.add(e); }
    @Override public boolean addAll(Collection<? extends E> c) { added += c.size(); return super.addAll(c); }
}
new CountingList<String>().addAll(List.of("a", "b")).added;   // 4, not 2
```

`AbstractCollection.addAll` calls `add` internally, so both overrides count. Nothing in the
`List` contract says whether it does; the subclass depends on a private detail that can change
in any release. This is the **fragile base class** problem.

Composition with delegation has no such coupling:

```java
final class CountingList<E> implements List<E> {
    private final List<E> delegate;
    private int added;
    @Override public boolean add(E e) { added++; return delegate.add(e); }
    // … delegate the rest
}
```

Extend only when the subtype genuinely **is** the supertype and honours its contract — the
[Liskov Substitution Principle](/design-patterns/solid-principles#l--liskov-substitution-principle).
Otherwise compose. Composition is the mechanism behind
[Decorator](/design-patterns/structural/decorator), [Strategy](/design-patterns/behavioral/strategy)
and [Adapter](/design-patterns/structural/adapter), and it is why a class you do not intend to be
extended should be `final` or `sealed`.

## Common mistakes

> [!MISTAKE] Overriding `equals` without `hashCode`
> The object then behaves correctly in a list and incorrectly in a `HashMap` or `HashSet`:
> equal keys land in different buckets. Override both, or use a `record`.

> [!MISTAKE] Calling an overridable method from a constructor
> The override runs before the subclass's fields are initialized, so it sees `null` and `0`.

> [!MISTAKE] Comparing boxed values with `==`
> It works up to 127 because of the `Integer` cache and silently stops working at 128.

> [!MISTAKE] Inheriting to reuse code
> If the subtype is not substitutable for the supertype, you have coupled two unrelated things.
> Delegate instead.

> [!MISTAKE] Treating `protected` as "safely shared"
> `protected` members are part of the public API for every future subclass, and they are
> effectively frozen once published.

## Quick check

**Is Java pass-by-value or pass-by-reference?**
Always pass-by-value; for objects the value copied is the reference, so mutations are visible
but reassignment is not.

**In what order does `new Subclass()` initialize state?**
Class initialization once, then `super(...)`, then instance field initializers and instance
blocks, then the constructor body.

**How do overriding and overloading differ?**
Overriding is resolved at runtime by the object's class; overloading is resolved at compile
time by the declared argument types.

**When does an abstract class beat an interface?**
When subclasses must share instance state, a constructor, or an algorithm skeleton.

**Why were `default` methods added to interfaces?**
To let a published interface gain methods without breaking existing implementations.

**What is the fragile base class problem?**
A subclass that overrides methods the superclass calls internally depends on unspecified
implementation detail, so a superclass change breaks it — `CountingList` double-counting is
the canonical example.

## Summary

- Primitives hold values, references hold addresses; `==` means different things for each.
- Initialization runs superclass first, then field initializers, then the constructor body.
- Overriding is dynamic, overloading is static, and fields are never polymorphic.
- Interfaces model roles and support many per class; abstract classes share state and skeletons.
- Prefer composition; inherit only when the subtype honours the supertype's contract.

## Related topics

- [Modern Java: Records, Sealed Classes and Pattern Matching](/java/fundamentals/modern-java-features)
- [SOLID Principles Explained](/design-patterns/solid-principles)
- [OO Design Principles Behind the Patterns](/design-patterns/oo-design-principles)

## References

- Joshua Bloch, *Effective Java*, 3rd edition — items 10–20 on `equals`, `hashCode`, inheritance and interfaces.
- Oracle, [The Java Language Specification, Java SE 21](https://docs.oracle.com/javase/specs/jls/se21/html/) — §8.1.1 (class modifiers), §8.4.8 (inheritance and overriding), §12.5 (instance creation).
- Oracle, [Default Methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html).
- OpenJDK, [JEP 513: Flexible Constructor Bodies](https://openjdk.org/jeps/513).
