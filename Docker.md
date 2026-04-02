# Docker — What I Learned

## What is Docker?
Docker lets you package an application and everything it needs 
(runtime, libraries, config) into a single unit called a container.
It runs the same way on any machine — no "works on my machine" problems.

## Image vs Container
- An **image** is the blueprint (like a class in C#)
- A **container** is a running instance of that image (like an object)
- You can run multiple containers from one image

## What is Docker Compose?
Docker Compose lets you define and run multiple containers together.
In our project we run 3 containers:
- `api` — the .NET 10 API
- `postgres` — PostgreSQL 16 database
- `redis` — Redis 7 cache
One command `docker-compose up --build` starts all three.

## Why depends_on with health checks?
Without it, Docker starts all containers at the same time.
The API boots in 2 seconds but PostgreSQL takes 8 seconds.
The API crashes because the DB isn't ready.
`condition: service_healthy` makes the API wait until 
PostgreSQL actually responds before starting.

## Why a volume for PostgreSQL?
Without a volume, every `docker-compose down` wipes the database.
The `postgres_data` volume persists data on the host machine
between container restarts.

## How containers talk to each other
All 3 containers join the same `erp_network`.
Inside that network they reach each other by service name:
- API connects to DB using `Host=postgres` (not localhost)
- API connects to Redis using `Host=redis` (not localhost)

## Interview answer: "What is Docker?"
Docker is a containerization platform that packages an application 
with its dependencies into isolated containers. Unlike VMs, containers 
share the host OS kernel making them lightweight and fast to start.
In our ERP project I used Docker Compose to orchestrate 3 containers —
API, PostgreSQL, and Redis — with health checks ensuring correct startup order.
