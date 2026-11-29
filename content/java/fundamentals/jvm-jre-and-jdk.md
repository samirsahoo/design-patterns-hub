---
title: "JVM, JRE and JDK: Compilation, Bytecode and Class Loading"
linkTitle: "JVM, JRE & JDK"
description: "What the JDK, JRE and JVM each contain, how javac turns source into bytecode, what a class file holds, the loading–linking–initialization sequence, the class loader delegation model, the runtime data areas, and how the interpreter and the C1/C2 JIT compilers execute code."
weight: 1
difficulty: beginner
status: complete
javaVersion: 21
tags: [java, jvm, bytecode, class-loading, jit]
keywords: [jvm jre jdk difference, java bytecode, class file format, class loading linking initialization, class loader delegation model, bootstrap platform application class loader, tiered compilation c1 c2, metaspace, noclassdeffounderror vs classnotfoundexception, jvm runtime data areas]
lastReviewed: 2026-11-29
related:
  - /java/advanced/garbage-collection
  - /java/advanced/java-module-system
  - /java/fundamentals/reflection-and-dynamic-proxies
---

## Simple definition

Three nested things share the word "Java":

- **JVM** — the *abstract machine* that executes `.class` bytecode. A specification, plus implementations such as HotSpot.
- **JRE** — the JVM **plus** the class libraries needed to *run* an application.
- **JDK** — the JRE **plus** the tools needed to *build* one: `javac`, `javap`, `jar`, `jlink`, `jcmd`, `jfr`.

JDK ⊃ JRE ⊃ JVM. You develop against a JDK; you ship something that contains a JVM.

> [!VERSION] There is no separate JRE download any more
> Oracle stopped shipping a standalone JRE after Java 8/11. Modern practice is to build a
> trimmed runtime image with `jlink`, or to ship a JDK base image. "Install the JRE" is
> advice from the Java 8 era.

## The problem

"Java is platform independent" hides the mechanism. `javac` does **not** produce machine
code, and it does almost no optimization. Understanding what it *does* produce — and who
optimizes it later — explains most startup, memory and `ClassNotFoundException` questions.

## From source to execution

```mermaid {title="Source to machine code: who does what"}
flowchart LR
    SRC["Order.java"] -->|javac| CF["Order.class<br/>bytecode"]
    CF --> CL["Class loader<br/>load"]
    CL --> LINK["Link<br/>verify · prepare · resolve"]
    LINK --> INIT["Initialize<br/>run &lt;clinit&gt;"]
    INIT --> INT["Interpreter<br/>tier 0"]
    INT -->|hot method| C1["C1 JIT<br/>tiers 1-3"]
    C1 -->|hotter| C2["C2 JIT<br/>tier 4"]
    C2 --> MC["Optimized machine code<br/>in the code cache"]
    C2 -.->|assumption broken| INT
```

`javac` checks types and emits bytecode. Everything to the right of the class file happens
inside the running JVM, on every start.

## Bytecode and the class file

Bytecode is a stack-based instruction set. Disassemble it with `javap -c`:

```java
int total(int a, int b) { return a + b; }
```

```text
0: iload_1        // push a
1: iload_2        // push b
2: iadd           // pop two, push sum
3: ireturn        // return top of stack
```

A class file is a fixed structure: the magic number `0xCAFEBABE`, major/minor version, the
**constant pool** (every class name, method signature, string literal and numeric constant
the class refers to), access flags, fields, methods and attributes such as `Code`,
`LineNumberTable` and `StackMapTable`.

Two consequences in daily work:

- The **major version** decides compatibility. A class compiled for 21 (major 65) will not
  load on a Java 17 JVM — that is `UnsupportedClassVersionError`. Use `--release 17` to
  compile for an older target, not just `-source`/`-target`.
- Bytecode is **not optimized**. `javac` does not inline, unroll or escape-analyse. Writing
  "clever" source for speed usually just hides intent from the JIT.

## Loading, linking, initialization

The JVM performs three steps per class, lazily, on first active use:

| Step | What happens | Typical failure |
|---|---|---|
| **Loading** | A class loader finds the bytes and defines a `Class` object | `ClassNotFoundException`, `NoClassDefFoundError` |
| **Linking** — verification | The bytecode verifier proves the code is type-safe and the stack is consistent | `VerifyError` |
| **Linking** — preparation | Static fields get default values (`0`, `false`, `null`) | — |
| **Linking** — resolution | Symbolic constant-pool references become direct references (may be lazy) | `NoSuchMethodError`, `IllegalAccessError` |
| **Initialization** | `<clinit>` runs: static initializers and static field assignments, once, thread-safely | `ExceptionInInitializerError` |

Initialization is where the JVM's one free guarantee lives: `<clinit>` runs **exactly once**
under a class-initialization lock. That is why the holder idiom in
[Singleton](/design-patterns/creational/singleton) needs no explicit synchronization.

## The class loader delegation model

```text
Bootstrap  (built-in, no ClassLoader object)  → java.base and the other platform modules
   └── Platform  (java.sql, java.xml.crypto, …)
          └── Application  (your -cp / -p classes)
                 └── Custom  (web containers, Spring Boot's nested-jar loader, plugins)
```

A loader **delegates to its parent first** and only searches its own locations if the parent
fails. This is what stops application code from redefining `java.lang.String`, and it is why
two loaders can define classes with the same name that are *not* the same type — the runtime
identity of a class is the pair (name, defining loader).

A class is unloaded only when its defining loader becomes unreachable. A thread, a shutdown
hook or a `ThreadLocal` that keeps a reference to a loader is the classic redeploy leak.

