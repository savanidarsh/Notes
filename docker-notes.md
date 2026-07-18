# Docker In One Shot — Complete Notes

Based on "Docker In One Shot" by Train With Shubham, covering basics to advanced with hands-on projects. Includes cloud professional perspective throughout.

---

## 1. What is Docker?

Docker is an **open-source containerization tool** that packages applications with all their dependencies into portable units called **containers**.

### The classic problem Docker solves

You build a website on Windows. Your client runs macOS. The libraries, environment, and OS-level tools differ between the two machines. Your app breaks on the client's side. You say: *"It works on my machine!"*

Docker eliminates this by creating a **self-contained environment** (a container) that includes everything the app needs — code, libraries, runtime, OS-level packages. You ship this container to anyone, and it runs identically everywhere.

### How Docker got here

- **Pre-2013**: A company called **dotCloud** faced the "works on my machine" problem internally. They containerized their workloads to fix it.
- **2013**: Docker was released publicly at the **PyCon** conference.
- **2017**: Docker was donated to the **CNCF** (Cloud Native Computing Foundation), the home for open-source cloud-native projects.
- **Today**: Docker is used by virtually every organization. It's an industry standard.

### Cloud professional perspective

Docker is a **non-negotiable skill** for DevOps, Cloud, and Security roles. Every major cloud provider has container services built around Docker: AWS ECS/EKS, Azure AKS/ACI, GCP GKE. Understanding Docker is the gateway to Kubernetes, CI/CD pipelines, and modern cloud-native architectures.

---

## 2. Virtualization vs Containerization

Before Docker, we used **Virtual Machines (VMs)** to isolate environments. Docker uses **containers** instead. The difference is fundamental.

### Virtual Machines (Virtualization)

- Use a **Hypervisor** (VMware, VirtualBox, Hyper-V) to create VMs
- Each VM runs a **full guest operating system** on top of the host OS
- The hypervisor allocates **dedicated** CPU, RAM, and disk to each VM
- Heavy: with 8GB RAM, you can run maybe 1–2 VMs before resources run out

### Containers (Containerization)

- Use a **Container Engine** (Docker Engine) instead of a hypervisor
- Containers **share the host OS kernel** — they do NOT run their own OS
- Resources are **shared** with the host, not permanently allocated
- Lightweight: with 8GB RAM, you can run dozens of containers

### Diagram: the architectural difference

```
VIRTUALIZATION                         CONTAINERIZATION
┌──────────┬──────────┐               ┌─────┬─────┬─────┐
│  App A   │  App B   │               │App A│App B│App C│
│ Guest OS │ Guest OS │               │Bins │Bins │Bins │
│ (full)   │ (full)   │               └─────┴─────┴─────┘
└──────────┴──────────┘               │   Docker Engine   │
│      Hypervisor      │              │(shares host kernel)│
│  Host Operating Sys  │              │ Host Operating Sys │
│      Hardware         │              │     Hardware       │
└───────────────────────┘              └────────────────────┘
```

### Container tools (not just Docker)

Docker is the most popular, but alternatives exist:
- **Podman** — daemonless container engine (no root required)
- **containerd** — low-level container runtime (Docker uses this internally)

### Cloud professional perspective

In cloud environments you'll encounter both. VMs power your EC2 instances (IaaS), while containers run inside those VMs or on managed container services. Most production workloads today use containers orchestrated by Kubernetes running on cloud VMs. Understanding both is essential.

---

## 3. Docker Architecture

Docker's architecture has **three core components** that work together.

### Docker Engine (Docker Application Container Engine)

The runtime environment where all containers execute. This is the heart of Docker.

### Docker Daemon (dockerd)

A **background service/process** that manages the lifecycle of containers. It:
- Listens for Docker CLI commands
- Manages container creation, start, stop, deletion
- Uses **containerd** internally — a CNCF project written in Go that handles the low-level container operations

### Docker CLI

The **command-line interface** you use to interact with Docker. Every command you type (`docker run`, `docker build`, `docker ps`) goes through the CLI to the Docker Daemon.

### Docker Client / Docker Desktop

A GUI application that connects to Docker Engine via its REST API. Shows containers, images, volumes visually. Available for Windows, macOS, and Linux.

### How they connect

```
You type a command
        │
   Docker CLI ──► Docker Daemon (dockerd)
                        │
                   containerd
                        │
                   Containers
```

When you run `docker ps`:
1. CLI sends the command to Docker Daemon
2. Daemon queries containerd for running containers
3. Result is returned and displayed in your terminal

### Verifying the architecture on a live system

```bash
# Check if Docker Engine is running
sudo systemctl status docker
# Output: "Docker Application Container Engine is active and running"

# The CLI
docker   # shows all available commands

# The Daemon (background process)
# dockerd runs containerd internally
```

### Cloud professional perspective

