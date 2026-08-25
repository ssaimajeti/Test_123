# AGENTS.md — E-commerce Platform Service

## 1. Stack

| Technology | Role |
|---|---|
| **Spring Boot 3.x** | Core backend microservices — auth, product catalog, order management |
| **Node.js 20 LTS + Express 4.x** | Shopping cart service, session middleware, lightweight API gateway |
| **Python 3.12 + FastAPI** | Search indexing service, recommendation engine, background workers |
| **React.js 18 + Vite** | Frontend SPA — product browsing, cart UI, user account pages |
| **MongoDB 7.x** | Document store for product catalog, cart state, user profiles |
| **Redis 7.x** | Session cache, cart TTL storage, rate-limiting, pub/sub for cart events |
| **MySQL 8.x** | Relational store for orders, payments, user credentials |
| **Mongoose** | ODM for Node.js ↔ MongoDB |
| **Spring Data JPA + Hibernate** | ORM for Spring Boot ↔ MySQL |
| **Motor (async)** | Python async driver for MongoDB |
| **Celery + Redis** | Python background task queue |
| **JWT (jjwt / jsonwebtoken / PyJWT)** | Stateless auth tokens across all services |
| **Nginx** | Reverse proxy, static asset serving, upstream routing |
| **Docker + Docker Compose** | Local orchestration of all services |
| **GitHub Actions** | CI/CD pipeline |
| **Jest / JUnit 5 / pytest** | Unit and integration testing per service |

---

## 2. Project Structure

