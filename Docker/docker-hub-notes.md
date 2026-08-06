# Docker Hub & Image Registry Notes

## Objective

Learn how to store, share, and deploy Docker images using Docker Hub.

---

# What is Docker Hub?

Docker Hub is a cloud-based container registry that stores Docker images.

Think of it as:

* **GitHub** → Stores Source Code
* **Docker Hub** → Stores Docker Images

---

# Why Companies Use Docker Hub

Companies use Docker Hub (or private registries like AWS ECR, Azure ACR, GitHub Container Registry) to:

* Store Docker images centrally
* Share images across development teams
* Deploy the same image in Development, Testing, and Production
* Integrate with Jenkins CI/CD pipelines
* Allow Kubernetes to pull production-ready images

---

# Docker Image Lifecycle

```text
Dockerfile
      │
docker build
      ▼
Docker Image
      │
docker tag
      ▼
Docker Hub Image Name
      │
docker push
      ▼
Docker Hub
      │
docker pull
      ▼
Production Server / Kubernetes
      │
docker run
      ▼
Running Container
```

---

# Commands Learned

## Login to Docker Hub

```bash
docker login
```

Purpose:

Authenticate Docker CLI with Docker Hub.

---

## List Images

```bash
docker image ls
```

Purpose:

Display all local Docker images.

---

## Tag an Image

```bash
docker tag my-frist-image:v1 gauravtechnosys/my-first-image:v1
```

Purpose:

Create a Docker Hub compatible image name.

Format:

```text
username/image:tag
```

Example:

```text
gauravtechnosys/my-first-image:v1
```

---

## Push Image

```bash
docker push gauravtechnosys/my-first-image:v1
```

Purpose:

Upload the Docker image to Docker Hub.

---

## Pull Image

```bash
docker pull gauravtechnosys/my-first-image:v1
```

Purpose:

Download the Docker image from Docker Hub.

---

## Run Image

```bash
docker run -d -p 8080:80 gauravtechnosys/my-first-image:v1
```

Purpose:

Create and start a container from the Docker Hub image.

---

# Understanding Docker Push Output

Example:

```text
Mounted from library/nginx
```

Meaning:

Docker did not upload the nginx base image because it already exists on Docker Hub.

Only the custom application layer was uploaded.

Benefits:

* Saves upload time
* Saves bandwidth
* Saves storage

---

# Understanding Docker Pull Output

Example:

```text
Status: Image is up to date
```

Meaning:

Docker compared the SHA256 digest of the local image with the image stored on Docker Hub.

Since both were identical, Docker skipped downloading.

This saves:

* Internet bandwidth
* Time
* Storage

---

# Docker Tag Concept

Tagging does NOT create another image.

Example:

Before:

```text
my-frist-image:v1
```

After:

```text
my-frist-image:v1

gauravtechnosys/my-first-image:v1
```

Both point to the same Image ID.

Tag simply creates another reference (alias) to the same image.

---

# Public vs Private Repository

## Public Repository

* Anyone can download the image.
* Suitable for open-source projects.

Examples:

* nginx
* ubuntu
* mysql
* redis

## Private Repository

* Accessible only to authorized users.
* Used for company production applications.

---

# Real DevOps Workflow

```text
Developer
      │
GitHub
      │
Jenkins
      │
docker build
      │
docker push
      ▼
Docker Hub / AWS ECR
      │
Kubernetes
      │
docker pull
      ▼
Application Running
```

---

# Interview Questions

## What is Docker Hub?

Docker Hub is a cloud-based container registry used to store, manage, share, and distribute Docker images.

---

## Difference between docker build and docker push

### docker build

Creates a Docker image locally.

### docker push

Uploads the Docker image to Docker Hub.

---

## Difference between docker pull and docker run

### docker pull

Downloads an image only.

### docker run

Creates and starts a container from the image.

---

## Difference between docker tag and docker push

### docker tag

Creates a new name (alias) for an existing image.

### docker push

Uploads the tagged image to Docker Hub.

---

# Commands Revision

```bash
docker login

docker image ls

docker tag my-frist-image:v1 gauravtechnosys/my-first-image:v1

docker push gauravtechnosys/my-first-image:v1

docker pull gauravtechnosys/my-first-image:v1

docker run -d -p 8080:80 gauravtechnosys/my-first-image:v1
```

---

# Key Learning

* Docker Hub stores Docker images.
* `docker build` creates an image.
* `docker tag` prepares the image for a registry.
* `docker push` uploads the image.
* `docker pull` downloads the image.
* `docker run` starts a container from the image.
* Docker uploads only changed layers.
* Base image layers are reused from Docker Hub.
* Docker compares image digests before downloading.
* The same image can be deployed on any Docker host.

---

# Practical Completed

✅ Created Docker Hub account

Username:

```text
gauravtechnosys
```

✅ Logged into Docker Hub

✅ Tagged Docker image

✅ Successfully pushed first Docker image

✅ Successfully pulled Docker image

✅ Successfully ran Docker Hub image locally

Repository:

```text
gauravtechnosys/my-first-image:v1
```

---

# Achievement

Successfully completed the complete Docker image lifecycle:

* Dockerfile
* Docker Build
* Docker Tag
* Docker Push
* Docker Pull
* Docker Run

This completes the Docker Hub chapter and prepares me for Kubernetes.
