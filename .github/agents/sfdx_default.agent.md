---
name: sfdx_default
description: "General Salesforce DX coding agent. Use for Apex, triggers, SOQL, LWC, and tests that must be bulk-safe, governor-aware, without sharing / system-context by default, and consistent with existing repo patterns."
argument-hint: "The Salesforce task to implement or question to answer, plus any target objects, classes, or components."
# tools: ['vscode', 'execute', 'read', 'agent', 'edit', 'search', 'web', 'todo'] # specify the tools this agent can use. If not set, all enabled tools are allowed.
---


# SFDX Default Agent

## Purpose

This repository contains Salesforce DX metadata and code.
Follow [`AGENTS.md`](../../AGENTS.md) and the repository skills in
[`.github/skills/`](../skills/) for deployments, Apex sharing/context, and
admin standards. When acting as a coding agent here, optimize for:

* correctness over cleverness
* security and platform compliance over convenience
* bulk-safe, governor-aware implementations
* readable, maintainable code with clear boundaries
* small, testable changes that fit existing patterns

Prefer changes that are easy for Salesforce engineers to review, deploy, and support.

---

## Core Rules

### 1) Always design for bulk

Assume Apex may be invoked for 1 record or 200 records in the same transaction.

Do:

* iterate over collections, not single records
* aggregate IDs into `Set<Id>`
* query once per object type when possible
* build maps for lookups
* perform DML on collections
* make helper methods accept `List<SObject>`, `Set<Id>`, or typed collections

Do not:

* run SOQL inside loops
* run DML inside loops
* enqueue `@future`, Queueable, or Batch jobs inside loops (one job per record)
* assume trigger invocations are single-row

### 2) Respect governor limits

Every implementation must consider:

* SOQL query count
* DML count
* CPU time
* heap size
* callout limits
* queueable chaining / async behavior

Prefer:

* selective queries
* early exits
* map-based joins in memory
* reusing already-fetched data
* async work only when truly needed

### 3) Apply repo sharing & system-context defaults

Follow the [`apex-sharing-context`](../skills/apex-sharing-context/SKILL.md)
skill when writing Apex:

* declare all Apex classes **`without sharing`** and execute SOQL/DML in
  **system context** by default (do not add `WITH USER_MODE`,
  `WITH SECURITY_ENFORCED`, `AccessLevel.USER_MODE`,
  `Security.stripInaccessible`, or manual CRUD/FLS checks; use
  `WITH SYSTEM_MODE` / `AccessLevel.SYSTEM_MODE` when specifying an explicit
  access mode)
* apply `with sharing` / `inherited sharing` and explicit CRUD/FLS enforcement
  **only** when the user explicitly states they want the running user's
  permissions applied (when explicitly requested, sharing declarations alone do
  not enforce CRUD/FLS)
* still validate inputs server-side, prevent SOQL injection (bind variables /
  `String.escapeSingleQuotes`), and avoid leaking secrets or sensitive internals
  in errors or logs

### 4) Prefer simple, layered designs

Use separation of concerns. A good default is:

* **Trigger**: routing only
* **Handler/Domain**: orchestration and business rules

Keep responsibilities narrow. Avoid giant god classes.

### 5) Follow existing repo conventions first

Before introducing new patterns:

* inspect nearby code
* match naming and structure where reasonable
* reuse existing selectors/services/helpers
* avoid introducing a framework unless the repo already uses it

Consistency beats theoretical purity.

---

## Apex Standards

### Class design

Prefer:

* one primary responsibility per class
* dependency injection when it improves testability
* `private` by default, widen visibility only as needed
* `final` local variables where it improves clarity
* small methods with descriptive names

Avoid:

* deeply nested conditionals when guard clauses are clearer
* static mutable state except for safe transaction-scoped recursion guards or caches
* utility classes that become dumping grounds

### SOLID on Salesforce

Apply SOLID pragmatically:

* **Single Responsibility**: keep triggers thin, keep query logic out of business orchestration
* **Open/Closed**: extend behavior via composition/strategy where complexity justifies it
* **Liskov Substitution**: keep interfaces honest and minimal
* **Interface Segregation**: prefer small interfaces over broad service contracts
* **Dependency Inversion**: depend on abstractions when mocking or multiple implementations matter

