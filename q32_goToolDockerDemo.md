Nice — let’s build a complete, exam-ready demonstration of **Docker**: what it is, how it works, why **Go** was a good choice for it, performance notes, and a hands-on step-by-step lab you can run during your practical. I’ll include runnable examples (a tiny Go web app), `Dockerfile`, `docker-compose.yml`, installation scripts, common Docker commands, and talking points for viva.

---

# 1) Short summary — what Docker is

Docker is an engine that **builds, ships and runs containers** — lightweight, portable runtime units that package an application and all its dependencies. A container runs on the host kernel but provides strong isolation (namespaces, cgroups). Docker organizes containers with images (layered, read-only) and a registry for sharing images.

---

# 2) Why Docker is written in Go (short, exam-style points)

* **Static binaries & easy cross-compilation**: Go creates single static executables which are easy to deploy.
* **Excellent concurrency primitives**: goroutines + channels make networking and daemon code simple and scalable.
* **Rich standard library**: networking, HTTP, TLS, archive/tar, JSON, etc., without many external deps.
* **Fast builds and small runtime requirements**: good for a daemon.
* **Strong ecosystem & portability**: easy to produce small server processes that run everywhere.

---

# 3) Docker architecture (concise)

* **Docker CLI** (client) — user commands (`docker run`, `docker build`)
* **Docker daemon (`dockerd`)** — server that manages images/containers
* **containerd** — container runtime manager (used by Docker)
* **runc** — OCI runtime that actually creates namespaces/cgroups and starts processes
* **Images** — layered, immutable filesystems (UnionFS-like)
* **Registry** — image storage (Docker Hub, private registries)
* **Networking** — bridge, host, overlay networks for containers
* **Storage** — volumes and bind mounts for persistent data
* **Security** — Linux namespaces, cgroups, seccomp, AppArmor/SELinux

---

# 4) Quick theory: how containers isolate processes

* **Namespaces**: PID, mount, net, UTS, IPC, user — isolate visibility of kernel resources.
* **cgroups**: resource control (CPU, memory, blkio).
* **Union filesystems** (overlayfs): layered images.
* **Capabilities / seccomp**: restrict syscalls and capabilities to reduce attack surface.

---

# 5) Hands-on demo — what you’ll run in the lab

We’ll:

1. Install Docker (script provided for Ubuntu).
2. Create a tiny Go HTTP app.
3. Dockerize it with a `Dockerfile`.
4. Build the image and run the container.
5. Show common Docker commands: `ps`, `logs`, `exec`, `inspect`, `images`, `rm`.
6. Demonstrate `docker-compose` with a second container (nginx reverse proxy).
7. Quick stress test and performance notes.

---

## A — Install Docker (Ubuntu script)

Save as `install_docker_ubuntu.sh` and run with `sudo`.

```bash
#!/bin/bash
set -e
# Install Docker Engine on Ubuntu (script for lab/demo)
# Tested on Ubuntu 20.04/22.04

sudo apt update
sudo apt install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Add Docker GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Add repo
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Allow current user to run docker without sudo (optional for demo)
sudo usermod -aG docker "$USER"

echo "Docker installed. You may need to re-login for group changes to take effect."
docker --version
```

(If exam environment is CentOS/RHEL, use the distro-specific install instructions. For containers/VMs you can show Docker already installed.)

---

## B — Minimal Go web app (files)

Create project directory:

```bash
mkdir -p docker-demo/go-web && cd docker-demo/go-web
```

`main.go`

```go
package main

import (
	"fmt"
	"net/http"
	"os"
)

func handler(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "Hello from Go in Docker!\nPID: %d\n", os.Getpid())
}

func main() {
	http.HandleFunc("/", handler)
	port := "8080"
	fmt.Println("Starting server on port", port)
	if err := http.ListenAndServe(":"+port, nil); err != nil {
		panic(err)
	}
}
```

`go.mod`

```text
module demo/go-web

go 1.20
```

---

## C — Dockerfile (multi-stage build for small image)

Create `Dockerfile` in same folder:

```Dockerfile
# Build stage
FROM golang:1.20-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -ldflags="-s -w" -o /app/main .

# Final stage: small runtime image
FROM alpine:3.18
RUN apk add --no-cache ca-certificates
COPY --from=build /app/main /app/main
EXPOSE 8080
ENTRYPOINT ["/app/main"]
```

Notes: multi-stage keeps final image small (only binary + certs).

---

## D — Build and run the container

From `docker-demo/go-web`:

```bash
# build image
docker build -t go-web-demo:1.0 .

# run container (detached) and map port 8080
docker run -d --name go-web -p 8080:8080 go-web-demo:1.0

# verify
docker ps
curl http://localhost:8080/
```

Expected curl output:

```
Hello from Go in Docker!
PID: 1
```

(Inside a container, the app usually runs as PID 1.)

---

## E — Useful Docker commands you must demonstrate (with short explanations)

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Show images
docker images

# View logs of a container
docker logs go-web

# Enter a running container (shell)
docker exec -it go-web /bin/sh

# Inspect container low-level details (network, mounts)
docker inspect go-web

# Stop / start / remove container
docker stop go-web
docker start go-web
docker rm go-web

# Remove image
docker rmi go-web-demo:1.0

