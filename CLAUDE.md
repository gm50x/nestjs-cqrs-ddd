# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Architecture

This is a **NestJS monorepo** implementing **Clean Architecture** with **CQRS** and **DDD** patterns for a ride-hailing service (Uber Branas IO demo).

## Project Structure

```
apps/
  uber-branas-io/             # Main application
    src/
      config/                 # Configuration classes
      account/                # Account domain context (3 files)
      payment/                # Payment domain context (1 file)
      ride/                   # Ride domain context (6 files)
    test/
libs/
  strategic-design/          # Shared domain events/entities

The codebase follows **vertical slice architecture** - each major domain context (payment, account, ride) has its own dedicated slice with layers: infra, application, drivers, and domain.
```

## Clean Architecture Layering

Each domain context follows this structure (from top to bottom):

- **domain/** - Entities, value objects, domain events, domain services
- **application/** - Commands, queries, application services, application events
- **drivers/** - HTTP controllers, HTTP services
- **infra/** - Repositories, database connections, external service integrations

## Domain Contexts

### Account Domain
- **Entities**: `Account` (user account, can be driver via carPlate)
- **Value Objects**: `Email`, `Password`, `Token`, `CarPlate`
- **Domain Events**: `AccountAuthenticatedEvent`, `AccountPasswordChangedEvent`, `AccountCreatedEvent`

### Payment Domain
- **Entities**: `Payment`
- **Domain Events**: `PaymentChargedEvent`

### Ride Domain
- **Entities**: `Ride`, `Position`
- **Domain Services**: `CarPlate`, `DistanceCalculator`, `FareCalculator`, `RideStatus`
- **Domain Events**: `RideRequestedEvent`, `RideAcceptedEvent`, `RideStartedEvent`, `RideFinishedEvent`, `PositionUpdatedEvent`

## Dependencies

### Key Internal Packages
- `@gedai/nestjs-core` - Context management
- `@gedai/nestjs-amqp` - AMQP/RabbitMQ integration
- `@gedai/nestjs-common` - Common utilities
- `@gedai/nestjs-tactical-design` - Tactical design patterns
- `@gedai/nestjs-tactical-design-mongoose` - Mongoose transactional patterns
- `@gedai/strategic-design` - Shared domain events

### Key External Packages
- `@nestjs/cqrs` - CQRS pattern support
- `@nestjs/mongoose` - MongoDB ODM
- `@nestjs/config` - Configuration management
- `mongoose` - MongoDB driver
- `winston` - Logging
- `helmet` - Security headers

## Commands

```bash
# Development
npm run start                # Start application
npm run start:dev            # Start with watch mode
npm run start:prod           # Production mode (uses dist/)

# Testing
npm run test                 # Unit tests (libs + apps)
npm run test:watch           # Watch mode for tests
npm run test:cov             # Test coverage
npm run test:integration     # Integration tests only
npm run test:integration:cov # Integration tests with coverage
npm run test:all             # All tests (unit + integration)
npm run test:all:cov         # All tests with coverage

# Build and Lint
npm run build                # Build production bundle
npm run lint                 # Lint and fix
npm run format               # Format TypeScript files
npm run docs                 # Generate API documentation
```

## Test Configuration

- **Unit tests**: `jest` - runs from `libs/` and `apps/` with regex `.*\.spec\.ts$`
- **Integration tests**: `jest --config ./test/config/jest-integration.js` - runs `*.test.ts` files
- **All tests**: `jest --config ./test/config/jest-all.js` - runs both `*.test.ts` and `*.spec.ts`
- **Coverage thresholds**: 80% lines, 50% branches (global)

## Configuration

Environment variables (see `.env.template`):

| Variable | Description |
|----------|-------------|
| `NODE_ENV` | Environment (development/staging/production) |
| `PORT` | Application port |
| `APP_NAME` | Application name for logging |
| `APP_DESCRIPTION` | App description |
| `APP_VERSION` | App version |
| `LOG_LEVEL` | Logging level (debug/info/error) |
| `LOG_FORMAT` | Log format (pretty/json) |
| `MONGO_URL` | MongoDB connection string |
| `AMQP_URL` | RabbitMQ connection string |
| `AMQP_EXCHANGE_EVENT_ROOT` | Root AMQP exchange for events |

## Docker Setup

```bash
# Start containers
docker compose up -d

# Services:
# - uber-branas-io: Main application (port 30000)
# - rabbitmq: RabbitMQ (ports 5672, 15672)
# - mongodb: MongoDB replica set (port 27017)
```

## HTTP Endpoints (Ride Domain)

Controllers are defined in `ride/drivers/http-drivers/`:
- `RequestRideController` - POST /ride
- `AcceptRideController` - POST /ride/:id/accept
- `StartRideController` - POST /ride/:id/start
- `FinishRideController` - POST /ride/:id/finish
- `UpdatePositionController` - PATCH /ride/:id/position
- `GetRideController` - GET /ride/:id

## Key Design Patterns

### CQRS
Commands and queries are separated into their own folders:
- `application/commands/` - Command handlers
- `application/queries/` - Query handlers

### Domain Events
Events are defined in `libs/strategic-design/` and shared across contexts.
Each event uses the `apply()` method on entities to publish after state changes.

### Dependency Injection
Configuration classes implement interfaces like `CommonConfigOptionsFactory`, `AmqpOptionsFactory`, `MongooseOptionsFactory`.

### Entity Pattern
Entities use `Entity` base class from `@gedai/nestjs-tactical-design` with ID-based tracking.

## Code Style

- **Formatting**: Prettier (configured in `.prettierrc`)
- **Linting**: ESLint with TypeScript, configured in `.eslintrc.js`
- **TypeScript**: Strict mode enabled (configured in `tsconfig.json`)
- **Testing**: Jest with ts-jest, TypeScript transformation

## Common Development Tasks

```bash
# Run a single test file
npm run test apps/uber-branas-io/src/account/domain/account.entity.spec.ts

# Watch a specific test
npm run test:watch apps/uber-branas-io/src/account/domain/account.entity.spec.ts

# Build only the main app
npm run build

# Start in debug mode
npm run start:debug
```

## VS Code Settings

Extensions recommended in `.vscode/extensions.json`:
- ESLint
- Prettier
- NestJS
- MongoDB for Node.js
- REST Client
- Thunder Client (API testing)
