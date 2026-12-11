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
- Updated `CMakeLists.txt`, `Dockerfile`, and `src/main.cpp`, built with zero warnings under `-Wall -Wextra -Wpedantic`, and verified `public.students` table creation on `sis-postgres`.
- Completed self-review, merged PR #24 into `develop`, deleted the merged branch, and closed Issue #14.

### GitHub Activity

- Meaningful commits: 3
- Pull requests: 1 (#24)
- Self-review comments: 1
- New issues: 5 (#14–#18)
- Closed issues: 1 (#14)

## December 12 - Full C++ CLI CRUD Operations & Input Validation

### Completed Tasks

- Created `feature/cpp-cli-crud` branch from `develop` for Issue #15.
- Implemented student input validation utilities (`include/student.hpp`, `src/student.cpp`) for student number, name, email, department, enrollment year, and GPA.
- Implemented full transactional, parameterized CRUD operations in `Database` (`create_student`, `list_students`, `find_student_by_number`, `search_students`, `update_student`, `delete_student`).
- Built interactive CLI menu and non-interactive `--check` mode in `src/main.cpp`.
- Updated `scripts/start.sh` to support `--build`, `--check`, and interactive `-it` terminal sessions (passed ShellCheck with exit code 0).
- Verified end-to-end Docker CLI CRUD flow (Add, List, Search, Update, Delete, Exit) live against `sis-postgres`.
- Completed self-review, merged PR #25 into `develop`, deleted the merged branch, and closed Issue #15.

### GitHub Activity

- Meaningful commits: 4 (Week 3 total: 7)
- Pull requests: 1 (#25) (Week 3 total: 2)
- Self-review comments: 1 (Week 3 total: 2; Project total: 5/5)
- Closed issues: 1 (#15) (Week 3 total: 2/5)

## Remaining Tasks

- Add C++ unit and integration test suite with CTest (Issue #16).
- Implement `scripts/reset.sh`, `scripts/push.sh`, and GitHub Actions CI pipeline (Issue #17).
- Complete final project documentation (installation guide, user manual, and final README), publish `v1.0` Docker Hub image, and merge `develop` into `main` (Issue #18).