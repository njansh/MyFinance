# MyFinance

A full-stack personal finance management system developed to apply and consolidate software engineering best practices, including Clean Architecture, Domain-Driven Design (DDD), and asynchronous processing.

![Java](https://img.shields.io/badge/Java-17-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3-brightgreen.svg)
![Next.js](https://img.shields.io/badge/Next.js-14-black.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Async-FF6600.svg)
![Coverage](https://img.shields.io/badge/Coverage-98%25-success.svg)

## About the Project

MyFinance was built with the goal of going beyond a traditional CRUD. The application solves real financial management problems by handling invoice reconciliation, budgets, and heavy file uploads without blocking the user interface.

The backend was structured to be resilient and highly testable, isolating business rules from frameworks and infrastructure details.

## Key Features

* **Financial Dashboard:** Consolidated view of income, expenses, balances, and goal progress.
* **Credit Card Management:** Control of limits, installments, and invoice closing/due dates.
* **Async Statement Processing:** CSV file uploads (Mercado Pago, Inter, etc.) processed in the background using RabbitMQ.
* **Recurring Transactions:** Automatic scheduling of fixed expenses operated by cron jobs.
* **Security:** Stateless authentication via JWT using `HttpOnly` cookies.

## Architecture and Technical Decisions

* **Clean Architecture & Ports and Adapters:** The domain and use case layers have no dependencies on the web, database, or messaging. Communication is strictly done through interfaces, with architectural rules enforced automatically via **ArchUnit**.
* **Domain-Driven Design (DDD):** Rich entities that guarantee their own consistency. Business validations and custom exceptions reside in the application's core.
* **Data Auditing & Caching:** Entity state changes are tracked using **Hibernate Envers**, while **Redis** handles caching for improved read performance.
* **Global Exception Handling:** Use of `ControllerAdvice` to catch domain and infrastructure errors, returning standardized and predictable responses to the frontend.
* **Messaging:** Implementation of producers and consumers with RabbitMQ to asynchronously handle the parsing and persistence of large volumes of data.

## Tech Stack

* **Backend:** Java 17, Spring Boot 3.3, Spring Security, Spring Data JPA, Hibernate Envers.
* **Database, Cache & Infra:** PostgreSQL, Flyway (Migrations), Redis, RabbitMQ, Docker.
* **Frontend:** Next.js 16 (App Router), React 19, Tailwind CSS.
* **Testing & Quality:** JUnit 5, Mockito, ArchUnit, JaCoCo.

## Quality and Testing

The project was developed with a strong emphasis on reliability, achieving **98% instruction coverage (99.2% line coverage)** in the backend (verified via JaCoCo).

* Almost total coverage in the Domain and Use Case layers.
* Automated architectural boundary checks using **ArchUnit**.
* Isolated tests for Workers (RabbitMQ) and scheduling routines (Jobs).
* Dynamic dependency injection verification via Reflection for the configuration layer.

To reproduce the coverage report locally:

```bash
./mvnw clean test
```

The generated HTML report will be available at `target/site/jacoco/index.html`.

## How to Run Locally

**1. Start the infrastructure (Database, Cache, and RabbitMQ)**
```bash
docker-compose up -d
```

**2. Start the Backend (Spring Boot)**
```bash
./mvnw clean install -DskipTests
./mvnw spring-boot:run
```

> The API will be available at `http://localhost:8080`. OpenAPI documentation is accessible via `/swagger-ui.html`.

**3. Start the Frontend (Next.js)**
```bash
cd frontend
npm install
npm run dev
```

> The interface will be available at `http://localhost:3000`.

---

Developed by [Nadson Jhony](https://www.linkedin.com/in/nadson-jhony-a8721b19a/) | [GitHub](https://github.com/njansh)

## Screenshots

### Swagger UI
![Swagger UI](docs/screenshots/myfinance-swagger.png)

### Frontend — tela de login
![Frontend](docs/screenshots/myfinance-frontend.png)

### Dashboard — área logada
![Dashboard](docs/screenshots/myfinance-dashboard.png)

### Cobertura de testes (JaCoCo)
![Cobertura JaCoCo](docs/screenshots/myfinance-cobertura.png)
