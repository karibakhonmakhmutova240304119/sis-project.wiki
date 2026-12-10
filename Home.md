# Student Information System (SIS)

## Overview
A C++ command-line Student Information System running inside Docker containers and connected to a PostgreSQL database via `libpqxx`.

## Architecture
- **Container 1:** Official `postgres:latest` image (persistent named volume)
- **Container 2:** Custom C++ application built from student's own `Dockerfile`
- **Network:** Private Docker bridge network for secure inter-container communication
- **Orchestration:** Pure Bash scripts (`start.sh`, `stop.sh`, `reset.sh`, `status.sh`, `push.sh`). No `docker-compose.yml` is used.


## Quick Links
- [Installation Guide](./INSTALL.md)
- [User Manual](./MANUAL.md)
- [Docker Hub Image](https://hub.docker.com/r/karibakhonmakhmutova240304119/sis-project-app)