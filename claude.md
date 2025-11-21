# Tesla Energy Platform - Backend Development Rules

## Project Overview

This is a **student assignment** for Tesla Energy, implementing a RESTful API to manage energy system configurations. The project follows Domain-Driven Design (DDD) principles with bounded context separation.

**Student Code:** u202319025
**Project Name:** pc27351u202319025
**Root Package:** `com.tesla.energy.platform.u202319025`

## Technical Stack

- **Java:** 21+ (Spring Boot 3.5 compatible)
- **Framework:** Spring Boot 3.5
- **ORM:** Spring Data JPA
- **Database:** MySQL (`teslaenergy` database)
- **Port:** 8080
- **Documentation:** OpenAPI/Swagger UI
- **Utilities:** Lombok (for accessors)

## Architecture & Design Patterns

### Bounded Contexts

1. **shared** - Common/reusable base elements (already implemented)
2. **crm** - Customer Relationship Management (contains CustomConfig)

### Layered Architecture (per bounded context)

```
<bounded-context>/
├── domain/
│   ├── model/
│   │   ├── aggregates/     # Aggregate roots
│   │   ├── entities/       # Domain entities
│   │   ├── valueobjects/   # Value objects (ProductId, TeslaCustomerId, etc.)
│   │   └── commands/       # Command objects (CQRS)
│   │   └── events/
│   │   └── queries/
│   ├── services/           # Domain services
│   └── exceptions/         # Domain exceptions
├── application/
│   └── internal/
│       ├── commandservices/  # Command handlers (CQRS)
│       └── queryservices/    # Query handlers (CQRS)
│       └── eventhandlers/
│       └── outboundservices/acl/
├── infrastructure/
│   └── persistence/
│       └── jpa/
│           └── repositories/ # JPA repository implementations
└── interfaces/
    └── rest/
        ├── resources/        # Request/Response DTOs
        ├── transform/        # Assemblers (Resource <-> Entity)
        └── controllers/      # REST controllers
```

## Domain Model - CRM Bounded Context

### CustomConfig Aggregate

**Entity Attributes:**
- `id` (Long) - Auto-generated primary key
- `productId` (ProductId - Value Object, Long, required)
- `teslaCustomerId` (TeslaCustomerId - Value Object, String, max 50 chars, required)
- `configName` (String, max 100 chars, required)
- `preferredBatteryLevel` (BatteryLevel - Value Object, Integer 20-100)
- `preferredChargeRate` (ChargeRate - Value Object, Double 0.5-2.0 kW)
- `scheduledTime` (Time, required)
- `installationAddress` (InstallationAddress - Embedded Value Object)

### InstallationAddress (Embedded Value Object)

- `street` (String)
- `city` (String)
- `postalCode` (String) - Validated per country (5 digits USA, 6 alphanumeric Canada)
- `country` (String)

## Business Rules

1. **Unique Configuration:** Cannot register two CustomConfigs with the same `configName` for the same `productId` AND `teslaCustomerId`
2. **Battery Level:** Must be integer between 20 and 100 (percentage)
3. **Charge Rate:** Must be decimal between 0.5 and 2.0 (kW)
4. **Postal Code Validation:** Country-specific format validation

## API Endpoint

### POST /api/v1/products/{productId}/custom-configs

Creates a new custom configuration for a product.

**Path Parameter:**
- `productId` (Long) - Product identifier

**Request Body:** CustomConfig data (excluding productId)

**Responses:**
- `201 Created` - Success with created resource and generated ID
- `400 Bad Request` - Validation errors
- `409 Conflict` - Duplicate configName for same product/customer

## Naming Conventions

### Java

- **Classes:** UpperCamelCase (e.g., `CustomConfig`, `BatteryLevel`)
- **Methods/Attributes:** lowerCamelCase (e.g., `configName`, `getPreferredBatteryLevel`)
- **Packages:** lowercase (e.g., `com.tesla.energy.platform.u202319025.crm`)
- **Language:** English only

### Database (Auto-applied via PhysicalNamingStrategy)

- **Tables:** snake_case, plural (e.g., `custom_configs`)
- **Columns:** snake_case (e.g., `config_name`, `preferred_battery_level`)
- **No mnemonics:** Use full descriptive names

### REST API

- **URLs:** lowercase, plural (e.g., `/api/v1/products/{productId}/custom-configs`)
- **HTTP Methods:** POST for creation
- **Status Codes:** Follow REST conventions (201 for created resources)

## Documentation Requirements

### JavaDoc

All key classes and methods must include:
- Purpose description in English
- `@param` for parameters
- `@return` for return values
- `@author` with student's full name

### OpenAPI/Swagger

- All endpoints documented
- Text in English
- Accessible at `/swagger-ui.html`

## Value Objects to Implement

```java
// ProductId - wraps Long
// TeslaCustomerId - wraps String (max 50 chars)
// BatteryLevel - Integer 20-100
// ChargeRate - Double 0.5-2.0
// InstallationAddress - Embedded with postal code validation
```

## Exception Handling

Implement global exception handling for:
- Validation errors (400)
- Business rule violations (400/409)
- Entity not found (404)
- Internal server errors (500)

## CQRS Pattern

- **Commands:** `CreateCustomConfigCommand` - handles creation logic
- **Command Service:** `CustomConfigCommandService` - processes commands
- **Query Service:** `CustomConfigQueryService` - handles reads (if needed)

## File Organization Example

```
src/main/java/com/tesla/energy/platform/u202319025/
├── crm/
│   ├── domain/
│   │   ├── model/
│   │   │   ├── aggregates/CustomConfig.java
│   │   │   ├── valueobjects/
│   │   │   │   ├── ProductId.java
│   │   │   │   ├── TeslaCustomerId.java
│   │   │   │   ├── BatteryLevel.java
│   │   │   │   ├── ChargeRate.java
│   │   │   │   └── InstallationAddress.java
│   │   │   └── commands/CreateCustomConfigCommand.java
│   │   └── services/CustomConfigCommandService.java
│   ├── application/internal/commandservices/
│   │   └── CustomConfigCommandServiceImpl.java
│   ├── infrastructure/persistence/jpa/repositories/
│   │   └── CustomConfigRepository.java
│   └── interfaces/rest/
│       ├── resources/
│       │   ├── CreateCustomConfigResource.java
│       │   └── CustomConfigResource.java
│       ├── transform/
│       │   └── CustomConfigResourceFromEntityAssembler.java
│       └── ProductCustomConfigsController.java
└── shared/ (already exists)
```

## Important Reminders

- Always validate business rules in the domain layer
- Use repository interface in domain, implementation in infrastructure
- Resources (DTOs) should not contain domain logic
- Assemblers handle transformation between layers
- Keep controllers thin - delegate to application services
