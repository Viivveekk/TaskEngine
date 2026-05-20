# ⚡ VK Engine

> **Production-ready, full-stack task management — fully containerized, zero local dependencies.**

VK Engine is a distributed, multi-container task management architecture delivered entirely via Docker Hub. The system features a decoupled topology with an **Nginx reverse-proxy**, a **Flask REST API** application server, and a **persistent SQLite** database tier — all orchestrated through a single `docker-compose.yml`.

**Docker is the only prerequisite.** No local runtimes, compilers, or database engines required.

---

## 📐 Architecture Overview

```
Client Browser
      │
      ▼
┌─────────────────┐
│  Nginx (: 8080) │  ← Reverse Proxy / Static Assets
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Flask API     │  ← REST Application Server
│  (cloudtask-    │
│   backend)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ SQLite Database │  ← Persistent Volume
└─────────────────┘
```

**Docker Hub Images**
- `vivekkalwar/cloudtask-frontend`
- `vivekkalwar/cloudtask-backend`

---

## 🚀 Quick Start

### 1. Boot the Application Stack

From the directory containing your `docker-compose.yml`, run:

```bash
docker compose up -d
```

The orchestration engine will automatically:
- Pull pre-built images from Docker Hub
- Construct host bridge network topology
- Mount persistent database volumes
- Start all services in detached (background) mode

### 2. Access the Dashboard

Once all containers are running, open your browser at:

**👉 [http://localhost:8080](http://localhost:8080)**

---

## 🛠️ Infrastructure Lifecycle Management

Run these commands from within the project directory (where `docker-compose.yml` lives):

| Operation | Command | Description |
|---|---|---|
| **Status Check** | `docker compose ps` | Audit deployment states and active network port maps |
| **View Logs** | `docker compose logs backend` | Tail runtime logs and exception records from the API container |
| **Stop Services** | `docker compose stop` | Gracefully pause execution and preserve system resources |
| **Tear Down** | `docker compose down` | Destroy active runtime instances without altering persisted data |
| **Hard Reset** | `docker compose down -v` | Wipe containers and clear all local storage volumes |

```bash
# Audit deployment states and check active network port maps
docker compose ps

# Tail runtime application logs and exception records from the API container
docker compose logs backend

# Gracefully pause execution and preserve system resources
docker compose stop

# Destroy active runtime instances safely without altering persisted data
docker compose down

# Wipe container nodes and clear out all local storage volumes (Hard Reset)
docker compose down -v
```

> ⚠️ **Warning:** `docker compose down -v` permanently deletes all persisted data. Use only for a full system reset.

---

## 📦 Prerequisites

| Requirement | Version |
|---|---|
| [Docker](https://docs.docker.com/get-docker/) | 20.10+ |
| [Docker Compose](https://docs.docker.com/compose/) | v2.0+ |

That's it. No Python, Node.js, SQLite, or any other local tooling needed.

---

## 👨‍💻 Author

**Vivek Kalwar**

---

<p align="center">
  Built with Docker · Powered by Flask & Nginx · Distributed via Docker Hub
</p>
