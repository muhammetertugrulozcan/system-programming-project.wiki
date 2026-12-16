# Week 3 - Progress Report

**Reporting Period:** December 9–18, 2026
**Final Submission Date:** December 18, 2026
**Status:** Development Completed - Submission Preparation In Progress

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

## December 14–16 - Schedule Adjustment

No project development work was performed during this period.

The planned Bash automation, GitHub Actions configuration, and final documentation tasks were rescheduled to December 17.

## December 17 - Final Development, CI and v1.0 Release

### Bash Automation

- Implemented `scripts/reset.sh` with confirmation, forced execution support, and idempotent resource removal.
- Implemented `scripts/push.sh` for versioned Docker Hub image publication.
- Updated `scripts/stop.sh` to remove containers and the Docker network while preserving persistent database storage.
- Verified repeated startup, shutdown, and reset operations using isolated Docker resources.
- Verified database record persistence across container removal and recreation.
- Verified reset cancellation and invalid release version handling.
- Passed Bash syntax and ShellCheck validation for all five scripts.
- Completed self-review and merged PR #28 into `develop`.

### GitHub Actions CI

- Created `.github/workflows/ci.yml`.
- Configured automated Bash syntax and ShellCheck validation.
- Configured automated C++ unit and PostgreSQL integration testing.
- Configured production Docker image build validation.
- Used isolated PostgreSQL infrastructure for integration testing.
- Configured temporary CI resource cleanup.
- Completed self-review and merged PR #29 into `develop`.
- Verified successful pull request and develop branch CI execution.

### Final Documentation

- Finalized `README.md` with architecture, usage, validation results, and project information.
- Created `INSTALL.md` with installation, configuration, testing, and troubleshooting instructions.
- Created `MANUAL.md` with complete interactive application usage instructions.
- Documented the native libpqxx compatibility limitation.
- Completed self-review and merged PR #30 into `develop`.

### Release Preparation

- Updated the CMake project version to 1.0.0.
- Improved shutdown handling for automatically removed application containers.
- Verified repeated shutdown and persistent volume preservation using isolated Docker resources.
- Completed self-review and merged PR #31 into `develop`.

### Docker Hub Publication

- Built the final production application image.
- Published the v1.0 and latest tags using `scripts/push.sh`.
- Successfully pulled both published image tags.
- Verified matching image identifiers and digests.
- Verified anonymous Docker Hub access using an empty Docker configuration directory.
- Verified PostgreSQL connectivity and database schema initialization using the final application image.
- Verified system status, container removal, network removal, and persistent volume preservation.
- Updated README.md to confirm successful publication.
- Completed self-review and merged PR #32 into `develop`.

### Final GitHub Release

- Created PR #33 to merge `develop` into `main`.
- Completed final release self-review.
- Verified all six reported CI checks for PR #33.
- Merged the final project into `main`.
- Verified identical file contents between `main` and `develop`.
- Verified a clean working tree.
- Verified successful main branch CI execution.
- Published GitHub Release v1.0.
- Verified that the v1.0 tag references the final main branch commit.
- Closed the remaining Issues #16, #17, and #18 through the final pull request.
- Completed the missing milestone assignments.
- Closed all three project milestones.

### GitHub Activity

