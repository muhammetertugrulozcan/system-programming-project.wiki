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
- Self-review comments: 1 (Week 3 total: 2; Project total: 5)
- Closed issues: 1 (#15) (Week 3 total: 2/5)

## December 12 - C++ Unit Testing

### Objectives

- Implement comprehensive student validation unit tests.
- Integrate automated testing with CMake and CTest.
- Verify student validation functionality before PostgreSQL integration testing.

### Completed Tasks

- Created the `feature/cpp-tests` branch from `develop` for Issue #16.
- Implemented `tests/test_student.cpp` with 53 individual unit test checks.
- Tested all eight student validation and utility functions.
- Covered valid inputs, invalid inputs, empty values, and boundary conditions.
- Tested GPA validation with NaN and infinity.
- Implemented individual PASS/FAIL reporting and a final test summary.
- Ensured that failed test checks return a non-zero exit code.
- Integrated automated unit testing with CMake and CTest.
- Added the `unit` test label to support separate unit and integration test execution.
- Successfully compiled the application and unit test executable.
- Executed all 53 unit test checks with a 100% success rate.
- Verified that unit tests do not require an active PostgreSQL connection.
- Completed Git diff checks without errors.
- Created and pushed two meaningful commits to GitHub.
- Created Pull Request #26 and completed self-review.
- Merged Pull Request #26 into `develop`.
- Successfully rebuilt the project and reran CTest after the merge.
- Verified that the local `develop` branch is synchronized with `origin/develop` and that the working tree is clean.

### Unit Test Coverage

| Function | Tested Scenarios |
|---|---|
| `trim()` | Empty strings, whitespace, internal spaces |
| `is_valid_student_number()` | Valid values, length boundaries, invalid characters |
| `is_valid_name()` | Valid names, empty values, maximum length |
| `is_valid_email()` | Valid and invalid email formats |
| `is_valid_department()` | Valid departments, empty values, maximum length |
| `is_valid_enrollment_year()` | Minimum and maximum year boundaries |
| `is_valid_gpa()` | Valid values, boundaries, NaN, infinity |
| `validate_student()` | Complete student records and invalid individual fields |

### Test Results

| Metric | Result |
|---|---|
| Total unit test checks | 53 |
| Passed | 53 |
| Failed | 0 |
| Success rate | 100% |
| CMake configuration | PASSED |
| C++ compilation | PASSED |
| CTest execution | PASSED |
| Git diff checks | PASSED |
| Post-merge build | PASSED |
| Post-merge test execution | PASSED |
| Working tree | CLEAN |

### Test Execution Commands

    cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON
    cmake --build build -j2
    ./build/test_student
    ctest --test-dir build --output-on-failure -L unit

### GitHub Activity

- Issue: #16 (In Progress)
- Pull Request: #26 (Merged)
- Feature branch: `feature/cpp-tests`
- Meaningful commits: 2 (Week 3 total: 9)
- Pull requests: 1 (Week 3 total: 3)
- Self-review comments: 1 (Week 3 total: 3; Project total: 6)
- Closed issues: 0 (Week 3 total: 2/5)

### Commit History

| Commit | Description |
|---|---|
| `ffabe12` | test: add comprehensive student validation unit tests |
| `81ee6a5` | build: integrate unit tests with CMake and CTest |
| `5f894a8` | Merge pull request #26 |

### Status

Unit testing completed successfully with all 53 individual checks passing.

Issue #16 remains in progress until PostgreSQL integration testing is completed.

## December 13 - PostgreSQL Integration & Logger Testing

### Completed Tasks

- Created the `feature/integration-tests` branch from `develop` for Issue #16.
- Created an isolated PostgreSQL test container and Docker network.
- Implemented `tests/test_database.cpp` with 44 integration checks covering CRUD operations, database constraints, parameterized queries, transaction rollback, and error handling.
- Implemented `tests/test_logger.cpp` with 8 checks covering log levels, timestamps, file creation, append behavior, and console-only logging.
- Updated `CMakeLists.txt` to integrate database and logger tests with CTest.
- Updated `Dockerfile` to support optional `BUILD_TESTING` and `ENABLE_INTEGRATION_TESTS` arguments.
- Successfully executed all 105 automated checks inside Docker.
- Verified normal application image compilation and PostgreSQL connectivity using `--check`.
- Removed temporary test infrastructure without affecting the original PostgreSQL environment.
- Completed Git diff checks, created three meaningful commits, completed self-review, and merged PR #27 into `develop`.
- Verified that the local `develop` branch is synchronized with `origin/develop` and that the working tree is clean.

### Test Results

| Test Category | Passed | Failed |
|---|---|---|
| Student validation | 53 | 0 |
| PostgreSQL integration | 44 | 0 |
| Logger | 8 | 0 |
| Total (Docker) | 105 | 0 |

- Local unit test checks: 61/61 passed.
- Docker CTest execution: 3/3 suites passed.
- Docker test success rate: 100%.
- Docker test execution time: 0.08 seconds.
- Normal application build and connectivity: PASSED.

### Technical Investigation

A double-free error occurred during native integration test shutdown on Ubuntu 26.04 with libpqxx 7.10.0.

The issue was investigated using GDB, AddressSanitizer, and an independent minimal libpqxx program. The error was reproduced independently of the project code.

All tests completed successfully inside the Ubuntu 24.04 Docker environment with libpqxx 7.8.1. Native integration testing remains affected by this issue, and the exact underlying cause has not been established.

### GitHub Activity

- Issue: #16 (In Progress)
- Pull Request: #27 (Merged)
- Feature branch: `feature/integration-tests`
- Meaningful commits: 3 (Week 3 total: 12)
- Pull requests: 1 (Week 3 total: 4)
- Self-review comments: 1 (Week 3 total: 4; Project total: 7)
- Closed issues: 0 (Week 3 total: 2/5)

### Commit History

| Commit | Description |
|---|---|
| `aa6df18` | test: add PostgreSQL CRUD and transaction rollback integration tests |
| `7ecfa62` | test: add logger unit tests for levels timestamps and file output |
| `d1db090` | build: integrate database and logger tests with CTest and Docker |
| `6b25aab` | Merge pull request #27 |

### Status

Unit and integration test implementation is complete, with all 105 checks passing inside Docker.

Issue #16 remains in progress due to the documented native libpqxx shutdown issue.

## Week 3 - Cumulative Progress

| Metric | Current Total |
|---|---|
| Meaningful commits | 12 |
| Pull requests | 4 |
| Merged pull requests | 4 |
| Self-review comments | 4 |
| New issues | 5 |
| Closed issues | 2 |
| Remaining open issues | 3 |
| Unit test checks | 61 |
| Integration test checks | 44 |
| Total automated checks | 105 |
| Unit test success rate | 100% |
| Docker test success rate | 100% |

## Remaining Tasks

- Resolve the native libpqxx integration testing issue and complete Issue #16.
- Implement `scripts/reset.sh`, `scripts/push.sh`, and GitHub Actions CI pipeline (Issue #17).
- Complete final project documentation, including installation guide, user manual, and final README (Issue #18).
- Publish the final `v1.0` Docker Hub image (Issue #18).
- Merge `develop` into `main` and finalize the project release (Issue #18).

## Planned Schedule

| Date | Planned Activity | Status |
|---|---|---|
| December 10 | Database schema, C++ database and logger layer | Completed |
| December 12 | C++ CLI CRUD operations and input validation | Completed |
| December 12 | C++ unit testing | Completed |
| December 13 | PostgreSQL integration and logger testing | Implemented; Docker validation passed |
| December 14 | Reset and push Bash scripts | Planned |
| December 15 | GitHub Actions CI/CD pipeline | Planned |
| December 16 | Final project documentation | Planned |
| December 17 | Docker Hub v1.0, final release and project submission | Planned |
| December 18 | Official submission deadline | Deadline |

## Overall Status

The database infrastructure, C++ database and logger layer, interactive CLI CRUD operations, student input validation, and automated test implementation have been completed successfully.

All 105 automated checks pass inside Docker. Native integration testing remains affected by the documented libpqxx shutdown issue.

The project remains in progress, with remaining Bash automation scripts, CI/CD configuration, final documentation, and release preparation scheduled before the submission deadline.

The target project submission date is December 17, 2026.