# Week 2: Docker Containers and Bash Orchestration (02/12 – 08/12)

## Goals Achieved
- [x] Implemented `start.sh` with `pg_isready` loop for database readiness
- [x] Created idempotent network and volume creation logic
- [x] Wrote `stop.sh`, `reset.sh`, `status.sh`, and `push.sh`
- [x] All scripts pass `shellcheck` validation with no warnings
- [x] Created `Dockerfile` for C++ application and pushed initial image to Docker Hub


## Technical Detail
The `start.sh` script uses `set -euo pipefail` and `trap` for cleanup. It checks if the network and volume exist before creating them, ensuring safe repeated execution.