```
ecommerce-platform/
│
├── AGENTS.md                          # This file
├── tasks.md                           # Agent-generated task checklist (created before coding)
├── docker-compose.yml                 # Orchestrates all services locally
├── docker-compose.override.yml        # Local dev overrides (ports, volumes, hot-reload)
├── .env.example                       # Master env variable template (no secrets)
├── .github/
│   └── workflows/
│       ├── ci.yml                     # Main CI pipeline
│       └── pr-checks.yml             # Lint + test on every PR
│
├── nginx/
│   ├── nginx.conf                     # Upstream routing rules
│   └── Dockerfile                     # Nginx image build
│
├── services/
│
│   ├── auth-service/                  # Spring Boot — user registration, login, JWT issuance
│   │   ├── Dockerfile
│   │   ├── pom.xml
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/ecommerce/auth/
│   │       │   │   ├── AuthServiceApplication.java
│   │       │   │   ├── config/
│   │       │   │   │   ├── SecurityConfig.java
│   │       │   │   │   └── JwtConfig.java
│   │       │   │   ├── controller/
│   │       │   │   │   └── AuthController.java
│   │       │   │   ├── service/
│   │       │   │   │   ├── AuthService.java
│   │       │   │   │   └── UserService.java
│   │       │   │   ├── repository/
│   │       │   │   │   └── UserRepository.java
│   │       │   │   ├── model/
│   │       │   │   │   └── User.java
│   │       │   │   ├── dto/
│   │       │   │   │   ├── LoginRequest.java
│   │       │   │   │   ├── RegisterRequest.java
│   │       │   │   │   └── AuthResponse.java
│   │       │   │   ├── exception/
│   │       │   │   │   └── GlobalExceptionHandler.java
│   │       │   │   └── util/
│   │       │   │       └── JwtUtil.java
│   │       │   └── resources/
│   │       │       ├── application.yml
│   │       │       └── application-test.yml
│   │       └── test/
│   │           └── java/com/ecommerce/auth/
│   │               ├── controller/AuthControllerTest.java
│   │               ├── service/AuthServiceTest.java
│   │               └── repository/UserRepositoryTest.java
│   │
│   ├── product-service/               # Spring Boot — product CRUD, category management
│   │   ├── Dockerfile
│   │   ├── pom.xml
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/ecommerce/product/
│   │       │   │   ├── ProductServiceApplication.java
│   │       │   │   ├── controller/
│   │       │   │   │   └── ProductController.java
│   │       │   │   ├── service/
│   │       │   │   │   └── ProductService.java
│   │       │   │   ├── repository/
│   │       │   │   │   └── ProductRepository.java   # Spring Data MongoDB
│   │       │   │   ├── model/
│   │       │   │   │   └── Product.java
│   │       │   │   ├── dto/
│   │       │   │   │   ├── ProductRequest.java
│   │       │   │   │   └── ProductResponse.java
│   │       │   │   └── exception/
│   │       │   │       └── GlobalExceptionHandler.java
│   │       │   └── resources/
│   │       │       ├── application.yml
│   │       │       └── application-test.yml
│   │       └── test/
│   │           └── java/com/ecommerce/product/
│   │               ├── controller/ProductControllerTest.java
│   │               └── service/ProductServiceTest.java
│   │
│   ├── cart-service/                  # Node.js + Express — cart CRUD, price calculations
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   ├── package-lock.json
│   │   ├── .eslintrc.json
│   │   ├── .prettierrc
│   │   ├── jest.config.js
│   │   └── src/
│   │       ├── index.js               # Express app entry point
│   │       ├── app.js                 # App factory (testable, no listen call)
│   │       ├── config/
│   │       │   ├── db.js              # MongoDB/Mongoose connection
│   │       │   └── redis.js           # Redis client setup
│   │       ├── routes/
│   │       │   └── cartRoutes.js
│   │       ├── controllers/
│   │       │   └── cartController.js
│   │       ├── services/
│   │       │   ├── cartService.js     # Business logic, cart calculations
│   │       │   └── pricingService.js  # Discount, tax, total computation
│   │       ├── models/
│   │       │   └── Cart.js            # Mongoose schema
│   │       ├── middleware/
│   │       │   ├── authMiddleware.js  # JWT verification
│   │       │   └── errorHandler.js
│   │       └── utils/
│   │           └── cartHelpers.js
│   └── tests/
│       ├── unit/
│       │   ├── cartService.test.js
│       │   └── pricingService.test.js
│       └── integration/
│           └── cartRoutes.test.js
│
│   ├── search-service/                # Python + FastAPI — product search, filtering
│   │   ├── Dockerfile
│   │   ├── requirements.txt
│   │   ├── requirements-dev.txt
│   │   ├── pyproject.toml
│   │   ├── .flake8
│   │   └── app/
│   │       ├── main.py                # FastAPI app factory
│   │       ├── api/
│   │       │   └── v1/
│   │       │       └── search.py      # Search endpoints
│   │       ├── services/
│   │       │   └── search_service.py  # Query building, result ranking
│   │       ├── repositories/
│   │       │   └── product_repository.py  # Motor async MongoDB queries
│   │       ├── models/
│   │       │   └── product.py         # Pydantic models
│   │       ├── core/
│   │       │   ├── config.py          # Settings via pydantic-settings
│   │       │   └── dependencies.py    # FastAPI DI providers
│   │       └── workers/
│   │           ├── celery_app.py      # Celery instance
│   │           └── index_worker.py    # Background indexing tasks
│   └── tests/
│       ├── unit/
│       │   └── test_search_service.py
│       └── integration/
│           └── test_search_routes.py
│
│   └── frontend/                      # React 18 + Vite — SPA
│       ├── Dockerfile
│       ├── package.json
│       ├── package-lock.json
│       ├── vite.config.js
│       ├── .eslintrc.json
│       ├── .prettierrc
│       ├── index.html
│       └── src/
│           ├── main.jsx               # React entry point
│           ├── App.jsx
│           ├── api/
│           │   ├── authApi.js         # Axios calls to auth-service
│           │   ├── productApi.js
│           │   └── cartApi.js
│           ├── components/
│           │   ├── auth/
│           │   │   ├── LoginForm.jsx
│           │   │   └── RegisterForm.jsx
│           │   ├── product/
│           │   │   ├── ProductCard.jsx
│           │   │   ├── ProductList.jsx
│           │   │   └── ProductSearch.jsx
│           │   └── cart/
│           │       ├── CartItem.jsx
│           │       ├── CartSummary.jsx
│           │       └── CartDrawer.jsx
│           ├── pages/
│           │   ├── HomePage.jsx
│           │   ├── ProductPage.jsx
│           │   ├── CartPage.jsx
│           │   └── AuthPage.jsx
│           ├── store/
│           │   ├── authSlice.js       # Redux Toolkit slice
│           │   ├── cartSlice.js
│           │   └── store.js
│           ├── hooks/
│           │   ├── useAuth.js
│           │   └── useCart.js
│           └── utils/
│               └── formatters.js
│       └── src/__tests__/
│           ├── components/
│           │   └── CartItem.test.jsx
│           └── pages/
│               └── CartPage.test.jsx
│
├── shared/
│   └── contracts/                     # Shared API contract types (JSON Schema)
│       ├── user.schema.json
│       ├── product.schema.json
│       └── cart.schema.json
│
└── scripts/
    ├── seed-db.js                     # MongoDB seed script
    ├── seed-mysql.sql                 # MySQL schema + seed data
    └── healthcheck.sh                 # Checks all service /health endpoints
```

