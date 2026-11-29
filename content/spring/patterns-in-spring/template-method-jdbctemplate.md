---
title: "Template Method in Spring: JdbcTemplate, Callbacks and the Real Hooks"
linkTitle: "Template Method: JdbcTemplate"
description: "Why Spring's *Template classes are callback-driven Strategy rather than textbook Template Method, how JdbcTemplate manages connections and translates exceptions, what JdbcClient changed, and where Spring does implement genuine Template Method hooks."
weight: 4
difficulty: intermediate
status: complete
javaVersion: 21
tags: [spring, patterns-in-spring, template-method, jdbc, callbacks]
keywords: [jdbctemplate template method pattern, rowmapper vs resultsetextractor, jdbcclient spring 6.1, transactiontemplate, dataaccessexception translation, spring template classes, oncePerRequestFilter doFilterInternal, abstractroutingdatasource, callback pattern spring]
lastReviewed: 2026-11-29
prerequisites:
  - /spring/data/spring-data-jpa-and-hibernate
related:
  - /design-patterns/behavioral/template-method
  - /design-patterns/behavioral/strategy
  - /spring/data/transactions
---

## Simple definition

The GoF **Template Method** pattern puts an invariant algorithm in a base class and leaves
`abstract` hooks for subclasses to fill. Spring's `*Template` classes fix the invariant steps
too — but they take the variable step as a **callback object passed in**, not as a subclass
override.

> [!KEY] The precise claim
> `JdbcTemplate` *resembles* Template Method and **is** Strategy: the fixed algorithm lives in a
> `final`-in-spirit method, and the varying part arrives as a parameter. Spring does implement
> real Template Method elsewhere — `AbstractApplicationContext.refresh()`,
> `OncePerRequestFilter.doFilterInternal`, `AbstractRoutingDataSource.determineCurrentLookupKey`.
> Both forms matter; conflating them teaches the wrong lesson about inheritance.

## The problem

Plain JDBC forces every query to repeat seven steps, of which only one is interesting:

```java
// The one interesting line is the row mapping; everything else is ceremony that must not leak.
try (Connection c = dataSource.getConnection();
     PreparedStatement ps = c.prepareStatement("select id, total from orders where status = ?")) {
    ps.setString(1, status);
    try (ResultSet rs = ps.executeQuery()) {
        List<Order> out = new ArrayList<>();
        while (rs.next()) out.add(new Order(rs.getLong("id"), rs.getBigDecimal("total")));
        return out;
    }
} catch (SQLException e) {
    throw new RuntimeException(e);        // vendor-specific error codes, lost context
}
```

Forget one `close()` and the pool leaks. Catch `SQLException` carelessly and a duplicate key is
indistinguishable from a dead connection. Both failures are invisible in a unit test and obvious
in production.

## What the template fixes and what you supply

```mermaid {title="JdbcTemplate: fixed algorithm, injected variation"}
flowchart LR
    APP["Repository"] -->|"RowMapper lambda"| T["JdbcTemplate.query()"]
    subgraph FIXED["Fixed steps, owned by the template"]
      direction TB
      S1["acquire connection<br/>(transaction-aware)"] --> S2["create & bind statement"]
      S2 --> S3["execute"]
      S3 --> S4["iterate ResultSet<br/>call your mapper"]
      S4 --> S5["close ResultSet, statement, connection"]
      S5 --> S6["translate SQLException"]
    end
    T --> FIXED
    FIXED -->|"mapped objects"| APP
    FIXED -->|"DataAccessException"| APP
```

```java
@Repository
class OrderJdbcRepository {
    private final JdbcTemplate jdbc;
    OrderJdbcRepository(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    private static final RowMapper<Order> MAPPER =            // the Strategy
            (rs, rowNum) -> new Order(rs.getLong("id"), rs.getBigDecimal("total"));

    List<Order> byStatus(String status) {
        return jdbc.query("select id, total from orders where status = ?", MAPPER, status);
    }
}
```

