# Docker Learning Notes

## Docker
Docker is a containerization platform that packages applications with all their dependencies into lightweight containers.

---

## Dockerfile
A Dockerfile is a text file containing instructions to build a Docker image.

Example:

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

Build the image:

```bash
docker build -t mywebsite:latest .
```

---

## Docker Compose

Docker Compose is a tool used to define and manage multiple containers using a single YAML file.

Start all services:

```bash
docker compose up -d
```

---

## Difference between Dockerfile and Docker Compose

| Dockerfile | Docker Compose |
|------------|----------------|
| Builds a Docker image | Runs multiple containers |
| Contains build instructions | Contains service configuration |
| One application | Multiple applications |

---

## Useful Docker Compose Commands

Start all services

```bash
docker compose up -d
```

Stop services

```bash
docker compose stop
```

Start stopped services

```bash
docker compose start
```

Remove containers, network and stop services

```bash
docker compose down
```

Show running Compose containers

```bash
docker compose ps
```

Validate docker-compose.yml

```bash
docker compose config
```

Check Docker Compose version

```bash
docker compose version
```

---

## Real Issues I Debugged

### 1. Container Name Conflict

Error:

```
Conflict. The container name "/website" is already in use.
```

Reason:

Another container already had the same name.

Solution:

Rename the container or remove the old one.

---

### 2. Port Conflict

Error:

```
Bind for 0.0.0.0:8086 failed: port is already allocated.
```

Reason:

Port 8086 was already occupied.

Solution:

Stop/remove the existing container or use another port.

---

### 3. Docker Compose Networking

Containers communicate using their service names.

Correct:

```
Server: postgres
```

Wrong:

```
Server: localhost
```

---

## Project Completed

### Jenkins Pipeline

- Built Docker image automatically.
- Deployed website container.
- Connected Jenkins with GitHub using SSH.

### Docker Compose Project

Services:

- Nginx
- PostgreSQL
- Adminer

Successfully connected Adminer to PostgreSQL using Docker Compose networking.

---

## Key Learning

- Docker Image
- Docker Container
- Dockerfile
- Docker Compose
- Multi-container deployment
- Docker Networking
- Debugging Docker errors

# Docker Volumes

## What is Docker Volume?
A Docker Volume is a persistent storage mechanism used to store data outside the container.

## Why use Docker Volume?
- Data persists even if the container is deleted.
- Easy backup and recovery.
- Used by databases like PostgreSQL and MySQL.

## Commands Learned

docker volume ls
docker compose up -d
docker compose down
docker exec -it postgres-volume psql -U gaurav -d companydb

## Interview Questions

Q. Why use Docker Volume?

Answer:
Docker Volume stores data outside the container. If the container is deleted, the data remains safe and can be reused by a new container.

## Practical

Created PostgreSQL container using Docker Compose.

Created employee table.

Inserted employee record.

Verified data persistence.
