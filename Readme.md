# Containerized Guestbook Application

## Project Overview

This project demonstrates how to containerize and run a multi-container Guestbook application using Docker and Docker Compose.

The application was provided as a starter Guestbook repository and was forked and cloned for this assignment. The application consists of a Python Flask web service and a Redis database service. Docker is used to containerize the Flask application, while Docker Compose is used to run the Flask and Redis containers together.

## Project Workflow

The project workflow includes:

1. Forking the starter Guestbook repository.
2. Cloning the forked repository locally.
3. Inspecting the application structure.
4. Creating or updating the Dockerfile for the Flask application.
5. Creating or updating the Docker Compose configuration.
6. Running the Flask and Redis services together.
7. Verifying container networking between Flask and Redis.
8. Configuring Redis persistence using a named Docker volume.
9. Scanning the Docker image using Docker Scout.
10. Pushing the application image to Docker Hub.
11. Documenting the full process in this README.

## Application Architecture

```text
User Browser
     |
     v
Flask Application Container
     |
     v
Redis Container
```
----

## Dockerfile Creation

A Dockerfile was created to containerize the Flask Guestbook application.

The Dockerfile defines the instructions Docker will use to build an image for the Flask application.

The Flask application uses Python, so the Dockerfile uses a Python base image.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Dockerfile Explanation

| Instruction | Explanation |
|---|---|
| `FROM python:3.12-slim` | Uses a lightweight Python image as the base image for the application |
| `WORKDIR /app` | Sets `/app` as the working directory inside the container |
| `COPY requirements.txt .` | Copies the dependency file into the container |
| `RUN pip install --no-cache-dir -r requirements.txt` | Installs the Python dependencies listed in `requirements.txt` |
| `COPY app.py .` | Copies the Flask application code into the container |
| `EXPOSE 5000` | Documents that the Flask application listens on port `5000` |
| `CMD ["python", "app.py"]` | Starts the Flask application when the container runs |

### Why `python:3.12-slim` Was Used

The Flask application is written in Python, so a Python base image is required.

The `python:3.12-slim` image was used because it provides Python while keeping the image smaller than the full Python image.

### Why `requirements.txt` Was Copied Before `app.py`

The `requirements.txt` file was copied before the application code so that Docker can cache the dependency installation layer.

This means that if only the application code changes, Docker does not need to reinstall the dependencies every time the image is rebuilt.

### Application Port

The Flask application runs on port `5000`.

In the `app.py` file, the application is started with:

```python
app.run(host="0.0.0.0", port=5000)
```

Because of this, the Dockerfile includes:

```dockerfile
EXPOSE 5000
```

### Redis Host Configuration

The Flask application connects to Redis using the hostname `redis`.

```python
r = redis.Redis(
    host='redis',
    port=6379,
    decode_responses=True
)
```

This is important because Docker Compose allows containers to communicate using service names.

The Redis service will be named `redis` in the `docker-compose.yml` file.

### Screenshot

![Dockerfile Created](screenshots/04-dockerfile-created.png)

---

## Docker Compose Setup

### Purpose

Docker Compose was used to run the Guestbook application as a multi-container application.

The project requires two services:

1. A Flask web application container
2. A Redis database container

The Flask application handles the web interface and user message submissions, while Redis stores the submitted guestbook messages.

Docker Compose allows both services to be defined and managed from a single `docker-compose.yml` file.

### Docker Compose File

The `docker-compose.yml` file was created in the root directory of the project.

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

  redis:
    image: redis:alpine
    container_name: guestbook-redis
    volumes:
      - redis-data:/data
    networks:
      - guestbook-network

networks:
  guestbook-network:
    driver: bridge

volumes:
  redis-data:
```

### Docker Compose Explanation

| Section | Explanation |
|---|---|
| `services` | Defines the containers that make up the application |
| `web` | Defines the Flask application service |
| `redis` | Defines the Redis database service |
| `build: .` | Builds the Flask application image using the Dockerfile in the current directory |
| `image: guestbook-app:v1` | Names and tags the Flask application image |
| `container_name: guestbook-web` | Assigns a readable name to the Flask container |
| `ports: "5001:5000"` | Maps port `5001` on the local machine to port `5000` inside the Flask container |
| `depends_on` | Starts the Redis service before the Flask service |
| `image: redis:alpine` | Uses the official lightweight Redis image |
| `container_name: guestbook-redis` | Assigns a readable name to the Redis container |
| `volumes: redis-data:/data` | Stores Redis data in a named Docker volume |
| `networks: guestbook-network` | Connects both containers to the same custom Docker network |

### Web Service Explanation

The `web` service represents the Flask Guestbook application.

```yaml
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

