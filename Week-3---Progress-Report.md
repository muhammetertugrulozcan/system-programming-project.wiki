# Week 3 - Progress Report

**Reporting Period:** December 9–18, 2026
**Final Submission Date:** December 18, 2026
**Status:** In Progress

## December 10 - Database Schema, C++ Database & Logger Layer

### Completed Tasks

- Created five Week 3 GitHub issues (#14, #15, #16, #17, #18) and added them to the Project Board.
- Created `feature/database-logger-layer` branch from `develop` for Issue #14.
- Added `sql/init.sql` defining the `students` table with primary key, unique constraints, check constraints (`enrollment_year`, `gpa`), and indexes.
- Added `include/student.hpp`, `include/logger.hpp`, and `include/database.hpp`.
- Implemented thread-safe timestamped `Logger` (`src/logger.cpp`) and `libpqxx` `Database` layer (`src/database.cpp`) with transactional schema initialization.
- Updated `CMakeLists.txt` (`sis_core` static library and `sis_app` with `-Wall -Wextra -Wpedantic`), `Dockerfile` (`COPY sql ./sql`), and `src/main.cpp`.
- Built `sis-project-app:latest` with zero compiler warnings and verified automatic `public.students` table creation on `sis-postgres`.
- Completed self-review, merged PR #24 into `develop`, deleted the merged branch, and closed Issue #14.

### GitHub Activity

- Meaningful commits: 3
- Pull requests: 1 (#24)
- Self-review comments: 1
- New issues: 5 (#14–#18)
- Closed issues: 1 (#14)

## Remaining Tasks

- Implement full C++ CLI CRUD operations, transactions, and input validation (Issue #15).
- Add C++ unit and integration test suite with CTest (Issue #16).
- Implement `scripts/reset.sh`, `scripts/push.sh`, and GitHub Actions CI pipeline (Issue #17).
- Complete final project documentation (installation guide, user manual, and final README), publish `v1.0` Docker Hub image, and merge `develop` into `main` (Issue #18).