Connection acquisition is **transaction-aware**: `DataSourceUtils` hands back the connection
already bound to the current `@Transactional` scope, so a `JdbcTemplate` call and a JPA call in
the same method share one transaction. That is why you must never take a `Connection` from a
callback and keep it.

### The callback interfaces

| Callback | You get | You return | Use when |
|---|---|---|---|
| `RowMapper<T>` | one row | one object | mapping rows to objects (the common case) |
| `ResultSetExtractor<T>` | the whole `ResultSet` | one object | joins that collapse many rows into one aggregate |
| `RowCallbackHandler` | one row | nothing | streaming side effects, no result in memory |
| `PreparedStatementSetter` | the statement | nothing | binding awkward parameters |
| `PreparedStatementCreator` | the connection | a statement | generated keys, custom statement options |
| `ConnectionCallback<T>` | the connection | anything | vendor-specific escapes, used rarely |

All of them are functional interfaces, so a lambda or method reference is the usual
implementation. Because the varying step is a *parameter*, one `JdbcTemplate` instance serves
every query in the application — it is thread-safe and should be a singleton, injected, never
constructed per call.

### Exception translation

`SQLExceptionTranslator` maps vendor SQL state and error codes onto Spring's
`DataAccessException` hierarchy: `DuplicateKeyException`,
`DataIntegrityViolationException`, `CannotAcquireLockException`,
`QueryTimeoutException`, `BadSqlGrammarException`. All are **unchecked**, so plumbing code does
not declare them, and all are portable, so a retry rule written against
`CannotAcquireLockException` keeps working after a database migration. This is an Adapter at the
boundary, not part of Template Method — but it is half the value of the template.

> [!VERSION] `JdbcClient` (Spring Framework 6.1+)
> A fluent facade over the same machinery, and the recommended entry point for new code:
>
> ```java
> List<Order> orders = jdbcClient
>         .sql("select id, total from orders where status = :status")
>         .param("status", status)
>         .query(Order.class)          // or .query(MAPPER)
>         .list();
> ```
>
> Named parameters, `optional()`, `single()`, `stream()` and record mapping, with
> `JdbcTemplate`'s connection handling and exception translation underneath.

## The same shape everywhere

| Template | Fixed steps | Your callback / strategy |
|---|---|---|
| `JdbcTemplate`, `JdbcClient` | connection, statement, close, translate | `RowMapper`, `ResultSetExtractor` |
| `TransactionTemplate` | begin, commit, rollback on error | `TransactionCallback` |
| `RestClient`, `WebClient`, `RestTemplate` | URI building, encoding, codecs, error decoding | `ResponseSpec` handlers, `ExchangeFilterFunction` |
| `JmsTemplate`, `KafkaTemplate`, `RabbitTemplate` | connection and session lifecycle, conversion | `MessageCreator`, `MessageConverter` |
| `RedisTemplate` | connection, serialization | `RedisCallback`, serializers |

`TransactionTemplate` is the programmatic twin of `@Transactional`, and the right tool when a
transaction must not span a whole method — for example around only the write part of a long
read-mostly operation:

```java
transactionTemplate.execute(status -> {          // begin … commit, or rollback on exception
    repository.save(order);
    outbox.append(new OrderPlaced(order.id()));
    return null;
});
```

## Where Spring really does use Template Method

```java
// Genuine GoF Template Method: the algorithm is final, the hook is abstract.
public abstract class OncePerRequestFilter extends GenericFilterBean {
    public final void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {
        // de-duplication, async dispatch handling, then:
        doFilterInternal((HttpServletRequest) req, (HttpServletResponse) res, chain);
    }
    protected abstract void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain) throws ServletException, IOException;
}
```

Others worth knowing: `AbstractApplicationContext.refresh()` calls a fixed sequence with
`postProcessBeanFactory` and `onRefresh` hooks; `AbstractRoutingDataSource` asks
`determineCurrentLookupKey()`; `AbstractView` asks `renderMergedOutputModel(...)`;
`AbstractAuthenticationProcessingFilter` asks `attemptAuthentication(...)`. Each one is an
abstract class you extend — and each one is a place where Spring's own evolution is constrained
by that inheritance, which is exactly why the `*Template` classes chose callbacks instead.