When working with AWS ECS, Azure Container Instances, or GKE, the cloud provider manages the Docker Engine/Daemon for you. But understanding the architecture helps you debug issues, optimize container performance, and design proper CI/CD pipelines.

---

## 4. Installing Docker

### Option A: Local (Docker Desktop)

1. Go to [docker.com](https://docker.com) and download **Docker Desktop**
2. Create a Docker Hub account (free)
3. Install and sign in
4. Docker Desktop installs everything: Docker Engine, CLI, Daemon, containerd

Docker Desktop gives you a GUI where you can see containers, images, volumes, builds, and more.

### Option B: AWS EC2 Instance

**Launch an EC2 instance:**

```
Name:          docker-in-one-shot
AMI:           Ubuntu
Instance type: t2.micro (free tier) or t2.medium (4GB RAM, better for projects)
Key pair:      Create new (.pem for SSH)
Storage:       15GB (Docker images eat up space fast; free tier gives 30GB)
Security:      Allow SSH (port 22)
```

**Connect via SSH:**

```bash
cd Downloads
chmod 400 docker-in-one-shot-key.pem
ssh -i "docker-in-one-shot-key.pem" ubuntu@<your-public-ip>
```

**Install Docker:**

```bash
# Update system packages
sudo apt-get update

# Install docker.io (includes Engine, Daemon, CLI, containerd — everything)
sudo apt-get install docker.io

# Verify Docker is running
sudo systemctl status docker
```

**Fix the permission error:**

When you run `docker ps`, you'll get "permission denied" because your user isn't in the docker group.

```bash
# Add your current user to the docker group
sudo usermod -aG docker $USER

# Refresh group membership (without logging out)
newgrp docker

# Test — should work now
docker ps
```

### Cloud professional perspective

In production AWS environments, you'd use ECS or EKS rather than installing Docker manually on EC2. But understanding manual installation helps with building custom AMIs, troubleshooting, self-managed clusters, and dev/test environments. The `t2.micro` free tier works for learning, but `t2.medium` (4GB RAM) is better when running multiple containers simultaneously.

---

## 5. Docker Images

### What is an image?

A Docker image is a **read-only blueprint** that contains everything needed to run an application:
- The application source code
- All required libraries and dependencies
- A base operating system environment
- Instructions on how to run the application

Think of it as a **recipe** or **cheat sheet**. The image itself doesn't run — you create **containers** from it.

### The golden rule

```
Dockerfile ──(docker build)──► Docker Image ──(docker run)──► Docker Container
(recipe)                        (blueprint)                    (running app)
```

- **Dockerfile** = set of instructions to build an image
- **Docker Image** = the built artifact containing everything
- **Docker Container** = a running instance of an image

You can create **multiple containers** from the same image, just like printing multiple copies from the same template.

### Where do images come from?

Two sources:
1. **Pull pre-built images** from Docker Hub (like `mysql`, `nginx`, `python`)
2. **Build your own** from a Dockerfile

### Image commands

```bash
# List all local images
docker images

# Pull an image from Docker Hub
docker pull hello-world
docker pull mysql
docker pull nginx

# Remove an image
docker rmi <image-id>

# Remove ALL images (force)
docker rmi -f $(docker images -aq)
```

### Docker Hub login

Docker Hub is the default public registry where images are stored. You need an account.

```bash
# Login (use Personal Access Token instead of password — more secure)
docker login
# Username: your-username
# Password: <paste personal access token>
```

To generate a Personal Access Token: Docker Hub → Account Settings → Personal Access Tokens → Generate New Token (give read/write/delete access).

### Pulling and running your first image

```bash
# Pull the hello-world test image
docker pull hello-world

# Run it (creates a container from the image)
docker run hello-world
# Output: "Hello from Docker! This message shows that your installation
#          appears to be working correctly."

# You don't need to pull first — docker run auto-pulls if not found locally
docker run hello-world
```

### Cloud professional perspective

In enterprise environments, you'd use **private registries** instead of Docker Hub: AWS ECR, Azure ACR, Google Artifact Registry, or self-hosted Harbor. CI/CD pipelines automatically build images and push them to these registries. Image layer caching and size optimization are critical for fast deployments.

---

## 6. Docker Containers

### What is a container?

A container is a **running instance** of a Docker image. It's where your application actually executes. Containers are isolated, lightweight, and ephemeral (data is lost when deleted unless you use volumes).

### Container lifecycle

```
Created ──► Running ──► Stopped ──► Removed
                │                      ▲
                └── Restarted ─────────┘
```

### Essential container commands

```bash
# Run a container
docker run <image-name>

# Run in detached/background mode (-d)
docker run -d <image-name>

# Run with interactive terminal and detached (-itd keeps it alive)
docker run -itd ubuntu

# List running containers
docker ps

# List ALL containers (including stopped/exited)
docker ps -a

# Stop a running container
docker stop <container-id>

# Start a stopped container
docker start <container-id>

# Restart a container
docker restart <container-id>

# Remove a stopped container
docker rm <container-id>

# Force stop and remove
docker stop <id> && docker rm <id>
```

### Entering a container (exec)

```bash
# Open a bash shell inside a running container
docker exec -it <container-id> bash

# Example: enter a MySQL container and use the database
docker exec -it <mysql-container-id> bash
mysql -u root -p root
SHOW DATABASES;
CREATE DATABASE devops;
USE devops;
exit   # exit MySQL
exit   # exit container shell
```

### Port mapping (-p)

Containers are isolated. To access an app running inside a container from the outside world, you must **map** ports.

```bash
# Syntax: -p <host-port>:<container-port>
docker run -d -p 8080:80 nginx

# Now access via http://<server-ip>:8080
```

```
┌────────────────────────────────┐
│       Host Machine             │
│                                │
│   Port 8080 ◄──── mapped ──►  │
│                                │
│   ┌──────────────────────┐     │
│   │   Docker Container    │     │
│   │   App running on :80  │     │
│   └──────────────────────┘     │
└────────────────────────────────┘
```

### Environment variables (-e)

Many containers need configuration via environment variables.

```bash
# MySQL requires a root password
docker run -d -e MYSQL_ROOT_PASSWORD=root mysql

# Multiple env vars — each needs its own -e flag
docker run -d \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=devops \
  mysql
```

### Logs and debugging

```bash
# View container logs
docker logs <container-id>

# Attach to a container (live log stream)
docker attach <container-id>
# Detach without stopping: Ctrl+P, Ctrl+Q
```

### Why -itd matters

If you run `docker run ubuntu` it will start, do nothing, and exit immediately. Ubuntu's default command finishes instantly. To keep it alive:

```bash
# -i = interactive, -t = terminal, -d = detached (background)
docker run -itd ubuntu
# Now the container stays running
```

### Cloud professional perspective

In cloud environments (AWS ECS, Kubernetes), you rarely interact with containers via `docker exec` in production. Instead, you use centralized logging (CloudWatch, Datadog), health checks, and monitoring dashboards. Port mapping in Docker corresponds to configuring **Security Groups** (AWS), **NSGs** (Azure), or **Firewall Rules** (GCP). Always follow the principle of least privilege — only expose necessary ports.

---

## 7. Writing Dockerfiles

### What is a Dockerfile?

A Dockerfile is a text file containing **instructions** (steps) to build a Docker image. Think of it as a recipe — follow the steps, and you get the same result every time.

### Dockerfile syntax

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Set the base image (always the first line) |
| `WORKDIR` | Set working directory inside the container |
| `COPY` | Copy files from host machine to container |
| `RUN` | Execute a command during image build (creates a layer) |
| `CMD` | Default command when container starts (can be overridden) |
| `ENTRYPOINT` | Fixed command when container starts (cannot be overridden) |
| `EXPOSE` | Document which port the app listens on (informational only) |
| `ENV` | Set environment variables |
| `LABEL` | Add metadata (author, version, etc.) |

### Layers and caching

Every instruction in a Dockerfile creates a **layer**. Docker caches layers. If you change line 4, only layers 4+ are rebuilt — layers 1–3 come from cache. This makes rebuilds fast.

### CMD vs ENTRYPOINT

- **CMD**: Sets the default command. Can be overridden at runtime with `docker run <image> <new-command>`.
- **ENTRYPOINT**: Sets a fixed command. Cannot be overridden. You can combine both: ENTRYPOINT = the executable, CMD = default arguments.

```dockerfile
# CMD example — can be overridden
CMD ["java", "Main"]

# ENTRYPOINT example — cannot be overridden
ENTRYPOINT ["python"]
CMD ["run.py"]
# Runs: python run.py (but you can override run.py with another file)
```

### Example: Java application

```dockerfile
FROM openjdk:17-jdk-alpine
WORKDIR /app
COPY src/Main.java /app/Main.java
RUN javac Main.java
CMD ["java", "Main"]
```

Build and run:

```bash
docker build -t java-app .
docker run java-app
# Output: Hello Docker! Current date is Wednesday November 6th...
```

### Example: Python Flask application

```dockerfile
FROM python:3.9
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
ENTRYPOINT ["python"]
CMD ["run.py"]
```

Build and run:

```bash
docker build -t flask-app .
docker run -d -p 80:80 flask-app
```

### Example: Node.js application

```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "index.js"]
```

### The universal Dockerfile pattern

Regardless of language, the pattern is always:

1. **Pick a base image** (`FROM`) — provides the runtime/language
2. **Set a working directory** (`WORKDIR`) — a folder inside the container
3. **Copy your code** (`COPY`) — from host machine to container
4. **Install dependencies** (`RUN`) — pip install, npm install, mvn install, etc.
5. **Run the app** (`CMD` or `ENTRYPOINT`)

### Rebuilding after code changes

When you change your source code on the host, the image is **not** auto-updated. You must rebuild:

```bash
docker build -t my-app .
docker run my-app
```

Docker uses cached layers for unchanged steps and only rebuilds what changed.

### Cloud professional perspective

As a DevOps/Cloud engineer, you don't write application code, but you **must** know how to write Dockerfiles for any language or framework. When in doubt: check the project README, ask the developer, or search "how to run/install [framework] [language]." The Dockerfile is your bridge between development and deployment.

---

## 8. Docker Networking

### Why networking matters

Each Docker container is **isolated** by default. Container A cannot talk to Container B unless they share a network. If your Flask app needs to connect to a MySQL database running in another container, you need Docker networking.

### Network types

Docker has seven network driver types. Four are important for daily use:

| Type | What it does | When to use it |
|------|-------------|----------------|
| **Bridge** (default) | Creates a virtual bridge between host and containers | Default for standalone containers |
| **Host** | Container shares the host's network stack directly | When you need maximum network performance |
| **User-defined bridge** | Custom bridge you create with a name | Multi-container apps (recommended) |
| **None** | No network at all — completely isolated | Security-sensitive workloads, batch jobs |

The remaining three (macvlan, ipvlan, overlay) are for Docker Swarm multi-host networking and are largely superseded by Kubernetes networking.

### Container name = hostname

On a **user-defined bridge** network, containers can reference each other by **container name** as the hostname. This is why naming containers matters.

```
Container: flask-app                Container: mysql
  │ MYSQL_HOST=mysql ──────────────►  │
  │                                   │
  └─────── same network ──────────────┘
           (two-tier)
```

### Network commands

```bash
# List all networks
docker network ls

# Create a custom bridge network
docker network create my-network -d bridge

# Inspect a network (see attached containers, IP ranges)
docker network inspect my-network

# Run a container on a specific network
docker run -d --name my-app --network my-network my-image

# Connect an existing container to a network
docker network connect my-network existing-container
```

### Practical example: connecting Flask + MySQL

```bash
# 1. Create a shared network
docker network create two-tier -d bridge

# 2. Run MySQL on that network
docker run -d \
  --name mysql \
  --network two-tier \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=devops \
  mysql

# 3. Run Flask app on the same network
docker run -d \
  --name flask-app \
  --network two-tier \
  -p 5000:5000 \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=root \
  -e MYSQL_DB=devops \
  two-tier-backend:latest

# 4. Verify both containers are on the same network
docker network inspect two-tier
# Shows both containers in the "Containers" section
```

### Common networking mistakes

- **Forgetting to put containers on the same network** — the #1 cause of "unknown server host" errors
- **Using the wrong container name as hostname** — the `MYSQL_HOST` value must exactly match the container name
- **Not opening ports in cloud security groups** — container ports must also be allowed in AWS Security Groups / Azure NSGs

### Cloud professional perspective

Docker networking maps to cloud networking concepts. Bridge networks are analogous to VPC subnets. In production, you'd use AWS VPC networking, Azure VNets, or GCP VPCs with proper network segmentation. Always use **user-defined bridge networks** (not the default bridge) for multi-container apps — they provide automatic DNS resolution by container name, which the default bridge does not.

---

## 9. Docker Volumes & Storage

### The problem: containers are ephemeral

When you delete a Docker container, **all data inside it is gone forever**. This is by design — containers are meant to be disposable.

Example: You run a MySQL container, add records, then accidentally delete the container. All your database data is lost.

### The solution: Docker Volumes

Volumes **persist data** by mapping a location on the host machine to a location inside the container. Even if the container is deleted, the data remains safely on the host.

```
┌──────────────────────────┐
│      Host Machine        │
│                          │
│  /var/lib/docker/        │◄── Data persists here
│  volumes/mysql-data/     │    even if container dies
│           ▲              │
│           │ (bind mount) │
│  ┌────────┴────────────┐ │
│  │  MySQL Container    │ │
│  │  /var/lib/mysql      │ │
│  └─────────────────────┘ │
└──────────────────────────┘
```

### Method 1: Named volumes (recommended)

```bash
# Create a named volume
docker volume create mysql-data

# Use it when running a container
docker run -d \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql

# Inspect where the volume lives on the host
docker volume inspect mysql-data
# Shows: Mountpoint: /var/lib/docker/volumes/mysql-data/_data
```

### Method 2: Bind mounts (host path)

```bash
# Create a directory on host
mkdir -p ~/volumes/mysql

# Mount that directory to the container
docker run -d \
  -v /home/ubuntu/volumes/mysql:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql
```

### Volume commands

```bash
# List all volumes
docker volume ls

# Create a volume
docker volume create <name>

# Inspect a volume (see mount path on host)
docker volume inspect <name>

# Remove a volume
docker volume rm <name>
```

### Proving persistence works

1. Run MySQL with a volume, add data
2. Stop and **delete** the container (`docker stop` + `docker rm`)
3. Run a new MySQL container with the **same volume**
4. All your data is still there

Without a volume, step 3 gives you an empty database.

### Cloud professional perspective

Volumes map to persistent storage services in the cloud: AWS EBS volumes, Azure Managed Disks, GCP Persistent Disks. When running containers on ECS/EKS, you'd use **EFS** (Elastic File System) for shared persistent storage across multiple containers. **Never rely on container filesystem for important data.** Always use volumes for databases, file uploads, and logs.

---

## 10. Docker Compose

### The problem: manual orchestration is painful

Running a multi-container app manually means typing multiple long commands:
- `docker network create ...`
- `docker volume create ...`
- `docker build -t backend .`
- `docker run -d --name db --network ... -e ... -v ... mysql`
- `docker run -d --name app --network ... -e ... -p ... backend`

For 3+ containers, this gets unmanageable fast.

### What is Docker Compose?

Docker Compose is a tool that lets you define and manage **multi-container applications** in a single YAML file. One command to start everything, one command to stop everything.

```bash
# Start everything defined in docker-compose.yml
docker compose up -d

# Stop and remove everything
docker compose down
```

### Installing Docker Compose

```bash
sudo apt-get install docker-compose-v2
```

### docker-compose.yml structure

```yaml
version: "3.8"

services:
  # Each service = one container
  service-name:
    image: image-name             # Use pre-built image
    # OR
    build:
      context: ./path             # Build from Dockerfile
    container_name: my-container
    ports:
      - "8080:80"                 # host:container
    environment:
      - KEY=value
    env_file:
      - .env                      # Load from file
    volumes:
      - vol-name:/path/in/container
    networks:
      - my-network
    depends_on:
      - other-service             # Start after this service
    restart: always               # Auto-restart on failure
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    command: "custom start command"

volumes:
  vol-name:

networks:
  my-network:
```

### Key properties explained

| Property | Purpose |
|----------|---------|
| `image` | Use a pre-built image from Docker Hub |
| `build.context` | Build an image from a Dockerfile at this path |
| `container_name` | Give the container a specific name (used as hostname) |
| `ports` | Map host:container ports |
| `environment` | Pass environment variables inline |
| `env_file` | Load environment variables from a file |
| `volumes` | Mount persistent storage |
| `networks` | Connect to specific networks |
| `depends_on` | Start order — this service starts after the dependency |
| `restart` | Restart policy: `always`, `on-failure`, `unless-stopped` |
| `healthcheck` | Verify a service is truly ready before dependents connect |
| `command` | Override the default CMD from the Dockerfile |

### Health checks: why depends_on isn't enough

`depends_on` only waits for a container to **start**, not for the service inside to be **ready**. MySQL's container starts in 2 seconds, but MySQL itself takes 15–30 seconds to initialize. Without health checks, your app tries to connect to MySQL before it's accepting connections — and crashes.

```yaml
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-proot"]
  interval: 10s       # Check every 10 seconds
  timeout: 5s         # Max 5 seconds per check
  retries: 5          # Try 5 times before marking unhealthy
  start_period: 60s   # Give 60 seconds for initial startup
```

### Docker Compose commands

```bash
# Start all services (foreground — see logs)
docker compose up

# Start all services (background)
docker compose up -d

# Start with forced rebuild of images
docker compose up --build

# Stop and remove all containers, networks
docker compose down

# View running services
docker compose ps

# View logs
docker compose logs
```

### Cloud professional perspective

Docker Compose is excellent for **development and testing** but is **not used in production** at scale. In production you'd use Kubernetes (EKS, AKS, GKE), AWS ECS with Task Definitions, or similar orchestration tools. However, Docker Compose files closely mirror Kubernetes manifests and ECS task definitions conceptually. Mastering Compose makes transitioning to production tools much easier. Think of `docker-compose.yml` as your "local Kubernetes."

---

## 11. Docker Registry & Docker Hub

### What is a registry?

A Docker Registry is a **storage and distribution system** for Docker images. Docker Hub is the default public registry — think of it as "GitHub for Docker images."

### Tagging and pushing images

Images on Docker Hub must be prefixed with your username.

```bash
# Step 1: Tag your local image for Docker Hub
docker image tag my-local-image:latest username/my-image:latest

# Step 2: Push to Docker Hub
docker push username/my-image:latest

# Step 3: Anyone can now pull it
docker pull username/my-image:latest
```

### Using Hub images in Docker Compose

Once an image is pushed to Docker Hub, you can reference it in Compose instead of building locally:

```yaml
services:
  my-app:
    image: username/my-image:latest   # Pull from Hub instead of building
    ports:
      - "5000:5000"
```

### Cloud professional perspective

In enterprise environments, use **private registries**: AWS ECR (Elastic Container Registry), Azure ACR, Google Artifact Registry, or self-hosted Harbor. Private registries provide vulnerability scanning, access control (IAM policies), encryption at rest, and geo-replication. CI/CD pipelines (GitHub Actions, Jenkins, GitLab CI) automatically build, scan, and push images. Never store secrets or credentials inside Docker images.

---

## 12. Multi-Stage Docker Builds

### The problem: bloated images

A full Python 3.7 base image is ~994 MB. Your final image ends up over 1 GB. Large images mean slow downloads, slow uploads, slow deployments, more storage cost, and a larger attack surface.

### The solution: split into stages

Multi-stage builds use **two or more `FROM` statements** in one Dockerfile. Use a large image to build/install dependencies in stage 1, then copy only the necessary artifacts into a small image in stage 2.

### Before and after

```
Single stage:  python:3.7       → Final image: ~1.01 GB
Multi-stage:   python:3.7-slim  → Final image: ~142 MB

That's an ~85% reduction.
```

### How it works: Python example

```dockerfile
# ==========================================
# STAGE 1: Install dependencies (big image)
# ==========================================
FROM python:3.7 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

# ==========================================
# STAGE 2: Run the app (small image)
# ==========================================
FROM python:3.7-slim
WORKDIR /app

# Copy ONLY the installed packages from Stage 1
COPY --from=builder /usr/local/lib/python3.7/site-packages \
                    /usr/local/lib/python3.7/site-packages

# Copy application code from host
COPY . .

ENTRYPOINT ["python"]
CMD ["run.py"]
```

### How it works: Java/Spring Boot example

```dockerfile
# Stage 1: Build with Maven (large image)
FROM maven:3.8.3-openjdk-17 AS builder
WORKDIR /app
COPY . .
RUN mvn clean install -DskipTests

# Stage 2: Run with lightweight JDK (small image)
FROM openjdk:17-jdk-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

### The key insight

Stage 1 needs a full-fat image to **compile and install** everything. But once dependencies are installed, you don't need all that build tooling to **run** the app. Stage 2 uses a slim/alpine image and just copies the built artifacts.

### Build and verify

```bash
docker build -t flask-app-mini .
docker images
# flask-app-mini    142 MB  ← multi-stage
# flask-app         1.01 GB ← single-stage
```

### Cloud professional perspective

Multi-stage builds are a **production best practice**. Smaller images = faster ECR/ACR pulls during deployments, lower storage costs, faster auto-scaling (Kubernetes pulls images on every new pod), and a smaller attack surface for security scanning. Always use alpine or slim base images when possible. In CI/CD pipelines, multi-stage builds reduce build time and artifact size significantly.

---

## 13. Monitoring & Logging in Docker

### Viewing logs

```bash
# View all logs for a container
docker logs <container-id>

# Follow logs in real-time (like tail -f)
docker logs -f <container-id>

# Attach to a container's stdout (see live output)
docker attach <container-id>
# Detach without stopping: Ctrl+P, Ctrl+Q
```

### Saving logs to a file

```bash
# Run docker attach in background, output goes to nohup.out
nohup docker attach <container-id> &

# All container output is now in nohup.out
cat nohup.out
```

### Cloud professional perspective

In production, you **never** use `docker logs` manually. Configure centralized logging instead:

- **AWS**: CloudWatch Logs with the `awslogs` log driver
- **Azure**: Azure Monitor / Log Analytics
- **GCP**: Cloud Logging (Stackdriver)
- **Self-managed**: ELK Stack (Elasticsearch + Logstash + Kibana) or Grafana + Loki
- **Monitoring**: Prometheus + Grafana for metrics, alerting, and dashboards

You can configure log drivers directly in Docker Compose:

```yaml
services:
  my-app:
    logging:
      driver: awslogs
      options:
        awslogs-group: my-app-logs
        awslogs-region: us-east-1
```

---

## 14. Introduction to Kubernetes

### Why not just Docker in production?

Docker containers are easy to kill. A simple `docker stop` and `docker rm` wipes your app. There's no built-in mechanism for:
- **Auto-recovery** when containers crash
- **Auto-scaling** when traffic spikes
- **Resource limits** per container
- **Rolling updates** without downtime

### What is Kubernetes?

Kubernetes (K8s) is a **container orchestration platform** that manages Docker containers at scale. Think of an orchestra — each musician (container) plays their part, and the conductor (Kubernetes) keeps everything in harmony.

### What Kubernetes provides

- **Auto-healing**: Container crashes → K8s automatically restarts it
- **Auto-scaling**: Traffic increases → K8s spins up more containers (pods)
- **Resource limits**: Set CPU/memory caps per container
- **Rolling updates**: Deploy new versions with zero downtime
- **Service discovery**: Containers find each other automatically

### Core Kubernetes concepts

| Concept | What it is |
|---------|-----------|
| **Pod** | Smallest unit. Wraps one or more containers |
| **Deployment** | Manages a set of identical Pods (desired state) |
| **Service** | Networking layer connecting Deployments to each other and to users |
| **Ingress** | Routes external HTTP traffic to internal services (like Nginx reverse proxy) |

### Docker → Kubernetes relationship

Kubernetes doesn't replace Docker — it **orchestrates** Docker containers. Inside every Kubernetes Pod, Docker (or containerd) containers are running. Kubernetes manages their lifecycle at scale.

### Cloud professional perspective

Kubernetes is the industry standard for container orchestration:
- **AWS EKS** (Elastic Kubernetes Service)
- **Azure AKS** (Azure Kubernetes Service)
- **GCP GKE** (Google Kubernetes Engine)

Learning path: Docker → Docker Compose → Kubernetes. Docker Compose for development, Kubernetes for production. Certifications like CKA (Certified Kubernetes Administrator) and CKAD are highly valued alongside Docker knowledge.

---

## 15. Project 1 — Two-Tier Flask App

A Flask web application connected to a MySQL database, demonstrating Docker networking, volumes, and Docker Compose.

### Architecture

```
┌──────────────┐  network   ┌──────────────┐
│  Flask App   │◄──────────►│   MySQL DB   │
│  (Python)    │  "two-tier" │  (Database)  │
│  Port: 5000  │            │  Port: 3306  │
└──────────────┘            └──────────────┘
```

### docker-compose.yml

```yaml
version: "3.8"
services:
  mysql:
    image: mysql
    container_name: mysql
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=root
      - MYSQL_DATABASE=devops
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - two-tier
    restart: always
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-proot"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 60s

  flask:
    build:
      context: .
    container_name: two-tier-backend
    ports:
      - "5000:5000"
    environment:
      - MYSQL_HOST=mysql
      - MYSQL_USER=root
      - MYSQL_PASSWORD=root
      - MYSQL_DB=devops
    networks:
      - two-tier
    depends_on:
      - mysql
    restart: always

volumes:
  mysql-data:

networks:
  two-tier:
```

### Run it

```bash
docker compose up -d
# Access: http://<server-ip>:5000
# Don't forget to open port 5000 in your cloud security group!
```

---

## 16. Project 2 — Three-Tier Django Notes App

A Django web app with Nginx reverse proxy and MySQL database. Three containers working together.

### Architecture

```
User ──► Nginx (port 80) ──► Django (port 8000) ──► MySQL (port 3306)
         (reverse proxy)      (backend + UI)         (database)
```

Nginx acts as a **reverse proxy**: users hit port 80, Nginx forwards requests internally to Django on port 8000. Users never need to know about port 8000.

### Nginx config (default.conf)

```nginx
server {
    listen 80;
    location / {
        proxy_pass http://django_container:8000;
    }
}
```

### docker-compose.yml

```yaml
version: "3.8"
services:
  nginx:
    build:
      context: ./nginx
    container_name: nginx_container
    ports:
      - "80:80"
    networks:
      - notes-app
    depends_on:
      - django
    restart: always

  django:
    build:
      context: .
    container_name: django_container
    ports:
      - "8000:8000"
    env_file:
      - .env
    networks:
      - notes-app
    depends_on:
      - db
    restart: always
    command: >
      sh -c "python manage.py migrate --noinput &&
             gunicorn notes_app.wsgi --bind 0.0.0.0:8000"

  db:
    image: mysql
    container_name: mysql
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=root
      - MYSQL_DATABASE=test_db
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - notes-app
    restart: always
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-proot"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 60s

volumes:
  mysql-data:

networks:
  notes-app:
```

### Key troubleshooting lessons

1. **Missing network assignment** was the biggest issue — all containers that need to talk must be on the same network
2. **Container name = hostname** — the `DB_HOST` value in your `.env` must match the MySQL container name exactly
3. **Health checks prevent race conditions** — MySQL takes time to fully initialize; without health checks, Django tries to connect before MySQL is ready and crashes
4. **`depends_on` ≠ "wait until ready"** — it only waits for the container to start, not for the service to be ready. Health checks bridge this gap
5. **Rebuild after config changes** — use `docker compose up --build` to force rebuilding images after Dockerfile or code changes

---

## 17. Project 3 — Spring Boot Expense Tracker

A Java Spring Boot app with Thymeleaf frontend, MySQL database, and multi-stage Docker build. Optionally served via Nginx.

### Architecture

```
┌─────────────────────┐         ┌──────────────┐
│  Spring Boot App    │────────►│    MySQL     │
│  (Thymeleaf UI +   │ network │  (Database)   │
│   Java backend)     │         │              │
│  Port: 8080         │         │  Port: 3306  │
└─────────────────────┘         └──────────────┘
```

### Multi-stage Dockerfile

```dockerfile
# Stage 1: Build the JAR with Maven
FROM maven:3.8.3-openjdk-17 AS builder
WORKDIR /app
COPY . .
RUN mvn clean install -DskipTests

# Stage 2: Run with lightweight JDK
FROM openjdk:17-jdk-alpine
WORKDIR /app
COPY --from=builder /app/target/expenses-app.jar /app/expenses-app.jar
CMD ["java", "-jar", "expenses-app.jar"]
```

### Spring Boot environment variable mapping

Spring Boot `application.properties` uses dot notation. In Docker Compose environment variables, convert dots to underscores and make everything UPPERCASE:

```
spring.datasource.url       →  SPRING_DATASOURCE_URL
spring.datasource.username  →  SPRING_DATASOURCE_USERNAME
spring.datasource.password  →  SPRING_DATASOURCE_PASSWORD
```

### docker-compose.yml

```yaml
version: "3.8"
services:
  java-app:
    build:
      context: .
    container_name: expenses-app
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/expenses_tracker?allowPublicKeyRetrieval=true&useSSL=false
      - SPRING_DATASOURCE_USERNAME=root
      - SPRING_DATASOURCE_PASSWORD=test@123
    networks:
      - expenses-app-network
    depends_on:
      - mysql_db
    restart: always

  mysql_db:
    image: mysql
    container_name: mysql
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=test@123
      - MYSQL_DATABASE=expenses_tracker
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - expenses-app-network
    restart: always
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-ptest@123"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 60s

volumes:
  mysql-data:

networks:
  expenses-app-network:
```

### Key gotcha: MySQL JDBC connection

If your Spring Boot app can't connect to MySQL in Docker, add this to the JDBC URL:

```
?allowPublicKeyRetrieval=true&useSSL=false
```

Without `allowPublicKeyRetrieval=true`, Java's MySQL connector refuses to authenticate in a Docker container environment.

---

## 18. Bonus — Docker Scout & Docker Init

### Docker Scout: image security scanning

Docker Scout analyzes your images for known vulnerabilities (CVEs) — including the base image and all installed packages.

```bash
# Quick vulnerability overview
docker scout quickview <image-name>

# Detailed CVE report
docker scout cves <image-name>
```

Sample output:

```
Target: myapp:latest
  Critical:  0
  High:      6
  Medium:    6
  Low:       52

Base image: python:3.8-slim
  High:      3
  Medium:    1
  Low:       28
```

Use this to identify which base image is introducing vulnerabilities and switch to a safer alternative.

**Cloud perspective:** In enterprise environments, integrate image scanning into CI/CD. AWS ECR has built-in scanning. Tools like **Trivy** (open-source), Snyk, and Aqua Security are widely used. Block deployments of images with critical vulnerabilities using policy engines like OPA or Kyverno.

### Docker Init: auto-generate Dockerfiles

`docker init` interactively generates a Dockerfile, docker-compose.yml, .dockerignore, and README based on your project.

```bash
mkdir my-project && cd my-project
docker init
# Answer: platform (Go/Python/Node/Java), version, port
# It generates all Docker files with best practices (multi-stage, non-root user, etc.)
```

### .dockerignore

Similar to `.gitignore`, this file excludes files from the Docker build context. Keeps images clean and small.

```
node_modules
.env
.git
__pycache__
*.pyc
```

---

## Quick Reference — Command Cheat Sheet

### Images

```bash
docker images                          # List images
docker build -t name:tag .             # Build from Dockerfile
docker pull image:tag                  # Pull from registry
docker push image:tag                  # Push to registry
docker rmi <id>                        # Remove image
docker rmi -f $(docker images -aq)     # Remove ALL images
docker image tag old:tag new:tag       # Retag / rename
```

### Containers

```bash
docker run <image>                     # Run container
docker run -d <image>                  # Detached (background)
docker run -it <image> bash            # Interactive shell
docker run -itd <image>               # Interactive + detached
docker run -p 8080:80 <image>          # Port mapping
docker run -e KEY=VAL <image>          # Environment variable
docker run -v vol:/path <image>        # Volume mount
docker run --name X <image>            # Name the container
docker run --network net <image>       # Specify network
docker ps                              # Running containers
docker ps -a                           # All containers
docker stop <id>                       # Stop
docker start <id>                      # Start
docker restart <id>                    # Restart
docker rm <id>                         # Remove
docker exec -it <id> bash             # Shell into container
docker logs <id>                       # View logs
docker attach <id>                     # Attach (live logs)
docker inspect <id>                    # Full container details
```

### Networks

```bash
docker network ls                      # List
docker network create name -d bridge   # Create
docker network inspect name            # Inspect
docker network connect net container   # Attach container
```

### Volumes

```bash
docker volume ls                       # List
docker volume create name              # Create
docker volume inspect name             # Inspect
docker volume rm name                  # Remove
```

### Docker Compose

```bash
docker compose up                      # Start (foreground)
docker compose up -d                   # Start (background)
docker compose up --build              # Rebuild + start
docker compose down                    # Stop + remove all
docker compose ps                      # List services
docker compose logs                    # View logs
```

### Cleanup

```bash
docker system prune                    # Remove stopped containers, unused networks, dangling images
docker system prune -a                 # Remove everything unused
```
