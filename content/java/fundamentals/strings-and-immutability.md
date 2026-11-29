---
title: "Strings and Immutability"
linkTitle: "Strings & immutability"
description: "Why String is immutable, compact strings and the byte[] backing array, the string constant pool and interning, how the compiler turns + into invokedynamic, StringBuilder in loops, text blocks, and how to design immutable classes with defensive copies."
weight: 5
difficulty: beginner
status: complete
javaVersion: 21
tags: [java, strings, immutability, performance]
keywords: [why is string immutable java, string constant pool, string intern, compact strings java 9, string concatenation invokedynamic, stringbuilder vs stringbuffer, text blocks java, immutable class design java, defensive copy, unmodifiable vs immutable collection]
lastReviewed: 2026-11-29
prerequisites:
  - /java/fundamentals/types-objects-and-inheritance
related:
  - /java/fundamentals/collections-framework
  - /java/fundamentals/modern-java-features
  - /java/advanced/java-memory-model
---

## Simple definition

A `String` is a **final class whose state never changes after construction**. Every method
that looks like mutation (`toUpperCase`, `trim`, `replace`, `concat`) returns a *new* string.
That single property is what makes strings safe to share between threads, safe as map keys
and cheap to cache.

## Why immutability was chosen

- **Sharing.** Literals can be pooled and reused because no holder can change them.
- **Thread safety for free.** No synchronization, no visibility problem — see the
  [Java Memory Model](/java/advanced/java-memory-model).
- **Safe hash keys.** `hashCode` is computed once and cached in a field; a mutable key would
  silently become unreachable in its own `HashMap`.
- **Security.** A file path or SQL fragment passed to a trusted method cannot be altered by
  another thread after the permission check and before the use.

The cost is allocation: every transformation produces garbage. That is the trade the platform
accepted, and it is why `StringBuilder` exists.

## What a String holds

```java
public final class String implements CharSequence, Comparable<String>, Serializable {
    private final byte[] value;   // since Java 9: bytes, not chars
    private final byte coder;     // LATIN1 or UTF16
    private int hash;             // cached, 0 means "not computed yet"
}
```

Before Java 9 the backing array was `char[]` — two bytes per character, whatever the content.
**Compact strings** (JEP 254) store Latin-1 text in one byte per character and switch to UTF-16
only when needed, typically cutting string footprint by a third to a half in real applications.

The cached `hash` has a corner case: the hash of `""` and of any string that genuinely hashes
to `0` is recomputed on every call, because `0` is the sentinel for "not yet computed".

> [!KEY] `length()` counts UTF-16 code units, not characters
> An emoji outside the Basic Multilingual Plane is one code point and **two** `char` values.
> Use `codePointCount`, `codePoints()` and `String.length()` deliberately when text can be
> non-Latin.

## The string constant pool and interning

String literals are stored in the constant pool of their class file and **interned** when the
class is initialized: all equal literals across the whole JVM resolve to one instance. The pool
itself lives in the heap (it moved out of PermGen in Java 7) and is implemented as a native
hash table whose size is set by `-XX:StringTableSize`.

```java
String a = "order";
String b = "order";
String c = new String("order");
String d = c.intern();
String e = "ord" + "er";          // folded by the compiler into the literal "order"

a == b;        // true  — same pooled instance
a == c;        // false — new String() always allocates
a == d;        // true  — intern() returns the pooled instance
a == e;        // true  — constant folding happens at compile time
a.equals(c);   // true  — content comparison, the only kind you should write
```

`intern()` is almost never the right tool: it costs a native hash-table lookup, and strings
that are never garbage are a leak with extra steps. If you need canonical instances of a
bounded set of values, use an `enum` or a `Map`.

## Concatenation: what the compiler emits

```java
String s = "order " + id + " total " + amount;        // one expression
```

Since Java 9 `javac` compiles this to a single `invokedynamic` call bootstrapped by
`StringConcatFactory`, which generates a method that sizes the result once and fills it. It is
faster than the old `StringBuilder` chain and needs no help from you.

A **loop** is different — the expression is re-evaluated every iteration, so each pass
allocates a whole new string:

```java
// O(n²) copying: avoid
String out = "";
for (Line line : lines) out += line.text() + "\n";

// O(n): one growable buffer
StringBuilder sb = new StringBuilder(lines.size() * 32);
for (Line line : lines) sb.append(line.text()).append('\n');
String out = sb.toString();

// Often clearer than either
String out = lines.stream().map(Line::text).collect(Collectors.joining("\n"));
```

