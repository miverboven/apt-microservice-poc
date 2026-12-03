# apt-microservice-poc

A runnable Spring Boot proof of concept for a small product/order shop: an API
gateway in front of product, inventory, and order services, with MongoDB for the
catalog and separate MySQL databases for stock and orders. It is aimed at
developers who want a small, readable example of HTTP-based service-to-service
communication and polyglot persistence.

> **Status:** proof of concept. There is no authentication, payment, or stock
> reservation, and it is not production-ready.

## Why this project

- **One front door.** Clients use the gateway on port `8083`; internal service
  ports and paths stay out of the client's way.
- **Separate data stores.** Products live in MongoDB, while inventory and orders
  each use their own MySQL database.
- **A real service-to-service call.** Placing an order asks the inventory service
  whether every SKU is in stock, then asks the product service for current prices.
- **One-command demo.** Docker Compose starts the gateway, three services, and
  their databases with seed data.
- **Small enough to read.** Four Maven modules, plain Spring Boot, no service
  registry, no message broker.

```text
Client
  |
  v
api-gateway :8083
  |-- GET/POST /products --> product-service :8080 --> MongoDB :27017
  `-- GET/POST /orders   --> order-service   :8081 --> MySQL   :3306
                                |--> inventory-service :8082 --> MySQL :3307
                                `--> product-service   :8080
```

## Quickstart

Requires Docker with Compose v2 (`docker compose`, not the old
`docker-compose`). This is an API-only project; there is no web UI.

```bash
git clone https://github.com/miverboven/apt-microservice-poc.git
cd apt-microservice-poc
docker compose up -d
```

The first start pulls several images and initializes two MySQL databases. When
the gateway is ready, list the seeded products:

```bash
curl http://localhost:8083/products
```

You should see a JSON array containing `tube6in` and `beam10ft`:

```json
[
  {
    "id": "65f1c0a1b2c3d4e5f6a7b8c9",
    "skuCode": "tube6in",
    "name": "Stainless steel acid-resistant seamless tube OD 6 mm x 1 mm steel grade 316 / 316L 180cm",
    "description": "",
    "price": 7.50
  },
  {
    "id": "65f1c0a1b2c3d4e5f6a7b8ca",
    "skuCode": "beam10ft",
    "name": "Wooden beam 10 feet long",
    "description": "Faux Wood Beams - 10 ft. Length & 10 in. Width Cast from natural wood beams with surface textures and wood-grain detail",
    "price": 5.50
  }
]
```

There are no health checks in the Compose file. If a Spring service exits before
its database is ready on the first run, start the stack again:

```bash
docker compose up -d
```

Stop everything with `docker compose down`. Add `-v` to delete the seeded
database volumes as well.

## Usage

The gateway exposes these routes:

| Gateway route | Method | Forwards to |
|---------------|--------|-------------|
| `/products` | `GET` | `/api/product/all` on product-service |
| `/products` | `POST` | `/api/product` on product-service |
| `/orders` | `GET` | `/api/order` on order-service |
| `/orders` | `POST` | `/api/order` on order-service |

The services also accept direct requests under `/api/...`; use their ports from
the table below for debugging.

### Create a product

```bash
curl -X POST http://localhost:8083/products \
  -H "Content-Type: application/json" \
  -d '{"skuCode":"bolt12mm","name":"Steel bolt 12 mm","description":"Zinc-plated hex bolt","price":1.25}'
```

Expected: HTTP `200` with an empty body. Call `GET /products` again to see the
new item.

### Check stock

The gateway does not route inventory, so call the inventory service directly:

```bash
curl "http://localhost:8082/api/inventory?skuCode=tube6in&skuCode=beam10ft"
```

Expected (order can vary):

```json
[
  { "skuCode": "tube6in", "isInStock": true },
  { "skuCode": "beam10ft", "isInStock": false }
]
```

### Place an order

```bash
curl -X POST http://localhost:8083/orders \
  -H "Content-Type: application/json" \
  -d '{"orderLineItemsDtoList":[{"skuCode":"tube6in","quantity":2}]}'
```

Expected:

```text
Order placed successfully
```

The order service looks up the current price, so the request does not need to
send one.

Ordering `beam10ft` fails because its seeded quantity is `0`:

```bash
curl -X POST http://localhost:8083/orders \
  -H "Content-Type: application/json" \
  -d '{"orderLineItemsDtoList":[{"skuCode":"beam10ft","quantity":1}]}'
```

Expected:

```text
Order placement failed
```

### List orders

```bash
curl http://localhost:8083/orders
```

Expected (IDs and order numbers vary):

```json
[
  {
    "orderNumber": "4b1f0c2e-8f8e-4a0c-9b7e-2f6a1d3c5e7f",
    "orderLineItemsList": [
      {
        "id": 1,
        "skuCode": "tube6in",
        "price": 7.50,
        "quantity": 2
      }
    ]
  }
]
```

## Configuration

### Ports

| Component | Host port | Notes |
|-----------|-----------|-------|
| api-gateway | `8083` | Public entry point |
| product-service | `8080` | Direct access for debugging |
| order-service | `8081` | Direct access for debugging |
| inventory-service | `8082` | Direct access for debugging |
| MongoDB | `27017` | Product catalog |
| MySQL (orders) | `3306` | Database `orderdb` |
| MySQL (inventory) | `3307` | Database `inventorydb` |

### Environment variables

