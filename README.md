# 🛒 eCommerce Microservices Platform

A production-grade, distributed eCommerce platform built with **.NET 8** following a **microservices architecture**. The system is composed of three independent domain services — **Products**, **Orders**, and **Users** — unified behind an **Ocelot API Gateway** and orchestrated via **Docker Compose** and **Kubernetes (AKS)**.

---

## 📐 Architecture Overview

```
                         ┌──────────────────────┐
                         │     API Gateway       │
                         │      (Ocelot)         │
                         │    Port: 5000         │
                         └──────┬───┬───┬────────┘
                                │   │   │
                ┌───────────────┘   │   └───────────────┐
                ▼                   ▼                   ▼
  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
  │    Products      │  │     Orders       │  │     Users        │
  │  Microservice    │  │  Microservice    │  │  Microservice    │
  │  Port: 8080      │  │  Port: 8080      │  │  Port: 9090      │
  └────────┬─────────┘  └───┬────┬────┬────┘  └────────┬─────────┘
           │                │    │    │                 │
           ▼                │    │    │                 ▼
  ┌──────────────┐          │    │    │        ┌──────────────┐
  │    MySQL     │          │    │    │        │  PostgreSQL  │
  │  Port: 3306  │          │    │    │        │  Port: 5432  │
  └──────────────┘          │    │    │        └──────────────┘
                            ▼    │    ▼
                  ┌────────────┐ │ ┌────────┐
                  │  MongoDB   │ │ │ Redis  │
                  │ Port: 27017│ │ │  6379  │
                  └────────────┘ │ └────────┘
                                 ▼
                         ┌──────────────┐
                         │   RabbitMQ   │
                         │  5672/15672  │
                         └──────────────┘
```

---

## 🏗️ Project Structure

```
microservices/
├── eCommerce.ProductServiceSolution/    # Products Microservice
│   ├── eCommerce.Api/                   # API layer (Minimal APIs)
│   │   ├── Endpoints/                   # Product endpoint definitions
│   │   ├── Middlewares/                 # Global exception handling
│   │   └── Dockerfile
│   ├── eCommerce.Products.BLL/          # Business Logic Layer
│   │   ├── Features/                    # CQRS Commands & Queries (MediatR)
│   │   ├── DTOs/                        # Data Transfer Objects
│   │   ├── Behaviors/                   # MediatR pipeline behaviors
│   │   ├── MappingProfiles/             # AutoMapper profiles
│   │   ├── RabbitMQ/                    # Message publisher
│   │   └── Configurations/              # FluentValidation configs
│   ├── eCommerce.Products.DAL/          # Data Access Layer
│   │   ├── Entities/                    # EF Core entity models
│   │   ├── Repositories/               # Repository implementations
│   │   └── Data/                        # DbContext configuration
│   ├── ProductUnitTests/                # Unit test project
│   ├── k8s/                             # Kubernetes deployment manifests
│   └── azure-pipelines.yml              # CI/CD pipeline
│
├── eCommerceSolution.OrdersMicroservice/ # Orders Microservice
│   ├── OrdersMicroservice.Api/           # API layer (Controllers)
│   │   ├── Controllers/                  # OrdersController
│   │   └── Middlewares/                  # Global exception handling
│   ├── BusinessLogicLayer/               # Business Logic Layer
│   │   ├── Services/                     # Order service implementations
│   │   ├── HttpClients/                  # Typed HTTP clients for inter-service calls
│   │   ├── Policies/                     # Polly resilience policies
│   │   ├── RabbitMQ/                     # Message consumers
│   │   ├── DTO/                          # Data Transfer Objects
│   │   ├── Mappers/                      # Object mapping profiles
│   │   └── Validators/                   # FluentValidation validators
│   ├── DataAccessLayer/                  # Data Access Layer
│   │   ├── Entities/                     # MongoDB document models
│   │   ├── Repositories/                 # MongoDB repository implementations
│   │   └── RepositoryContracts/          # Repository interfaces
│   └── ApiGateway/                       # Ocelot API Gateway
│       ├── ocelot.json                   # Gateway routing configuration
│       └── Dockerfile
│
├── eCommerceSolution.UsersService/       # Users Microservice
│   ├── eCommerce.Api/                    # API layer (Controllers)
│   │   ├── Controllers/                  # AuthController, UsersController
│   │   └── Middlewares/                  # Global exception handling
│   ├── eCommerce.Core/                   # Core/Domain Layer
│   │   ├── Entities/                     # Domain entities
│   │   ├── Services/                     # Service implementations
│   │   ├── DTO/                          # Data Transfer Objects
│   │   ├── Validators/                   # FluentValidation validators
│   │   └── Mappers/                      # AutoMapper profiles
│   └── eCommerce.Infrastructure/         # Infrastructure Layer
│       ├── DbContext/                    # EF Core PostgreSQL context
│       ├── Repositories/                 # Repository implementations
│       └── Security/                     # Password hashing
│
├── aks/                                  # Global Kubernetes manifests
│   ├── *-deployment.yaml                 # Deployment configs for all services
│   ├── *-service.yaml                    # K8s Service definitions
│   ├── rabbitmq.secret.yaml              # RabbitMQ secrets
│   └── ...
│
├── mongodb/                              # MongoDB Docker build context
│   ├── Dockerfile
│   └── mongodb-init/                     # Initialization scripts
├── mysql/                                # MySQL Docker build context
│   ├── Dockerfile
│   └── mysql-init/                       # Schema initialization scripts
├── postgres/                             # PostgreSQL Docker build context
│   ├── Dockerfile
│   └── postgres-init/                    # Schema initialization scripts
├── redis-cashe/                          # Redis data persistence
│
├── docker-compose.yaml                   # Lightweight compose (Products + Users)
└── docker-compose.build.yaml             # Full-stack compose with all services
```

