---
title: "Factory Method in Spring: @Bean Methods, FactoryBean and @Lookup"
linkTitle: "Factory Method: @Bean & FactoryBean"
description: "Which of Spring's creation mechanisms really are the Factory Method pattern: @Bean methods as instance and static factory methods, proxyBeanMethods and inter-bean calls, FactoryBean for complex construction, and @Lookup and ObjectProvider for getting a prototype from a singleton."
weight: 2
difficulty: intermediate
status: complete
javaVersion: 21
tags: [spring, patterns-in-spring, factory-method, factorybean, configuration]
keywords: [spring bean factory method, factorybean vs bean, proxybeanmethods false, inter-bean method calls spring, lookup method injection, objectprovider spring, prototype bean in singleton, ampersand factorybean name, spring instance supplier]
lastReviewed: 2026-11-29
prerequisites:
  - /spring/core/configuration-and-component-scanning
related:
  - /design-patterns/creational/factory-method
  - /spring/core/bean-lifecycle-and-scopes
  - /comparisons/factory-patterns
---

## Simple definition

The GoF **Factory Method** pattern defers the choice of concrete class to a *subclass* that
overrides a creation method. Spring creates objects in four distinct ways, and only one of
them is that pattern:

| Mechanism | Relationship to GoF Factory Method |
|---|---|
| `@Bean` method | **Resembles** it — a static or instance factory method; the variation point is configuration, not subclassing |
| `FactoryBean<T>` | **Resembles** it — an object whose job is to produce another object; closest to a factory *object* |
| `@Lookup` method | **Implements** it — Spring generates a subclass that overrides an abstract creation method |
| `ObjectProvider<T>` | Neither — a deferred, typed lookup handle into the container |

Being precise here matters: the lesson "Spring is built on Factory Method" teaches nothing,
while "the container is the single factory, and these are its four entry points" predicts
behaviour.

## The problem each one solves

Direct `new` hard-codes a concrete class and its construction recipe into the caller. A
container solves that by owning construction — but then the caller needs a way to say "give me
*this* object, built *this* way, and possibly a fresh one each time".

```mermaid {title="Four ways a Spring bean gets created"}
flowchart TD
    C["ApplicationContext<br/>the one real factory"]
    C --> B1["@Bean method<br/>container calls your code"]
    C --> B2["FactoryBean.getObject()<br/>bean that builds a bean"]
    C --> B3["@Lookup method<br/>CGLIB subclass overrides it"]
    C --> B4["ObjectProvider.getObject()<br/>caller pulls on demand"]
    B1 --> P["Bean instance in the<br/>requested scope"]
    B2 --> P
    B3 --> P
    B4 --> P
```

## `@Bean` methods

A `@Bean` method *is* the simple-factory idiom: a method that returns a configured instance,
with the container as its only caller.

```java
@Configuration
public class PaymentConfig {

    @Bean                                              // instance factory method
    PaymentGateway paymentGateway(GatewayProperties props, RestClient.Builder builder) {
        return props.sandbox()
                ? new SandboxGateway()                 // the decision lives here
                : new LiveGateway(builder.baseUrl(props.url()).build());
    }

    @Bean
    @ConditionalOnProperty("payments.audit.enabled")   // …or in a condition
    AuditingGateway auditingGateway(PaymentGateway delegate) {
        return new AuditingGateway(delegate);          // Decorator, assembled by configuration
    }
}
```

Three facts that decide behaviour:

- The **method name is the bean name**, and the **return type is the injection type**. Declare
  the interface, not the implementation, unless callers need the concrete type.
- Parameters are injected. A `@Bean` method is the right place to build third-party classes you
  cannot annotate.
- The method runs **once per bean definition** for a singleton. It is not a hook you can call
  for fresh instances.

### `proxyBeanMethods` and inter-bean calls

`@Configuration` classes are, by default, enhanced by a CGLIB subclass so that calling one
`@Bean` method from another returns the *registered singleton* rather than a new object:

