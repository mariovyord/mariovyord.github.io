---
title: "Automating Spring Boot Architecture When Coding with AI"
description: "Using Spring Modulith and ArchUnit to keep domain boundaries intact once AI writes a big part of your backend."
pubDate: "December 31 2026"
tags: ["architecture", "backend", "ai", "java", "spring"]
status: "seedling"
---

AI coding agents don't care about your bounded contexts. Ask one to "send a confirmation email when a holiday is booked" and it will inject `CustomerRepository` straight into `HolidayService`, because that's the shortest path to working code.

The diff looks fine and the tests pass. But a few hundred of those later, your carefully modeled domains turn into a tangle of services calling each other's repositories. That's **architectural rot**, and AI speeds it up: more code, less attention per line.

The [frontend version of this problem](/notes/automate-your-architecture/) gets solved with lint rules. On the Spring Boot side, the tools are **Spring Modulith** and **ArchUnit**, and the rules come from **Domain-Driven Design**.

## Rules Belong in Tests

Docs and prompts are suggestions. An agent might skip `ARCHITECTURE.md`, forget it halfway through a task, or decide the shortcut is fine "just this once". And nobody spots an illegal dependency in line 340 of a 1,000-line diff.

So the advice is the same: **if an architectural rule matters, make the build fail when it's broken.** In Java, that means a test. Agents already run `./mvnw test` and fix what's red, so an architecture violation becomes just another failing test in that loop. And a test that describes your modules can't drift out of date like a wiki page does.

## An Example Structure

DDD gives you the boundaries: each **bounded context** becomes a module, organized by business area instead of by technical layer. No top-level `controllers/`, `services/`, `repositories/`.

```
com.example.travel/
├── TravelApplication.java
├── shared/                    # value objects and utils with no business logic
├── holidays/                  # a bounded context = an application module
│   ├── package-info.java      # module metadata (allowed dependencies)
│   ├── HolidayBooked.java     # public API: domain event other modules may listen to
│   ├── controllers/           # REST endpoints, speak DTOs only
│   ├── services/              # use cases, transactions, event publishing
│   ├── mappers/               # domain <-> DTO
│   └── domain/                # entities, value objects, repositories
└── customers/                 # another bounded context, same idea
```

The layers inside a module are the familiar ones. The DDD part is the level above: the top-level split is by business area, not by layer.

The rules that make it work:

- **Encapsulation.** Public types in a module's root package are its API. Everything in subpackages is internal, including services.
- **Domain isolation.** Modules never touch each other's internals, and entities reference other modules' entities by ID, not by object.
- **Talk through events.** Instead of `holidays` calling `customers`, it publishes `HolidayBooked` and `customers` reacts. The dependency points one way only.
- **Dependency direction inside a module.** `controllers` → `services` → `domain`. Controllers never see entities or repositories; `mappers` turn domain objects into DTOs. `domain` depends on nothing else in the module.
- **No cycles** between modules.

## Spring Modulith: Boundaries Between Modules