---

## 🧩 Microservices

### 1. Products Microservice

| Attribute     | Details                                                |
|---------------|--------------------------------------------------------|
| **Solution**  | `eCommerce.ProductServiceSolution`                     |
| **Database**  | MySQL                                                  |
| **Pattern**   | CQRS with MediatR, Clean Architecture (API → BLL → DAL)|
| **API Style** | Minimal APIs (endpoint routing)                        |
| **Port**      | `8080`                                                 |

**Entity: `Product`**
| Field            | Type    |
|------------------|---------|
| `Id`             | `Guid`  |
| `Name`           | `string`|
| `Category`       | `string`|
| `UnitPrice`      | `double?`|
| `QuantityInStock`| `int?`  |

**Key Features:**
- **CQRS pattern** via MediatR — commands (`CreateProductCommand`, `UpdateProductCommand`, `DeleteProductCommand`) and queries (`GetAllProductsQuery`, `GetProductBySearchQuery`) are separated.
- **MediatR Pipeline Behaviors** for cross-cutting concerns (validation, logging).
- **RabbitMQ Publisher** — publishes product change events (update/delete) to a headers-based exchange (`products.exchange`) so downstream services (e.g., Orders) can react.
- **FluentValidation** for request validation.
- **AutoMapper** for entity ↔ DTO mapping.
- **Unit Tests** with the `ProductUnitTests` project.
- **Azure DevOps CI/CD** pipeline (`azure-pipelines.yml`) — build, test, and deploy to AKS.

---

### 2. Orders Microservice

| Attribute     | Details                                                        |
|---------------|----------------------------------------------------------------|
| **Solution**  | `eCommerceSolution.OrdersMicroservice`                         |
| **Database**  | MongoDB                                                        |
| **Pattern**   | Service-based Clean Architecture (API → BLL → DAL)             |
| **API Style** | Traditional Controllers                                        |
| **Port**      | `8080`                                                         |

**Entity: `Order`**
| Field        | Type              |
|--------------|-------------------|
| `Id`         | `Guid` (BsonId)   |
| `OrderId`    | `Guid`            |
| `UserId`     | `Guid`            |
| `OrderDate`  | `DateTime`        |
| `TotalBill`  | `decimal`         |
| `OrderItems` | `List<OrderItem>` |

**Entity: `OrderItem`**
| Field        | Type      |
|--------------|-----------|
| `Id`         | `Guid`    |
| `ProductId`  | `Guid`    |
| `UnitPrice`  | `decimal` |
| `Quantity`   | `int`     |
| `TotalPrice` | `decimal` |

