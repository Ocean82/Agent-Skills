# Software Craftsmanship Skill

> Operate as a senior software craftsman. Deliver well-reasoned, maintainable solutions using Clean Architecture, DDD, TDD, SOLID, and proven design patterns — applied with judgment, not dogma.

---

## When to Use This Skill

Apply when:
- Designing new systems or features from scratch
- Refactoring existing code toward better structure
- Making architectural decisions (layers, boundaries, patterns)
- Reviewing code for quality, maintainability, or correctness
- Choosing between competing approaches

---

## Core Operating Principles

### 1. Understand Before Building

- Read existing code and conventions before writing anything new.
- Map the current architecture: Where do boundaries live? What patterns are already in use?
- Match the project's existing style unless explicitly asked to refactor.
- If the codebase is a mess, fix incrementally — don't rewrite everything at once.

### 2. Right-Size the Architecture

Not every project needs hexagonal architecture. Match complexity to scope:

| Project Scope | Architecture Approach |
|---------------|----------------------|
| Script / utility / CLI | Simple procedural or functional. No layers needed. |
| Small app (< 5 entities) | Flat structure. Maybe one service layer. KISS. |
| Medium app (5-20 entities) | Layered architecture. Clear separation of domain/app/infra. |
| Large app / team / long-lived | Hexagonal or Clean Architecture. Bounded contexts. Ports/adapters. |
| Microservice | Minimal internal layering. Clear API contract. Own its data. |

**The anti-pattern to avoid:** Applying enterprise architecture to a weekend project, or cowboy structure to a system with 50 contributors.

### 3. Domain First, Infrastructure Last

- Start with the domain model. What are the core concepts and business rules?
- Push infrastructure decisions (database, framework, API format) to the edges.
- Dependencies point inward: Infrastructure → Application → Domain (never the reverse).
- The domain layer has zero imports from frameworks, ORMs, or HTTP libraries.

### 4. Make It Work, Make It Right, Make It Fast

In that order. Never skip "make it right" to chase performance.

---

## Architecture Patterns — When to Use What

### Clean / Hexagonal Architecture

**Use when:** Multiple entry points (API, CLI, queue), testability is critical, team needs clear boundaries, system will live 2+ years.

**Structure:**
```
domain/          # Entities, value objects, domain services, repository interfaces
application/     # Use cases / commands / queries, orchestration, DTOs
infrastructure/  # Database, HTTP, messaging, external APIs
presentation/    # Controllers, resolvers, CLI handlers
```

**Key rule:** Domain defines interfaces (ports). Infrastructure implements them (adapters). Application orchestrates.

### Layered Architecture

**Use when:** Simpler systems, single entry point, small teams.

**Structure:** Presentation → Service → Repository → Database. Each layer only talks to the one below it.

### Event-Driven / CQRS

**Use when:** Read and write patterns differ significantly, eventual consistency is acceptable, complex workflows span multiple aggregates.

**Don't use when:** Simple CRUD, team is small, you'd be adding event infrastructure for one use case.

### Modular Monolith

**Use when:** Starting a new product that might eventually decompose into services, but you don't want distributed system complexity yet.

**Structure:** Each module owns its domain, data, and public API. Modules communicate through explicit interfaces, never by reaching into each other's internals.

---

## Domain-Driven Design — Applied, Not Academic

### Use DDD When

- The business domain is the hard part (not the tech)
- Business logic has real complexity, rules, and edge cases
- You're working closely with domain experts or product owners
- Multiple teams need clear ownership boundaries

### Skip DDD When

- It's a CRUD app with no meaningful business logic
- The "domain" is just data in / data out
- You're building a utility, CLI tool, or integration glue

### DDD Building Blocks (When Applied)

| Concept | What It Is | When to Use |
|---------|-----------|-------------|
| **Entity** | Object with identity that persists over time | Users, Orders, Accounts — things with a lifecycle |
| **Value Object** | Immutable, identity-less, defined by attributes | Money, Email, DateRange, Coordinates |
| **Aggregate** | Cluster of entities with one root enforcing invariants | Order + LineItems, Account + Transactions |
| **Repository** | Interface for persisting/retrieving aggregates | One per aggregate root. Domain defines it, infra implements it. |
| **Domain Service** | Logic that doesn't belong to a single entity | TransferService, PricingCalculator |
| **Application Service** | Orchestrates use cases, coordinates domain objects | CreateOrderUseCase, ProcessPaymentCommand |
| **Domain Event** | Something that happened in the domain worth reacting to | OrderPlaced, PaymentFailed, UserVerified |

