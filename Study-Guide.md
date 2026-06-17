<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ERP Inventory API — Complete Study Guide</h1>
<blockquote>
<p><code>erp-inventory-api</code> | .NET 10 | Clean Architecture | PostgreSQL | Redis | Docker</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#1-project-overview">Project overview</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#2-clean-architecture">Clean Architecture</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#3-domain-layer">Domain layer</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#4-api-design">API design</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#5-jwt-authentication">JWT Authentication</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#6-custom-middleware-pipeline">Custom middleware pipeline</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#7-filtering-sorting--cursor-pagination">Filtering, sorting &amp; cursor pagination</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#8-redis-caching">Redis caching</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#9-docker">Docker</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#10-docker-compose">Docker Compose</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#11-openapi--scalar-setup-for-net-10">OpenAPI / Scalar setup for .NET 10</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#12-github-actions-ci">GitHub Actions CI</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#13-security-reference">Security reference</a></li>
<li><a href="https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#14-interview-qa">Interview Q&amp;A</a></li>
</ol>
<hr>
<h2>1. Project overview</h2>
<h3>What this API does</h3>
<p>A production-grade ERP (Enterprise Resource Planning) inventory management backend. Companies use it to track products, group them into categories, assign them to warehouses, and manage stock levels. Every operation is secured behind JWT authentication with role-based access control.</p>
<h3>Technology stack</h3>

Technology | Version | Purpose
-- | -- | --
.NET | 10 | Runtime and SDK
ASP.NET Core | 10 | Web framework — handles HTTP requests
Entity Framework Core | 10 | ORM — maps C# classes to PostgreSQL tables
PostgreSQL | 16 | Primary relational database
Redis | 7 | In-memory cache — speeds up repeated GET requests
Serilog | 10 | Structured logging with enrichers
Scalar | 2.13 | Interactive API documentation UI
Bogus | 35.6 | Fake data generation for seeding
Docker | — | Containerization
Docker Compose | — | Multi-container local environment
GitHub Actions | — | CI pipeline