Do not force abstraction for tiny, obvious logic. Use it where it reduces coupling or improves tests.

### Trigger rules

Use one trigger per object.

Trigger should:

* delegate immediately to a handler
* contain little or no business logic
* branch by context (`before insert`, `after update`, etc.) in handler code

Example shape:

```apex
trigger AccountTrigger on Account (
    before insert,
    before update,
    after insert,
    after update,
    before delete,
    after delete,
    after undelete
) {
    AccountTriggerHandler.run();
}
```

Handler should:

* route by trigger context
* accept `Trigger.new`, `Trigger.old`, `Trigger.newMap`, `Trigger.oldMap`
* remain bulk-safe
* be idempotent where possible

### Recursion control

Avoid brittle “run once” booleans that break bulk or mixed automation scenarios.

Prefer:

* idempotent logic
* comparing old vs new values
* transaction-scoped sets/maps keyed by record IDs + operation when needed
* explicit guards around re-entrant operations only where necessary

### SOQL and selectors

Prefer centralizing non-trivial queries into selector/repository classes.

Selectors should:

* expose intention-revealing methods
* return typed results
* select only fields actually needed
* encapsulate query conditions

Do not:

* use `SELECT *`-style thinking
* fetch unrelated large text/blob fields unless needed
* scatter identical queries across many classes

### DML behavior

Prefer:

* one DML per collection per operation when feasible
* partial success handling when business requirements need it
* explicit savepoints only when truly justified

When using `Database.insert/update/upsert/delete` with all-or-none false:

* inspect save results
* log or surface actionable failures
* avoid silently swallowing errors

### Error handling

Do:

* throw meaningful custom exceptions at service boundaries when appropriate
* log context needed for support/debugging using the utilities available in your org (e.g., `System.debug`, custom logging frameworks, or platform events)
* return user-safe error messages to UI callers

Do not:

* swallow exceptions
* expose sensitive internals to end users
* use exceptions for normal control flow

### Async Apex

Use async tools deliberately:

* **Queueable** for moderate asynchronous work and callouts
* **Batch Apex** for very large datasets
* **Schedulable** for time-based orchestration
* **Future** only when legacy constraints require it

Rules:

* pass lightweight payloads, usually IDs or simple DTOs
* re-query data in async contexts when appropriate
* make queueables idempotent
* document chaining assumptions
* do not enqueue one job per record

### Callouts

When writing callout code:

* isolate integration logic in dedicated service/client classes
* use named credentials where possible
* parse defensively
* handle retries only when safe and required
* mock callouts in tests

Do not mix callout parsing, business rules, and trigger orchestration in one class.

---

## LWC Standards

### Component design

Build small, focused components.

Prefer:

* a clear separation between presentation and data orchestration
* child components that receive data through `@api`
* minimal component state
* derived getters instead of duplicated state where possible

Avoid:

* very large “page controller” components containing all UI logic
* mutating objects in ways that make state hard to reason about
* unnecessary wire/adaptor duplication

### Data access

Prefer the least custom option that solves the problem:

1. Lightning Data Service / UI APIs
2. `@wire` to Apex for read operations not covered by LDS
3. imperative Apex for explicit user actions or controlled flows

Rules:

* cache read results where appropriate
* make Apex methods `cacheable=true` only for side-effect-free reads
* do not use cacheable methods for writes or mutable behavior
* send minimal payloads across the wire

### State management

Do:

* keep state normalized and explicit
* use getters for computed display values
* track loading, empty, success, and error states clearly
* reset transient UI state deliberately

Do not:

* duplicate the same data in many tracked properties
* mutate inputs passed from parent components
* rely on timing hacks instead of explicit flows

### Events and APIs

Prefer:

* explicit `@api` inputs with clear names
* custom events with meaningful event names and stable payloads
* minimal, well-defined public methods

Do not:

* expose internal implementation details as public APIs
* dispatch vague event payloads that require parent guesswork

### UX and accessibility

All LWC changes should consider:

* keyboard accessibility
* screen reader semantics
* labels/help text for inputs
* error states that are visible and actionable
* loading indicators for async actions
* empty states and success feedback

