# Architecture Synthesis

## Scope

Which ADRs and project context are represented by this architecture?

## Architecture shape

Describe the simplest coherent system shape.

## Domain/module map

| Module/domain | Owns | Does not own | Depends on |
|---|---|---|---|
| | | | |

## Core domain objects

| Object | Type | Owner | Identity | Lifecycle notes |
|---|---|---|---|---|
| | | | | |

## State machines

Describe or link each material lifecycle.

## Data model

Describe persistence ownership, key relationships, historical snapshots, constraints, and indexes.

## Commands/actions and queries

List the important behaviors and ownership boundaries.

## Events

List important domain/application events and whether they are synchronous or asynchronous.

## Transactions and concurrency

- Transaction boundaries:
- Locking order:
- Idempotency keys:
- Retry behavior:
- External IO boundaries:

## Tenancy and authorization

- Tenant identity:
- Query scoping:
- Permission model:
- Operator/delegated access:
- Serialization/data-visibility boundaries:

## Integrations

- ...

## Runtime and infrastructure

- ...

## Operations and observability

- ...

## Testing strategy

- ...

## External validation gates

| Gate | Blocks | Owner | Status |
|---|---|---|---|
| | | | |

## Known trade-offs

- ...