| Builder | Synchronized | Use |
|---|---|---|
| `StringBuilder` | no | everything (a builder is almost always local to one thread) |
| `StringBuffer` | yes | legacy code only; the lock is pure overhead |

Other everyday tools: `String.join`, `String.format` / `"%s".formatted(...)`, `repeat`,
`strip` (Unicode-aware, unlike `trim`), `isBlank`, `lines()` and **text blocks**:

```java
String query = """
        select id, total
        from orders
        where status = ?
        """;                       // incidental indentation is stripped
```

## Designing immutable classes

```java
public final class Money {                        // 1. final: no subclass can add mutability
    private final BigDecimal amount;              // 2. all fields private final
    private final List<String> tags;

    public Money(BigDecimal amount, List<String> tags) {
        this.amount = Objects.requireNonNull(amount);
        this.tags = List.copyOf(tags);            // 3. copy mutable input
    }
    public List<String> tags() { return tags; }   // 4. return an immutable view or a copy
    public Money plus(BigDecimal more) {          // 5. "mutators" return new instances
        return new Money(amount.add(more), tags);
    }
}
```

The five rules: make the class `final` (or `sealed`), make every field `private final`, copy
mutable constructor arguments, never hand out a reference to internal mutable state, and return
new instances instead of mutating. A `record` gives you rules 1, 2 and 5 automatically — but
**not** 3 and 4, because records are only *shallowly* immutable.

> [!MISTAKE] "Unmodifiable" is not "immutable"
> `Collections.unmodifiableList(list)` is a **view**: changes to `list` show through it. Only
> `List.copyOf`, `List.of` and `Collectors.toUnmodifiableList` give you a snapshot that cannot
> change underneath you.

## Common mistakes

> [!MISTAKE] Building strings with `+=` in a loop
> Quadratic copying. Use `StringBuilder` or `Collectors.joining`.

> [!MISTAKE] Comparing strings with `==`
> It happens to work for literals and fails for anything read from a file, a request or a
> database. Use `equals`, or `equalsIgnoreCase` for case-insensitive comparison.

> [!MISTAKE] `s.toUpperCase()` with the default locale
> In a Turkish locale `"title".toUpperCase()` produces a dotted capital I and breaks protocol
> comparisons. Pass `Locale.ROOT` for machine-facing text.

> [!MISTAKE] Holding passwords in a `String`
> An immutable string cannot be cleared and may sit in the pool or a heap dump. Use `char[]`
> and zero it.

> [!MISTAKE] Returning the internal collection from an immutable object
> One `getLines().clear()` from a caller and the invariant is gone. Copy or wrap.

## Quick check

**Why is `String` immutable?**
To make pooling, caching of the hash, thread-safe sharing and use as a map key sound.

**What changed with compact strings?**
The backing array became `byte[]` plus a coder flag, so Latin-1 text uses one byte per
character instead of two.

**What does `intern()` do, and when should you use it?**
It returns the canonical pooled instance for equal content; almost never — prefer an enum or
an explicit map.

**How is `"a" + b + "c"` compiled today?**
To one `invokedynamic` call into `StringConcatFactory`, not to a `StringBuilder` chain.

**Which builder should you use, and why?**
`StringBuilder`; `StringBuffer`'s synchronization is wasted on a buffer local to one thread.

**Name three rules for an immutable class.**
Final class, private final fields, defensive copies of mutable input and output; mutators
return new instances.

## Summary

- `String` is final and immutable; every "mutation" allocates.
- Literals are interned once per JVM; `new String(...)` and runtime concatenation are not.
- One `+` expression is fine; `+` inside a loop is quadratic — use `StringBuilder` or `joining`.
- Compact strings cut footprint; `length()` still counts UTF-16 code units.
- Immutability needs `final`, private final fields and defensive copies — records give you only part of that.

## Related topics

- [The Java Collections Framework: Internal Architecture](/java/fundamentals/collections-framework)
- [Modern Java: Records, Sealed Classes and Pattern Matching](/java/fundamentals/modern-java-features)
- [The Java Memory Model and Happens-Before](/java/advanced/java-memory-model)

## References

- OpenJDK, [JEP 254: Compact Strings](https://openjdk.org/jeps/254) and [JEP 280: Indify String Concatenation](https://openjdk.org/jeps/280).
- Oracle, [`String` API documentation, Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html).
- Joshua Bloch, *Effective Java*, 3rd edition — item 17 (minimize mutability), item 63 (string concatenation).
- Oracle, [Text Blocks](https://docs.oracle.com/en/java/javase/21/text-blocks/index.html).
