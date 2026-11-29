---
title: "Proxy in Spring: AOP, @Transactional and the Self-Invocation Trap"
linkTitle: "Proxy: AOP & @Transactional"
description: "How Spring implements the Proxy pattern with JDK dynamic proxies and CGLIB subclasses, how AbstractAutoProxyCreator wraps beans, how the interceptor chain executes, which methods can never be advised, and the five ways to fix self-invocation."
weight: 3
difficulty: intermediate
status: complete
javaVersion: 21
tags: [spring, patterns-in-spring, proxy, aop, transactions]
keywords: [spring proxy pattern, jdk dynamic proxy vs cglib, proxytargetclass, transactional not working self invocation, abstractautoproxycreator, interceptor chain spring aop, aspectj load time weaving spring, final method not advised, transactional private method]
lastReviewed: 2026-11-29
prerequisites:
  - /spring/core/aop-and-proxies
related:
  - /design-patterns/structural/proxy
  - /spring/data/transactions
  - /spring/data/caching
---

## Simple definition

Spring **implements** the GoF **Proxy** pattern, and it is the single most load-bearing pattern
in the framework. `@Transactional`, `@Cacheable`, `@Async`, `@Retryable`, `@PreAuthorize`,
`@Validated`, `@Observed` and every `@Aspect` you write all work the same way: the container
does not inject your bean, it injects an object that *looks like* your bean, adds behaviour, and
delegates.

```mermaid {title="What the container actually injects"}
flowchart LR
    CALLER["Caller bean"] -->|interface or subclass type| PX["Proxy"]
    PX --> I1["TransactionInterceptor<br/>begin / commit / rollback"]
    I1 --> I2["CacheInterceptor"]
    I2 --> I3["Your @Around advice"]
    I3 --> T["Target bean<br/>your code"]
    T -. "this.otherMethod()" .-> T
```

The dashed arrow is the whole article: a call the target makes on **itself** never leaves the
target, so no interceptor sees it.

## Two proxy mechanisms

| | JDK dynamic proxy | CGLIB proxy |
|---|---|---|
| Built from | the target's **interfaces** | a generated **subclass** of the target class |
| Needs | at least one interface | a non-`final` class; `final` methods are skipped |
| Injected type | the interface(s) only | the class, so either works |
| Implementation | `java.lang.reflect.Proxy` + `InvocationHandler` | bytecode generation (CGLIB, repackaged in `spring-core`) |
| Constructor | not called | the subclass constructor runs; fields stay `null` and are never used |

Spring Framework chooses a JDK proxy when the target implements interfaces, unless
`proxyTargetClass = true`. **Spring Boot sets `proxyTargetClass = true`** for transactions,
caching and AOP, so CGLIB is the default in Boot applications. That is why injecting a concrete
class usually works in a Boot app and throws in a plain Spring app:

```text
BeanNotOfRequiredTypeException: Bean named 'orderService' is expected to be of type
'com.acme.OrderServiceImpl' but was actually of type 'com.sun.proxy.$Proxy42'
```

The fix is to inject the interface, not the implementation — the same rule that
[dependency injection](/spring/core/dependency-injection) asks for anyway.

## How the wrapping happens

Proxying is a **bean post-processing** step, not a compile-time one:

1. The container instantiates your bean and injects its dependencies.
2. `@PostConstruct` and `afterPropertiesSet()` run on the **raw** object.
3. `AbstractAutoProxyCreator` (a `BeanPostProcessor`) runs in
   `postProcessAfterInitialization`, asks every `Advisor` whether its pointcut matches any
   method of the class, and if any does, returns a proxy in place of the bean.
4. Everyone who gets this bean injected from now on gets the proxy.

Two consequences follow immediately. Advice never applies **inside** initialization callbacks,
because the proxy does not exist yet. And a bean that nothing matches is injected raw, so the
absence of a proxy is normal, not a bug.

At call time, `ReflectiveMethodInvocation` walks the matched interceptors in order and finally
invokes the target method. Ordering is set by `@Order`/`Ordered`; Spring's own interceptors have
fixed defaults — transaction advice runs **outside** cache advice by default, which is why a
`@Cacheable` miss inside a transaction loads under that transaction.

## Which methods can never be advised

Because advice lives in a proxy, it can only intercept what a caller routes through the proxy:

| Not advised | Why |
|---|---|
| `private` methods | not visible to a subclass or an interface |
| `final` methods and `final` classes | CGLIB cannot override them (silently, for methods) |
| `static` methods | not dispatched through an instance |
| constructors and `@PostConstruct` | the proxy does not exist yet |
| any `this.method(...)` call | never leaves the target object |
| calls on a `new`-ed instance | the container never saw it |

Spring's reference documentation also restricts proxy-mode `@Transactional` to **public**
methods; an annotation on a protected or package-private method is silently ignored. AspectJ
mode has no such limit.

> [!WARNING] Silence is the real problem
> None of these produce an error. The method runs, the data is written without a transaction,
> the cache is never consulted, and the `@Async` call blocks the caller. Make this failure mode
> visible by asserting it in a test: call through the injected bean and assert on the rollback or
> the cache hit, not on the method's return value alone.

## The self-invocation trap, with five fixes

```java
@Service
public class OrderService {

    public void importAll(List<OrderDto> batch) {
        for (OrderDto dto : batch) saveOne(dto);     // internal call: NO transaction
    }

    @Transactional
    public void saveOne(OrderDto dto) { repository.save(dto.toEntity()); }
}
```