[Spring Modulith](https://spring.io/projects/spring-modulith) treats every direct subpackage of your application's main package as a module, and it understands the root-package-is-API convention out of the box. One test checks the whole thing:

```java
class ModularityTests {

  ApplicationModules modules = ApplicationModules.of(TravelApplication.class);

  @Test
  void verifiesModularStructure() {
    modules.verify(); // no cycles, no access to other modules' internals
  }

  @Test
  void writesDocumentation() {
    new Documenter(modules).writeDocumentation(); // C4 and UML diagrams, generated
  }
}
```

To make allowed dependencies explicit, declare them per module:

```java
// holidays/package-info.java
@org.springframework.modulith.ApplicationModule(allowedDependencies = "shared")
package com.example.travel.holidays;
```

Now `holidays` can't depend on `customers` at all. When it needs to tell the outside world something happened, it publishes an event:

```java
// holidays/HolidayBooked.java
public record HolidayBooked(UUID holidayId, UUID customerId) {}

// customers/services/BookingHistory.java
@Service
class BookingHistory {

  @ApplicationModuleListener // async, transactional, runs after the booking commits
  void on(HolidayBooked event) {
    // ...
  }
}
```

The agent tries to inject `CustomerRepository` into `HolidayService`, `verify()` fails with a message naming the exact violation, and it has to find the proper way in or ask you.

If another module really needs to call a service directly, expose it on purpose: move a small facade into the module root, or mark the package with `@NamedInterface` and list it in `allowedDependencies` (`"holidays :: services"`). Either way, it's a deliberate decision instead of a sneaky injection.

## ArchUnit: Rules Inside a Module

Spring Modulith guards the borders between modules. [ArchUnit](https://www.archunit.org) guards what happens inside them:

```java
@AnalyzeClasses(packages = "com.example.travel", importOptions = ImportOption.DoNotIncludeTests.class)
class LayerTests {

  @ArchTest
  static final ArchRule layers = layeredArchitecture()
      .consideringOnlyDependenciesInLayers()
      .layer("Controllers").definedBy("..controllers..")
      .layer("Services").definedBy("..services..")
      .layer("Mappers").definedBy("..mappers..")
      .layer("Domain").definedBy("..domain..")
      .whereLayer("Controllers").mayNotBeAccessedByAnyLayer()
      .whereLayer("Services").mayOnlyBeAccessedByLayers("Controllers")
      .whereLayer("Mappers").mayOnlyBeAccessedByLayers("Services")
      .whereLayer("Domain").mayOnlyBeAccessedByLayers("Services", "Mappers");
}
```

One rule, and the most common agent shortcuts (a controller calling a repository, an entity leaking straight into a JSON response, a service calling a controller) turn into red tests.

If you'd rather express DDD concepts directly, [jMolecules](https://github.com/xmolecules/jmolecules) lets you annotate `@AggregateRoot`, `@ValueObject`, and friends, and ships ArchUnit rules that check them. Spring Modulith picks those up too.

## Beyond Dependencies: Generate, Don't Write

Anything the agent writes by hand, it can get wrong. Anything generated, it can't.

For REST APIs, write the OpenAPI spec first and let [openapi-generator](https://openapi-generator.tech) produce the controller interfaces (`interfaceOnly=true`). Your classes in `controllers/` implement them, so an endpoint that drifts from the contract doesn't compile, and the frontend generates its client from the same spec.

The same goes for persistence: schema changes go through [Flyway](https://flywaydb.org) or [Liquibase](https://www.liquibase.com) migrations, with `spring.jpa.hibernate.ddl-auto=validate`, so a mismatched entity fails at startup instead of silently altering a table.

## Close the Loop

1. **Run it in CI.** Both tools are plain JUnit tests, so `./mvnw verify` already covers them.
2. **Tell the agent the checks exist.** One line in `AGENTS.md`: *"Architecture rules are enforced by tests in `ModularityTests` and `LayerTests`. Run them after changes and never weaken them."*
3. **Guard the rules themselves.** The easiest "fix" is to add `"customers"` to `allowedDependencies` or `@Disabled` a test. Treat changes to architecture tests, `package-info.java`, and API specs like changes to CI: a human looks at them.
4. **Start loose, tighten over time.** On an existing codebase, wrap rules in ArchUnit's `FreezingArchRule.freeze(...)` so existing violations are recorded and only new ones fail.

## Final Thought

DDD tells you where the boundaries should be. Spring Modulith and ArchUnit make sure they're still there next month, after a few hundred AI-generated pull requests. A couple of test classes is all it takes to turn your architecture from a diagram on a wiki into something the build actually checks.

## Further Reading

- https://spring.io/projects/spring-modulith
- https://docs.spring.io/spring-modulith/reference/
- https://www.archunit.org/userguide/html/000_Index.html
- https://github.com/xmolecules/jmolecules
- https://openapi-generator.tech
- https://martinfowler.com/bliki/BoundedContext.html
