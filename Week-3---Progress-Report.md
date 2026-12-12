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

## Week 3 - Cumulative Progress

| Metric | Current Total |
|---|---|
| Meaningful commits | 9 |
| Pull requests | 3 |
| Merged pull requests | 3 |
| Self-review comments | 3 |
| New issues | 5 |
| Closed issues | 2 |
| Remaining open issues | 3 |
| Unit test checks | 53 |
| Unit test success rate | 100% |

## Remaining Tasks

- Complete PostgreSQL integration tests, including CRUD operations, transaction handling, and error handling (Issue #16).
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
| December 13 | PostgreSQL integration testing | Planned |
| December 14 | Reset and push Bash scripts | Planned |
| December 15 | GitHub Actions CI/CD pipeline | Planned |
| December 16 | Final project documentation | Planned |
| December 17 | Docker Hub v1.0 and final release | Planned |
| December 18 | Final verification and project submission | Planned |

## Overall Status

The database infrastructure, C++ database and logger layer, interactive CLI CRUD operations, student input validation, and unit testing have been completed successfully.

The project remains in progress, with integration testing, remaining Bash automation scripts, CI/CD configuration, final documentation, and release preparation scheduled before the submission deadline.