# Citronix — Lemon Farm Management API

A Spring Boot REST API for managing lemon-farm operations, including farms, fields, trees, harvests, and sales.

## Overview

Citronix models the main activities of a lemon farm and applies business rules to keep farm, field, tree, harvest, and sales data consistent. The codebase follows a layered backend structure.

## Features

- **Farm management:** create, update, retrieve, and search farms.
- **Field management:** associate fields with farms and validate field-area constraints.
- **Tree management:** record planting dates and calculate expected productivity by tree age.
- **Harvest management:** record seasonal harvests and harvest quantities.
- **Sales management:** record sales and calculate revenue from quantity and unit price.

## Technology Stack

| Area | Technologies |
|---|---|
| Language | Java 21 |
| Backend | Spring Boot 3.3.5, Spring Web |
| Persistence | Spring Data JPA, PostgreSQL |
| Validation | Spring Boot Validation |
| Mapping | MapStruct |
| Boilerplate reduction | Lombok |
| Testing | Spring Boot Test, JUnit, Mockito |
| Build | Maven |

## Architecture

The application uses a layered structure:

- **Controller:** exposes HTTP endpoints.
- **Service:** implements business rules and use cases.
- **Repository:** handles persistence through Spring Data JPA.
- **Entity / DTO / Mapper:** separates persistence models from API representations.

## Getting Started

### Prerequisites

- JDK 21
- Maven 3.8+
- PostgreSQL

### Configure the database

Create a PostgreSQL database for the application, then configure the connection using environment variables or your local application configuration. Do not commit real credentials.

Example environment variables:

```properties
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/citronix
SPRING_DATASOURCE_USERNAME=your_username
SPRING_DATASOURCE_PASSWORD=your_password
```

### Build and run

```bash
git clone https://github.com/BelAnouar/citronix.git
cd citronix
./mvnw clean verify
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

## Tests

Run the test suite with:

```bash
./mvnw test
```

## API Documentation

The README currently does not identify a verified OpenAPI/Swagger URL. Add the generated documentation URL here once it is confirmed.

## Project Status

This repository is a portfolio and learning project. Review the source and tests for the current implementation status; the feature list describes the documented domain scope and should not be interpreted as a production-readiness claim.

## Author

**Anouar Belhassan** — Java / Spring Boot Developer

- GitHub: https://github.com/BelAnouar
- LinkedIn: https://www.linkedin.com/in/anouar-belhassan