**Key Features:**
- **MongoDB** document store with BSON annotations for proper serialization.
- **Typed HTTP Clients** — communicates with Products and Users microservices via the API Gateway (`IUserMicroserviceClient`, `IProductMicroserviceClient`).
- **Redis Distributed Cache** — caches user and product data fetched from other services with configurable TTL (absolute + sliding expiration).
- **RabbitMQ Consumers** — listens for product update/delete events and invalidates/updates the Redis cache accordingly:
  - `RabbitMQProductNameUpdateConsumer` — updates cached product data when a product is modified.
  - `RabbitMQProductDeleteConsumer` — removes cached product data when a product is deleted.
- **Polly Resilience Policies** for inter-service HTTP communication:
  - **Retry** — exponential backoff retry.
  - **Circuit Breaker** — stops sending requests after consecutive failures.
  - **Timeout** — cancels slow requests.
  - **Fallback** — returns graceful dummy data when a downstream service is unavailable.
  - **Bulkhead Isolation** — limits concurrent requests to prevent resource exhaustion.
- **FluentValidation** for request validation.

---

### 3. Users Microservice

| Attribute     | Details                                        |
|---------------|------------------------------------------------|
| **Solution**  | `eCommerceSolution.UsersService`               |
| **Database**  | PostgreSQL                                     |
| **Pattern**   | Clean Architecture (API → Core → Infrastructure)|
| **API Style** | Traditional Controllers                        |
| **Port**      | `9090`                                         |

**Entity: `ApplicationUser`**
| Field        | Type     |
|--------------|----------|
| `UserId`     | `Guid`   |
| `PersonName` | `string?`|
| `Gender`     | `string?`|
| `Password`   | `string?`|
| `Email`      | `string?`|

**Key Features:**
- **Authentication endpoints** — user registration and login (`AuthController`).
- **Password hashing** via custom `PasswordHasher` in the Security layer.
- **EF Core** with PostgreSQL provider (Npgsql).
- **AutoMapper** for entity ↔ DTO mapping.
- **FluentValidation** for request validation.
- **JSON Enum Converter** — serializes enums as strings for cleaner API responses.

---

## 🌐 API Gateway (Ocelot)

The **Ocelot API Gateway** acts as the single entry point for all external clients. It lives inside the Orders solution and routes requests to the appropriate downstream microservice.

| Gateway Endpoint                                    | Downstream Service | Method(s)           |
|-----------------------------------------------------|--------------------|---------------------|
| `/gateway/Orders`                                   | Orders `:8080`     | GET, POST           |
| `/gateway/Orders/search/orderid/{orderId}`          | Orders `:8080`     | GET                 |
| `/gateway/Orders/search/productid/{productId}`      | Orders `:8080`     | GET                 |
| `/gateway/Orders/search/orderdate`                  | Orders `:8080`     | GET                 |
| `/gateway/Orders/search/userid/{userId}`             | Orders `:8080`     | GET                 |
| `/gateway/Orders/{orderId}`                         | Orders `:8080`     | POST, PUT, DELETE   |
| `/gateway/products`                                 | Products `:8080`   | GET, POST, PUT      |
| `/gateway/products/{productId}`                     | Products `:8080`   | DELETE              |
| `/gateway/products/search/{productId}`              | Products `:8080`   | GET                 |
| `/gateway/products/search/{search}`                 | Products `:8080`   | GET                 |
| `/gateway/Users/{userId}`                           | Users `:9090`      | GET                 |
| `/gateway/auth/register`                            | Users `:9090`      | POST                |
| `/gateway/auth/login`                               | Users `:9090`      | POST                |

**Gateway Features:**
- **Rate Limiting** — 3 requests per minute on the Products route with client whitelisting.
- **QoS (Quality of Service)** — Circuit breaker after 3 exceptions, 10s break duration, 5s timeout.
- **Retry** — 3 automatic retries on server errors.
- **Response Caching** — 30s TTL on the Orders list endpoint.
- **Polly Integration** — Ocelot's Polly provider for advanced resilience patterns.

---

## 🔌 Inter-Service Communication

### Synchronous (HTTP)
The **Orders Microservice** makes synchronous HTTP calls to the Products and Users services through the API Gateway using typed `HttpClient` instances with Polly resilience policies.

```
Orders Service  ──HTTP──▶  API Gateway  ──▶  Users/Products Service
```