The Flask service is built from the Dockerfile in the project root directory.

The application runs on port `5000` inside the container. Since port `5000` was already in use on the local machine, local port `5001` was mapped to container port `5000`.

This means the application is accessed through:

```text
http://localhost:5001
```

### Redis Service Explanation

The `redis` service represents the Redis database container.

```yaml
redis:
  image: redis:alpine
  container_name: guestbook-redis
  volumes:
    - redis-data:/data
  networks:
    - guestbook-network
```

Redis is used to store the guestbook messages submitted through the Flask web application.

The Redis service uses the official `redis:alpine` image.

A named Docker volume called `redis-data` is mounted to `/data` inside the Redis container to persist stored messages.

### Docker Network Explanation

A custom Docker bridge network was created for the application.

```yaml
networks:
  guestbook-network:
    driver: bridge
```

Both the Flask container and Redis container are connected to the same network.

This allows the Flask application to communicate with Redis using the Redis service name:

```python
host='redis'
```

The connection in `app.py` is configured as:

```python
r = redis.Redis(
    host='redis',
    port=6379,
    decode_responses=True
)
```

This works because Docker Compose automatically provides service-name-based DNS resolution within the custom network.

### Docker Volume Explanation

A named Docker volume was configured for Redis persistence.

```yaml
volumes:
  redis-data:
```

The volume is used in the Redis service:

```yaml
volumes:
  - redis-data:/data
```

This allows Redis data to remain available even if the Redis container is stopped or recreated.

### Running the Application with Docker Compose

Before starting the application, the Docker Compose file was checked using:

```bash
docker compose config
```

The application was then started using:

```bash
docker compose up --build -d
```

### Command Explanation

| Command | Explanation |
|---|---|
| `docker compose config` | Validates and displays the Docker Compose configuration |
| `docker compose up` | Creates and starts the services defined in `docker-compose.yml` |
| `--build` | Rebuilds the Flask image before starting the containers |
| `-d` | Runs the containers in detached mode |

### Verifying Running Containers

After starting the application, I verified the running containers with:

```bash
docker compose ps
```

Expected running services:

```text
guestbook-web
guestbook-redis
```

### Application Access

The Guestbook application was accessed in the browser using:

```text
http://localhost:5001
```

The application loaded successfully, and messages could be submitted through the web interface.

### Screenshot

![Docker Compose Containers Running](screenshots/docker-compose-containers-running.png)

### What I Learned

I learned that Docker Compose is used to manage multi-container applications.

Instead of running the Flask and Redis containers separately, Docker Compose allowed both services to be defined in one file and started with one command.

I also learned that containers in the same Docker Compose network can communicate using service names. In this project, the Flask application connects to Redis using the hostname `redis`.

I learned that Docker volumes are important for persistence because containers are temporary, but volumes can keep data even when containers are recreated.

---

## Docker Network Verification

### Purpose

After starting the Flask and Redis containers with Docker Compose, I verified that both containers were connected through a custom Docker network.

This step was important because the Flask application needs to communicate with the Redis container in order to store and retrieve guestbook messages.

### Network Requirement

The assignment requires communication between:

```text
Flask Container
Redis Container
```

The Flask application must use the Redis service name as the hostname.

In the `app.py` file, the Redis connection is configured as:

```python
r = redis.Redis(
    host='redis',
    port=6379,
    decode_responses=True
)
```

The hostname `redis` works because the Redis service is named `redis` in the `docker-compose.yml` file.

### Docker Compose Network Configuration

The custom network was defined in the `docker-compose.yml` file:

```yaml
networks:
  guestbook-network:
    driver: bridge
```

Both services were connected to the same network:

```yaml
services:
  web:
    networks:
      - guestbook-network

  redis:
    networks:
      - guestbook-network
```

### Why a Custom Network Was Used

A custom Docker bridge network allows containers in the same Docker Compose project to communicate with each other using service names.

This means the Flask container can reach the Redis container using:

```text
redis
```

instead of using an IP address.

This is better because container IP addresses can change, but service names remain consistent inside the Docker Compose network.

### Step 1: Confirm Running Containers

I first checked that both containers were running:

```bash
docker compose ps
```

Expected running containers:

```text
guestbook-web
guestbook-redis
```

### Step 2: List Docker Networks

I listed the available Docker networks using:

```bash
docker network ls
```

The custom network appeared with a name similar to:

```text
en_guest_book_app_guestbook-network
```
### Screenshot
![Docker Network List](screenshots/docker-network-list.png)

Docker Compose automatically prefixes the network name with the project directory name.

### Step 3: Inspect the Custom Network

I inspected the custom Docker network using:

```bash
docker network inspect en_guest_book_app_guestbook-network
```

The inspection output showed that both containers were attached to the same network:

```text
guestbook-web
guestbook-redis
```
### Screenshot
![Docker Network Inspect](screenshots/docker-network-inspect.png)

This confirmed that the Flask and Redis containers were connected through the custom Docker network.

### Step 4: Test Redis Connection from the Flask Container

To verify communication directly, I entered the Flask container:

```bash
docker exec -it guestbook-web sh
```

Inside the Flask container, I opened the Python interpreter:

```bash
python
```

Then I tested the Redis connection:

```python
import redis
r = redis.Redis(host='redis', port=6379, decode_responses=True)
r.ping()
```

Expected output:

```python
True
```

The `True` response confirmed that the Flask container could successfully communicate with the Redis container using the service name `redis`.

### Exit Commands

After testing, I exited the Python interpreter:

```python
exit()
```

Then I exited the Flask container:

```bash
exit
```

### Screenshot Evidence
![Redis Ping from Flask Container](screenshots/redis-ping-from-web-container.png)

### Explanation

The network verification proved that Docker Compose networking was working correctly.

The Flask container and Redis container were connected to the same custom bridge network. Because of this, the Flask application could communicate with Redis using the service name `redis`.

This is important because containers should not rely on hardcoded IP addresses. Docker Compose service names provide a reliable way for containers to discover and communicate with each other.

### What I Learned

I learned that Docker Compose automatically provides DNS resolution for services connected to the same network.

I also learned that `localhost` should not be used when one container needs to communicate with another container. Inside a container, `localhost` refers to that same container, not another service.

For this reason, the Flask application connects to Redis using:

```python
host='redis'
```

This works because `redis` is the service name defined in the Docker Compose file.

--- 

## Docker Volume Persistence Testing

### Purpose

Docker volumes were used to make sure Redis data persists even when containers are stopped and recreated.

This step verifies that guestbook messages stored in Redis are not lost after running `docker compose down` and starting the containers again.

### Why Docker Volumes Are Needed

Containers are temporary by design.

If data is stored only inside a container, that data may be lost when the container is removed or recreated.

To prevent this, Redis was configured to use a named Docker volume.

The volume stores Redis data outside the lifecycle of the Redis container.

### Docker Compose Volume Configuration

The named volume was defined in the `docker-compose.yml` file:

```yaml
volumes:
  redis-data:
```

The volume was attached to the Redis service:

```yaml
redis:
  image: redis:alpine
  container_name: guestbook-redis
  volumes:
    - redis-data:/data
  networks:
    - guestbook-network
```

### Volume Explanation

| Configuration | Explanation |
|---|---|
| `redis-data` | The named Docker volume used to persist Redis data |
| `/data` | The directory inside the Redis container where Redis stores data |
| `redis-data:/data` | Mounts the named Docker volume to the Redis data directory |

### Persistence Test Flow

The persistence test followed this process:

```text
Submit message in Guestbook application
        |
        v
Stop and remove containers using docker compose down
        |
        v
Start containers again using docker compose up -d
        |
        v
Check if the submitted message still exists
```

### Step 1: Confirm Containers Were Running

I first checked that both containers were running:

```bash
docker compose ps
```

Expected containers:

```text
guestbook-web
guestbook-redis
```

### Step 2: Submit a Test Message

I opened the Guestbook application in the browser:

```text
http://localhost:5001
```

Then I submitted a test message:

```text
Testing Redis volume persistence
```

The message appeared successfully in the Guestbook application.

### Step 3: Stop and Remove Containers

I stopped and removed the containers using:

```bash
docker compose down
```

This command stops and removes the containers and network.

However, it does not remove named volumes unless the `-v` option is added.

I did not use:

```bash
docker compose down -v
```

because that would remove the Redis volume and delete the stored data.

### Screenshot
![Guestbook Message Before Docker Compose Down](screenshots/volume-test-message-before-down.png)