> [!NOTE] Java 9 renamed the middle loader
> The old *extension* class loader and the `ext`/`endorsed` directories were removed by the
> module system. The **platform** class loader replaced it.

## Runtime data areas

| Area | Shared? | Holds | Exhaustion signal |
|---|---|---|---|
| Heap | per JVM | all objects and arrays | `OutOfMemoryError: Java heap space` |
| Metaspace | per JVM | class metadata (native memory, not the heap) | `OutOfMemoryError: Metaspace` |
| Code cache | per JVM | JIT-compiled machine code | `CodeCache is full`, compilation disabled |
| Thread stack | per thread | frames, locals, operand stack | `StackOverflowError` |
| PC register, native stack | per thread | execution position, JNI frames | — |

Metaspace replaced PermGen in Java 8; it grows into native memory, so a class-loader leak
shows up as native growth rather than a heap error.

## Interpreter, JIT and ahead-of-time work

HotSpot starts by **interpreting**, counts method invocations and loop back-edges, and
promotes hot methods through **tiered compilation**: C1 compiles quickly with light
optimization and collects profiles, C2 compiles slowly with aggressive optimization —
inlining, escape analysis, loop transforms, vectorization — based on those profiles.

Because C2 optimizes on *observed* behaviour, it speculates: a call site seen with one
receiver type is inlined monomorphically. If a later load breaks the assumption, the frame
is **deoptimized** back to the interpreter and recompiled. This is why benchmarks need
warm-up, and why `-XX:TieredStopAtLevel=1` (C1 only) can beat the default for short-lived
CLI processes.

```bash
java -XX:+PrintFlagsFinal -version | grep -i tiered   # effective flag values
java -verbose:class -jar app.jar                      # what gets loaded, in order
jcmd <pid> VM.classloader_stats                       # loader and metaspace footprint
```

> [!VERSION] AOT is arriving incrementally
> JDK 24 added ahead-of-time class loading and linking (JEP 483) behind an AOT cache, and
> later releases extend it with AOT method profiling. GraalVM Native Image remains the
> separate, more radical option: a closed-world native binary with near-zero startup, no JIT
> and restricted reflection. Both reduce startup cost, not peak throughput.

## Containers

Since Java 10 the JVM reads cgroup limits (`-XX:+UseContainerSupport`, on by default) and
sizes the default heap from the **container** limit, not the host. Prefer
`-XX:MaxRAMPercentage=75` to a fixed `-Xmx` in Kubernetes, and remember the heap is only part
of the footprint: metaspace, code cache, thread stacks and native buffers live outside it.

## Common mistakes

> [!MISTAKE] Shipping a JDK image when a runtime image would do
> `jlink --add-modules $(jdeps --print-module-deps app.jar)` produces a runtime of tens of
> megabytes instead of hundreds, and removes compiler and debug tooling from production.

> [!MISTAKE] Confusing `ClassNotFoundException` with `NoClassDefFoundError`
> The **exception** means something asked for a class by name at runtime (`Class.forName`)
> and no loader found it. The **error** means the class was present when the caller was
> compiled but is missing now — or that its `<clinit>` already failed once.

> [!MISTAKE] Setting `-Xmx` to the whole container memory
> The JVM then has no budget left for metaspace, stacks and native memory, and the kernel OOM
> killer stops the container with no Java error at all.

> [!MISTAKE] Benchmarking without warm-up
> The first thousand iterations measure the interpreter. Use JMH, which handles warm-up,
> dead-code elimination and fork isolation.

## Quick check

**What is the difference between the JVM, the JRE and the JDK?**
The JVM executes bytecode; the JRE is the JVM plus the class libraries; the JDK is the JRE
plus development tools such as `javac` and `jlink`.

**Does `javac` optimize code?**
Barely. It emits straightforward bytecode; C1 and C2 do the optimization at runtime using
profiles.

**Name the phases between finding a class file and running its first method.**
Loading, linking (verification, preparation, resolution) and initialization (`<clinit>`).

**Why can two classes with the same fully qualified name be different types?**
Class identity is (name, defining class loader), so different loaders define distinct types.

**Where does class metadata live, and what error signals its exhaustion?**
Metaspace, in native memory; `OutOfMemoryError: Metaspace`.

**Why does deoptimization exist?**
C2 inlines and specializes on observed profiles; when a later class load invalidates an
assumption, the method falls back to the interpreter and is recompiled.

## Summary

- JDK ⊃ JRE ⊃ JVM; build with a JDK, ship a `jlink` runtime image.
- `javac` emits portable, unoptimized bytecode plus a constant pool.
- Each class is loaded, linked and initialized lazily; `<clinit>` runs once under a lock.
- Loaders delegate upward, and class identity includes the defining loader.
- The interpreter runs everything first; C1 and C2 compile what proves hot.

## Related topics

- [Garbage Collection: G1, ZGC and Tuning Basics](/java/advanced/garbage-collection)
- [The Java Platform Module System](/java/advanced/java-module-system)
- [Reflection API and Dynamic Proxies](/java/fundamentals/reflection-and-dynamic-proxies)

## References

- Oracle, [The Java Virtual Machine Specification, Java SE 21](https://docs.oracle.com/javase/specs/jvms/se21/html/) — chapter 4 (class file format) and chapter 5 (loading, linking, initialization).
- OpenJDK, [JEP 483: Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483).
- OpenJDK, [JEP 261: Module System](https://openjdk.org/jeps/261) — removal of the extension mechanism.
- Oracle, [HotSpot Virtual Machine Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/21/gctuning/).
