# Visitor Counter — Docker & CI/CD DevOps Project

A containerized Flask + Redis visitor counter application behind an Nginx reverse proxy, built with production Docker best practices and an automated GitHub Actions CI/CD pipeline.

## Architecture

```text
Client -> Nginx (Reverse Proxy, Port 80) -> Flask App (Port 5000) -> Redis (Persistent Volume)
```

## Key DevOps Features

- **Multi-stage Dockerfile:** Uses `python:3.12-slim` with a separate builder stage and `--no-cache-dir` to keep the final image minimal.
- **Container Security:** Runs the application as a non-root user (`appuser1`), uses `.dockerignore` to keep build contexts clean, and only exposes Nginx on port `80` (keeping Flask and Redis on the internal Docker network).
- **Separated Dev & Prod Compose:**
  - `docker-compose.yml` + `nginx.conf`: Local development with `build: .` and `redis-commander` on `redis.hooram.test`.
  - `docker-compose.prod.yml` + `nginx.prod.conf`: Production setup pulling the pre-built image from Docker Hub with `restart: unless-stopped` and without exposing database admin tools.
- **CI/CD Pipeline (GitHub Actions):**
  - **CI (`build-and-push`):** Automatically builds and pushes the Docker image to Docker Hub tagged with both `latest` and the commit SHA on every push to `main`.
  - **CD (`deploy`):** Tested end-to-end on a Linux environment via a GitHub Self-hosted Runner (`docker compose pull && docker compose up -d && docker image prune -f`). For security, the self-hosted runner was removed before making this repository public, and the `deploy` job is gated behind `workflow_dispatch`.
![CI/CD pipeline](docs/pipeline.png)

## Quick Start (Local Development)

```bash
git clone https://github.com/mamazi051/visitorCounter.git
cd visitorCounter
docker compose up -d --build
curl -H 'Hosts: hooram.test" http://localhost
```

## Production Run

```bash
docker compose -f docker-compose.prod.yml up -d
```

## Docker Hub Image

`mamazi051/visit-counter:latest`