### Step 4: Start the Containers Again

I started the containers again using:

```bash
docker compose up -d
```

Then I confirmed that the containers were running:

```bash
docker compose ps
```

### Step 5: Verify Message Persistence

After restarting the containers, I opened the application again:

```text
http://localhost:5001
```

The message submitted before stopping the containers was still visible.

This confirmed that Redis data persisted successfully through the Docker named volume.

### Step 6: Verify the Docker Volume Exists

I listed the Docker volumes using:

```bash
docker volume ls
```

The Redis volume appeared with a name similar to:

```text
en_guest_book_app_redis-data
```
### Screenshot
![Docker Volume List](screenshots/docker-volume-list.png)


### Commands Used

```bash
docker compose ps
docker compose down
docker compose up -d
docker compose ps
docker volume ls
```

### Expected Result

The submitted guestbook message should remain available after the containers are stopped and recreated.

This proves that the Redis data is stored in the Docker volume instead of only inside the Redis container.

### Screenshot Evidence

![Guestbook Message After Docker Compose Up](screenshots/volume-test-message-after-up.png)

### Important Note

The command below should not be used during the persistence test:

```bash
docker compose down -v
```

This command removes named volumes.

If it is used, the Redis volume will be deleted and the stored guestbook messages will be lost.

### What I Learned

I learned that Docker containers are temporary, but Docker volumes provide persistent storage.

I also learned that Redis stores data inside the `/data` directory, and by mounting a named volume to this directory, the guestbook messages can survive container removal and recreation.

This confirmed that the application uses Docker volumes correctly for Redis persistence.

---

## Docker Scout Vulnerability Scanning

### Purpose

Docker Scout was used to scan the Guestbook application image for security vulnerabilities.

This step helped identify vulnerable packages inside the Docker image and provided recommendations for improving the image security.

### Image Scanned

The Docker image scanned was:

```text
guestbook-app:v1
```

### Docker Scout Version Check

Before scanning the image, I checked that Docker Scout was available using:

```bash
docker scout version
```

### Docker Scout CVE Scan

I scanned the image for vulnerabilities using:

```bash
docker scout cves guestbook-app:v1
```

### Initial Scan Result

Docker Scout successfully analyzed the image and indexed 132 packages.

The scan detected:

```text
11 vulnerable packages
38 total vulnerabilities
```

### Vulnerability Summary

| Severity | Count |
|---|---:|
| Critical | 1 |
| High | 2 |
| Medium | 7 |
| Low | 26 |
| Unspecified | 2 |

### Analyzed Image Details

| Field | Value |
|---|---|
| Image | `guestbook-app:v1` |
| Digest | `a5769e51cb55` |
| Platform | `linux/amd64` |
| Size | `57 MB` |
| Packages | `132` |
| Vulnerabilities | `1C 2H 7M 26L 2?` |

### Vulnerable Packages Found

Docker Scout reported vulnerabilities in the following packages:

```text
perl
pip
tar
glibc
util-linux
systemd
coreutils
sqlite3
apt
shadow
openssl
```

### Notable Findings

The initial scan showed that the image contained one critical vulnerability and two high vulnerabilities.

The package with the highest severity findings was:

```text
perl 5.40.1-6
```

Docker Scout reported the following severity counts for the `perl` package:

```text
1 Critical
2 High
2 Medium
2 Low
```

The scan also reported vulnerabilities in `pip 25.0.1`, including medium and low severity issues with available fixed versions.

### Screenshot
![Docker Scout CVE Scan](screenshots/docker-scout-cves.png)


### Docker Scout Recommendations

After scanning for CVEs, I checked Docker Scout recommendations using:

```bash
docker scout recommendations guestbook-app:v1
```

### Recommendation Result

Docker Scout detected the current base image as:

```text
python:3.12-slim
```

Docker Scout reported that the current base image was up to date, but still contained vulnerabilities.

The current base image had:

```text
1 Critical
2 High
7 Medium
26 Low
2 Unspecified
```

### Recommended Base Image Options

Docker Scout suggested alternative base image tags, including:

| Recommended Tag | Vulnerability Result | Notes |
|---|---|---|
| `3.13-slim` | `1C 2H 3M 25L 2?` | Removes 5 vulnerabilities |
| `3.14-slim` | `1C 2H 3M 25L 2?` | Removes 5 vulnerabilities |
| `alpine` | `0C 0H 0M 0L` | Removes all detected vulnerabilities and reduces image size |