---

## 3. Required Workflow

The agent **must** follow these steps in order. Do not skip or reorder.

### Step 1 — Read All Specifications
- Read every file in `docs/` and `specs/` if present.
- Read `AGENTS.md` (this file) in full before writing any code.
- Identify all service boundaries, data contracts, and cross-service dependencies.

### Step 2 — Create `tasks.md`
- Create `tasks.md` at the repository root before writing any implementation code.
- Structure it as a checklist grouped by service: `auth-service`, `product-service`, `cart-service`, `search-service`, `frontend`, `infra`.
- Each task must be atomic (one logical unit of work), marked `[ ]` initially.
- Include tasks for: scaffolding, model/schema creation, service logic, controller/route, tests, Dockerfile, and CI.
- Example format:
  ```markdown
  ## auth-service
  - [ ] Scaffold Spring Boot project with pom.xml dependencies
  - [ ] Create User JPA entity and UserRepository
  - [ ] Implement AuthService with register and login methods
  - [ ] Write JWT issuance and validation in JwtUtil
  - [ ] Implement AuthController with /auth/register and /auth/login
  - [ ] Write unit tests for AuthService (≥90% coverage)
  - [ ] Write integration tests for AuthController
  - [ ] Create Dockerfile
  ```
- Mark tasks `[x]` as each is completed.

### Step 3 — Implement Services in This Order
1. **Shared contracts** — define JSON schemas in `shared/contracts/`
2. **auth-service** — must be functional before any other service calls it
3. **product-service** — depends on MongoDB; no auth dependency at repo layer
4. **search-service** — depends on product data existing in MongoDB
5. **cart-service** — depends on auth JWT middleware and product data
6. **frontend** — implement after all backend APIs are defined
7. **Nginx config** — wire all upstreams last
8. **docker-compose.yml** — validate full stack starts cleanly

### Step 4 — Test Each Service Before Moving On
- Run the service's test suite to green before starting the next service.
- Do not proceed with a service that has failing tests.
- Validate coverage meets 90% threshold using the coverage tool for each stack.

### Step 5 — Integration Validation
- Run `docker-compose up --build` and confirm all containers reach healthy state.
- Execute `scripts/healthcheck.sh` — all `/health` endpoints must return `200`.
- Run cross-service integration tests if present.

### Step 6 — Final Checklist
- All `tasks.md` items are marked `[x]`.
- No hardcoded secrets anywhere in source files.
- All environment variables are documented in `.env.example`.
- `README.md` exists with local setup instructions.

---

## 4. Coding Conventions

### General (All Services)
- All environment-specific values must come from environment variables — never hardcode URLs, passwords, or keys.
- Every service must expose a `GET /health` endpoint returning `{ "status": "ok", "service": "<name>" }`.
- Inter-service communication uses JWT Bearer tokens in the `Authorization` header.
- Use semantic versioning for all API paths: `/api/v1/...`.
- Timestamps must be stored and transmitted as ISO 8601 UTC strings.

### Spring Boot (auth-service, product-service)
- Package structure: `com.ecommerce.<service-name>.<layer>` — layers are `controller`, `service`, `repository`, `model`, `dto`, `config`, `exception`, `util`.
- Class names: `PascalCase`. Method names: `camelCase`. Constants: `SCREAMING_SNAKE_CASE`.
- Use `@RestController` + `@RequestMapping("/api/v1/...")` on all controllers.
- DTOs must be Java Records where possible (Java 17+); use `@Valid` on all request bodies.
- Repository interfaces extend `JpaRepository` (MySQL) or `MongoRepository` (MongoDB) — no custom SQL unless necessary.
- All service methods must declare checked exceptions explicitly; use a `GlobalExceptionHandler` annotated with `@RestControllerAdvice`.
- Use constructor injection exclusively — no `@Autowired` on fields.
- `application.yml` is the only config file format; no `application.properties`.
- Sensitive values (passwords, JWT secret) must reference `${ENV_VAR_NAME}` placeholders.

### Node.js / Express (cart-service)