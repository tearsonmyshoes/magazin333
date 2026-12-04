# E-commerce

Demo marketplace API written in Java Spring Boot (PostgreSQL, JWT authentication).

The API has two roles:

- `USER` — assigned automatically on registration. Can browse products,
  categories, and brands, but cannot change anything.
- `ADMIN` — the built-in administrator account. Can create, update, and delete
  products, categories, and brands.

Browsing and filtering products is public. Product changes require an admin
token.

## Run everything with Docker Compose

Build the Spring Boot image and start it together with PostgreSQL and Redis:

```bash
docker compose up --build
```

The API is available at `http://localhost:8080`. If that host port is taken, set
`APP_PORT` or add it to a `.env` file:

```bash
APP_PORT=8081 docker compose up --build
```

In PowerShell:

```powershell
$env:APP_PORT = '8081'
docker compose up --build
```

To run in the background:

```bash
docker compose up -d --build
```

The app waits for Postgres and Redis to become healthy before starting. It uses
the Compose service names (`postgres` and `redis`) for networking; the `DB_*` and
`REDIS_*` environment variables in `compose.yaml` can be changed if needed.

To stop everything and remove the database/cache volumes:

```bash
docker compose down -v
```

## Running locally

Requirements: JDK 17+ and Docker (for the local PostgreSQL and Redis
containers) or existing PostgreSQL 14+ and Redis servers.

Start PostgreSQL and Redis with Docker Compose:

```bash
docker compose up -d postgres redis
```

This starts PostgreSQL on `localhost:5433` (database `ecommerce`, user/password
`postgres`) and Redis on `localhost:6379`. To start only one of them:

```bash
docker compose up -d postgres
docker compose up -d redis
```

Windows (PowerShell or cmd):

```bat
mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
./mvnw spring-boot:run
```

On Windows the wrapper automatically picks an installed JDK 17+ even when
`JAVA_HOME` points to an older Java version. If you start `ServerApplication`
from an IDE, make sure the project SDK is set to JDK 17+ as well.

The server listens on `http://localhost:8080`. Database schema is updated
automatically by Hibernate (`ddl-auto=update`).

Database connection can be overridden with environment variables:
`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`.

To start from a clean database, remove the container volumes:

```bash
docker compose down -v
```

Only `POST /api/products/search` is cached in Redis. The key is
`/api/products/search:<request body>`, the value is the JSON response, and the
TTL is 60 seconds (configurable via `app.cache.product-search.ttl`). Expired
entries are written to the application log.

The Redis container enables keyspace notifications (needed to log cache
expirations) and stores data in the `redis-data` volume. Connection settings can
be overridden with environment variables:

```bash
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
```

The app keeps working without Redis; cache reads and writes are skipped and a
warning is logged.

### Port 8080 is already in use

This means another copy of the application is still running, usually a previous
run that was not stopped. Stop it instead of starting a second one. On Windows:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen | Select-Object OwningProcess
Stop-Process -Id <PID> -Force
```

To run on a different port:

```bat
mvnw.cmd spring-boot:run -Dspring-boot.run.arguments=--server.port=8081
```

When starting from IntelliJ, enable **Single instance only** in the run
configuration so pressing Run again reuses the running application instead of
launching a duplicate.

## Roles and the administrator account

Registration (`POST /api/auth/register`) always creates a `USER`, even if a role
is sent in the request body.

On startup the application ensures that this administrator exists:

| Email                        | Password      | Role    |
|------------------------------|---------------|---------|
| `lagcompensation@admin.test` | `123456789ww` | `ADMIN` |

The credentials can be changed with `app.admin.email` and `app.admin.password`
in `src/main/resources/application.properties`. The seeded account is not
recreated if it already exists; its password is reset only when it no longer
matches the configured value.

The role is returned by `/api/auth/login`, `/api/auth/register`, and
`/api/users/me` as `USER` or `ADMIN`.

## Endpoints

### Auth (public)

| Method | Path                 | Description                     |
|--------|----------------------|---------------------------------|
| POST   | `/api/auth/register` | Register `{ email, password }`  |
| POST   | `/api/auth/login`    | Log in and receive a JWT token  |

Send the token as `Authorization: Bearer <token>`.

### Users

| Method | Path            | Description                      |
|--------|-----------------|----------------------------------|
| GET    | `/api/users/me` | Current user's id, email, role, joined |

### Products

| Method | Path                    | Auth       | Description                              |
|--------|-------------------------|------------|------------------------------------------|
| GET    | `/api/products`         | public     | List all products                        |
| GET    | `/api/products/{id}`    | public     | Get one product                          |
| POST   | `/api/products/filter`  | public     | Filter products (body may be empty)      |
| POST   | `/api/products/search`  | public     | Search products (same as filter)         |
| POST   | `/api/products`         | admin      | Publish a product                        |
| PUT    | `/api/products/{id}`    | admin      | Partially update a product               |
| PATCH  | `/api/products/{id}`    | admin      | Partially update a product (PATCH)       |
| DELETE | `/api/products/{id}`    | admin      | Delete a product                         |

Create product body:

```json
{
  "name": "Phone",
  "description": "A nice phone",
  "price": 99.99,
  "stock": 10,
  "categoryId": 1,
  "brandId": 1
}
```

### Categories / Brands

| Method | Path                  | Auth   | Description            |
|--------|-----------------------|--------|------------------------|
| GET    | `/api/categories`     | public | List categories        |
| GET    | `/api/categories/{id}`| public | Get category           |
| POST   | `/api/categories`     | admin  | Create category        |
| PUT    | `/api/categories/{id}`| admin  | Update category        |
| PATCH  | `/api/categories/{id}`| admin  | Update category        |
| DELETE | `/api/categories/{id}`| admin  | Delete category        |
| GET    | `/api/brands`         | public | List brands            |
| GET    | `/api/brands/{id}`    | public | Get brand              |
| POST   | `/api/brands`         | admin  | Create brand           |
| PUT    | `/api/brands/{id}`    | admin  | Update brand           |
| PATCH  | `/api/brands/{id}`    | admin  | Update brand           |
| DELETE | `/api/brands/{id}`    | admin  | Delete brand           |

## Tests

Integration/context tests use Testcontainers (PostgreSQL), so Docker must be running:

```bat
mvnw.cmd test
```