### Best Recommendation

The strongest recommendation was to use:

```text
python:alpine
```

Docker Scout showed that the Alpine-based image would reduce the vulnerability count to:

```text
0 Critical
0 High
0 Medium
0 Low
```

It also showed that the Alpine image was smaller than the current image.

### Dockerfile Security Improvement

Based on the Docker Scout recommendation, the Dockerfile base image was updated.

The original base image was:

```dockerfile
FROM python:3.12-slim
```

It was changed to:

```dockerfile
FROM python:alpine
```

### Updated Dockerfile

```dockerfile
FROM python:alpine

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```
### Screenshot
![Updated Dockerfile with Alpine Base Image](screenshots/dockerfile-alpine-update.png)

### Rebuild After Security Improvement

After updating the Dockerfile, the application image was rebuilt using Docker Compose:

```bash
docker compose down
docker compose up --build -d
```

### Application Verification

After rebuilding the image, I confirmed that the application still worked by opening it in the browser:

```text
http://localhost:5001
```

The Guestbook application loaded successfully after the base image change.

### Rescan Command

After rebuilding the image with the Alpine base image, the image should be scanned again using:

```bash
docker scout cves guestbook-app:v1
```

Docker Scout recommendations can also be checked again using:

```bash
docker scout recommendations guestbook-app:v1
```

### Screenshot Evidence

![Application Running After Image Rebuild](screenshots/app-running-after-alpine-rebuild.png)

### What I Learned

I learned that Docker Scout can be used to scan Docker images for known vulnerabilities.

I also learned that vulnerabilities can come from both application dependencies and operating system packages included in the base image.

The scan showed that the original `python:3.12-slim` image had several vulnerabilities. Docker Scout recommended using an Alpine-based Python image because it was smaller and had fewer detected vulnerabilities.

By changing the base image from `python:3.12-slim` to `python:alpine`, the image became more secure and lightweight.

This showed how Docker Scout can be used not only to identify vulnerabilities, but also to guide image improvement decisions.


---


## Docker Hub Image Push

### Purpose

Docker Hub was used to publish the Guestbook application image to an online container registry.

This makes the Docker image available outside the local machine and allows others to pull and run the image.

### Local Image

The local Docker image used for this project was:

```text
guestbook-app:v1
```

Before pushing the image, I confirmed that the image existed locally using:

```bash
docker images
```

### Docker Hub Login

I logged in to Docker Hub from the terminal using:

```bash
docker login
```

This authenticated my local Docker CLI with my Docker Hub account.

### Image Tagging

Before pushing the image to Docker Hub, I tagged the local image using my Docker Hub username and repository name.

The tagging command followed this format:

```bash
docker tag guestbook-app:v1 oulaw09/guestbook:v1
```

The purpose of tagging the image was to prepare it for upload to Docker Hub.

Docker Hub requires the image name to include the Docker Hub username and repository name.

### Image Push

After tagging the image, I pushed it to Docker Hub using:

```bash
docker push outlaw09/guestbook:v1
```

This uploaded the `guestbook:v1` image to my Docker Hub repository.

### Docker Hub Repository

After the push completed successfully, I confirmed that the repository was created on Docker Hub.

The Docker Hub image link is:

```text
https://hub.docker.com/r/outlaw09/guestbook
```

### Commands Used

```bash
docker login
docker tag guestbook-app:v1 oulaw09/guestbook:v1
docker push outlaw09/guestbook:v1
```

### Command Explanation

| Command | Explanation |
|---|---|
| `docker login` | Authenticates the local Docker CLI with Docker Hub |
| `docker tag guestbook-app:v1 DOCKERHUB_USERNAME/guestbook:v1` | Tags the local image with the Docker Hub username, repository name, and version tag |
| `docker push DOCKERHUB_USERNAME/guestbook:v1` | Uploads the tagged image to Docker Hub |

### Screenshot Evidence

![Docker Login, Tag, and Push Success](screenshots/docker-push-success.png)

![Docker Hub Repository Created](screenshots/dockerhub-repository.png)

### What I Learned

I learned that Docker images can be stored locally and also pushed to a remote container registry such as Docker Hub.

I also learned that an image must be tagged using the Docker Hub username and repository name before it can be pushed.

The `docker push` command uploads the tagged image to Docker Hub, making it accessible for deployment, sharing, or project submission.





