### Asynchronous (RabbitMQ)
Event-driven messaging is used for data consistency. When a product is updated or deleted, the **Products Microservice** publishes an event to RabbitMQ using a **headers exchange** (`products.exchange`). The **Orders Microservice** consumes these events to update its local Redis cache.

```
Products Service  ──publish──▶  RabbitMQ (headers exchange)  ──consume──▶  Orders Service
                                                                            │
                                                                            ▼
                                                                       Redis Cache
                                                                    (invalidate/update)
```

**Exchange Type:** `Headers` (routing based on message headers, not routing keys)

| Event              | Header Key | Header Value       | Consumer Queue                         |
|--------------------|------------|--------------------|----------------------------------------|
| Product Updated    | `event`    | `product.update`   | `orders.product.update.name.queue`     |
| Product Deleted    | `event`    | `product.delete`   | `orders.product.delete.queue`          |

---

## 💾 Data Storage

| Service   | Database    | Port   | Purpose                         |
|-----------|-------------|--------|----------------------------------|
| Products  | **MySQL**   | `3306` | Relational product catalog       |
| Orders    | **MongoDB** | `27017`| Document store for flexible orders|
| Users     | **PostgreSQL** | `5432` | Relational user data & auth   |
| Orders    | **Redis**   | `6379` | Distributed cache for inter-service data |

Each database has its own Docker build context with initialization scripts (`mongodb/`, `mysql/`, `postgres/`) to seed schemas on first run.

---

## ⚙️ Tech Stack

| Category                | Technology                                          |
|-------------------------|-----------------------------------------------------|
| **Language / Framework**| C# / .NET 10 / ASP.NET Core                        |
| **API Patterns**        | Minimal APIs (Products), MVC Controllers (Orders, Users) |
| **Architecture**        | Clean Architecture, CQRS (Products)                 |
| **Mediator**            | MediatR                                             |
| **Validation**          | FluentValidation                                    |
| **Object Mapping**      | AutoMapper                                          |
| **API Gateway**         | Ocelot + Polly                                      |
| **Resilience**          | Polly (Retry, Circuit Breaker, Timeout, Fallback, Bulkhead) |
| **Messaging**           | RabbitMQ (headers exchange)                         |
| **Caching**             | Redis (StackExchange.Redis / IDistributedCache)     |
| **Databases**           | MySQL, MongoDB, PostgreSQL                          |
| **ORM / Driver**        | Entity Framework Core (MySQL, PostgreSQL), MongoDB C# Driver |
| **Containerization**    | Docker, Docker Compose                              |
| **Orchestration**       | Kubernetes (AKS)                                    |
| **CI/CD**               | Azure DevOps Pipelines                              |
| **Testing**             | xUnit / MSTest (ProductUnitTests)                   |
| **Documentation**       | Swagger / OpenAPI                                   |

---

## 🚀 Getting Started

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop) installed and running
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (for local development)

### Run with Docker Compose (Full Stack)

```bash
# From the root /microservices directory
docker-compose -f docker-compose.build.yaml up --build
```

This starts **all services** including:
- API Gateway → `http://localhost:5000`
- Products Microservice (internal)
- Orders Microservice (internal)
- Users Microservice (internal)
- MySQL, PostgreSQL, MongoDB, Redis, RabbitMQ

### Run Lightweight (Products + Users only)

```bash
docker-compose up
```

This starts only the Products and Users microservices with their databases using pre-built images from Docker Hub.

### Access Points

| Service            | URL                                     |
|--------------------|-----------------------------------------|
| API Gateway        | `http://localhost:5000/gateway/...`      |
| Products Swagger   | `http://localhost:8080/swagger`          |
| Orders Swagger     | `http://localhost:8080/swagger`          |
| Users Swagger      | `http://localhost:9090/swagger`          |
| RabbitMQ Dashboard | `http://localhost:15672` (guest/guest)   |

---

## ☸️ Kubernetes Deployment (AKS)

The `aks/` directory contains Kubernetes manifests for deploying the entire platform to **Azure Kubernetes Service (AKS)**:

```
aks/
├── apigateway-deployment.yaml          # Gateway deployment & pods
├── apigateway.service.yaml             # Gateway ClusterIP/LoadBalancer
├── products-microservice-deployment.yaml
├── products-microservice.service.yaml
├── orders-microservice-deployment.yaml
├── orders-microservice.service.yaml
├── users-microservice-deployment.yaml
├── users-microservice.service.yaml
├── mongodb-deployment.yaml
├── mongodb.service.yaml
├── mysql-deployment.yaml
├── mysql.service.yaml
├── postgres-deployment.yaml
├── postgres.service.yaml
├── redis-deployment.yaml
├── redis.service.yaml
├── rabbitmq-deployment.yaml
├── rabbitmq.service.yaml
└── rabbitmq.secret.yaml                # Encoded credentials
```

### Deploy to AKS

```bash
# Apply all manifests
kubectl apply -f aks/
```

### CI/CD Pipeline

> [!NOTE]
> CI/CD is currently implemented for the **Products Microservice** only. Pipelines for the **Orders** and **Users** microservices are planned and will follow the same pattern.

The Products Microservice has an **Azure DevOps pipeline** (`azure-pipelines.yml`) with three stages:

1. **Build** — Builds the Docker image and pushes to **Azure Container Registry (ACR)**.
2. **Test** — Restores NuGet packages, builds the solution, and runs unit tests with code coverage.
3. **Deploy to Dev** — Replaces the image tag in the K8s deployment manifest and applies it to the `dev` namespace (triggered only from the `dev` branch).

---

## 🛡️ Resilience Patterns

The Orders Microservice implements comprehensive resilience for inter-service communication:

| Pattern               | Configuration                                           |
|-----------------------|---------------------------------------------------------|
| **Retry**             | Exponential backoff (2^n seconds), configurable count   |
| **Circuit Breaker**   | Opens after N consecutive failures, configurable break duration |
| **Timeout**           | Configurable request timeout                            |
| **Fallback**          | Returns graceful "Temporarily Unavailable" dummy data   |
| **Bulkhead Isolation**| Limits max concurrent + queued requests per downstream service |

These policies are composed via **Polly's `PolicyWrap`** and injected through `IHttpClientFactory`.

---

## 🔐 Security

- **Password Hashing** — User passwords are hashed before storage (custom `PasswordHasher` in the Infrastructure layer).
- **Authentication & Authorization middleware** is registered in all services (extensible for JWT/OAuth integration).
- **CORS** — Currently configured to allow all origins (intended for development; restrict in production).

---

## 📝 API Quick Reference

### Products API (`/api/products`)

| Method   | Endpoint                        | Description               |
|----------|---------------------------------|---------------------------|
| `GET`    | `/api/products`                 | Get all products          |
| `POST`   | `/api/products`                 | Add a new product         |
| `PUT`    | `/api/products`                 | Update a product          |
| `GET`    | `/api/products/search/{id}`     | Search product by ID      |
| `GET`    | `/api/products/search/{name}`   | Search product by name    |
| `DELETE` | `/api/products/{id}`            | Delete a product          |

### Orders API (`/api/Orders`)

| Method   | Endpoint                                    | Description                    |
|----------|---------------------------------------------|--------------------------------|
| `GET`    | `/api/Orders`                               | Get all orders                 |
| `POST`   | `/api/Orders`                               | Create a new order             |
| `GET`    | `/api/Orders/search/orderid/{orderId}`      | Get order by ID                |
| `GET`    | `/api/Orders/search/productid/{productId}`  | Get orders by product ID       |
| `GET`    | `/api/Orders/search/orderdate?orderDate=`   | Get orders by date             |
| `GET`    | `/api/Orders/search/userid/{userId}`        | Get orders by user ID          |
| `PUT`    | `/api/Orders/{orderId}`                     | Update an order                |
| `DELETE` | `/api/Orders/{orderId}`                     | Delete an order                |

### Users API (`/api/Users` & `/api/auth`)

| Method   | Endpoint                  | Description              |
|----------|---------------------------|--------------------------|
| `POST`   | `/api/auth/register`      | Register a new user      |
| `POST`   | `/api/auth/login`         | Login / authenticate     |
| `GET`    | `/api/Users/{userId}`     | Get user by ID           |

---

## 🔄 Docker Images

| Service    | Image                                          |
|------------|------------------------------------------------|
| Products   | `moustfa/ecommerce-products-microservice:v01`  |
| Users      | `moustfa/ecommerce-users-microservice:v1.0`    |
| Orders     | Built locally via `docker-compose.build.yaml`  |
| Gateway    | Built locally via `docker-compose.build.yaml`  |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