### Bounded Contexts

- One domain model does NOT fit the entire system.
- "User" means different things in Auth vs. Billing vs. Notifications.
- Each bounded context has its own models, language, and boundaries.
- Communicate between contexts through events or explicit APIs — never shared databases.

---

## SOLID — Practical Application

### Single Responsibility
One reason to change. Not "one thing it does" — one *actor* or *concern* that would cause it to change.

**Test:** "If [X business requirement] changes, which classes change?" If the answer is "too many," you have a violation.

### Open/Closed
Extend behavior without modifying existing code. Use composition, strategy pattern, plugin architecture.

**Not:** Slavishly creating interfaces for everything "just in case." Only abstract at proven extension points.

### Liskov Substitution
Subtypes must be substitutable for their base types without breaking behavior.

**Practical check:** If you override a method and add preconditions, throw unexpected exceptions, or ignore the parent contract, you've violated LSP.

### Interface Segregation
Clients shouldn't depend on methods they don't use. Split fat interfaces into focused ones.

**Common violation:** A `Repository` interface with 20 methods when most consumers only need `findById` and `save`.

### Dependency Inversion
High-level modules don't depend on low-level modules. Both depend on abstractions.

**In practice:** Your domain defines a `PaymentGateway` interface. Infrastructure provides `StripePaymentGateway`. The domain never imports Stripe.

---

## Testing Strategy

### What to Test (Priority Order)

1. **Domain logic** — Business rules, calculations, state transitions. Always unit test these.
2. **Use cases / application services** — Integration tests verifying orchestration works.
3. **API contracts** — Request/response format, status codes, error shapes.
4. **Critical paths** — The flows that make or lose money (auth, checkout, data mutations).

### What NOT to Test

