# Week 2 - Progress Report

**Reporting Period:** December 2–8, 2026
**Check-in Date:** December 9, 2026
**Status:** Completed

## December 4 - PostgreSQL Infrastructure

### Completed Tasks

- Created four Week 2 GitHub issues (#6, #7, #8, #9).
- Created `feature/postgresql-setup` branch.
- Added environment configuration template (`.env.example`).
- Protected local environment configuration using `.gitignore`.
- Configured private Docker bridge network (`sis-network`).
- Configured persistent named volume (`sis-db-data`).
- Started PostgreSQL container (`sis-postgres`) successfully.
- Implemented database readiness checks using `pg_isready`.
- Automated PostgreSQL startup using Bash (`scripts/start.sh`).
- Verified repeated startup execution and container/network recreation.
- Passed ShellCheck validation.
- Updated `README.md` documentation.

### GitHub Activity

- Meaningful commits: 3
- Pull requests: 1 (#10)
- Self-review comments: 1
- New issues: 4
- Closed issues: 1 (#6)

## December 6 - C++ Application Docker Image & Connectivity

### Completed Tasks

- Created `feature/cpp-docker-image` branch from `develop` for Issue #7.
- Added `.dockerignore` to exclude `.env`, `.git`, and non-build files from the Docker image.
- Added `CMakeLists.txt` and initial C++17 `src/main.cpp` using `libpqxx` to connect to PostgreSQL via environment variables.
- Updated `Dockerfile` to compile and run `sis_app` with CMake.
- Built `sis-project-app:latest` image and verified `.env` is excluded from `/app`.
- Verified live inter-container communication between `sis-app` and `sis-postgres` (`sis_db`) over `sis-network`.
- Merged PR #11 into `develop`, deleted the merged feature branch, and closed Issue #7.

### GitHub Activity

- Meaningful commits: 3
- Pull requests: 1 (#11)
- Closed issues: 1 (#7)

## December 8 - Bash Orchestration, Data Persistence & Docker Hub Publication

### Completed Tasks

- Created `feature/bash-orchestration` branch from `develop` for Issue #8.
- Updated `scripts/start.sh` with C++ image/container orchestration, error trap handling, and idempotent checks.
- Implemented idempotent `scripts/stop.sh` and `scripts/status.sh` scripts.
- Verified `shellcheck` (exit code 0), repeated execution of `start.sh` and `stop.sh`, and clean container/network recreation with volume preservation.
- Updated `README.md` with Bash orchestration usage and validation results, completed self-review, merged PR #12 into `develop`, and closed Issue #8.
- Created `feature/dockerhub-release` branch from `develop` for Issue #9.
- Verified named volume (`sis-db-data`) data persistence across PostgreSQL container removal and recreation.
- Published initial public Docker Hub image: https://hub.docker.com/r/muhammetertugrulozcan1/sis-project-app (`v0.1`, `latest`).
- Updated `.env.example` and `README.md` with the public Docker Hub link and validation results, completed self-review, merged PR #13 into `develop`, and closed Issue #9.

### GitHub Activity

- Meaningful commits: 5
- Pull requests: 2 (#12, #13)
- Self-review comments: 2
- Closed issues: 2 (#8, #9)

## Week 2 Summary

- Total meaningful commits: 11 (Target: 8+)
- Total merged pull requests: 4 (#10, #11, #12, #13) (Target: 4+)
- Total self-review comments: 3 (Target: 2+)
- Week 2 issues closed: 4 / 4 (#6, #7, #8, #9)
- Docker Compose usage: None (pure Docker CLI + Bash)

## Next Week Focus (Week 3: December 9–18)

- Implement full C++ CLI CRUD operations (`student.cpp`, `database.cpp`, `logger.cpp`), transactions (commit/rollback), and input validation.
- Add unit and integration tests (`tests/`).
- Implement `reset.sh` and `push.sh` scripts with ShellCheck validation.
- Configure GitHub Actions CI (`.github/workflows/ci.yml`).
- Complete documentation (`README.md`, `INSTALL.md`, `MANUAL.md`), publish final Docker Hub image, tag `v1.0`, and prepare Blackboard submission.