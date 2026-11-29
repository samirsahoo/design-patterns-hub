---
title: "Patterns in Spring"
description: "Where Spring implements, resembles, or simply benefits from classic design patterns."
weight: 60
planned:
  - "Dependency Injection and the container"
  - "Strategy: pluggable interfaces such as `PasswordEncoder`"
  - "Observer: application events"
  - "Adapter: `HandlerAdapter` in Spring MVC"
  - "Decorator: wrapping beans with `BeanPostProcessor`"
  - "Chain of Responsibility: the servlet filter chain and Spring Security"
---

Published: [Factory Method: `@Bean` methods, `FactoryBean` and `@Lookup`](/spring/patterns-in-spring/factory-method-bean-and-factorybean), [Proxy: AOP, `@Transactional` and the self-invocation trap](/spring/patterns-in-spring/proxy-aop-and-self-invocation) and [Template Method: `JdbcTemplate` and callbacks](/spring/patterns-in-spring/template-method-jdbctemplate).

Each article states which of three cases applies:
- Spring *implements* the pattern.
- Spring's design *resembles* the pattern.
- The pattern is *useful in* Spring applications.

Labelling every abstraction a "GoF pattern" teaches the wrong lesson.
