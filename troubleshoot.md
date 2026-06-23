# Troubleshooting Report

## Issue 1: Flask Web Container Did Not Start

### Problem

After running Docker Compose, only the Redis container was running.

The command below was used to check the running services:

```bash
docker compose ps
```

The output showed that only the Redis container was active:

```text
NAME              IMAGE          COMMAND                  SERVICE   STATUS
guestbook-redis   redis:alpine   "docker-entrypoint.s…"   redis     Up
```

The Flask web container was not running.

When checking all containers with:

```bash
docker compose ps -a
```

The Flask web container showed the status:

```text
Created
```

### Cause

The Flask web container was created but could not start because there was a port conflict on the local machine.

The Docker Compose file initially tried to map local port `5000` to container port `5000`.

```yaml
ports:
  - "5000:5000"
```

However, port `5000` was already being used by another process on the local machine.

### Error Message

```text
Error response from daemon: ports are not available: exposing port TCP 0.0.0.0:5000: bind: address already in use
```

### Solution

The port mapping in `docker-compose.yml` was updated from:

```yaml
ports:
  - "5000:5000"
```

to:

```yaml
ports:
  - "5001:5000"
```

This allowed the Flask application to continue running on port `5000` inside the container while being accessible through port `5001` on the local machine.

### Corrected Configuration

```yaml
services:
  web:
    build: .
    image: guestbook-app:v1
    container_name: guestbook-web
    ports:
      - "5001:5000"
    depends_on:
      - redis
    networks:
      - guestbook-network
```

### Commands Used to Fix the Issue

```bash
docker compose down
docker compose up --build -d
docker compose ps
```

### Result

After updating the port mapping and restarting Docker Compose, both containers started successfully.

The application was accessible in the browser at:

```text
http://localhost:5001
```

### Lesson Learned

I learned that the left side of a Docker port mapping represents the local machine port, while the right side represents the container port.

In this case:

```text
5001:5000
```

means:

```text
local machine port 5001 → container port 5000
```

I also learned that if a local port is already in use, Docker cannot bind another container to that same port. Changing the local port fixed the issue without changing the Flask application code.