```java
@Configuration                                  // proxyBeanMethods = true (default)
class Config {
    @Bean A a() { return new A(); }
    @Bean B b() { return new B(a()); }          // returns the singleton A
}

@Configuration(proxyBeanMethods = false)        // "lite" mode: no CGLIB subclass
class LiteConfig {
    @Bean A a() { return new A(); }
    @Bean B b() { return new B(a()); }          // plain Java call: a SECOND, unmanaged A
}
```

Spring Boot's own auto-configuration uses `proxyBeanMethods = false` to save startup time and
avoid CGLIB — and therefore always injects dependencies as **method parameters** instead of
calling sibling methods. Copy that habit: parameter injection is correct in both modes.

> [!MISTAKE] Turning off `proxyBeanMethods` without fixing inter-bean calls
> Nothing fails loudly. You simply get two instances, one of which the container never
> post-processes, so it has no AOP proxy, no `@Transactional`, no metrics and no lifecycle
> callbacks.

## `FactoryBean<T>`

`FactoryBean` is for construction that is too complex or too stateful for a single method —
typically wrapping a third-party builder that needs its own lifecycle.

```java
public class TenantDataSourceFactoryBean implements FactoryBean<DataSource>, InitializingBean {
    private HikariDataSource created;
    @Override public void afterPropertiesSet() { created = buildFromTenantRegistry(); }
    @Override public DataSource getObject()     { return created; }
    @Override public Class<?> getObjectType()   { return DataSource.class; }
    @Override public boolean isSingleton()      { return true; }
}
```

Injecting by type gives you the **product** (`DataSource`). To obtain the factory itself,
prefix the bean name with `&`:

```java
FactoryBean<?> factory = context.getBean("&tenantDataSource", FactoryBean.class);
```

Spring's own `LocalContainerEntityManagerFactoryBean`, `ProxyFactoryBean` and
`SqlSessionFactoryBean` work this way. In application code, prefer a `@Bean` method: it is
plainer, it supports constructor injection of its inputs, and it does not have `FactoryBean`'s
two sharp edges.

> [!TRADEOFF] FactoryBean's cost
> `getObjectType()` must answer **before** the product is built, because autowiring by type and
> `@ConditionalOnBean` depend on it. Returning `null` makes the bean invisible to type-based
> resolution. `FactoryBean`s are also instantiated eagerly during context refresh, before most
> other beans, which makes ordering bugs easy to create.

## `@Lookup`: the one that really is Factory Method

When a singleton needs a **fresh prototype instance per call**, injecting it once is wrong — the
singleton would keep the first instance forever.

```java
@Component
public abstract class ReportRunner {

    @Lookup
    protected abstract ReportContext newContext();      // abstract creation method

    public Report run(ReportRequest request) {
        ReportContext ctx = newContext();               // a new prototype every call
        return ctx.render(request);
    }
}

@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
class ReportContext { /* per-report mutable state */ }
```

Spring subclasses `ReportRunner` with CGLIB and implements `newContext()` as a container
lookup. That is the GoF shape exactly: an abstract method on the creator, overridden to decide
the product — except the subclass is generated rather than written.

The modern alternative, and the one to reach for first, is `ObjectProvider`:

```java
@Component
class ReportRunner {
    private final ObjectProvider<ReportContext> contexts;
    ReportRunner(ObjectProvider<ReportContext> contexts) { this.contexts = contexts; }

    Report run(ReportRequest request) { return contexts.getObject().render(request); }
}
```

`ObjectProvider` also handles "zero or one" (`getIfAvailable`), "zero or one unique"
(`getIfUnique`), ordered streams (`orderedStream()`) and arguments (`getObject(args)`), and it
needs no abstract class, so it is testable with a plain lambda.