| Variable | Used by | Default | Description |
|----------|---------|---------|-------------|
| `MONGODB_HOST` | product-service | `localhost` | MongoDB host |
| `MONGODB_PORT` | product-service | `27017` | MongoDB port |
| `MYSQL_DB_HOST` | order-service, inventory-service | `localhost` | MySQL host |
| `MYSQL_DB_PORT` | order-service | `3306` | MySQL port |
| `MYSQL_DB_PORT` | inventory-service | `3307` | MySQL port |
| `PRODUCT_SERVICE_BASEURL` | order-service, api-gateway | `localhost:8080` | Product service `host:port`, no scheme |
| `INVENTORY_INFO_SERVICE_BASEURL` | order-service | `localhost:8082` | Inventory service `host:port`, no scheme |
| `ORDER_SERVICE_BASEURL` | api-gateway | `localhost:8081` | Order service `host:port`, no scheme |

Base URL variables omit the scheme; the code prepends `http://`. Service ports
are fixed with `server.port`, not environment variables.

MySQL credentials are hard-coded to `root` / `abc123` in
[order-service/application.properties](order-service/src/main/resources/application.properties)
and
[inventory-service/application.properties](inventory-service/src/main/resources/application.properties).
The `MYSQL_DB_USERNAME` and `MYSQL_DB_PASSWORD` values in
[docker-compose.yml](docker-compose.yml) are currently ignored. If you change
the MySQL root password, update both properties files.

## Development

Requires JDK 17. The Maven wrapper is committed, so Maven itself is not
required.

### Project layout

| Path | Purpose |
|------|---------|
| `api-gateway/` | Spring Cloud Gateway routes for products and orders |
| `product-service/` | Product catalog backed by MongoDB |
| `inventory-service/` | Stock lookup backed by MySQL |
| `order-service/` | Order placement, inventory check, price lookup |
| `docker-compose.yml` | Local stack using published Docker Hub images |

### Run from source

Start only the databases:

```bash
docker compose up -d mongo-products mysql-order mysql-inventory
```

Then start each service in its own terminal from the repository root:

```bash
cd product-service && ./mvnw spring-boot:run
cd order-service && ./mvnw spring-boot:run
cd inventory-service && ./mvnw spring-boot:run
cd api-gateway && ./mvnw spring-boot:run
```

On Windows, use the `.cmd` wrapper, for example
`.\product-service\mvnw.cmd -f product-service\pom.xml spring-boot:run`.

### Tests

Run the tests for each module from the repository root:

```bash
./product-service/mvnw -f product-service/pom.xml test
./order-service/mvnw -f order-service/pom.xml test
./inventory-service/mvnw -f inventory-service/pom.xml test
./api-gateway/mvnw -f api-gateway/pom.xml test
```

There is no root aggregator POM, so each module is built and tested separately.
No formatter or linter is configured; the unit tests are the current check.

### Build

```bash
./product-service/mvnw -f product-service/pom.xml clean package
./order-service/mvnw -f order-service/pom.xml clean package
./inventory-service/mvnw -f inventory-service/pom.xml clean package
./api-gateway/mvnw -f api-gateway/pom.xml clean package
```

Each Dockerfile copies `target/*.jar`, so build the JAR before running
`docker build`:

```bash
docker build -t product-service ./product-service
docker build -t order-service ./order-service
docker build -t inventory-service ./inventory-service
docker build -t api-gateway ./api-gateway
```

[docker-compose.yml](docker-compose.yml) still references the published
`miverboven/*` images. To test local images with Compose, change the `image:`
entries or push your tags to a registry.

### CI

The [GitHub Actions workflow](.github/workflows/main-flow.yml) builds, tests, and
pushes each service to Docker Hub on every push. It runs `mvn package` with tests, so a failing unit test stops that service's image from being
published. Set the `DOCKER_USER` and `DOCKER_PASSWORD` repository secrets before
relying on it.

## Troubleshooting

**`curl` cannot connect, or services keep restarting**

Check that Docker is running with `docker info`. The Compose file has no health
checks or restart policies, so a service can exit if its database is still
initializing. Inspect it with:

```bash
docker compose ps
docker compose logs product-service
```

Then run `docker compose up -d` again.

**`Bind for 0.0.0.0:8083 failed: port is already allocated`**

Another process or an old stack is using the port. Stop it, or change the host
side of the mapping in `docker-compose.yml` (for example, `9093:8083`).

**An order for `beam10ft` fails**

Expected: the seed data gives it a quantity of `0`. Use `tube6in` for a
successful order.

**Changing `MYSQL_DB_USERNAME` or `MYSQL_DB_PASSWORD` does nothing**

Those Compose values are not read by the services. Update the hard-coded
`spring.datasource.username` and `spring.datasource.password` properties as
described under Configuration.

**My local code changes do not appear in `docker compose up`**

Compose runs the published `miverboven/*` images, not your working tree. Build
and tag local images, then point the `image:` entries at them, or run the
services from Maven.

**`UnsupportedClassVersionError`**

The services target Java 17. Check `java -version` and run with JDK 17 or newer.

## Limitations as PoC

- Stock is checked but never decremented or reserved, so the same stock can be
  ordered repeatedly.
- Unknown SKUs are not rejected explicitly; an empty inventory response passes
  the `allMatch` check.
- There is no authentication, authorization, payment, retry, circuit breaker, or
  schema migration.
- Tests are unit tests with mocked repositories and HTTP clients; there are no
  integration tests against real databases.
- This
repository is a teaching example.