| Fix | How | When to choose it |
|---|---|---|
| **Split the bean** | move `saveOne` to `OrderImporter` and inject it | default choice: the boundary becomes explicit and testable |
| **Move the annotation outward** | annotate `importAll` instead | when one transaction per batch is actually what you want |
| **Self-injection** | `@Autowired @Lazy OrderService self;` then `self.saveOne(dto)` | small, surgical, but hides the indirection |
| `AopContext.currentProxy()` | needs `@EnableAspectJAutoProxy(exposeProxy = true)` | last resort; couples your code to Spring AOP |
| **AspectJ weaving** | `@EnableLoadTimeWeaving` or compile-time weaving, `mode = ASPECTJ` | when internal calls, `private` methods or field access must be advised |

AspectJ changes the mechanism rather than the pattern: advice is woven into the bytecode, so
there is no proxy and no self-invocation problem — at the cost of a weaving agent or a build-time
step, and of advice you can no longer see in a stack trace boundary.

> [!KEY] The one-sentence rule
> Advice applies to calls that cross the bean boundary. If the call did not cross a boundary,
> nothing was intercepted.

## Where else Spring uses Proxy

| Proxy | Purpose |
|---|---|
| `@Transactional`, `@Cacheable`, `@Async`, `@Retryable` | cross-cutting behaviour around your methods |
| Scoped proxies (`@Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)`) | a singleton can hold a request- or session-scoped bean |
| `@Lazy` on an injection point | defers creation until the first call |
| Spring Data repository interfaces | a proxy implements the interface from the method names |
| `@HttpExchange` / `@FeignClient` interfaces | a proxy turns a method call into an HTTP request |
| `@ConfigurationProperties` with constructor binding | immutable target, no proxy — contrast case |

The pattern is the same each time: the client depends on a type, and Spring supplies an
implementation that adds something before delegating. This is GoF Proxy in its *virtual*,
*protection* and *smart reference* variants — see
[Proxy](/design-patterns/structural/proxy) for the taxonomy and
[Adapter vs Decorator vs Proxy vs Facade](/comparisons/adapter-decorator-proxy-facade) for why
Decorator looks identical in code and differs in intent.

## Common mistakes

> [!MISTAKE] `@Transactional` on a private or self-called method
> No transaction, no error. Split the bean so the call crosses the proxy.

> [!MISTAKE] Making a service class or method `final`
> CGLIB cannot subclass it, so proxying either fails at startup or skips the method.

> [!MISTAKE] Injecting the implementation class
> Works with CGLIB, breaks the day an interface-based proxy is used. Inject the interface.

> [!MISTAKE] Expecting `@Async` or `@Transactional` to work from `@PostConstruct`
> Initialization callbacks run before the proxy exists. Use `ApplicationRunner` or an
> `ApplicationReadyEvent` listener.

> [!MISTAKE] Reading `getClass().getName()` for logging or equality
> It returns `OrderServiceImpl$$SpringCGLIB$$0`. Use `AopUtils.getTargetClass(bean)`, and
> `AopProxyUtils.ultimateTargetObject(bean)` when you need the real instance.

## Quick check

**Which GoF pattern does Spring AOP implement, and with what two mechanisms?**
Proxy — JDK dynamic proxies over interfaces, and CGLIB subclass proxies over classes.

**What is Spring Boot's default, and why does it matter?**
`proxyTargetClass = true`, so CGLIB; injecting a concrete class therefore usually works in Boot
but fails under interface-based proxies.

**At which point in the bean lifecycle is the proxy created?**
In `postProcessAfterInitialization`, after dependency injection and after `@PostConstruct`.

**Why does `this.saveOne(dto)` skip `@Transactional`?**
The call never passes through the proxy, so no interceptor runs.

**List three kinds of method that can never be advised by a proxy.**
`private`, `final` and `static` methods — plus constructors and initialization callbacks.

**What does AspectJ weaving change?**
Advice is woven into the target bytecode, so internal calls are intercepted and no proxy is
needed; it requires an agent or compile-time weaving.

## Summary

- Spring injects proxies, not your beans, whenever any advisor matches.
- JDK proxies need interfaces; CGLIB needs a non-final class and is Boot's default.
- The proxy is created after injection and after `@PostConstruct`, by a `BeanPostProcessor`.
- Only calls that cross the bean boundary are advised — self-invocation silently is not.
- Fix self-invocation by splitting the bean; reach for AspectJ only when you must advise
  internal calls.

## Related topics

- [AOP, Advice Types and Proxies](/spring/core/aop-and-proxies)
- [Proxy Pattern](/design-patterns/structural/proxy)
- [Transactions: @Transactional, Propagation and Isolation](/spring/data/transactions)
- [Adapter vs Decorator vs Proxy vs Facade](/comparisons/adapter-decorator-proxy-facade)

## References

- Spring Framework reference, [Aspect Oriented Programming with Spring](https://docs.spring.io/spring-framework/reference/core/aop.html) — proxying mechanisms and `proxyTargetClass`.
- Spring Framework reference, [Understanding the Spring Framework transaction abstraction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html) — proxy mode and method visibility.
- Spring Framework API, [`AopUtils`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/aop/support/AopUtils.html), [`AopContext`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/aop/framework/AopContext.html).
- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, 1994 — Proxy.
