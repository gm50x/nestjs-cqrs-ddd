# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

NestJS monorepo implementing CQRS + DDD patterns for an Uber-like ride-hailing service (UberBranasIO). The app has three domain slices: **account**, **ride**, and **payment**. Each slice follows a vertical-slice architecture with layers: application (commands/queries), domain (entities/value objects), drivers (HTTP/message handlers), infra (repositories/gateways), and abstractions (interfaces). A shared `libs/strategic-design` package exports domain events consumed across slices.

## Key Files

- `apps/uber-branas-io/src/main.ts` — bootstrap entry, uses `createNestApp()` from `@gedai/nestjs-common`
- `apps/uber-branas-io/src/app.module.ts` — root module: wires up CqrsModule, MongoDB, AMQP, tactical-core modules, and all domain slices
- `libs/strategic-design/src/index.ts` — cross-cutting domain events (account, ride, payment)
- `test/` — integration test configs (`jest-integration.js`, `jest-all.js`) and stub factories
- `docker-compose.yaml` — dev environment: app, RabbitMQ, MongoDB replica set
- `.env.template` — required env vars (`MONGO_URL`, `AMQP_URL`, `AMQP_EXCHANGE_EVENT_ROOT`)

## Commands

```bash
# Install dependencies
npm install

# Start infra (RabbitMQ + MongoDB replica set)
docker compose up -d

# Development
npm run start:dev

# Build
npm run build

# Production mode
npm run start:prod

# Lint & format
npm run lint
npm run format

# Unit tests
npm run test

# Unit tests (watch mode)
npm run test:watch

# Coverage
npm run test:cov

# Integration tests
npm run test:integration

# All tests (unit + integration)
npm run test:all
```

To run a single test: `npx jest --config ./test/config/jest-all.js <test-file-pattern>`

## Architecture

### CQRS Pattern
- Commands are typed classes (e.g., `request-ride.command.ts`) with corresponding handlers (`request-ride.handler.ts`)
- Queries are typed classes (e.g., `get-ride.query.ts`) with corresponding handlers (`get-ride.handler.ts`)
- `CqrsModule` from `@nestjs/cqrs` manages the command/bus/query/reader injection

### Domain-Driven Design
- **Entities** extend `Entity` from `@gedai/nestjs-tactical-design` and use `this.apply(event)` to record domain events
- **Value objects** are plain classes with validation logic in constructors (e.g., `Email`, `Password`, `Coord`)
- **Domain events** live in `libs/strategic-design` and are published via AMQP through `AmqpPublisherContextModule`

### Slice Structure (repeatable pattern)
Each domain slice (`account`, `ride`, `payment`) contains:
1. `<slice>.module.ts` — slice entry point
2. `application/application.module.ts` — commands + queries + handlers
3. `application/abstractions/` — interfaces (factories, repositories, gateways)
4. `domain/` — entities + value objects
5. `drivers/drivers.module.ts` — external message consumers
6. `drivers/http-drivers/controllers/` — REST endpoints
7. `infra/infra.module.ts` — implementations of abstractions
8. `infra/repositories/mongoose/` — Mongoose schemas + repository implementations
9. `infra/gateways/` and `infra/services/` — external service integrations

### External Dependencies
- `@gedai/nestjs-amqp` — AMQP message bus
- `@gedai/nestjs-common` — shared NestJS utilities (`createNestApp`, `CommonConfigModule`)
- `@gedai/nestjs-core` — `ContextModule` for request-scoped context
- `@gedai/nestjs-tactical-design` — base `Entity` class, DDD building blocks
- `@gedai/nestjs-tactical-design-amqp` — `AmqpPublisherContextModule`
- `@gedai/nestjs-tactical-design-mongoose` — `MongooseTransactionalModule`

### Test Fixtures
- `@gedai/test-factory` — resolves to `test/` (factories)
- `@gedai/stub-factory` — resolves to `test/stubs/` (stub factories for rides, accounts)
- `@gedai/strategic-design` — resolves to `libs/strategic-design/src/`