# Show container resource usage (live)
docker stats go-web
```

For the exam, run a few of these and explain the output.

---

## F — docker-compose example (Go app + nginx reverse proxy)

Create `docker-compose.yml`:

```yaml
version: '3.8'
services:
  app:
    image: go-web-demo:1.0
    build: .
    container_name: go-web
    ports:
      - "8080:8080"

  proxy:
    image: nginx:stable-alpine
    container_name: nginx-proxy
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
```

Create `nginx.conf` mapping `/` to `http://app:8080`:

```nginx
server {
    listen 80;
    location / {
        proxy_pass http://app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Run:

```bash
docker-compose up -d --build
curl http://localhost/
```

This demonstrates service composition and service discovery via Docker Compose network.

---

## G — Quick stress check (demo only)

A small loop to hit endpoint and observe `docker stats`:

```bash
for i in $(seq 1 200); do curl -s http://localhost:8080/ >/dev/null & done
docker stats --no-stream
```

Talk about what you observe: CPU% and MEM usage in `docker stats`. Explain that real benchmarking requires tools like `wrk` or `ab` and multiple metrics (latency, p95, p99).

---

# 6) Performance notes & best practices

* **Containers are lightweight** — faster startup than VMs.
* **Overheads**: containers share host kernel — minimal CPU overhead; IO and network overhead may depend on storage driver and overlayfs.
* **Resource limits**: set cgroups with `--cpus`, `--memory` to control usage (e.g. `docker run --memory=256m --cpus="0.5" ...`).
* **Multi-stage builds** keep images small → better distribution & startup times.
* **Use alpine or distroless** base images for smaller images (security & speed benefits).
* **Avoid running as root** inside container for safety — add a non-root user in Dockerfile for production.
* **Use volume mounts** for persistent data, but be aware of performance implications for certain storage drivers.

---

# 7) Why Go helps Docker performance and maintainability (practical points)

* Docker daemon handles many concurrent network and disk tasks — goroutines give lightweight concurrency with low memory overhead.
* Static binary reduces runtime dependencies in production (less moving parts).
* Go’s single-binary distribution simplifies cross-platform releases and continuous delivery of daemon + CLI tools.

---

# 8) Talk points for viva / answer sheet (short bullets)

* Docker uses **namespaces** (PID, net, mount) and **cgroups** for isolation.
* Docker images are **layered**; `COPY`/`RUN` create layers. Layer caching speeds subsequent builds.
* `docker build -t name:tag .` creates an image; `docker run -p host:container image` runs it.
* Use `docker logs`, `docker exec -it`, `docker inspect` to debug.
* Use `docker-compose` for multi-service applications.
* Security considerations: prefer `SUID/CapDrop`, `seccomp`, do not run processes as root in containers.
* Swap Docker root to overlay2 for best performance in Linux (explain briefly if asked).

---

# 9) Example exam answer (concise) — compare Docker vs VM

* Docker containers: share host kernel, lightweight, faster startup, smaller images.
* VMs: full OS each, heavier, better isolation (hardware virtualized).
* Use containers for microservices, VMs for OS-level isolation when needed.

---

# 10) Ready-to-submit Markdown (`docker_demo.md`)

Below is a short markdown you can paste into your answer sheet.

```markdown
# Demonstration: Docker — theory, usage, and demo (with Go app)

## Aim
To demonstrate Docker: how it works, why it's implemented in Go, performance considerations, and hands-on usage (build, run, compose).

## Tools
- Docker Engine + Docker Compose
- Go (to build a sample application)
- nginx (as reverse proxy)

## Steps performed
1. Installed Docker (Ubuntu script).
2. Wrote a simple Go HTTP server (`main.go`).
3. Created a multi-stage `Dockerfile` for small image.
4. Built and ran the image:
   - `docker build -t go-web-demo:1.0 .`
   - `docker run -d --name go-web -p 8080:8080 go-web-demo:1.0`
5. Observed container with:
   - `docker ps`, `docker logs go-web`, `docker stats go-web`
6. Demonstrated multi-service with `docker-compose` (Go app + nginx).
7. Performed light stress test and explained results.

## Key commands (cheat sheet)
- `docker build -t name:tag .`
- `docker run -d --name container -p hostPort:containerPort image`
- `docker ps`, `docker logs <name>`, `docker exec -it <name> /bin/sh`
- `docker images`, `docker rmi <image>`
- `docker-compose up -d --build`

## Docker internals
- Client ↔ Daemon (`dockerd`) ↔ containerd ↔ runc (OCI)
- Isolation: Linux namespaces + cgroups
- Storage: image layers (overlay filesystem)
- Security: capabilities, seccomp, AppArmor/SELinux

## Why Go for Docker
- Static binaries, concurrency primitives, fast builds, small runtime dependencies.

## Performance notes
- Containers are lightweight; startup << VM.
- Resource limits via `--memory` and `--cpus`.
- Use multi-stage builds and small base images for fast pulls and security.

## Conclusion
Docker simplifies packaging and deploying applications. Go made Docker maintainable and performant because of its concurrency model, binary distribution, and standard library.

```

---

## Anything else you want for the demo?

I can:

* Produce a **PowerPoint** style lab script (step-by-step slides).
* Add a **seccomp/AppArmor example** to show security settings.
* Add a **small benchmark script** using `wrk` or `ab` (if allowed in the lab).
* Produce the `nginx.conf`, `docker-compose.yml`, and all files as a zip-like file that you can copy into the VM.

Which of those (if any) would you like me to add?
