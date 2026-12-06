# Skill Test 1 - Microservices with Docker

In this task I containerized 4 Node.js microservices using Docker and ran them together using Docker Compose.

The services are:

- User Service - port 3000
- Product Service - port 3001
- Order Service - port 3002
- Gateway Service - port 3003

The gateway service does not have its own data. It calls the other 3 services and returns their response.

## Architecture

```mermaid
flowchart LR
    C[Client]

    C -->|localhost:3000| U[User Service]
    C -->|localhost:3001| P[Product Service]
    C -->|localhost:3002| O[Order Service]
    C -->|localhost:3003| G[Gateway Service]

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

All 4 containers are in the same docker network. From my machine I can reach every service on its own port, and the gateway reaches the other services using their service names.

## What I did

### 1. Dockerfiles

I created one Dockerfile inside each service folder. All 4 Dockerfiles are almost the same, only the port number is different.

Steps in the Dockerfile:

- `FROM node:20-alpine` - I used the node 20 alpine image because it is small in size
- `WORKDIR /usr/src/app` - sets the working folder inside the container
- `COPY package*.json ./` and `RUN npm install` - installs express and axios. I copied package.json first so docker can use cache when only the code changes
- `COPY app.js ./` - copies the code
- `EXPOSE 3000` - the port of the service (3001, 3002, 3003 for the others)
- `CMD ["node", "app.js"]` - starts the app

I also added a `HEALTHCHECK` which calls the `/health` endpoint of the service, and `USER node` so the app does not run as root.

I copied app.js and package.json from the `Microservices` folder into each service folder in `submission`, so that every service can be built from its own folder.

### 2. docker-compose.yml

In docker-compose.yml I defined all 4 services. Each service:

- is built from its own folder
- has its port mapped to the same port on my machine (for example `3000:3000`)
- is connected to the network `microservices-net`

All services are on the same network, so they can talk to each other using the service name. For example the gateway calls `http://user-service:3000/users`. Because of this the service names in the compose file have to be the same as in the gateway code (user-service, product-service, order-service).

I used `depends_on` with `condition: service_healthy` for the gateway, so it starts only after the other 3 services are healthy.

## How to run

You need Docker Desktop installed and running. You can check with:

```
docker --version
docker compose version
```

Clone the repo and go to the submission folder:

```
git clone https://github.com/harshraithatha/Microservices-Task.git
cd Microservices-Task/submission
```

Build and start all the services:

```
docker compose up --build -d
```

Check if all containers are running:

```
docker compose ps
```

All 4 should show `Up` and `(healthy)`. It can take around 15 seconds to become healthy.

To stop everything:

```
docker compose down
```

## How to test each service

You can open the GET links in the browser or use curl in the terminal.

**User Service**

```
curl http://localhost:3000/users
```

It returns John Doe and Jane Smith.

**Product Service**

```
curl http://localhost:3001/products
```

It returns Laptop and Phone with prices.

**Order Service**

At the start there are no orders, so `/orders` returns `[]`. To create an order:

```
curl -X POST http://localhost:3002/orders -H "Content-Type: application/json" -d '{"userId": 1, "productId": 2}'
```

Then list the orders:

```
curl http://localhost:3002/orders
```

Note: orders are kept in memory only, so they are gone when the container restarts.

**Gateway Service**

```
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

If these return the same data as the services above, it means the gateway is able to reach the other containers over the docker network.

Every service also has a `/health` endpoint, for example `http://localhost:3000/health`.

## Troubleshooting

Some problems I faced or which can happen:

- **Cannot connect to the Docker daemon** - Docker Desktop was not running. I started Docker Desktop and ran the command again.
- **Port is already allocated** - some other app is using the port. Check with `lsof -i :3000` and stop that app, or change the port on the left side in docker-compose.yml (like `4000:3000`).
- **Gateway gives "Error fetching users"** - the gateway is not able to reach the user service. Check if all containers are running with `docker compose ps` and check the logs.
- **Container is unhealthy or keeps restarting** - check the logs with `docker compose logs user-service` (or the name of the service).
- **Changes in code are not showing** - run `docker compose up --build -d` again so the image is built again.

Some commands that were useful:

```
docker compose logs -f
docker compose restart order-service
docker network ls
docker images
```

## Screenshots

All containers running (`docker compose ps`):

![docker compose ps](screenshots/01-docker-compose-ps.png)

Containers in Docker Desktop:

![Docker Desktop](screenshots/02-docker-desktop.png)

User Service:

![User service](screenshots/03-user-service.png)

Product Service:

![Product service](screenshots/04-product-service.png)

Order Service - creating and listing orders:

![Order service](screenshots/05-order-service.png)

Gateway Service:

![Gateway service](screenshots/06-gateway-service.png)