- Non-merge commits added: 10
- Pull requests created and merged: 6 (#28–#33)
- Self-review comments added: 6
- Closed issues: 3 (#16, #17, #18)
- Closed milestones: 3
- GitHub Release: v1.0

### Commit History

| Commit | Description |
|---|---|
| `92897a4` | feat: implement safe and idempotent Docker reset script |
| `5af6a38` | fix: remove containers and network while preserving database volume |
| `6e0b3ed` | feat: automate versioned Docker Hub image publication |
| `d753769` | ci: automate Bash validation, C++ tests and Docker builds |
| `bd10541` | docs: finalize project overview, architecture and validation results |
| `a5ac683` | docs: add installation, configuration and testing guide |
| `d3ad09c` | docs: add comprehensive student information system user manual |
| `cd9e7cb` | chore: bump project version to 1.0.0 |
| `d4bd8d0` | fix: handle automatically removed application containers during shutdown |
| `39a0ce2` | docs: confirm successful v1.0 Docker Hub publication |
| `d29a299` | Merge pull request #33 into main |

### Final Validation Results

| Validation | Result |
|---|---|
| Student validation | 53/53 passed |
| Logger | 8/8 passed |
| PostgreSQL integration | 44/44 passed |
| Total automated Docker checks | 105/105 passed |
| Docker CTest suites | 3/3 passed |
| Bash syntax | PASSED |
| ShellCheck | PASSED |
| Repeated startup | PASSED |
| Repeated shutdown | PASSED |
| Reset behavior | PASSED |
| Persistent storage | PASSED |
| GitHub Actions CI | PASSED |
| Docker Hub v1.0 publication | PASSED |
| Docker Hub latest publication | PASSED |
| Anonymous Docker Hub access | PASSED |
| Final image database connectivity | PASSED |
| Main and develop file consistency | VERIFIED |
| GitHub Release tag | VERIFIED |

### Final Release Information

- Version: v1.0
- Release date: December 17, 2026
- Final main commit: `d29a2993a87d1ece0f54c6641338c37af1976e12`
- Docker Hub image: `muhammetertugrulozcan1/sis-project-app`
- Published tags: `v1.0`, `latest`
- GitHub Release: https://github.com/muhammetertugrulozcan/system-programming-project/releases/tag/v1.0
- Docker Hub: https://hub.docker.com/r/muhammetertugrulozcan1/sis-project-app

### Known Limitations

Native integration testing on Ubuntu 26.04 with libpqxx 7.10.0 remains affected by the documented shutdown issue.

All automated tests pass inside the supported Ubuntu 24.04 Docker environment.

Issue #16 was closed based on successful testing in the supported Docker environment. The native compatibility issue has not been resolved.

Resource cleanup during all possible script failure scenarios has not been fully verified.

## Week 3 - Cumulative Progress

| Metric | Current Total |
|---|---|
| Meaningful commits | 22 |
| Pull requests | 10 |
| Merged pull requests | 10 |
| Self-review comments | 10 |
| New issues | 5 |
| Closed issues | 5 |
| Remaining open issues | 0 |
| Unit test checks | 61 |
| Integration test checks | 44 |
| Total automated checks | 105 |
| Unit test success rate | 100% |
| Docker test success rate | 100% |

## Final Project Activity

| Metric | Result |
|---|---|
| Non-merge commits, including initial commit | 38 |
| Merged pull requests | 16 |
| Total issues | 12 |
| Closed issues | 12 |
| Open issues | 0 |
| Closed milestones | 3/3 |
| GitHub Release | v1.0 |
| Docker Hub final tags | v1.0 and latest |
| Main branch CI | Passed |

## Remaining Tasks

- Verify final Project Board status and activity.
- Prepare the final presentation.
- Prepare the live demonstration script.
- Prepare technical questions and answers for the presentation.
- Create and verify the final submission ZIP archive.
- Submit the required project files and links through Blackboard.

## Planned Schedule

| Date | Planned Activity | Status |
|---|---|---|
| December 10 | Database schema, C++ database and logger layer | Completed |
| December 12 | C++ CLI CRUD operations and input validation | Completed |
| December 12 | C++ unit testing | Completed |
| December 13 | PostgreSQL integration and logger testing | Completed in Docker |
| December 14 | Reset and push Bash scripts | Rescheduled |
| December 15 | GitHub Actions CI/CD pipeline | Rescheduled |
| December 16 | Final project documentation | Rescheduled |
| December 17 | Bash automation, CI, documentation and v1.0 release | Completed |
| December 17 | Presentation and submission preparation | In Progress |
| December 18 | Official submission deadline | Deadline |

## Overall Status

The database infrastructure, C++ database and logger layer, interactive CLI CRUD operations, student input validation, automated tests, Bash automation, GitHub Actions CI, and final documentation have been completed.

All 105 automated checks pass inside Docker. Native integration testing remains affected by the documented libpqxx shutdown issue.

The final v1.0 release has been published on GitHub and Docker Hub. The final main branch CI pipeline has passed successfully.

All 12 project issues and all three milestones have been closed.

Software development is complete. Presentation preparation, Project Board verification, and final Blackboard submission remain in progress.

The target project submission date is December 17, 2026.