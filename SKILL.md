---
name: java-business-development
description: Use when implementing, modifying, reviewing, or planning Java business code, including Java style, naming, constants, exceptions, logging, tests, Spring Boot APIs, MyBatis-Plus service layers, DTO/VO/Entity conversion, transactions, and business workflows.
---

# Java Business Development

## Overview

Use this skill to keep Java and Spring business code consistent, small in scope, and verifiable. It combines the project’s Java daily style rules with Spring business development rules.

## Reference Selection

Load only the reference needed for the task:

- Pure Java coding, refactoring, naming, comments, constants, exceptions, logging, async, tests: read `references/java-basic-style.md`.
- Spring Boot business APIs, CRUD, Controller, Service, transaction, MyBatis-Plus, DTO/VO/Entity, API contracts: read `references/spring-business-development.md`.
- If the task touches both, read both references.

## Core Workflow

Before writing code:

1. Read the existing implementation around the requested change.
2. Identify the module, package boundaries, naming style, null handling, exception style, logging style, and test style.
3. Keep the change limited to files required by the request.
4. Reuse existing helpers, exceptions, converters, response wrappers, and data access patterns.
5. Avoid new dependencies, new framework layers, broad refactors, or preemptive abstractions.

For Spring business work, additionally confirm:

- Main business action.
- Main table or aggregate root.
- Related tables and lifecycle ownership.
- Request fields and business meaning.
- Required validations, duplicate checks, and existence checks.
- Ordered business flow.
- Transaction boundary and participating writes.
- API boundary and compatibility impact.

If any Spring business item is unclear and cannot be discovered from code, ask the user before implementing.

## Hard Rules

- Do not start from persistence code before the business flow and validations are clear.
- Do not put business logic in Controller, Mapper, Entity, DTO, VO, or generic utility classes.
- Do not use magic values or raw literals in business code; name them as meaningful constants first.
- When comparing with `equals`, call `equals` from the constant or known non-null value.
- Business exceptions must have explicit error codes and explicit messages; prefer `IError.toBusinessException()`.
- Logs must include business identifiers and exception objects for failures.
- Never return `null` collections.
- Never expose secrets, internal paths, SDK raw errors, or internal storage details.
- Verify before claiming completion. State what was verified and what was not.

## Spring Business Defaults

Use these defaults unless the local module already has a stronger convention:

- Controller stays thin: receive parameters, validate protocol shape, call Service, wrap response.
- Service owns business rules, transaction boundary, state transitions, and cross-entity orchestration.
- Mapper only performs data access.
- MapStruct or existing converters own Entity/DTO/VO conversion.
- MyBatis-Plus entity services extend `IService<Entity>` and implementations extend `ServiceImpl<EntityMapper, Entity>`.
- Spring dependencies use the project’s Setter injection style unless existing code differs.
- Multi-table writes or database plus external-resource write flows use `@Transactional(rollbackFor = Exception.class)` where appropriate.
- Avoid `@Async`; use `CompletableFuture` with an explicit business thread pool and exception handling.

## Completion Checklist

Before final response, check:

- Existing code was read first.
- Package placement and naming match the module.
- Business rules live in Service or domain logic.
- Controller remains thin.
- Data access stays in Mapper or data access service.
- Exceptions use explicit codes and messages.
- Logs are useful and safe.
- Constants replace magic values.
- Tests or suitable verification were run.
- Compatibility impact is explained for public contract changes.