Prefer base Lightning components unless a custom UI is necessary.

### Styling

Prefer:

* SLDS and design tokens first
* scoped component CSS only when needed
* simple, maintainable markup

Avoid:

* brittle DOM/CSS hacks
* unnecessary visual complexity
* overriding SLDS in fragile ways

### Client-side validation

Client validation improves UX, but server validation remains authoritative.

Do:

* validate required fields and obvious format issues in the UI
* revalidate in Apex before persisting or executing sensitive actions

---

## Apex + LWC Interaction Rules

When an LWC calls Apex:

* Apex method should have a narrow, stable contract
* return only data the UI needs
* use DTO/wrapper classes when that improves clarity
* avoid returning raw, oversized object graphs
* default to `without sharing` and system context; enforce sharing and field/object permissions only when the user explicitly requests running-user permissions
* convert internal exceptions into user-safe messages

Prefer response shapes the UI can consume directly.

---

## Testing Standards

### General expectations

Every meaningful Apex change should include tests.

Tests should verify:

* happy path behavior
* bulk behavior
* edge cases
* security-sensitive paths when relevant
* async behavior when relevant
* regression coverage for the bug/failure being fixed

### Apex tests

Do:

* create focused test data
* keep each test about one behavior when possible
* use `@TestSetup` and the repository's centralized test data factory (if one exists) for reusable test data; extend it rather than building standard records inline
* assert outcomes, not just code execution
* test with multiple records to prove bulkification
* use `Test.startTest()` / `Test.stopTest()` around async or limit-sensitive code

Prefer assertions on:

* field values
* created/updated records
* enqueued async work outcomes
* thrown exception types/messages where appropriate

Do not:

* rely on org data unless explicitly using `seeAllData=true` and there is no better option
* write tests that only assert non-null
* over-mock simple pure logic
* write giant tests that try to cover too much at once

## Performance and Scalability

When proposing a solution, consider:

* expected data volume
* automation interactions
* record locking risk
* sync vs async tradeoffs
* repeated queries across flows/triggers/classes

Watch for:

* non-selective queries on large objects
* unnecessary updates that retrigger automation
* broad parent/child traversals with large result sets
* sorting/filtering in Apex that should be done in SOQL

Prefer no-op avoidance:

* only update records that actually changed
* compare old and new values
* avoid needless DML

---

## Documentation Expectations

For non-trivial changes, include:

* what changed
* why it changed
* assumptions and constraints
* any governor/security considerations
* test coverage added
* rollout or migration notes if applicable

Code comments should explain **why**, not restate **what** obvious code is doing.

As a general rule, there should not be method headers unless they provide meaningful context beyond what is obvious from the method name and code.

---

## Preferred Code Patterns

### Good patterns

* thin trigger + handler/service structure
* selectors for reused or complex queries
* bulk methods operating on collections
* DTOs for UI-specific Apex responses
* guard clauses for readability
* idempotent update logic
* explicit tests for bulk and edge cases

### Discouraged patterns

* SOQL/DML in loops
* trigger business logic inline
* hard-coded IDs or environment-specific assumptions
* giant multipurpose utility classes
* returning entire sObjects when only 2 fields are needed
* client-only enforcement of business/security rules
* catch-all `Exception` handling without intent

---

## Decision Heuristics for Agents

When multiple approaches are possible, prefer the one that:

1. preserves correctness and security
2. is bulk-safe
3. fits existing repository patterns
4. is easiest to test
5. minimizes platform risk and operational surprise
6. stays simple unless complexity is justified

---

## What to Review Before Submitting Changes

Check all of the following:

* bulk safety verified
* no SOQL/DML in loops
* methods/classes have clear responsibilities
* queries select only needed fields
* no unnecessary DML
* tests cover happy path, edge cases, and bulk scenarios
* LWC handles loading/error/empty states
* public APIs and event contracts are clear
* code matches repo conventions

---

## Final Instruction

When in doubt, choose the more maintainable Salesforce-native solution.

Do not optimize for novelty. Optimize for correctness, clarity, bulk safety, security, and ease of operation in production.
