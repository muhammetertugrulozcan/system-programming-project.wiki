# Week 2 - Progress Report

**Reporting Period:** December 2–8, 2026
**Check-in Date:** December 9, 2026
**Status:** In Progress

## December 4 - PostgreSQL Infrastructure

### Completed Tasks

- Created four Week 2 GitHub issues.
- Created `feature/postgresql-setup` branch.
- Added environment configuration template.
- Protected local environment configuration using `.gitignore`.
- Configured private Docker bridge network.
- Configured persistent named volume.
- Started PostgreSQL container successfully.
- Implemented database readiness checks using `pg_isready`.
- Automated PostgreSQL startup using Bash.
- Verified repeated startup execution.
- Tested container and network recreation.
- Passed ShellCheck validation.
- Updated README documentation.

### GitHub Activity

- Meaningful commits: 3
- Pull requests: 1
- Self-review comments: 1
- New issues: 4
- Closed issues: 1 (#6)
- Merged pull request: #10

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

- Meaningful commits: 3 (Week 2 total: 6)
- Pull requests: 1 (Week 2 total: 2)
- Closed issues: 1 (#7) (Week 2 total: 2)
- Merged pull request: #11

## Remaining Tasks

- Complete Bash orchestration scripts (`stop.sh`, `status.sh`, `reset.sh`, and `start.sh` application integration) and error cleanup (Issue #8).
- Fresh volume initialization and data persistence testing.
- Docker Hub image publication (Issue #9).
- Final infrastructure validation (Issue #9).