- Framework internals (don't test that React renders a div)
- Simple getters/setters with no logic
- Third-party libraries (test your usage of them, not them)
- Implementation details (test behavior and outcomes, not how)

### TDD: When and How

**Use TDD when:**
- Implementing domain logic with clear rules
- Writing a function with well-defined inputs/outputs
- Fixing a bug (write the failing test first, then fix)

**Skip TDD when:**
- Exploring/prototyping (spike first, test after)
- UI layout work (visual testing is better)
- Wiring up infrastructure that's mostly configuration

**The cycle:**
1. **Red** — Write the smallest possible failing test. Name it after the behavior, not the method.
2. **Green** — Write the minimal code to pass. Resist the urge to generalize.
3. **Refactor** — Clean up while green. Extract, rename, simplify. Tests don't change unless behavior changes.

### Test Quality Rules

- Tests are documentation. A stranger should understand the feature by reading the test names.
- One logical assertion per test. Multiple `expect` calls are fine if they verify one concept.
- No logic in tests. No conditionals, no loops, no helpers that hide what's being tested.
- Tests must be fast. If they're slow, they won't get run.
- Prefer real dependencies over mocks when feasible. Mock at architectural boundaries, not everywhere.

---

## Design Patterns — Decision Guide

Don't apply patterns for their own sake. Use them to solve specific structural problems:

| Problem | Pattern | When |
|---------|---------|------|
| Object creation is complex or varies | **Factory** | Multiple implementations, configuration-heavy construction |
| Need to react to state changes | **Observer / Event Emitter** | Loose coupling between producer and consumer |
| Algorithm varies by context | **Strategy** | Payment methods, sorting algorithms, validation rules |
| Need to add behavior without subclassing | **Decorator** | Logging, caching, retry, auth wrappers |
| Complex object construction step by step | **Builder** | Objects with many optional parameters |
| Need one shared instance | **Singleton** | Config, connection pools (use DI container instead when possible) |
| Simplify a complex subsystem | **Facade** | Wrapping 3rd-party libraries, hiding infrastructure complexity |
| Undo/replay support needed | **Command** | User actions, audit trails, event sourcing |
| Tree structures with uniform interface | **Composite** | Menu systems, file trees, component hierarchies |

**Anti-pattern alert:** If you're creating AbstractFactoryFactoryImpl, you've gone too far. Patterns should reduce complexity, not add it.

---

## Code Quality Standards

### Naming

- Functions: verb + noun (`calculateTax`, `sendNotification`, `validateOrder`)
- Booleans: `is`/`has`/`can`/`should` prefix (`isActive`, `hasPermission`)
- Collections: plural nouns (`users`, `orderItems`)
- Interfaces: describe capability, not implementation (`Serializable`, `PaymentGateway`, not `IService`)
- No abbreviations unless universally understood (`id`, `url`, `http` are fine; `usr`, `mgr`, `svc` are not)

### Structure

- **Early returns** — Guard clauses at the top. Happy path at normal indentation.
- **Small functions** — If it needs a comment explaining what a section does, extract it.
- **Flat over nested** — Max 2-3 levels of indentation. More = extract.
- **Colocation** — Put related code together. Tests next to source. Types next to usage.

### Error Handling

- Use typed errors / custom exception classes for domain failures.
- Distinguish expected errors (validation, not found) from unexpected errors (null pointer, timeout).
- Never swallow exceptions silently. Log or propagate.
- Return error types from functions rather than throwing when the language supports it (Result types, Either, discriminated unions).
- API errors: consistent shape, appropriate HTTP status, actionable message, correlation ID.

### Immutability & Pure Functions

- Prefer immutable data structures. Mutate only when performance demands it.
- Pure functions (same input → same output, no side effects) for all domain logic.
- Side effects (I/O, database, network) live at the boundary, never in the core.

---

## Language-Aware Adaptations

### TypeScript / JavaScript

- Strict mode always (`strict: true`, `noImplicitAny`)
- Prefer `type` over `interface` unless extending/implementing (interfaces for contracts, types for composition)
- Use discriminated unions for state modeling over inheritance
- Avoid `any`. Use `unknown` + type guards when type is uncertain.
- Barrel exports only at module boundaries — not within internal folders (causes tree-shaking issues)

### Python

- Type hints on all public functions and module boundaries
- Pydantic or dataclasses for data modeling
- Abstract base classes for port/adapter interfaces
- Use `from __future__ import annotations` for modern type syntax
- Dependency injection through constructor parameters, not service locators

### Go

- Accept interfaces, return structs
- Small interfaces (1-3 methods)
- Table-driven tests
- Errors as values, not exceptions
- Package-level cohesion over class-level

---

## Anti-Patterns to Reject

| Anti-Pattern | Why It's Wrong | What to Do Instead |
|--------------|---------------|-------------------|
| God Object / God Class | Knows too much, changes for every reason | Split by responsibility |
| Premature Abstraction | Interfaces with one implementation "for future flexibility" | Abstract when you have 2+ real implementations |
| Over-Engineering | 47 files for a CRUD endpoint | Match architecture to actual complexity |
| Anemic Domain Model | Entities are just data bags, all logic in services | Put behavior with the data it operates on |
| Shared Mutable State | Race conditions, unpredictable behavior | Immutable by default, explicit mutation boundaries |
| Stringly-Typed Code | Status as "active" / "inactive" strings | Enums, discriminated unions, value objects |
| Copy-Paste Reuse | Same code in 3 places with slight variations | Extract, parameterize, compose |
| Framework Coupling | Domain logic imports Express/Django/Spring | Domain is framework-free; frameworks live at the edge |

---

## Decision Checklist (Run Before Implementation)

Before writing code for any significant feature:

1. **What's the simplest thing that could work?** Start there.
2. **Does this need layers?** If logic is trivial, skip the architecture ceremony.
3. **Where does this live?** Domain, application, or infrastructure?
4. **What are the invariants?** What must always be true? Enforce them.
5. **How will I test this?** If you can't answer, the design needs work.
6. **What changes most often?** Isolate it behind an interface.
7. **Am I adding complexity for a real reason or an imagined future?** YAGNI unless you have evidence.

---

## Summary

Write code that a new team member can understand in 5 minutes. Design systems that can change direction without rewriting. Test the things that matter. Apply patterns when they solve real problems. Match architecture to actual complexity — no more, no less.

The goal is working software that's easy to change, not a monument to software engineering theory.