> [!TRADEOFF] Callback versus subclass
> Subclass hooks give the base class control and a compile-time contract, but a class can extend
> only one base, the hook set is frozen once published, and testing needs a subclass. Callbacks
> compose freely, work as lambdas, allow several strategies per call, and keep the template
> `final` and shareable. Prefer callbacks for library code you cannot change later.

## Common mistakes

> [!MISTAKE] Creating a `JdbcTemplate` per request or per repository call
> It is thread-safe and stateless after construction. Inject the auto-configured bean.

> [!MISTAKE] Returning or caching the `Connection`, `Statement` or `ResultSet` from a callback
> The template closes them when the callback returns, and the connection belongs to the
> transaction. Map eagerly, or use `RowCallbackHandler`/`stream()` for large results.

> [!MISTAKE] `queryForObject` for a row that may not exist
> It throws `EmptyResultDataAccessException`. Use `JdbcClient.optional()`, or `query(...)` and
> check the list.

> [!MISTAKE] Using `RowMapper` where the query returns a join
> One row per line item means one aggregate per line item. Use a `ResultSetExtractor` to collapse
> them.

> [!MISTAKE] Catching `SQLException` around a template call
> The template already translated it. Catch the specific `DataAccessException` subtype, or
> nothing.

> [!MISTAKE] Choosing `RestTemplate` for new code
> It is in maintenance mode. Use `RestClient` (blocking) or `WebClient` (reactive) — see
> [Spring WebFlux and Project Reactor](/spring/web/webflux-and-reactive-programming).

## Quick check

**Is `JdbcTemplate` the Template Method pattern?**
Not strictly. The algorithm is fixed, but the varying step arrives as a callback parameter, which
is Strategy. It only *resembles* Template Method.

**Name three steps `JdbcTemplate` owns.**
Acquiring a transaction-aware connection, creating and closing the statement and result set, and
translating `SQLException` into `DataAccessException`.

**`RowMapper` or `ResultSetExtractor`?**
`RowMapper` for one object per row; `ResultSetExtractor` when several rows form one object.

**Why are Spring's data-access exceptions unchecked and vendor-neutral?**
So plumbing code need not declare them and so retry and error handling survive a change of
database.

**Give an example of genuine Template Method in Spring.**
`OncePerRequestFilter.doFilter` calling the abstract `doFilterInternal`, or
`AbstractRoutingDataSource.determineCurrentLookupKey`.

**Why do library templates prefer callbacks to subclass hooks?**
Callbacks compose, work as lambdas, allow multiple strategies per call, and let the template stay
final and evolve without breaking subclasses.

## Summary

- The `*Template` classes own the invariant resource and error handling and take the variable
  step as a callback.
- `JdbcTemplate` is thread-safe, transaction-aware and translates exceptions into a portable
  hierarchy; `JdbcClient` is the fluent modern front end.
- `TransactionTemplate`, `JmsTemplate`, `RedisTemplate` and the HTTP clients repeat the shape.
- Real Template Method appears in Spring's abstract base classes, where the hook is an
  overridable method.
- Choose callbacks for code others extend; choose subclass hooks when the algorithm owns shared
  state.

## Related topics

- [Template Method Pattern](/design-patterns/behavioral/template-method)
- [Strategy Pattern](/design-patterns/behavioral/strategy)
- [Transactions: @Transactional, Propagation and Isolation](/spring/data/transactions)
- [Strategy vs State vs Template Method](/comparisons/strategy-state-template-method)

## References

- Spring Framework reference, [Using `JdbcTemplate`](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html) and [Unified JDBC query/update operations: `JdbcClient`](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html#jdbc-JdbcClient).
- Spring Framework reference, [Consistent exception hierarchy](https://docs.spring.io/spring-framework/reference/data-access/dao.html).
- Spring Framework reference, [Programmatic transaction management](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html).
- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, 1994 — Template Method and Strategy.
