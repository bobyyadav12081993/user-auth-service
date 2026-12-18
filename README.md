# ShopNest — User Auth Service

Authentication and JWT validation microservice for the **ShopNest** e-commerce platform, built with Java 17, Spring Boot 4.2, Spring Security Crypto, JJWT, and MySQL.

## ShopNest Microservices Suite

| Service | Role | Repository |
| --- | --- | --- |
| **User Auth Service** *(this repo)* | Spring Boot 4 + JJWT authentication & RBAC | [user-auth-service](https://github.com/bobyyadav12081993/user-auth-service) |
| **Product Catalog UI** | React 19 + TypeScript + Vite storefront | [product-catalog-ui](https://github.com/bobyyadav12081993/product-catalog-ui) |
| **Product Catalog API** | Spring Boot 4 + MySQL + Flyway + Resilience4j + Groq AI | [product-catalog](https://github.com/bobyyadav12081993/product-catalog) |
| **Catalog MCP Server** | Java 17 stdio MCP server for AI clients | [catalog-mcp](https://github.com/bobyyadav12081993/catalog-mcp) |

## Technology Stack

- **Language & Framework:** Java 17, Spring Boot 4.2.0, Spring Web MVC, Spring Data JPA
- **Security & Tokens:** Spring Security Crypto (password hashing), JJWT `0.13.0`
- **Database:** MySQL
- **Build Tool:** Maven Wrapper (`mvnw` / `mvnw.cmd`)

## Responsibilities

- User registration (`signup`) and credential verification (`login`)
- Signed JWT issuance and bearer-token / role (`ADMIN`, `USER`) validation for downstream services like `product-catalog`
- Runs on port `8081` by default (proxied via `/auth` from `product-catalog-ui`)

## Run Locally

```powershell
.\mvnw.cmd spring-boot:run
```

Ensure MySQL is running and configured in `src/main/resources/application.properties` (or via environment variables) before starting.

## Roadmap (In Progress)

- Redis-backed token revocation / session caching
- Consul service discovery registration
- Kafka user-event publishing