| Need | Use |
|---|---|
| Build a third-party or conditional object once | `@Bean` method |
| Construction needs its own lifecycle and state | `FactoryBean<T>` |
| Fresh prototype per call, no constructor change | `ObjectProvider<T>` (or `@Lookup`) |
| Optional dependency | `ObjectProvider.getIfAvailable()` |
| All implementations, in order | `List<T>` or `ObjectProvider.orderedStream()` |

> [!VERSION] AOT and instance suppliers
> Under Spring's ahead-of-time processing (native images, `spring-boot-maven-plugin:process-aot`),
> bean definitions carry a generated **instance supplier** instead of reflective metadata.
> `@Bean` methods and `FactoryBean`s both still work, but CGLIB-based `@Configuration` proxying
> and `@Lookup` need the extra generated classes — another reason auto-configuration prefers
> `proxyBeanMethods = false`.

## Common mistakes

> [!MISTAKE] Injecting a prototype bean into a singleton
> Injection happens once, so the "prototype" becomes a shared singleton in practice. Use
> `ObjectProvider` or `@Lookup`.

> [!MISTAKE] Putting business logic or I/O in a `@Bean` method
> It runs during context refresh, before the application is ready, with no transaction and no
> retry. Move it to an `ApplicationRunner` or an event listener.

> [!MISTAKE] Returning the implementation type from a `@Bean` method by habit
> The return type is the autowiring type; a concrete return type quietly couples every injection
> point to the implementation.

> [!MISTAKE] Expecting `@Lookup` to work on a final class or a final method
> It is implemented by subclassing, so neither the class nor the lookup method may be `final`,
> and the method must be visible to the generated subclass.

## Quick check

**Is a `@Bean` method the GoF Factory Method pattern?**
No. It is a static/instance factory method; the variation point is configuration and conditions,
not a subclass overriding a hook.

**What does `proxyBeanMethods = false` change?**
It removes the CGLIB subclass of the configuration class, so a call from one `@Bean` method to
another is a plain Java call that creates an unmanaged second instance.

**How do you get the `FactoryBean` itself rather than its product?**
Ask for the bean name prefixed with `&`.

**Why must `FactoryBean.getObjectType()` be accurate?**
Autowiring by type and `@ConditionalOnBean` consult it before the product exists; `null` makes
the bean invisible.

**Which Spring mechanism is literally Factory Method, and how is it implemented?**
`@Lookup`: Spring generates a CGLIB subclass that overrides the abstract creation method with a
container lookup.

**Preferred way to obtain a fresh prototype from a singleton?**
Inject `ObjectProvider<T>` and call `getObject()` per use.

## Summary

- The `ApplicationContext` is the factory; `@Bean`, `FactoryBean`, `@Lookup` and
  `ObjectProvider` are four entry points into it.
- `@Bean` methods are simple factory methods — one instance per definition, named by the method.
- `proxyBeanMethods = false` makes inter-bean calls plain calls; inject parameters instead.
- `FactoryBean` suits construction with its own lifecycle, at the price of early instantiation
  and a type that must be known in advance.
- `@Lookup` is the real Factory Method; `ObjectProvider` is the simpler modern answer.

## Related topics

- [Factory Method Pattern](/design-patterns/creational/factory-method)
- [Factory Patterns Compared](/comparisons/factory-patterns)
- [Bean Lifecycle and Scopes](/spring/core/bean-lifecycle-and-scopes)
- [Configuration, @Bean, Component Scanning and Profiles](/spring/core/configuration-and-component-scanning)

## References

- Spring Framework reference, [Java-based container configuration](https://docs.spring.io/spring-framework/reference/core/beans/java.html) — `@Bean`, lite mode, inter-bean references.
- Spring Framework reference, [Customizing instantiation logic with a `FactoryBean`](https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html).
- Spring Framework API, [`ObjectProvider`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/beans/factory/ObjectProvider.html) and [`@Lookup`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/beans/factory/annotation/Lookup.html).
- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, 1994 — Factory Method.