<hr>
<h2>14. Interview Q&amp;A</h2>
<h3>Clean Architecture</h3>
<p><strong>Q: What is the Dependency Rule?</strong>
Every source code dependency must point inward toward higher-level policies. Domain knows nothing about Application. Application knows nothing about Infrastructure or API. If you find yourself referencing a database library from a service class, you've violated the Dependency Rule.</p>
<p><strong>Q: What is the Dependency Inversion Principle?</strong>
High-level modules should not depend on low-level modules. Both should depend on abstractions. <code>ProductService</code> depends on <code>IProductRepository</code> (abstraction in Application). <code>ProductRepository</code> implements <code>IProductRepository</code> (concrete in Infrastructure). Swapping the database means rewriting <code>ProductRepository</code> only — <code>ProductService</code> never changes.</p>
<p><strong>Q: Why are interfaces defined in Application and not Infrastructure?</strong>
If <code>IProductRepository</code> lived in Infrastructure, Application would need to reference Infrastructure to use it — creating an inward-pointing dependency violation. Interfaces in Application allow Infrastructure to implement them while Application remains independent.</p>
<p><strong>Q: What is the difference between <code>Scoped</code>, <code>Singleton</code>, and <code>Transient</code>?</strong>
<code>Singleton</code> — one instance for the entire application lifetime. Use for stateless, thread-safe services (Redis connection, cache service). <code>Scoped</code> — one instance per HTTP request. Use for EF Core <code>DbContext</code>, repositories, and services (not thread-safe, request-specific). <code>Transient</code> — new instance every injection. Use for lightweight, stateless utilities. Wrong lifetime causes bugs: a Singleton depending on a Scoped service creates a "captive dependency" — the Scoped service outlives its intended scope.</p>
<h3>API Design</h3>
<p><strong>Q: What is the difference between PUT and PATCH?</strong>
<code>PUT</code> replaces the entire resource. If you PUT without including a field, that field is set to null/default. <code>PATCH</code> partially updates — only the provided fields change. This project uses <code>PUT</code> for simplicity, requiring the full object on update. <code>PATCH</code> with JSON Patch (RFC 6902) is more correct for large entities.</p>
<p><strong>Q: What is <code>[ApiController]</code> and what does it enable?</strong>
<code>[ApiController]</code> is an attribute that enables several automatic behaviors in ASP.NET Core: automatic HTTP 400 response when model validation fails (no need to check <code>ModelState.IsValid</code>), automatic binding inference (<code>[FromBody]</code> for complex types, <code>[FromRoute]</code> for route params, <code>[FromQuery]</code> for simple types), and automatic ProblemDetails formatting for errors. Without it, you'd write this boilerplate in every action.</p>
<p><strong>Q: What is the difference between <code>IActionResult</code> and <code>ActionResult&lt;T&gt;</code>?</strong>
<code>IActionResult</code> is untyped — the compiler doesn't know what's in the response body. <code>ActionResult&lt;T&gt;</code> is typed — the compiler knows the success response type, which helps OpenAPI generate accurate schemas. <code>ActionResult&lt;ProductResponseDto&gt;</code> tells Scalar that a 200 response contains a <code>ProductResponseDto</code>.</p>
<p><strong>Q: What is model binding?</strong>
Model binding is ASP.NET Core's process of mapping HTTP request data (route values, query string, body) to action method parameters. When you declare <code>[FromQuery] ProductQueryParams queryParams</code>, ASP.NET Core automatically reads each property from the query string — <code>?pageSize=20&amp;sortBy=price</code> maps to <code>queryParams.PageSize = 20</code> and <code>queryParams.SortBy = "price"</code>.</p>
<h3>JWT</h3>
<p><strong>Q: What is the difference between authentication and authorization?</strong>
Authentication answers "who are you?" — validates identity via JWT signature, expiry, and claims. Authorization answers "what can you do?" — checks the established identity against required roles or policies. <code>UseAuthentication</code> sets <code>HttpContext.User</code>. <code>UseAuthorization</code> checks <code>HttpContext.User</code> against <code>[Authorize]</code> attributes. Authentication must run first.</p>
<p><strong>Q: Can someone read the JWT payload?</strong>
Yes — the payload is Base64URL encoded, not encrypted. Anyone who intercepts the token can decode and read the claims. Never put sensitive data (passwords, credit card numbers, PII) in JWT claims. The signature only proves the token hasn't been tampered with — it doesn't hide the content. For encrypted tokens, use JWE (JSON Web Encryption).</p>
<p><strong>Q: How would you implement token refresh?</strong>
Issue two tokens on login: a short-lived access token (15 minutes) and a long-lived refresh token (7 days, stored in HttpOnly cookie to prevent XSS). Client uses the access token for API calls. When it expires, the client calls <code>POST /api/auth/refresh</code> with the refresh token. Server validates it, checks it's not revoked (Redis/DB lookup), issues a new access token. On logout, invalidate the refresh token. Limits exposure window to 15 minutes if an access token is stolen.</p>
<p><strong>Q: What is the <code>jti</code> claim used for?</strong>
JWT ID — a unique GUID per token. The foundation for token revocation: store revoked <code>jti</code> values in Redis with TTL equal to remaining token lifetime. On each request, check Redis for the <code>jti</code> before accepting the token. Without <code>jti</code>, you cannot revoke individual tokens — every issued token is valid until expiry.</p>
<h3>Redis</h3>
<p><strong>Q: What is the cache-aside pattern?</strong>
The application manages the cache explicitly. On read: check cache first; if miss, query DB and store result in cache. On write: update DB first (source of truth), then invalidate related cache keys. The next read repopulates the cache with fresh data. Alternative patterns (write-through, read-through) handle cache population automatically but are more complex to implement.</p>
<p><strong>Q: Why invalidate cache instead of updating it on writes?</strong>
If you update the cache after writing to the DB and the cache write fails, you have stale data cached indefinitely. Invalidation is simpler: delete the key. If the delete fails, the cached entry will eventually expire via TTL. The worst case is serving slightly stale data for the TTL duration — acceptable for most use cases.</p>
<p><strong>Q: Why is <code>IConnectionMultiplexer</code> registered as Singleton?</strong>
<code>ConnectionMultiplexer</code> manages a connection pool to Redis. Creating TCP connections is expensive — this is a shared resource meant to be reused. The library is explicitly designed to be used as a singleton. A Scoped or Transient registration would create and destroy a new connection pool per request, which is extremely wasteful.</p>
<p><strong>Q: What happens if Redis goes down?</strong>
With graceful degradation (every operation in <code>try/catch</code>), the application continues working — requests fall through to PostgreSQL. Performance degrades (slower responses, higher DB load) but the API remains functional. Without graceful degradation, a Redis outage causes a cascading failure that takes down the API. Cache failures should never crash the application.</p>
<h3>Docker</h3>
<p><strong>Q: What is the difference between a Docker image and a container?</strong>
An image is a read-only template — a blueprint. A container is a running instance of that image. You can run many containers from one image. Like a class (image) and its instances (containers) in OOP.</p>
<p><strong>Q: What is a multi-stage Docker build?</strong>
A Dockerfile with multiple <code>FROM</code> instructions. Each stage can copy artifacts from previous stages. The final stage contains only what's needed to run the app — not the SDK used to build it. The .NET SDK is ~700MB; the ASP.NET runtime is ~200MB. Multi-stage builds produce much smaller, more secure images by excluding build tools from production.</p>
<p><strong>Q: What is a named volume and why is it needed?</strong>
A named volume is a Docker-managed storage area on the host that persists independently of containers. Without a volume, all data inside a container (like PostgreSQL's data files) is lost when the container is removed. <code>docker compose down</code> removes containers but preserves named volumes. <code>docker compose down -v</code> removes volumes too — wiping the database.</p>
<p><strong>Q: Why does <code>localhost</code> fail as a database hostname inside Docker?</strong>
Inside a container, <code>localhost</code> resolves to the container's own loopback interface. PostgreSQL is in a different container. Docker Compose creates a bridge network and registers each service name as a DNS hostname within that network. The API container resolves <code>postgres</code> to the PostgreSQL container's IP via Docker's internal DNS.</p>
<h3>Middleware</h3>
<p><strong>Q: What is <code>context.Response.HasStarted</code>?</strong>
A boolean that returns true when at least one byte of the response body has been written to the network. After this point, response headers are read-only — any attempt to set them throws <code>InvalidOperationException</code>. Streaming responses (OpenAPI JSON, file downloads) trigger <code>HasStarted</code> immediately on first write. Middleware that sets headers in <code>finally</code> blocks must check <code>HasStarted</code> first.</p>
<p><strong>Q: What is the Chain of Responsibility pattern?</strong>
A behavioral design pattern where a request passes through a chain of handlers. Each handler decides to process it, pass it on, or stop the chain. ASP.NET Core middleware is exactly this: each <code>InvokeAsync</code> receives <code>HttpContext</code> and a <code>RequestDelegate</code> to the next handler. Middleware can short-circuit by returning without calling <code>_next</code> — this is how auth middleware returns 401 without reaching the controller.</p>
<p><strong>Q: What is RFC 7807 ProblemDetails?</strong>
A standardized JSON format for HTTP error responses (RFC 7807). Instead of a bare <code>500</code> with no body, clients receive a machine-readable structure: <code>type</code> (URI identifying the error), <code>title</code> (human-readable summary), <code>status</code> (HTTP status code), <code>detail</code> (specific explanation), <code>instance</code> (the request URL that caused the error). Clients parse errors consistently. This project adds <code>correlationId</code> as an extension field.</p>
<h3>Cursor Pagination</h3>
<p><strong>Q: Why must cursor params be passed alongside all filter/sort params?</strong>
The cursor marks position within a specific ordered result set. <code>?sortBy=price&amp;cursor=abc</code> means "give me products after position <code>abc</code> in the price-sorted list." If you change to <code>?sortBy=name&amp;cursor=abc</code>, the cursor is invalid — <code>abc</code> is a position in a different ordered sequence. All pagination parameters must be consistent across pages.</p>
<p><strong>Q: What is deferred execution in EF Core?</strong>
LINQ queries in EF Core are not executed when they are written — they build an expression tree. The SQL is generated and sent to the database only when you enumerate the results (call <code>ToListAsync()</code>, <code>FirstOrDefaultAsync()</code>, etc.). This allows you to compose queries incrementally — add <code>Where()</code>, <code>OrderBy()</code>, <code>Take()</code> conditionally — and the database receives one optimized query rather than multiple round trips.</p>
<p><strong>Q: What is <code>AsNoTracking()</code> and when should you use it?</strong>
EF Core's change tracker keeps a snapshot of every loaded entity to detect modifications for <code>SaveChanges()</code>. <code>AsNoTracking()</code> skips this — entities are loaded but not tracked. Use it for any read-only query where you don't intend to update the data. Reduces memory usage and query overhead, especially significant for large result sets like paginated lists.</p></body></html><!--EndFragment-->
</body>
</html># ERP Inventory API — Complete Study Guide

> `erp-inventory-api` | .NET 10 | Clean Architecture | PostgreSQL | Redis | Docker

---

## Table of Contents

1. [[Project overview](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#1-project-overview)](#1-project-overview)
2. [[Clean Architecture](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#2-clean-architecture)](#2-clean-architecture)
3. [[Domain layer](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#3-domain-layer)](#3-domain-layer)
4. [[API design](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#4-api-design)](#4-api-design)
5. [[JWT Authentication](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#5-jwt-authentication)](#5-jwt-authentication)
6. [[Custom middleware pipeline](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#6-custom-middleware-pipeline)](#6-custom-middleware-pipeline)
7. [[Filtering, sorting & cursor pagination](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#7-filtering-sorting--cursor-pagination)](#7-filtering-sorting--cursor-pagination)
8. [[Redis caching](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#8-redis-caching)](#8-redis-caching)
9. [[Docker](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#9-docker)](#9-docker)
10. [[Docker Compose](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#10-docker-compose)](#10-docker-compose)
11. [[OpenAPI / Scalar setup for .NET 10](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#11-openapi--scalar-setup-for-net-10)](#11-openapi--scalar-setup-for-net-10)
12. [[GitHub Actions CI](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#12-github-actions-ci)](#12-github-actions-ci)
13. [[Security reference](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#13-security-reference)](#13-security-reference)
14. [[Interview Q&A](https://claude.ai/chat/9dd6f47c-2c8b-41ec-b6e8-21ee8f9ab374#14-interview-qa)](#14-interview-qa)

---

## 1. Project overview

### What this API does

A production-grade ERP (Enterprise Resource Planning) inventory management backend. Companies use it to track products, group them into categories, assign them to warehouses, and manage stock levels. Every operation is secured behind JWT authentication with role-based access control.

### Technology stack

| Technology | Version | Purpose |
|---|---|---|
| .NET | 10 | Runtime and SDK |
| ASP.NET Core | 10 | Web framework — handles HTTP requests |
| Entity Framework Core | 10 | ORM — maps C# classes to PostgreSQL tables |
| PostgreSQL | 16 | Primary relational database |
| Redis | 7 | In-memory cache — speeds up repeated GET requests |
| Serilog | 10 | Structured logging with enrichers |
| Scalar | 2.13 | Interactive API documentation UI |
| Bogus | 35.6 | Fake data generation for seeding |
| Docker | — | Containerization |
| Docker Compose | — | Multi-container local environment |
| GitHub Actions | — | CI pipeline |

### Feature checklist

- [x] Clean Architecture — strict layer separation
- [x] Full CRUD — Products, Categories, Warehouses
- [x] JWT Authentication — register, login, role-based authorization
- [x] Custom middleware — correlation ID, timing, exception handling, request logging
- [x] Filtering, sorting, cursor-based pagination on all entities
- [x] Redis caching — cache-aside pattern on all GET endpoints
- [x] OpenAPI / Scalar documentation
- [x] Database seeding — 500 products, 10 categories, 5 warehouses, 3 users
- [x] Docker Compose — API + PostgreSQL + Redis in one command
- [x] GitHub Actions CI — build + test on push to main
- [ ] Refresh tokens (planned)
- [ ] Azure deployment (planned)

### API endpoints

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create account, receive JWT |
| POST | `/api/auth/login` | Public | Login, receive JWT |
| GET | `/api/product` | JWT | Paginated, filtered, sorted products |
| GET | `/api/product/{id}` | JWT | Single product by ID |
| POST | `/api/product` | JWT | Create product |
| PUT | `/api/product/{id}` | JWT | Update product |
| DELETE | `/api/product/{id}` | JWT Admin | Delete product |
| GET | `/api/categories` | JWT | Paginated, filtered categories |
| GET | `/api/categories/{id}` | JWT | Single category |
| POST | `/api/categories` | JWT | Create category |
| PUT | `/api/categories/{id}` | JWT | Update category |
| DELETE | `/api/categories/{id}` | JWT Admin | Delete category |
| GET | `/api/warehouse` | JWT | Paginated, filtered warehouses |
| GET | `/api/warehouse/{id}` | JWT | Single warehouse |
| POST | `/api/warehouse` | JWT | Create warehouse |
| PUT | `/api/warehouse/{id}` | JWT | Update warehouse |
| DELETE | `/api/warehouse/{id}` | JWT Admin | Delete warehouse |
| GET | `/health` | Public | Health check — DB connectivity |

---

## 2. Clean Architecture

### What is Clean Architecture?

Clean Architecture is a software design philosophy introduced by Robert C. Martin (Uncle Bob) in 2012. The fundamental idea is that **business rules should not depend on frameworks, databases, UI, or any external agency**. The core of your application — the business logic — should be pure C# with no framework dependencies.

The architecture is organized in concentric circles. Dependencies only flow **inward** — outer layers know about inner layers, but inner layers know nothing about outer layers.

```
┌──────────────────────────────────────────┐
│              API Layer                   │  Controllers, Middleware, Program.cs
│   ┌──────────────────────────────────┐   │
│   │       Application Layer          │   │  Services, Interfaces, DTOs
│   │   ┌──────────────────────────┐   │   │
│   │   │   Infrastructure Layer   │   │   │  EF Core, Redis, External APIs
│   │   │   ┌──────────────────┐   │   │   │
│   │   │   │  Domain Layer    │   │   │   │  Entities, Value Objects
│   │   │   │  (no deps)       │   │   │   │
│   │   │   └──────────────────┘   │   │   │
│   │   └──────────────────────────┘   │   │
│   └──────────────────────────────────┘   │
└──────────────────────────────────────────┘
```

### The four layers explained

**Domain Layer** — the heart of the application. Contains entities (`Product`, `Category`, `Warehouse`, `User`) and `BaseEntity`. Has zero external dependencies — no NuGet packages, no framework references. Pure C# classes that represent business concepts.

**Application Layer** — defines what the system can do. Contains service interfaces (`IProductService`), repository interfaces (`IProductRepository`), DTOs, query params, and business logic in service implementations. Depends only on Domain. Knows nothing about databases or HTTP.

**Infrastructure Layer** — implements how things are done. Contains EF Core `AppDbContext`, repository implementations, `AuthService`, `CacheService`. This is where SQL queries, Redis calls, and database connections live. Depends on Application (to implement its interfaces) and Domain (to use entities).

**API Layer** — the delivery mechanism. Contains controllers, middleware, `Program.cs`, and OpenAPI transformers. Wires everything together via dependency injection. Depends on Application (to call services) and Infrastructure (to register implementations).

### The Dependency Rule enforced via .csproj references

```
Domain.csproj        → no references
Application.csproj   → <ProjectReference to Domain />
Infrastructure.csproj → <ProjectReference to Application />, Domain
API.csproj           → <ProjectReference to Application />, Infrastructure
```

If you accidentally try to reference Infrastructure from Application, the build fails. The project structure enforces the architecture.

### Why does this matter in interviews?

**Testability** — `ProductService` depends on `IProductRepository`. In unit tests you inject a mock. No database required, tests run in milliseconds.

**Replaceability** — swap PostgreSQL for SQL Server by rewriting `ProductRepository`. The service layer never changes. Swap Redis for Memcached by rewriting `CacheService`. The service layer never changes.

**Separation of concerns** — a controller's job is to receive HTTP and return HTTP. A service's job is to execute business logic. A repository's job is to talk to the database. Each layer has one reason to change.

**The D in SOLID** — Dependency Inversion Principle. High-level modules (services) depend on abstractions (interfaces). Low-level modules (repositories) implement those abstractions. Neither depends on the other directly.

### Project folder structure

```
erp-inventory-api/
├── ERPInventoryApi.Domain/
│   ├── Common/
│   │   └── BaseEntity.cs
│   └── Entities/
│       ├── Product.cs
│       ├── Category.cs
│       ├── Warehouse.cs
│       └── User.cs
│
├── ERPInventoryApi.Application/
│   ├── DTOs/
│   │   ├── Auth/
│   │   │   ├── LoginRequest.cs
│   │   │   ├── RegisterRequest.cs
│   │   │   └── AuthResponse.cs
│   │   ├── Common/
│   │   │   └── PagedResult.cs
│   │   ├── Products/
│   │   │   ├── ProductRequestDto.cs
│   │   │   ├── ProductResponseDto.cs
│   │   │   └── ProductQueryParams.cs
│   │   ├── Categories/
│   │   │   ├── CategoryRequestDto.cs
│   │   │   ├── CategoryResponseDto.cs
│   │   │   └── CategoryQueryParams.cs
│   │   └── Warehouses/
│   │       ├── WarehouseRequestDto.cs
│   │       ├── WarehouseResponseDto.cs
│   │       └── WarehouseQueryParams.cs
│   ├── Helpers/
│   │   └── CacheKeys.cs
│   ├── Interfaces/
│   │   ├── IAuthService.cs
│   │   ├── ICacheService.cs
│   │   ├── IProductRepository.cs
│   │   ├── IProductService.cs
│   │   ├── ICategoryRepository.cs
│   │   ├── ICategoryService.cs
│   │   ├── IWarehouseRepository.cs
│   │   └── IWarehouseService.cs
│   └── Services/
│       ├── ProductService.cs
│       ├── CategoryService.cs
│       └── WarehouseService.cs
│
├── ERPInventoryApi.Infrastructure/
│   ├── Data/
│   │   └── AppDbContext.cs
│   ├── Repositories/
│   │   ├── ProductRepository.cs
│   │   ├── CategoryRepository.cs
│   │   └── WarehouseRepository.cs
│   └── Services/
│       ├── AuthService.cs
│       └── CacheService.cs
│
├── ERPInventoryApi.API/
│   ├── Controllers/
│   │   ├── AuthController.cs
│   │   ├── ProductController.cs
│   │   ├── CategoriesController.cs
│   │   └── WarehouseController.cs
│   ├── Infrastructure/
│   │   ├── OpenApi/
│   │   │   └── BearerSecuritySchemeTransformer.cs
│   │   └── Seeding/
│   │       └── DatabaseSeeder.cs
│   ├── Middleware/
│   │   ├── CorrelationIdMiddleware.cs
│   │   ├── RequestTimingMiddleware.cs
│   │   ├── GlobalExceptionMiddleware.cs
│   │   └── RequestLoggingMiddleware.cs
│   └── Program.cs
│
└── ERPInventoryApi.Tests/
```

---

## 3. Domain layer

### BaseEntity

Every entity inherits from `BaseEntity`:

```csharp
public abstract class BaseEntity
{
    public Guid Id { get; set; } = Guid.NewGuid();
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
}
```

**Why Guid over int for Id?**
- GUIDs can be generated in the application without a database roundtrip — important for offline scenarios and distributed systems
- No sequential guessing — `product/1`, `product/2` reveals business volume to competitors
- Safe to merge data from multiple databases — no ID collisions
- Downside: 16 bytes vs 4 bytes, slightly worse B-tree index performance — acceptable tradeoff for most APIs

**Why `DateTime.UtcNow` not `DateTime.Now`?**
`DateTime.Now` returns local time which varies by server timezone and daylight saving rules. If your server moves regions or daylight saving changes, stored times become inconsistent. `DateTime.UtcNow` is always unambiguous. The rule: store UTC always, convert to local time in the client/UI.

**Why `abstract`?**
You never instantiate `BaseEntity` directly — it only exists to be inherited. `abstract` enforces this at compile time.

### Product entity

```csharp
public class Product : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public string SKU { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
    public int ReorderPoint { get; set; }
    public Guid CategoryId { get; set; }
    public Guid WarehouseId { get; set; }
    public Category Category { get; set; } = null!;
    public Warehouse Warehouse { get; set; } = null!;
}
```

**Why `decimal` for Price and not `double`?**
`double` is IEEE 754 binary floating-point. It cannot represent `0.1` exactly in binary — the closest representable value is `0.1000000000000000055511151231...`. Arithmetic compounds the error: `0.1 + 0.2 = 0.30000000000000004` in binary floating point. For financial calculations this is unacceptable. `decimal` is a 128-bit base-10 type — it represents monetary values exactly. Always use `decimal` for money.

**What is SKU?**
Stock Keeping Unit. A unique alphanumeric identifier for a specific product variant. Example: `LAPTOP-DELL-XPS15-2024-BLK`. Used in warehouses for picking, inventory counts, and purchase orders.

**What is ReorderPoint?**
The stock level that triggers a reorder alert. When `StockQuantity <= ReorderPoint`, the system signals that more stock should be ordered. For example: if ReorderPoint is 20 and StockQuantity drops to 18, trigger a purchase order.

**What is a navigation property?**
`Category` and `Warehouse` are EF Core navigation properties. EF Core uses them to resolve foreign key relationships automatically. When you `Include(p => p.Category)` in a query, EF Core performs a JOIN and populates the `Category` property. Without `Include`, the property is null.

**What is `null!`?**
The null-forgiving operator. It tells the C# nullable analyzer "I know this looks like it could be null but I guarantee it won't be at runtime." EF Core populates navigation properties when loaded with `Include()`. Without `null!` the compiler would warn about uninitialized non-nullable reference types.

**Why `= string.Empty` on string properties?**
Without initialization, string properties would be null until set. With `= string.Empty` they default to `""`. This prevents null reference exceptions and aligns with C# 8+ nullable reference types — the compiler knows the property is never null.

---

## 4. API design

### REST principles

REST (Representational State Transfer) is an architectural style for designing networked APIs. Six constraints define a RESTful system:

**1. Client-Server** — the client and server are separate. The client handles UI, the server handles data. They communicate only over HTTP.

**2. Stateless** — each request contains everything needed to process it. The server stores no session state between requests. JWT enables this — the token carries identity.

**3. Cacheable** — responses declare whether they can be cached. Redis implements this at the application level in this project.

**4. Uniform Interface** — consistent conventions: resources are nouns, HTTP methods are verbs, status codes are standardized.

**5. Layered System** — the client doesn't know if it's talking to the real server or a load balancer or a cache. Each layer only knows the adjacent layer.

**6. Code on Demand (optional)** — servers can send executable code to clients. Rarely used.

### HTTP methods and what they mean

| Method | Purpose | Idempotent | Safe |
|---|---|---|---|
| GET | Read a resource | Yes | Yes |
| POST | Create a resource | No | No |
| PUT | Replace a resource entirely | Yes | No |
| PATCH | Partially update a resource | Yes | No |
| DELETE | Remove a resource | Yes | No |

**Idempotent** means calling the operation multiple times produces the same result as calling it once. `DELETE /product/123` twice — the product is gone either way.

**Safe** means the operation has no side effects — it only reads, never modifies.

### HTTP status codes used in this project

| Code | Meaning | When used |
|---|---|---|
| 200 OK | Success | GET, PUT succeed |
| 201 Created | Resource created | POST succeed (ideally) |
| 204 No Content | Success, no body | DELETE succeed |
| 400 Bad Request | Client sent invalid data | Validation failure, bad request body |
| 401 Unauthorized | Not authenticated | Missing or invalid JWT |
| 403 Forbidden | Authenticated but not authorized | Valid JWT but wrong role |
| 404 Not Found | Resource doesn't exist | `GetById` with unknown ID |
| 409 Conflict | State conflict | Duplicate username on register |
| 500 Internal Server Error | Server bug | Unhandled exception |

### URL naming conventions

```
# Collections — plural nouns
GET  /api/product          ← get all products
POST /api/product          ← create a product

# Specific resource — noun + ID
GET    /api/product/{id}   ← get one product
PUT    /api/product/{id}   ← update one product
DELETE /api/product/{id}   ← delete one product

# Filtering via query params — never in the path
GET /api/product?categoryId=xxx&minPrice=100&sortBy=price
```

**Why nouns not verbs?**
Bad: `GET /api/getProducts`, `POST /api/createProduct`
Good: `GET /api/product`, `POST /api/product`
The HTTP method IS the verb. The URL should be the resource name only.

### DTOs — Data Transfer Objects

DTOs are classes that define what data crosses the API boundary. They are separate from domain entities for three reasons:

**Security** — the `User` entity has `PasswordHash`. You never want that in an API response. The `AuthResponse` DTO includes only `Token`, `Username`, `Role`, `ExpiresAt`.

**Versioning** — you can change your database schema (entity) without breaking the API contract (DTO) — or vice versa.

**Shape** — the API response shape may differ from the database shape. `ProductResponseDto` includes `CategoryName` and `WarehouseName` (from navigation properties) which don't exist as columns on the products table.

### Request DTOs (input)

```csharp
// What the client sends to create/update
public record ProductRequestDto(
    string Name,
    string SKU,
    string Description,
    decimal Price,
    int StockQuantity,
    int ReorderPoint,
    Guid CategoryId,
    Guid WarehouseId
);
```

### Response DTOs (output)

```csharp
// What the client receives back — enriched with related data
public record ProductResponseDto(
    Guid Id,
    string Name,
    string SKU,
    string Description,
    decimal Price,
    int StockQuantity,
    int ReorderPoint,
    Guid CategoryId,
    string CategoryName,     // resolved from navigation property
    Guid WarehouseId,
    string WarehouseName,    // resolved from navigation property
    DateTime CreatedAt,
    DateTime UpdatedAt
);
```

**Why `record` not `class`?**
C# records are immutable by default and have value-based equality. Two `ProductResponseDto` instances with the same property values are considered equal. They also generate `ToString()` automatically. For DTOs that are just data carriers with no behavior, `record` is the right choice.

### Controller anatomy

```csharp
[ApiController]           // enables automatic model validation, binding, ProblemDetails
[Route("api/[controller]")] // route = "api/product" (controller name minus "Controller")
[Authorize]               // all actions require valid JWT unless overridden
public class ProductController : ControllerBase  // ControllerBase = no View support
{
    private readonly IProductService _productService;

    // Constructor injection — ASP.NET Core DI resolves IProductService automatically
    public ProductController(IProductService productService)
        => _productService = productService;

    [HttpGet]
    [ProducesResponseType(typeof(PagedResult<ProductResponseDto>), 200)]
    public async Task<IActionResult> GetAll([FromQuery] ProductQueryParams queryParams)
    {
        var result = await _productService.GetPagedAsync(queryParams);
        return Ok(result);  // 200 + JSON body
    }

    [HttpGet("{id:guid}")]
    public async Task<IActionResult> GetById(Guid id)
    {
        var result = await _productService.GetByIdAsync(id);
        return result is null ? NotFound() : Ok(result);
    }

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] ProductRequestDto dto)
    {
        var result = await _productService.CreateAsync(dto);
        return Ok(result);
    }

    [HttpPut("{id:guid}")]
    public async Task<IActionResult> Update(Guid id, [FromBody] ProductRequestDto dto)
    {
        var result = await _productService.UpdateAsync(id, dto);
        return Ok(result);
    }

    [HttpDelete("{id:guid}")]
    [Authorize(Roles = "Admin")]  // override — only Admins can delete
    public async Task<IActionResult> Delete(Guid id)
    {
        await _productService.DeleteAsync(id);
        return NoContent();  // 204
    }
}
```

**`[ApiController]`** — enables several automatic behaviors: automatic HTTP 400 for invalid model state, automatic binding from route/query/body based on parameter type, automatic ProblemDetails formatting for errors.

**`ControllerBase` vs `Controller`** — `ControllerBase` is for API-only controllers with no Razor view support. `Controller` inherits from `ControllerBase` and adds view-related methods (`View()`, `ViewBag`, etc.). Always use `ControllerBase` for REST APIs.

**`[FromQuery]` vs `[FromBody]` vs `[FromRoute]`** — these tell ASP.NET Core where to bind the parameter from. `[FromQuery]` reads from `?key=value` in the URL. `[FromBody]` deserializes the request body as JSON. `[FromRoute]` reads from `{id}` in the URL template. `[ApiController]` infers these automatically for simple types but being explicit is clearer.

### Dependency Injection in ASP.NET Core

DI is a design pattern where objects receive their dependencies from an external source rather than creating them. ASP.NET Core has a built-in IoC (Inversion of Control) container.

**Three lifetimes:**

| Lifetime | Created | Disposed | Use for |
|---|---|---|---|
| `Singleton` | Once on startup | App shutdown | Stateless services, Redis connection |
| `Scoped` | Once per HTTP request | End of request | Database context, repositories, services |
| `Transient` | Every injection | After use | Lightweight stateless utilities |

```csharp
// In Program.cs
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddSingleton<IConnectionMultiplexer>(...);  // Redis — one connection pool
builder.Services.AddSingleton<ICacheService, CacheService>();
```

**Why is `AppDbContext` Scoped?**
EF Core's `DbContext` tracks entity changes within a unit of work (one request). It is not thread-safe — sharing one context across concurrent requests causes race conditions. Scoped lifetime means one context per request, disposed at request end. All repositories in the same request share the same context and the same transaction.

**Why is `IConnectionMultiplexer` Singleton?**
`ConnectionMultiplexer` from StackExchange.Redis manages a connection pool to Redis. Creating connections is expensive. One pool shared across all requests is the correct pattern — the library is designed for this.

---

## 5. JWT Authentication

### What is JWT?

JSON Web Token (RFC 7519) is a compact, self-contained string for securely transmitting claims between parties. Unlike sessions, the server stores nothing — the token itself carries all information needed to verify identity.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9         ← Header (Base64URL)
.eyJzdWIiOiJ1c2VyLWd1aWQiLCJyb2xlIjoiQWRtaW4ifQ==  ← Payload (Base64URL)
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c        ← Signature (HMAC-SHA256)
```

**Header** — algorithm and token type: `{ "alg": "HS256", "typ": "JWT" }`

**Payload** — claims (data about the user): `{ "sub": "user-guid", "role": "Admin", "exp": 1234567890 }`

**Signature** — `HMAC-SHA256(Base64URL(header) + "." + Base64URL(payload), secretKey)`. Only the server knows the secret, so only the server can produce a valid signature. Anyone can read the payload but cannot forge a new one without the key.

### Stateless vs stateful authentication

| | Sessions (stateful) | JWT (stateless) |
|---|---|---|
| Server stores | Session data in memory/DB | Nothing |
| Client stores | Session ID cookie | JWT token |
| Scalability | Hard — all servers share session store | Easy — any server validates any token |
| Revocation | Instant — delete the session | Hard — valid until expiry |
| Horizontal scaling | Requires sticky sessions or shared store | Trivial |

### Token flow

```
1. POST /api/auth/register or /api/auth/login
2. AuthService validates credentials
3. Server builds Claims array (sub, unique_name, role, jti)
4. Server signs the JWT with secret key using HS256
5. Server returns { token, username, role, expiresAt }
6. Client stores token (localStorage or memory)
7. Client sends: Authorization: Bearer <token> on every request
8. ASP.NET Core JwtBearerHandler validates signature, expiry, issuer, audience
9. Sets HttpContext.User (ClaimsPrincipal) if valid
10. [Authorize] checks the principal against required roles
```

### Claims used

| Claim | Key | Value | Purpose |
|---|---|---|---|
| Subject | `sub` | User GUID | Uniquely identifies the user |
| Username | `unique_name` | "faizan" | Display purposes |
| Role | `role` | "Admin" / "User" | `[Authorize(Roles = "Admin")]` |
| JWT ID | `jti` | New GUID | Foundation for token revocation |

### Password hashing

Passwords are stored as `Base64(salt):Base64(SHA256(salt + passwordBytes))`.

```csharp
private static string HashPassword(string password)
{
    var salt = RandomNumberGenerator.GetBytes(16);  // 16 random bytes
    var saltedPassword = salt.Concat(Encoding.UTF8.GetBytes(password)).ToArray();
    var hash = SHA256.HashData(saltedPassword);
    return $"{Convert.ToBase64String(salt)}:{Convert.ToBase64String(hash)}";
}

private static bool VerifyPassword(string password, string storedHash)
{
    var parts        = storedHash.Split(':');
    var salt         = Convert.FromBase64String(parts[0]);
    var expectedHash = Convert.FromBase64String(parts[1]);
    var actualHash   = SHA256.HashData(salt.Concat(Encoding.UTF8.GetBytes(password)).ToArray());
    return CryptographicOperations.FixedTimeEquals(actualHash, expectedHash);
}
```

**Why salt?** Without a salt, two users with the same password produce the same hash. An attacker with a precomputed table of common password hashes (rainbow table) can instantly reverse the hash. A random salt makes every hash unique, defeating rainbow tables.

**Why `FixedTimeEquals`?** A naive `==` exits on the first mismatched byte, leaking timing information. An attacker measuring response times can determine how many leading bytes match, gradually reconstructing the hash. `FixedTimeEquals` always compares every byte in constant time.

**Production note:** SHA-256 is fast — a GPU processes billions per second. BCrypt and Argon2 are deliberately slow (configurable work factor) and memory-hard (resist GPU parallelism). Use them in production.

### Token validation parameters

```csharp
new TokenValidationParameters
{
    ValidateIssuer           = true,   // must be from "ERPInventoryApi"
    ValidateAudience         = true,   // must be for "ERPInventoryApiClients"
    ValidateLifetime         = true,   // must not be expired
    ValidateIssuerSigningKey = true,   // signature must match our secret
    ValidIssuer              = "ERPInventoryApi",
    ValidAudience            = "ERPInventoryApiClients",
    IssuerSigningKey         = new SymmetricSecurityKey(secretKeyBytes),
    ClockSkew                = TimeSpan.Zero  // no grace period
}
```

**`ClockSkew`** — by default ASP.NET Core allows 5-minute clock skew: a token that expired 4 minutes ago is still accepted, compensating for server clock drift in distributed systems. `TimeSpan.Zero` enforces strict expiry. Correct for NTP-synchronized servers.

### Generating the secret key

```powershell
# PowerShell — 64 cryptographically random bytes → Base64
$bytes = New-Object byte[] 64
[System.Security.Cryptography.RandomNumberGenerator]::Fill($bytes)
[Convert]::ToBase64String($bytes)
```

HS256 requires minimum 32 bytes (256 bits). 64 bytes gives extra margin. Store in `appsettings.Development.json` locally, Azure Key Vault in production.

---

## 6. Custom middleware pipeline

### What is middleware?

Middleware is software that intercepts HTTP requests and responses as they pass through the ASP.NET Core pipeline. Each middleware component:
- Receives `HttpContext` (the request + response)
- Does something before calling `_next`
- Calls `await _next(context)` to pass to the next component
- Does something after `_next` returns (on the response path)
- Or short-circuits by returning without calling `_next`

This is the **Chain of Responsibility** design pattern.

```csharp
public class ExampleMiddleware
{
    private readonly RequestDelegate _next;

    public ExampleMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        // --- BEFORE: runs on the way IN (request) ---
        Console.WriteLine("Before");

        await _next(context);  // call next middleware

        // --- AFTER: runs on the way BACK (response) ---
        Console.WriteLine("After");
    }
}
```

### Pipeline order

```
Request  ──► Correlation ──► Timing ──► Exception ──► Logging ──► Auth ──► Controller
Response ◄── Correlation ◄── Timing ◄── Exception ◄── Logging ◄── Auth ◄── Controller
```

**Why this exact order:**
- `CorrelationId` first — every subsequent log line carries the trace ID
- `RequestTiming` second — clock starts before any other work, even error handling
- `GlobalException` third — wraps everything below, catching all unhandled exceptions
- `RequestLogging` fourth — logs both successful and error responses
- `Authentication` before `Authorization` — establish identity before checking permissions

### CorrelationIdMiddleware

**Purpose:** Attach a unique trace ID to every request so you can find all log lines for one request across thousands of log entries.

**Key behaviors:**
- Reads `X-Correlation-Id` header from the incoming request. Uses it if present (distributed tracing from upstream services), generates a new `Guid` if absent.
- Stores in `context.Items["X-Correlation-Id"]` — accessible by controllers and `GlobalExceptionMiddleware`.
- Uses `Response.OnStarting` callback to add the ID to response headers — fires at the last safe moment before headers are sent.
- Wraps pipeline in `logger.BeginScope` — Serilog adds the ID to every log entry automatically.

**Why `Response.OnStarting` not direct assignment?**
Headers become read-only once the first byte of the response body is written. `OnStarting` is a callback queue that fires synchronously just before streaming begins — the last safe moment to set headers.

### RequestTimingMiddleware

**Purpose:** Measure request duration. Log slow requests as warnings. Add `X-Response-Time-Ms` header.

```csharp
public async Task InvokeAsync(HttpContext context)
{
    var sw = Stopwatch.StartNew();
    try
    {
        await _next(context);
    }
    finally
    {
        sw.Stop();
        if (!context.Response.HasStarted)  // ← critical guard
        {
            context.Response.Headers["X-Response-Time-Ms"] = sw.ElapsedMilliseconds.ToString();
        }
        var level = sw.ElapsedMilliseconds > 1000 ? LogLevel.Warning : LogLevel.Information;
        _logger.Log(level, "Request {Method} {Path} completed in {Elapsed}ms", ...);
    }
}
```

**`context.Response.HasStarted`** — returns true when at least one byte of the response body has been written to the network. After this point headers are read-only. Streaming endpoints (OpenAPI JSON, file downloads) trigger this immediately. Without the guard you get `InvalidOperationException: Headers are read-only, response has already started`.

**Why `try/finally` not `try/catch`?** `finally` guarantees the timing log is written whether the request succeeds or throws. `catch` would swallow exceptions meant for `GlobalExceptionMiddleware`.

### GlobalExceptionMiddleware

**Purpose:** Single catch-all that converts every unhandled exception into a structured RFC 7807 ProblemDetails JSON response. Without it, ASP.NET Core returns an HTML error page.

```csharp
var (statusCode, title) = exception switch
{
    UnauthorizedAccessException => (401, "Unauthorized"),
    InvalidOperationException   => (400, "Bad request"),
    KeyNotFoundException        => (404, "Not found"),
    _                          => (500, "An unexpected error occurred")
};
```

**ProblemDetails (RFC 7807):**
```json
{
  "type": "https://httpstatuses.com/400",
  "title": "Bad request",
  "status": 400,
  "detail": "Username 'faizan' is already taken.",
  "instance": "/api/auth/register",
  "correlationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

Clients parse errors consistently without string matching. The `correlationId` lets support teams find every log line for the failing request.

### RequestLoggingMiddleware

**Purpose:** Log request bodies, safe headers, and response bodies for debugging and audit.

**`EnableBuffering()`** — `HttpRequest.Body` is forward-only by default. Read it once and it's consumed. `EnableBuffering()` swaps it for a seekable `FileBufferingReadStream`. After reading, reset `Body.Position = 0` so the controller receives the full body.

**Response capture pattern:**
```csharp
var originalBody = context.Response.Body;
var memoryStream = new MemoryStream();          // no "await using" — controlled disposal
context.Response.Body = memoryStream;
try
{
    await _next(context);
    // read and log memoryStream
    memoryStream.Position = 0;
    await memoryStream.CopyToAsync(originalBody);
}
finally
{
    context.Response.Body = originalBody;        // restore BEFORE disposing
    await memoryStream.DisposeAsync();
}
```

**Why restore before disposing?** If an exception propagates to `GlobalExceptionMiddleware`, it writes to `context.Response.Body`. If that's still pointing at the disposed `MemoryStream`, you get `ObjectDisposedException`. Restoring the original stream first ensures the exception handler always has a valid stream.

**Sensitive headers never logged:** `Authorization`, `Cookie`, `X-Api-Key` — tokens in log files are a security incident.

---

## 7. Filtering, sorting & cursor pagination

### Why cursor pagination over offset?

**Offset pagination** (`?page=3&pageSize=20`) skips rows:
```sql
SELECT * FROM products ORDER BY created_at DESC OFFSET 40 LIMIT 20
```
Problems: O(n) cost that grows with page depth; unstable under concurrent writes (inserted rows shift positions, causing skipped or duplicated results).

**Cursor pagination** (`?cursor=last-seen-id`) seeks by position:
```sql
SELECT * FROM products WHERE created_at < :last_seen_value ORDER BY created_at DESC LIMIT 21
```
Benefits: O(log n) index seek regardless of depth; stable under concurrent writes.

### ProductQueryParams

```csharp
public class ProductQueryParams
{
    public Guid? Cursor { get; set; }          // null = first page

    private int _pageSize = 10;
    public int PageSize                         // clamped 1-50
    {
        get => _pageSize;
        set => _pageSize = value > 50 ? 50 : value < 1 ? 1 : value;
    }

    // Filters
    public Guid? CategoryId { get; set; }
    public Guid? WarehouseId { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public string? Search { get; set; }        // Name, SKU, Description

    // Sorting
    public string SortBy { get; set; } = "createdat";
    public string SortOrder { get; set; } = "desc";
}
```

**Why clamp PageSize?** Without a maximum, `?pageSize=1000000` triggers a massive database query. Clamping to 50 protects the database.

### The `pageSize + 1` trick

```csharp
var items = await query.Take(q.PageSize + 1).ToListAsync();

var hasNextPage = items.Count > q.PageSize;
if (hasNextPage) items.RemoveAt(items.Count - 1); // remove the extra

return new PagedResult<Product>
{
    Items      = items,
    NextCursor = hasNextPage ? items[^1].Id : null
};
```

Fetch one extra item. If you received it, more pages exist. The last real item's ID becomes the cursor. One query — no `COUNT(*)` needed.

### The tiebreaker

```csharp
query = query.ThenBy(p => p.Id);
```

If ten products share the same price and you sort by price, the database can return them in any order — differing between page 1 and page 2 queries, causing duplicates or skipped rows. `Id` is unique and stable, providing deterministic ordering when the primary sort field has ties.

### Cursor WHERE clause

```csharp
// Price ascending — give me products AFTER the cursor
query = query.Where(p =>
    p.Price > cursorItem.Price ||
    (p.Price == cursorItem.Price && p.Id > cursorItem.Id));
```

"Products with a higher price than the cursor, OR at the same price but with a later Id." Handles ties in the sort field correctly.

### PagedResult response

```json
{
  "items": [
    { "id": "abc...", "name": "Dell XPS 15", "price": 1299.99 },
    { "id": "def...", "name": "Logitech MX Keys", "price": 99.99 }
  ],
  "nextCursor": "def...",
  "hasNextPage": true,
  "count": 2
}
```

Client gets the next page with: `GET /api/product?cursor=def...&pageSize=20&sortBy=price&sortOrder=asc`

**The cursor must be passed alongside all original filter/sort params.** The cursor only marks position within a specific ordered result set — changing the sort order invalidates the cursor.

### EF Core LINQ filtering

```csharp
// Filters are applied conditionally — only if the param has a value
if (q.CategoryId.HasValue)
    query = query.Where(p => p.CategoryId == q.CategoryId.Value);

if (!string.IsNullOrWhiteSpace(q.Search))
{
    var search = q.Search.Trim().ToLower();
    query = query.Where(p =>
        p.Name.ToLower().Contains(search) ||
        p.SKU.ToLower().Contains(search) ||
        p.Description.ToLower().Contains(search));
}
```

EF Core translates this to parameterized SQL at query execution time. No SQL is sent to the database until `ToListAsync()` is called — this is called **deferred execution**.

**Production note on search:** `LIKE '%term%'` with a leading wildcard cannot use a B-tree index — it does a full table scan. For large datasets use PostgreSQL full-text search (`tsvector`/`tsquery`) or Elasticsearch.

### `AsNoTracking()`

```csharp
var items = await query.AsNoTracking().Take(q.PageSize + 1).ToListAsync();
```

EF Core's change tracker keeps a snapshot of every loaded entity to detect modifications for `SaveChanges()`. `AsNoTracking()` skips this overhead — entities are not tracked. Use it for any read-only query. Reduces memory usage and improves query performance, especially for large result sets.

---

## 8. Redis caching

### What is Redis?

Redis (Remote Dictionary Server) is an open-source, in-memory key-value data store. It stores data in RAM which makes reads 10-100x faster than disk-based databases. It supports:
- Strings, hashes, lists, sets, sorted sets
- TTL (Time to Live) — keys automatically expire
- Pub/Sub messaging
- Atomic operations

Redis is single-threaded for command execution — this eliminates concurrency bugs without locks and is why Redis is extremely fast.

### What is StackExchange.Redis?

The .NET client library for Redis. The `IConnectionMultiplexer` manages a connection pool to Redis. It is designed to be shared as a singleton — creating connections is expensive, reusing a pool is efficient.

```csharp
// Program.cs — register as Singleton
builder.Services.AddSingleton<IConnectionMultiplexer>(
    ConnectionMultiplexer.Connect("redis:6379"));
```

### Cache-aside pattern

The application manages the cache explicitly. The database is always the source of truth.

```
READ:
  1. Check Redis for key
  2a. HIT  → deserialize and return (no DB query)
  2b. MISS → query PostgreSQL
           → serialize result
           → store in Redis with TTL
           → return result

WRITE (create/update/delete):
  1. Write to PostgreSQL first (source of truth)
  2. Invalidate related Redis keys
  3. Next read repopulates cache from fresh DB data
```

**Why invalidate instead of update?** If the Redis write fails after the DB write succeeds, you have stale data cached. Invalidation is simpler and safer: delete the key, next read fetches fresh data.

### CacheService implementation

```csharp
public async Task<T?> GetAsync<T>(string key)
{
    try
    {
        var value = await _db.StringGetAsync(key);
        if (!value.HasValue) return default;  // cache MISS
        return JsonSerializer.Deserialize<T>(value!, JsonOptions);
    }
    catch (Exception ex)
    {
        // Cache failure must never crash the application
        _logger.LogWarning(ex, "Cache GET failed for {Key} — falling through to DB", key);
        return default;
    }
}
```

**Graceful degradation** — every Redis operation is in `try/catch`. If Redis goes down, the application continues working — just slower, hitting the database directly. This is the correct production behavior.

### Cache key design

```csharp
public static class CacheKeys
{
    // Prefixes — used for bulk invalidation
    public const string ProductsPrefix   = "products:";
    public const string CategoriesPrefix = "categories:";
    public const string WarehousesPrefix = "warehouses:";

    // Single item keys
    public static string ProductById(Guid id)   => $"products:single:{id}";
    public static string CategoryById(Guid id)  => $"categories:single:{id}";
    public static string WarehouseById(Guid id) => $"warehouses:single:{id}";

    // Paged query keys — encode all params that affect results
    public static string ProductsPaged(ProductQueryParams q)
        => $"products:paged:cursor={q.Cursor}:size={q.PageSize}:cat={q.CategoryId}:" +
           $"wh={q.WarehouseId}:min={q.MinPrice}:max={q.MaxPrice}:" +
           $"search={q.Search}:sortBy={q.SortBy}:sortOrder={q.SortOrder}";
}
```

**Why encode all params in the key?** `GET /api/product?pageSize=10` and `GET /api/product?pageSize=10&categoryId=xxx` return different results. Each unique combination of params needs its own cache entry. If the key doesn't include `categoryId`, the first call caches all products and the second call returns the wrong data.

### Cache invalidation on writes

```csharp
// In ProductService.CreateAsync / UpdateAsync / DeleteAsync:
await _cache.RemoveAsync(CacheKeys.ProductById(id));         // remove specific item
await _cache.RemoveByPrefixAsync(CacheKeys.ProductsPrefix);  // remove all paged results
```

`RemoveByPrefixAsync` uses Redis `SCAN` with a pattern to find all matching keys, then deletes them in bulk. This is why prefix-based key naming is important.

### TTL strategy

| Cache entry | TTL | Reason |
|---|---|---|
| Paged results | 5 minutes | Frequently changing (new products, updates) |
| Single item | 10 minutes | Less frequently changing |
| Categories list | 15 minutes | Rarely changes |

**Why not cache forever?** Data becomes stale. A product's stock quantity changes — the cached version shows the old value. TTL provides an automatic safety net even if invalidation fails.

### Verifying cache hits in logs

```
# First request — MISS, hits PostgreSQL
[DBG] Cache MISS: products:paged:cursor=:size=10:...
[INF] Executed DbCommand (24ms) SELECT * FROM products ...

# Second identical request — HIT, no SQL
[DBG] Cache HIT: products:paged:cursor=:size=10:...
# No DbCommand log — served from Redis
```

### Redis CLI — useful commands for debugging

```bash
# Connect to Redis inside the container
docker exec -it erp_redis redis-cli

# List all product cache keys
KEYS products:*

# See a specific key's value
GET products:single:some-guid

# Check a key's remaining TTL (in seconds)
TTL products:paged:cursor=:size=10:...

# Manually delete a key
DEL products:single:some-guid

# Flush all keys (nuclear option — clears entire cache)
FLUSHALL

# Monitor all Redis commands in real time
MONITOR
```

---

## 9. Docker

### What is Docker?

Docker is a platform for building, shipping, and running applications in **containers**. A container is a lightweight, isolated environment that includes everything needed to run an application: code, runtime, system libraries, and configuration.

### Containers vs Virtual Machines

| | Virtual Machine | Container |
|---|---|---|
| Isolation | Full OS virtualization | Process-level isolation |
| Size | Gigabytes | Megabytes |
| Startup | Minutes | Seconds |
| Resource usage | High — each VM has its own OS | Low — shared host OS kernel |
| Portability | Limited | High — runs identically everywhere |

A VM virtualizes hardware and runs a full OS. A container virtualizes the OS and shares the host kernel. Containers are faster, lighter, and more portable.

### Core Docker concepts

**Image** — a read-only template containing the application and all its dependencies. Built from a `Dockerfile`. An image is like a class in OOP.

**Container** — a running instance of an image. Like an object instantiated from a class. You can run multiple containers from the same image.

**Dockerfile** — a text file with instructions to build an image. Each instruction creates a layer.

**Registry** — a storage and distribution system for images. Docker Hub is the public registry. Azure Container Registry (ACR) is a private registry.

**Volume** — persistent storage that survives container restarts. Without volumes, all data inside a container is lost when it stops.

**Network** — Docker's virtual network that allows containers to communicate. On the same network, containers resolve each other by service name.

### Dockerfile for .NET 10

```dockerfile
# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Copy project files and restore dependencies
COPY ["ERPInventoryApi.API/ERPInventoryApi.API.csproj", "ERPInventoryApi.API/"]
COPY ["ERPInventoryApi.Application/ERPInventoryApi.Application.csproj", "ERPInventoryApi.Application/"]
COPY ["ERPInventoryApi.Domain/ERPInventoryApi.Domain.csproj", "ERPInventoryApi.Domain/"]
COPY ["ERPInventoryApi.Infrastructure/ERPInventoryApi.Infrastructure.csproj", "ERPInventoryApi.Infrastructure/"]
RUN dotnet restore "ERPInventoryApi.API/ERPInventoryApi.API.csproj"

# Copy everything and build
COPY . .
WORKDIR "/src/ERPInventoryApi.API"
RUN dotnet build -c Release -o /app/build

# Stage 2: Publish
FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

# Stage 3: Runtime (smallest possible image)
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
EXPOSE 8080
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "ERPInventoryApi.API.dll"]
```

**Multi-stage build** — uses three FROM instructions. The final image contains only the runtime and published output — not the SDK (which is ~700MB). This produces a much smaller final image (~200MB vs ~900MB).

**Why copy `.csproj` files first and restore before copying source?**
Docker caches each layer. If source files change but `.csproj` files don't, Docker reuses the cached `dotnet restore` layer. This dramatically speeds up rebuilds — the package restore step (which downloads NuGet packages) is only rerun when dependencies change.

### Essential Docker commands

```bash
# Build an image from the current directory
docker build -t erp-api:latest .

# Run a container from an image
docker run -p 5000:8080 erp-api:latest

# Run in background (detached mode)
docker run -d -p 5000:8080 erp-api:latest

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# View container logs
docker logs erp_api
docker logs -f erp_api        # follow (live tail)

# Execute a command inside a running container
docker exec -it erp_api bash
docker exec -it erp_redis redis-cli

# Stop a container
docker stop erp_api

# Remove a container
docker rm erp_api

# List images
docker images

# Remove an image
docker rmi erp-api:latest

# Remove all stopped containers, unused images, networks
docker system prune
```

### Docker image layers

Every instruction in a Dockerfile creates a layer. Layers are cached and reused:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0  # Layer 1 — base image
WORKDIR /app                                # Layer 2
COPY --from=publish /app/publish .          # Layer 3 — your app
ENTRYPOINT [...]                            # Layer 4
```

If Layer 3 changes (your code), only Layer 3 and above are rebuilt. Layers 1 and 2 are reused from cache. This is why ordering matters — put things that change least frequently at the top.

---

## 10. Docker Compose

### What is Docker Compose?

Docker Compose is a tool for defining and running multi-container applications. You describe the entire application stack in a single `docker-compose.yml` file and manage it with one command.

Without Compose you'd manually run:
```bash
docker network create erp_network
docker run -d --name erp_postgres --network erp_network ...
docker run -d --name erp_redis --network erp_network ...
docker run -d --name erp_api --network erp_network -p 5000:8080 ...
```

With Compose:
```bash
docker compose up --build
```

### docker-compose.yml explained

```yaml
services:

  api:
    build:
      context: .                           # build context = current directory
      dockerfile: ERPInventoryApi.API/Dockerfile
    container_name: erp_api
    ports:
      - "5000:8080"                        # host:container
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
    depends_on:
      postgres:
        condition: service_healthy         # wait for postgres health check
      redis:
        condition: service_healthy
    networks:
      - erp_network

  postgres:
    image: postgres:16                     # official PostgreSQL image
    container_name: erp_postgres
    environment:
      POSTGRES_DB: erp_inventory
      POSTGRES_USER: erp_user
      POSTGRES_PASSWORD: erp_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data  # persist DB across restarts
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U erp_user -d erp_inventory"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - erp_network

  redis:
    image: redis:7-alpine                  # alpine = minimal Linux image
    container_name: erp_redis
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - erp_network

volumes:
  postgres_data:                           # named volume — persists data

networks:
  erp_network:
    driver: bridge                         # default Docker network driver
```

### Key concepts explained

**`ports: "5000:8080"`** — port mapping: `host_port:container_port`. The .NET app listens on 8080 inside the container (`ASPNETCORE_HTTP_PORTS=8080`). You access it at `localhost:5000` on your machine.

**`depends_on: condition: service_healthy`** — the API container waits until PostgreSQL passes its health check before starting. Without this, the API starts while the database is still initializing and the first requests fail with `connection refused`.

**`healthcheck`** — Docker periodically runs the test command inside the container. `pg_isready` exits 0 when PostgreSQL accepts connections. `redis-cli ping` returns `PONG` when Redis is ready.

**`volumes: postgres_data`** — named volume. PostgreSQL stores data in `/var/lib/postgresql/data` inside the container. Without a volume, this directory is part of the container filesystem — deleted when the container is removed. A named volume persists independently of the container.

**`networks: erp_network`** — all three containers share this bridge network. Docker's internal DNS resolves service names to container IPs. The API reaches PostgreSQL at hostname `postgres` and Redis at `redis`.

**Why `localhost` fails inside Docker:** Inside a container, `localhost` resolves to the container's own loopback adapter (`127.0.0.1`), not the host machine. PostgreSQL is in a different container. Use the service name: `Host=postgres` in the connection string.

### Docker Compose commands

```bash
# Start all services (use cached images)
docker compose up

# Start all services AND rebuild images from current code
docker compose up --build

# Start in background
docker compose up --build -d

# Stop all services (containers remain)
docker stop erp_api erp_postgres erp_redis

# Stop and remove containers (volumes preserved)
docker compose down

# Stop, remove containers AND volumes (wipes database)
docker compose down -v

# View logs for all services
docker compose logs

# Follow logs for specific service
docker compose logs -f api

# Rebuild only (don't start)
docker compose build

# List running services
docker compose ps

# Execute command in a running service
docker compose exec api bash
docker compose exec redis redis-cli
```

**Always use `--build` during development.** `docker compose up` without `--build` runs the last built image — it will not pick up code changes made since the last build.

### ASPNETCORE_ENVIRONMENT

Controls which `appsettings.{Environment}.json` file is loaded and which code paths run:

```csharp
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();           // only expose docs in Development
    app.MapScalarApiReference();
}
```

In Docker, set via:
```yaml
environment:
  - ASPNETCORE_ENVIRONMENT=Development
```

Without this, the default is `Production` — `MapOpenApi()` never runs and Scalar shows an empty document.

### Database seeding

The `DatabaseSeeder` runs automatically on startup in Development:

```csharp
if (app.Environment.IsDevelopment())
{
    using var scope  = app.Services.CreateScope();
    var db           = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    var seederLogger = scope.ServiceProvider.GetRequiredService<ILogger<Program>>();
    await DatabaseSeeder.SeedAsync(db, seederLogger);
}
```

`SeedAsync` calls `MigrateAsync()` first — applying any pending EF Core migrations automatically on startup. Then checks if data exists and skips if already seeded.

**Seeded data:**
- 3 users: `admin` / `Admin@1234` (Admin role), `faizan` / `User@1234` (User role)
- 10 categories: Laptops, Monitors, Keyboards, etc.
- 5 warehouses: random realistic names and addresses
- 500 products: spread across categories and warehouses, varied prices

---

## 11. OpenAPI / Scalar setup for .NET 10

### What is OpenAPI?

OpenAPI (formerly Swagger) is a standard specification for describing REST APIs in machine-readable JSON. Tools read the spec and generate interactive documentation where developers can test endpoints in the browser without writing any code.

### .NET 10 breaking changes from .NET 9

`Microsoft.OpenApi 2.x` (shipped with .NET 10) removed:
- `OpenApiSecurityScheme.Reference` property
- `OpenApiReference` class
- `ReferenceType` enum
- `SecuritySchemes` dictionary type changed from `Dictionary<string, OpenApiSecurityScheme>` to `Dictionary<string, IOpenApiSecurityScheme>`

**Replacement:**
```csharp
// .NET 9 (broken in .NET 10)
new OpenApiSecurityScheme { Reference = new OpenApiReference { Id = "Bearer", Type = ReferenceType.SecurityScheme } }

// .NET 10 correct
new OpenApiSecuritySchemeReference("Bearer", document)
```

### BearerSecuritySchemeTransformer

```csharp
internal sealed class BearerSecuritySchemeTransformer(
    IAuthenticationSchemeProvider authenticationSchemeProvider)  // primary constructor injection
    : IOpenApiDocumentTransformer
{
    public async Task TransformAsync(
        OpenApiDocument document,
        OpenApiDocumentTransformerContext context,
        CancellationToken cancellationToken)
    {
        var schemes = await authenticationSchemeProvider.GetAllSchemesAsync();

        if (schemes.Any(s => s.Name == "Bearer"))
        {
            document.Components ??= new OpenApiComponents();
            document.Components.SecuritySchemes ??= new Dictionary<string, IOpenApiSecurityScheme>();

            document.Components.SecuritySchemes["Bearer"] = new OpenApiSecurityScheme
            {
                Type         = SecuritySchemeType.Http,
                Scheme       = "bearer",
                BearerFormat = "JWT",
                In           = ParameterLocation.Header,
                Description  = "Enter your JWT token. Get one from POST /api/auth/login"
            };

            document.Security ??= new List<OpenApiSecurityRequirement>();
            document.Security.Add(new OpenApiSecurityRequirement
            {
                [new OpenApiSecuritySchemeReference("Bearer", document)] = []
            });
        }
    }
}
```

### Testing flow in Scalar

1. `POST /api/auth/register` — `{ "username": "faizan", "password": "Test@1234", "role": "Admin" }`
2. Copy the `token` from the response
3. Click **Authorize** in Scalar — paste token (Scalar adds `Bearer ` automatically)
4. `GET /api/product?pageSize=10` — should return 200 with paginated data
5. Try filters: `GET /api/product?search=laptop&sortBy=price&sortOrder=asc`
6. Remove auth and retry any endpoint — should return 401

---

## 12. GitHub Actions CI

### What is CI/CD?

**CI (Continuous Integration)** — automatically build and test code on every commit. Catch broken builds and failing tests immediately rather than at deployment time.

**CD (Continuous Delivery/Deployment)** — automatically deploy code to staging or production after CI passes. This project currently has CI; CD to Azure is planned.

### What is GitHub Actions?

GitHub Actions is GitHub's built-in CI/CD platform. Workflows are defined in YAML files in `.github/workflows/`. They run on GitHub's hosted servers (runners) triggered by events like pushes or pull requests. Free for public repos; limited free minutes for private repos.

### Core concepts

**Workflow** — a YAML file in `.github/workflows/`. Defines the entire automation.

**Event** — what triggers the workflow: `push`, `pull_request`, `schedule`, `workflow_dispatch` (manual).

**Job** — a group of steps that run on the same runner. Multiple jobs run in parallel by default.

**Step** — a single task within a job. Either a shell command (`run:`) or a prebuilt action (`uses:`).

**Runner** — the virtual machine that executes the workflow. `ubuntu-latest`, `windows-latest`, `macos-latest`.

**Action** — a reusable unit of automation. `actions/checkout@v4` clones the repo. `actions/setup-dotnet@v4` installs .NET.

### The CI workflow

```yaml
name: CI

on:
  push:
    branches: [ main ]        # trigger on push to main
  pull_request:
    branches: [ main ]        # trigger on PRs targeting main

jobs:
  build-and-test:
    runs-on: ubuntu-latest    # use GitHub's Ubuntu runner

    steps:
      - name: Checkout code
        uses: actions/checkout@v4     # clone the repo

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'   # install .NET 10

      - name: Restore dependencies
        run: dotnet restore           # download NuGet packages

      - name: Build
        run: dotnet build --no-restore --configuration Release

      - name: Test
        run: dotnet test --no-build --configuration Release --verbosity normal
```

**`--no-restore`** — build step skips restore because it already ran. Avoids redundant NuGet downloads.

**`--no-build`** — test step skips build because the binary from the previous step already exists.

**`--configuration Release`** — build in Release mode (optimized, no debug symbols) — same as production.

### Why `pull_request` trigger?

When a developer opens a PR to merge into `main`, GitHub Actions runs the workflow on the PR's code before it's merged. The PR shows a green checkmark (CI passed) or red X (CI failed). You can configure branch protection rules to prevent merging if CI fails — mandatory quality gate.

### Status badge

Add to your README to show CI status:
```markdown
![CI](https://github.com/faizkhan005/erp-inventory-api/actions/workflows/ci.yml/badge.svg)
```

---

## 13. Security reference

| Concern | This project | Production recommendation |
|---|---|---|
| Secret key | `appsettings.Development.json` | Azure Key Vault |
| Password hashing | SHA-256 + random 16-byte salt | BCrypt or Argon2 |
| Token lifetime | 60 minutes | 15 minutes + refresh token |
| Token revocation | None — stateless | Redis blocklist on `jti` |
| Clock skew | `TimeSpan.Zero` | Keep at zero |
| Sensitive log headers | Authorization, Cookie filtered | Audit logging + SIEM |
| OpenAPI docs | Development only | Never expose in production |
| HTTPS | Dev only | `UseHttpsRedirection()` + HSTS |
| CORS | Not configured | Explicit origin allowlist |
| Rate limiting | Not configured | `AddRateLimiter()` in .NET 7+ |
| Input validation | `[ApiController]` model binding | FluentValidation for complex rules |

---

## 14. Interview Q&A

### Clean Architecture

**Q: What is the Dependency Rule?**
Every source code dependency must point inward toward higher-level policies. Domain knows nothing about Application. Application knows nothing about Infrastructure or API. If you find yourself referencing a database library from a service class, you've violated the Dependency Rule.

**Q: What is the Dependency Inversion Principle?**
High-level modules should not depend on low-level modules. Both should depend on abstractions. `ProductService` depends on `IProductRepository` (abstraction in Application). `ProductRepository` implements `IProductRepository` (concrete in Infrastructure). Swapping the database means rewriting `ProductRepository` only — `ProductService` never changes.

**Q: Why are interfaces defined in Application and not Infrastructure?**
If `IProductRepository` lived in Infrastructure, Application would need to reference Infrastructure to use it — creating an inward-pointing dependency violation. Interfaces in Application allow Infrastructure to implement them while Application remains independent.

**Q: What is the difference between `Scoped`, `Singleton`, and `Transient`?**
`Singleton` — one instance for the entire application lifetime. Use for stateless, thread-safe services (Redis connection, cache service). `Scoped` — one instance per HTTP request. Use for EF Core `DbContext`, repositories, and services (not thread-safe, request-specific). `Transient` — new instance every injection. Use for lightweight, stateless utilities. Wrong lifetime causes bugs: a Singleton depending on a Scoped service creates a "captive dependency" — the Scoped service outlives its intended scope.

### API Design

**Q: What is the difference between PUT and PATCH?**
`PUT` replaces the entire resource. If you PUT without including a field, that field is set to null/default. `PATCH` partially updates — only the provided fields change. This project uses `PUT` for simplicity, requiring the full object on update. `PATCH` with JSON Patch (RFC 6902) is more correct for large entities.

**Q: What is `[ApiController]` and what does it enable?**
`[ApiController]` is an attribute that enables several automatic behaviors in ASP.NET Core: automatic HTTP 400 response when model validation fails (no need to check `ModelState.IsValid`), automatic binding inference (`[FromBody]` for complex types, `[FromRoute]` for route params, `[FromQuery]` for simple types), and automatic ProblemDetails formatting for errors. Without it, you'd write this boilerplate in every action.

**Q: What is the difference between `IActionResult` and `ActionResult<T>`?**
`IActionResult` is untyped — the compiler doesn't know what's in the response body. `ActionResult<T>` is typed — the compiler knows the success response type, which helps OpenAPI generate accurate schemas. `ActionResult<ProductResponseDto>` tells Scalar that a 200 response contains a `ProductResponseDto`.

**Q: What is model binding?**
Model binding is ASP.NET Core's process of mapping HTTP request data (route values, query string, body) to action method parameters. When you declare `[FromQuery] ProductQueryParams queryParams`, ASP.NET Core automatically reads each property from the query string — `?pageSize=20&sortBy=price` maps to `queryParams.PageSize = 20` and `queryParams.SortBy = "price"`.

### JWT

**Q: What is the difference between authentication and authorization?**
Authentication answers "who are you?" — validates identity via JWT signature, expiry, and claims. Authorization answers "what can you do?" — checks the established identity against required roles or policies. `UseAuthentication` sets `HttpContext.User`. `UseAuthorization` checks `HttpContext.User` against `[Authorize]` attributes. Authentication must run first.

**Q: Can someone read the JWT payload?**
Yes — the payload is Base64URL encoded, not encrypted. Anyone who intercepts the token can decode and read the claims. Never put sensitive data (passwords, credit card numbers, PII) in JWT claims. The signature only proves the token hasn't been tampered with — it doesn't hide the content. For encrypted tokens, use JWE (JSON Web Encryption).

**Q: How would you implement token refresh?**
Issue two tokens on login: a short-lived access token (15 minutes) and a long-lived refresh token (7 days, stored in HttpOnly cookie to prevent XSS). Client uses the access token for API calls. When it expires, the client calls `POST /api/auth/refresh` with the refresh token. Server validates it, checks it's not revoked (Redis/DB lookup), issues a new access token. On logout, invalidate the refresh token. Limits exposure window to 15 minutes if an access token is stolen.

**Q: What is the `jti` claim used for?**
JWT ID — a unique GUID per token. The foundation for token revocation: store revoked `jti` values in Redis with TTL equal to remaining token lifetime. On each request, check Redis for the `jti` before accepting the token. Without `jti`, you cannot revoke individual tokens — every issued token is valid until expiry.

### Redis

**Q: What is the cache-aside pattern?**
The application manages the cache explicitly. On read: check cache first; if miss, query DB and store result in cache. On write: update DB first (source of truth), then invalidate related cache keys. The next read repopulates the cache with fresh data. Alternative patterns (write-through, read-through) handle cache population automatically but are more complex to implement.

**Q: Why invalidate cache instead of updating it on writes?**
If you update the cache after writing to the DB and the cache write fails, you have stale data cached indefinitely. Invalidation is simpler: delete the key. If the delete fails, the cached entry will eventually expire via TTL. The worst case is serving slightly stale data for the TTL duration — acceptable for most use cases.

**Q: Why is `IConnectionMultiplexer` registered as Singleton?**
`ConnectionMultiplexer` manages a connection pool to Redis. Creating TCP connections is expensive — this is a shared resource meant to be reused. The library is explicitly designed to be used as a singleton. A Scoped or Transient registration would create and destroy a new connection pool per request, which is extremely wasteful.

**Q: What happens if Redis goes down?**
With graceful degradation (every operation in `try/catch`), the application continues working — requests fall through to PostgreSQL. Performance degrades (slower responses, higher DB load) but the API remains functional. Without graceful degradation, a Redis outage causes a cascading failure that takes down the API. Cache failures should never crash the application.

### Docker

**Q: What is the difference between a Docker image and a container?**
An image is a read-only template — a blueprint. A container is a running instance of that image. You can run many containers from one image. Like a class (image) and its instances (containers) in OOP.

**Q: What is a multi-stage Docker build?**
A Dockerfile with multiple `FROM` instructions. Each stage can copy artifacts from previous stages. The final stage contains only what's needed to run the app — not the SDK used to build it. The .NET SDK is ~700MB; the ASP.NET runtime is ~200MB. Multi-stage builds produce much smaller, more secure images by excluding build tools from production.

**Q: What is a named volume and why is it needed?**
A named volume is a Docker-managed storage area on the host that persists independently of containers. Without a volume, all data inside a container (like PostgreSQL's data files) is lost when the container is removed. `docker compose down` removes containers but preserves named volumes. `docker compose down -v` removes volumes too — wiping the database.

**Q: Why does `localhost` fail as a database hostname inside Docker?**
Inside a container, `localhost` resolves to the container's own loopback interface. PostgreSQL is in a different container. Docker Compose creates a bridge network and registers each service name as a DNS hostname within that network. The API container resolves `postgres` to the PostgreSQL container's IP via Docker's internal DNS.

### Middleware

**Q: What is `context.Response.HasStarted`?**
A boolean that returns true when at least one byte of the response body has been written to the network. After this point, response headers are read-only — any attempt to set them throws `InvalidOperationException`. Streaming responses (OpenAPI JSON, file downloads) trigger `HasStarted` immediately on first write. Middleware that sets headers in `finally` blocks must check `HasStarted` first.

**Q: What is the Chain of Responsibility pattern?**
A behavioral design pattern where a request passes through a chain of handlers. Each handler decides to process it, pass it on, or stop the chain. ASP.NET Core middleware is exactly this: each `InvokeAsync` receives `HttpContext` and a `RequestDelegate` to the next handler. Middleware can short-circuit by returning without calling `_next` — this is how auth middleware returns 401 without reaching the controller.

**Q: What is RFC 7807 ProblemDetails?**
A standardized JSON format for HTTP error responses (RFC 7807). Instead of a bare `500` with no body, clients receive a machine-readable structure: `type` (URI identifying the error), `title` (human-readable summary), `status` (HTTP status code), `detail` (specific explanation), `instance` (the request URL that caused the error). Clients parse errors consistently. This project adds `correlationId` as an extension field.

### Cursor Pagination

**Q: Why must cursor params be passed alongside all filter/sort params?**
The cursor marks position within a specific ordered result set. `?sortBy=price&cursor=abc` means "give me products after position `abc` in the price-sorted list." If you change to `?sortBy=name&cursor=abc`, the cursor is invalid — `abc` is a position in a different ordered sequence. All pagination parameters must be consistent across pages.

**Q: What is deferred execution in EF Core?**
LINQ queries in EF Core are not executed when they are written — they build an expression tree. The SQL is generated and sent to the database only when you enumerate the results (call `ToListAsync()`, `FirstOrDefaultAsync()`, etc.). This allows you to compose queries incrementally — add `Where()`, `OrderBy()`, `Take()` conditionally — and the database receives one optimized query rather than multiple round trips.

**Q: What is `AsNoTracking()` and when should you use it?**
EF Core's change tracker keeps a snapshot of every loaded entity to detect modifications for `SaveChanges()`. `AsNoTracking()` skips this — entities are loaded but not tracked. Use it for any read-only query where you don't intend to update the data. Reduces memory usage and query overhead, especially significant for large result sets like paginated lists.