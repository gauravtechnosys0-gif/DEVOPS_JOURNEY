# Docker Networking Notes

## What is Docker Network?

Docker Network allows containers to communicate with each other securely.

---

## Types of Docker Networks

### 1. Bridge Network

- Default Docker network
- Most commonly used
- Containers communicate with each other
- Default driver is Bridge

Example:

Jenkins → Website

---

### 2. Host Network

- Container shares the host machine network
- No separate network namespace
- Better performance
- Less isolation

---

### 3. None Network

- No network connectivity
- Used for secure or isolated applications

---

## Custom Bridge Network

Production applications generally use Custom Bridge Networks.

Advantages:

- Better security
- Better isolation
- Docker DNS
- Easy communication using container names

Example:

HR Network

- HR App
- HR Database

School Network

- School App
- School Database

---

## Create Custom Network

```bash
docker network create devops-network
```

Check:

```bash
docker network ls
```

---

## Inspect Network

```bash
docker network inspect devops-network
```

Read only these fields:

- Name
- Driver
- Subnet
- Gateway
- Containers
- IP Address

---

## Docker DNS

Docker automatically resolves container names.

Example:

website

↓

172.22.0.2

Instead of:

http://172.22.0.2

Use:

http://website

---

## Connect Container

```bash
docker network connect devops-network website
```

```bash
docker network connect devops-network jenkins
```

---

## Verify

```bash
docker network inspect devops-network
```

Both containers should appear.

---

## Test Communication

Enter Jenkins

```bash
docker exec -it jenkins bash
```

Inside Jenkins

```bash
curl http://website
```

Output:

Welcome to Jenkins CI/CD

Created by Gaurav Kumar

This proves Docker DNS is working.

---

## Interview Questions

### What is Docker Network?

Docker Network allows containers to communicate with each other.

---

### Why Custom Bridge instead of Default Bridge?

- Better isolation
- Better security
- Docker DNS
- Production ready

---

### Why use Container Name instead of IP?

Container IP can change.

Container Name remains same.

Docker DNS automatically resolves the name.

Example

website

instead of

172.22.0.2
