# CodeAlpha — Web Server using Docker

A simple web server project completed as part of the CodeAlpha DevOps internship. A custom Nginx Docker image serves a static web page, with a health-check endpoint and Docker Compose support.

## Tools used
- Docker
- Nginx (Alpine image)
- HTML/CSS
- Docker Compose

## Project structure
```text
CodeAlpha_WebServerDocker/
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── index.html
└── README.md
```

## How to run

### Option 1: Docker commands
```bash
docker build -t codealpha-web-server .
docker run -d --name codealpha-web-server -p 8080:80 codealpha-web-server
```

Open http://localhost:8080 in your browser.
Health check: http://localhost:8080/health

### Option 2: Docker Compose
```bash
docker compose up -d --build
```

## Useful commands
```bash
docker ps                         # list running containers
docker logs codealpha-web-server  # view container logs
docker inspect --format='{{.State.Health.Status}}' codealpha-web-server
docker stop codealpha-web-server
docker rm codealpha-web-server
docker compose down               # if started with Compose
```

## What I learned
- A Dockerfile is a recipe for building an image; a container is a running instance of that image.
- Port mapping (`8080:80`) connects a port on my computer to a port inside the container.
- A health check lets Docker report whether the web server is responding.
- Container logs are the first place to look when troubleshooting.
- Docker Compose makes multi-step container startup repeatable with one command.

## Screenshots to add before submission
- [ ] `docker build` success
- [ ] `docker ps` showing the running container
- [ ] Browser showing the web page at localhost:8080
- [ ] Browser or terminal showing `/health` returning `healthy`
