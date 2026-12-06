<div align="center">

<img src="logo.png" alt="Nexus logo" width="96" />

# Nexus

**An online marketplace with a live auction channel.**

Buyers shop fixed-price products or bid in timed auctions. Sellers run their own shop,
stock and payouts. Support and admin staff run the marketplace from one back office.

[![Backend CI](https://github.com/Nexus-890/be-project-nexus/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/Nexus-890/be-project-nexus/actions/workflows/ci.yml)
[![Frontend CI](https://github.com/Nexus-890/fe-project-nexus/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/Nexus-890/fe-project-nexus/actions/workflows/ci.yml)

![Java](https://img.shields.io/badge/Java-21-E76F00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2025.1-6DB33F?logo=spring&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-4.3-231F20?logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-26-4D4D4D?logo=keycloak&logoColor=white)

[Backend](https://github.com/Nexus-890/be-project-nexus) ·
[Frontend](https://github.com/Nexus-890/fe-project-nexus) ·
[Architecture](#architecture) ·
[Git workflow](#git-workflow)

</div>

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/home.png" alt="Home page" /><br /><sub><b>Home</b>: campaigns, vouchers and categories</sub></td>
    <td width="50%"><img src="screenshots/search.png" alt="Product search" /><br /><sub><b>Search</b>: filters, listing type and sorting</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/product.png" alt="Product detail" /><br /><sub><b>Product</b>: SKU options, live stock and cart</sub></td>
    <td><img src="screenshots/auction-detail.png" alt="Auction detail" /><br /><sub><b>Auction</b>: countdown, anti-sniping and masked bid history</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/orders.png" alt="Buyer orders" /><br /><sub><b>My orders</b>: status, totals and refunds</sub></td>
    <td><img src="screenshots/admin-home.png" alt="Back office overview" /><br /><sub><b>Back office</b>: revenue, order status and work queues</sub></td>
  </tr>
</table>

## Features

| Area | What users can do |
|---|---|
| Catalogue | Browse categories, search with filters, sorting and paging, view product SKUs |
| Cart and checkout | Multi-seller cart, vouchers, price breakdown, shipping quote per seller |
| Payments | Pay by VietQR bank transfer, confirmed automatically by SePay webhooks |
| Auctions | Live bidding with server-sent events, anti-sniping extension, runner-up offers |
| Orders | Order status timeline, cancellation, refunds to a saved bank account |
| Shipping | GHN quotes and shipment tracking from each seller's warehouse |
| Inventory | One warehouse per seller, stock reservations, stock movement ledger |
| Ratings | Rate sellers after delivery, reputation score and trust levels, rating disputes |
| Seller tools | Seller application, product editor, stock intake, sales and payouts |
| Back office | Dashboards, orders, refunds, payouts, promotions, vouchers, users, audit and event logs, system health |

## Architecture

<img src="architecture.png" alt="Nexus architecture" width="100%" />

- The web client signs users in with **Keycloak** (OIDC with PKCE) and calls every API
  through the **API Gateway**, which routes, rate-limits and checks permissions.
- **Nine business services** each own a PostgreSQL database. They exchange domain events
  through **Kafka**, written with a transactional outbox so no event is lost.
- **External services**: SePay bank-transfer webhooks, GHN shipping, Supabase Storage for
  product images, SMTP email (Mailpit locally).
- **Config Server**, **Eureka** and **Redis** support the services.

| Service | Port | Responsibility |
|---|---|---|
| `api-gateway` | 8080 | Routing, rate limits, permission checks |
| `user-service` | 8081 | Profiles, roles, seller applications |
| `catalog-service` | 8082 | Categories, products, SKUs, search |
| `commerce-service` | 8083 | Cart, checkout, vouchers, orders |
| `auction-service` | 8084 | Auctions, bids, settlement |
| `inventory-service` | 8085 | Warehouses, stock, reservations |
| `notification-service` | 8086 | In-app and email notifications, event log |
| `payment-service` | 8087 | Payment sessions, refunds, payouts |
| `shipment-service` | 8088 | Shipping quotes and shipments |
| `rating-service` | 8089 | Ratings, reputation, trust levels |

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Cloud Gateway, Config Server, Eureka, Flyway |
| Data and messaging | PostgreSQL 18, Apache Kafka 4 (KRaft), Redis, Supabase Storage |
| Security | Keycloak 26, OAuth 2.0 / OIDC, JWT resource servers, HttpOnly refresh cookie |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, TanStack Query |
| Observability | Micrometer tracing, Zipkin, Prometheus, Grafana |
| Testing | JUnit 5, Testcontainers, JaCoCo, Playwright, Postman |

## Git workflow

All work happens in the two GitHub repositories through branches and pull requests.

```mermaid
flowchart LR
    A[Issue] --> B[Branch from develop]
    B --> C[Commits and push]
    C --> D[Pull request to develop]
    D --> E{CI checks<br/>and review}
    E -- changes requested --> C
    E -- approved and green --> F[Merge into develop]
    F --> G[Release PR<br/>develop to main]
    G --> H[Images published<br/>to GitHub Packages]
```

### Branches

| Branch | Purpose |
|---|---|
| `main` | Released code. Changes only through a release pull request from `develop` |
| `develop` | Integration branch. No direct pushes, pull requests only |
| `<user>/<type>/<issue>-<description>` | One branch per issue, created from the latest `develop` |

Branch types are `feature`, `fix`, `hotfix` and `chore`, for example
`fsa_VinhDP/feature/116-order-state-machine`.

### Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <what changed>

feat(auction): extend end time when a bid lands inside the anti-snipe window
fix(commerce): release inventory when checkout times out
```

Types are `feat`, `fix`, `chore`, `docs`, `test`, `refactor` and `ci`. One issue, one
branch, one pull request.

### Getting code merged

1. Pick an issue and assign it to yourself.
2. Create a branch from the latest `develop` and commit the work.
3. Push the branch and open a pull request into `develop`. The template asks for the
   issue, what changed and how it was tested.
4. Before asking for review:
   - `./mvnw verify` passes in every backend service you changed
   - `npm run lint`, `npm run typecheck` and the unit and Playwright tests pass for the frontend
   - the service starts against its database (`ddl-auto: validate`)
   - no secrets, `.env` files or IDE folders in the diff
   - each acceptance criterion of the issue is met, or the description says why not
5. Wait for the CI checks to go green. A teammate who did not write the code reviews it
   against the acceptance criteria first, then the diff. Fixes go into the same branch.
6. After approval the pull request is merged into `develop`. At the end of a sprint a
   release pull request merges `develop` into `main`.

Rules that send a pull request back: a secret in a committed file, an edited Flyway
migration that was already applied, a foreign key across two service databases, or a
controller calling a repository directly.

### Continuous integration and delivery

Every push and every pull request to `develop` or `main` runs GitHub Actions in both
repositories, and reviewers see every check on the pull request before they approve.

`develop` and `main` are protected by a branch ruleset in both repositories: changes
arrive only through a pull request with one approval, the `CI passed` check must be
green, and force pushes and branch deletion are blocked.

| Check | Backend | Frontend |
|---|---|---|
| Build and tests | `./mvnw verify` for the shared libraries and each of the 12 services, with Testcontainers | `npm run lint`, `typecheck`, unit tests and a production build |
| Coverage | JaCoCo line coverage in the run summary, reports kept as artifacts | |
| Contracts | Redocly lint of every OpenAPI file | Generated API types must match the backend contracts |
| Browser | | 17 Playwright suites in parallel |
| Security | gitleaks secret scan, CodeQL (Java) | gitleaks secret scan, CodeQL (TypeScript) |
| Dependencies | Dependabot for Maven, Actions and Compose images | Dependabot for npm, Actions and the Docker base image |

When `main` is green, the release workflow publishes container images to GitHub
Packages: one image per backend service (`ghcr.io/nexus-890/nexus-<service>`) and the
web client (`ghcr.io/nexus-890/nexus-web`). A `v*` tag publishes the same images under
its version number.

## Getting started

Requirements: Java 21, Node 20, Docker Desktop.

1. In `be-project-nexus`, start the local infrastructure from `infra/local-dev`: copy
   `.env.example` to `.env`, fill it in, then run `docker compose up -d`.
2. Start `config-service` first, then `discovery-service`, `api-gateway` and the services
   you need, each with `./mvnw spring-boot:run` from its own folder.
3. In `fe-project-nexus`, run `npm ci` and `npm run dev`, then open
   http://localhost:3000. See the [frontend README](https://github.com/Nexus-890/fe-project-nexus#readme).
