# Microservices with Docker and Docker Compose

Four Node.js (Express) microservices, each in its own Docker container, started together with Docker Compose.

| Service | Folder | Port | Main endpoint |
|---|---|---|---|
| User Service | `user-service/` | 3000 | `GET /users` |
| Product Service | `product-service/` | 3001 | `GET /products` |
| Order Service | `order-service/` | 3002 | `GET /orders`, `POST /orders` |
| Gateway Service | `gateway-service/` | 3003 | `/api/users`, `/api/products`, `/api/orders` |

Every service also has a `GET /health` endpoint.

## Architecture

```mermaid
flowchart LR
    C[Client<br/>localhost:3003]

    C -->|localhost:3000| U[User Service]
    C -->|localhost:3001| P[Product Service]
    C -->|localhost:3002| O[Order Service]
    C --> G[Gateway Service]

    subgraph D["Docker Network: microservices-net"]
        G
        U
        P
        O
    end

    U <-->|http://user-service:3000| G
    P <-->|http://product-service:3001| G
    O <-->|http://order-service:3002| G
```

```
                 localhost:3003
   Client ───────────────► gateway-service ──┐
     │                                       │  Docker network: microservices-net
     │ localhost:3000 ──► user-service    ◄──┤  (services reach each other by name,
     │ localhost:3001 ──► product-service ◄──┤   e.g. http://user-service:3000)
     │ localhost:3002 ──► order-service   ◄──┘
```

- All four containers join the user-defined bridge network `microservices-net`. Docker's built-in DNS lets the gateway call the other services by their service names (`user-service`, `product-service`, `order-service`).
- Each port is also published to `localhost`, so you can test every service directly.
- The gateway starts only after the other three services pass their health checks (`depends_on` with `condition: service_healthy`).

## Files

```
submission/
├── user-service/      Dockerfile, app.js, package.json, .dockerignore
├── product-service/   Dockerfile, app.js, package.json, .dockerignore
├── order-service/     Dockerfile, app.js, package.json, .dockerignore
├── gateway-service/   Dockerfile, app.js, package.json, .dockerignore
├── docker-compose.yml
├── screenshots/
└── README.md
```

### Dockerfile (same pattern for every service, only the port changes)

| Instruction | Purpose |
|---|---|
| `FROM node:20-alpine` | Small official Node.js 20 base image |
| `WORKDIR /usr/src/app` | Working directory inside the container |
| `COPY package*.json ./` + `RUN npm install --omit=dev` | Installs dependencies. Copying `package.json` first lets Docker cache this layer, so rebuilds are faster when only code changes |
| `COPY app.js ./` | Copies the application code |
| `USER node` | Runs the app as a non-root user |
| `EXPOSE <port>` | Documents the port the service listens on |
| `HEALTHCHECK` | Calls `/health` every 10 s so Docker knows whether the service is healthy |
| `CMD ["node", "app.js"]` | Starts the service |

## Setup

**Prerequisites:** Docker Desktop (or Docker Engine with the Compose plugin) installed and running.

```bash
docker --version
docker compose version
```

**1. Clone the repository**

```bash
git clone https://github.com/harshraithatha/Microservices-Task.git
cd Microservices-Task/submission
```

**2. Build the images and start the containers**

```bash
docker compose up --build -d
```

(`docker-compose up --build -d` also works with the older standalone Compose.)

**3. Check that all four containers are running and healthy**

```bash
docker compose ps
```

Every service should show `Up ... (healthy)`.

**4. Stop everything when you are done**

```bash
docker compose down
```

## Testing each service

### User Service (port 3000)

```bash
curl http://localhost:3000/health
curl http://localhost:3000/users
```

Expected: `[{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]`

### Product Service (port 3001)

```bash
curl http://localhost:3001/health
curl http://localhost:3001/products
```

Expected: `[{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]`

### Order Service (port 3002)

```bash
curl http://localhost:3002/health
curl http://localhost:3002/orders
curl -X POST http://localhost:3002/orders \
     -H "Content-Type: application/json" \
     -d '{"userId": 1, "productId": 2}'
```

Expected: `[]` at first; the POST returns the new order with an `id` and `timestamp`.

### Gateway Service (port 3003)

The gateway forwards requests over the Docker network to the other services:

```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
curl -X POST http://localhost:3003/api/orders \
     -H "Content-Type: application/json" \
     -d '{"userId": 2, "productId": 1}'
```

If `/api/users` returns the user list, service-to-service communication over `microservices-net` is working.

You can also open the GET URLs in a browser, e.g. http://localhost:3003/api/products.

## Troubleshooting

| Problem | Cause / fix |
|---|---|
| `Cannot connect to the Docker daemon` | Docker Desktop is not running. Start it and wait until it reports "running". |
| `Bind for 0.0.0.0:3000 failed: port is already allocated` | Another program uses the port. Find it with `lsof -i :3000` and stop it, or change the left side of the port mapping, e.g. `"4000:3000"`. |
| Gateway returns `{"error":"Error fetching users"}` | The gateway cannot reach the target service. Check it is running (`docker compose ps`), check its logs, and confirm all services are on `microservices-net` (`docker network inspect submission_microservices-net`). |
| A container keeps restarting or shows `unhealthy` | Read its logs: `docker compose logs user-service` (or `docker compose logs -f` for all). |
| Code changes do not show up | Rebuild the images: `docker compose up --build -d`. |
| `npm install` fails during build | Check your internet connection, then rebuild without cache: `docker compose build --no-cache`. |
| Start completely fresh | `docker compose down --rmi local` and then `docker compose up --build -d`. |

Useful commands:

```bash
docker compose logs -f                   # follow logs of all services
docker compose logs gateway-service      # logs of one service
docker compose exec gateway-service sh   # open a shell inside a container
docker compose restart order-service     # restart one service
docker images | grep microservices       # list the built images
```

## Screenshots

**Images built and containers running (`docker compose ps`)**

![docker compose ps](screenshots/01-docker-compose-ps.png)

**Docker Desktop – containers running**

![Docker Desktop](screenshots/02-docker-desktop.png)

**User Service – http://localhost:3000/users**

![User service](screenshots/03-user-service.png)

**Product Service – http://localhost:3001/products**

![Product service](screenshots/04-product-service.png)

**Order Service – create and list orders**

![Order service](screenshots/05-order-service.png)

**Gateway Service – /api/users, /api/products, /api/orders**

![Gateway service](screenshots/06-gateway-service.png)
