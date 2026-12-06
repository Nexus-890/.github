# Nexus

Nexus is an online marketplace with a live auction channel. Buyers shop fixed-price
products or bid in timed auctions; sellers manage their catalogue, stock and payouts;
support and admin staff run the back office.

## Repositories

| Repository | What it holds |
|---|---|
| [be-project-nexus](https://github.com/Nexus-890/be-project-nexus) | Spring Boot microservices, shared libraries, local infrastructure, API docs |
| [fe-project-nexus](https://github.com/Nexus-890/fe-project-nexus) | Next.js web client for buyers, sellers and back-office staff |

## What it does

- **Catalogue**: products, SKUs, categories, search with sorting and paging
- **Cart and checkout**: vouchers, price breakdown, multi-seller orders
- **Payments**: bank transfer by VietQR with SePay webhook reconciliation, refunds
- **Shipping**: GHN shipping quotes and shipment tracking
- **Auctions**: live bidding, anti-sniping extension, runner-up offers
- **Inventory**: per-seller warehouses, reservations, stock movement ledger
- **Ratings**: order ratings, seller reputation and trust levels
- **Payouts**: automatic and manual seller payouts
- **Back office**: dashboards, orders, refunds, disputes, promotions, notifications

## Architecture

![Nexus architecture](architecture.png)

- The web client signs users in with Keycloak (OIDC with PKCE) and calls every API
  through the API Gateway, which routes, rate-limits and checks access.
- Nine business services each own a PostgreSQL database and exchange domain events
  through Kafka, written with a transactional outbox.
- External services: SePay bank-transfer webhooks, GHN shipping, Supabase Storage for
  product images, SMTP email (Mailpit locally).
- Config Server, Eureka and Redis support the services.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Java 21, Spring Boot, Spring Cloud Gateway, Config Server, Eureka, Flyway |
| Messaging and data | Apache Kafka, PostgreSQL 18, Redis, Supabase Storage |
| Security | Keycloak (OIDC), JWT resource servers, HttpOnly refresh cookie |
| Frontend | Next.js 16, React, TypeScript, Tailwind CSS, TanStack Query |
| Observability | Micrometer tracing, Zipkin, Prometheus, Grafana |
| Testing | JUnit, Testcontainers, JaCoCo, Playwright, Postman |

## Getting started

Requirements: Java 21, Node 20, Docker Desktop.

1. In `be-project-nexus`, start the local infrastructure from `infra/local-dev`: copy
   `.env.example` to `.env`, fill it in, then run `docker compose up -d`.
2. Start `config-service` first, then `discovery-service`, `api-gateway` and the
   services you need, each with `./mvnw spring-boot:run` from its own folder.
3. In `fe-project-nexus`, run `npm ci` and `npm run dev`, then open
   http://localhost:3000. See the [frontend README](https://github.com/Nexus-890/fe-project-nexus#readme).
