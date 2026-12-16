# Student Information System

## Project Overview

This project is an individual term project developed for the System Programming course at Fenerbahçe University.

The main objective is to develop a containerized, command-line Student Information System using C++, PostgreSQL, Docker, and Bash scripting.

## Project Objectives

- Develop a C++ command-line application.
- Implement student record management with CRUD operations.
- Integrate PostgreSQL database management.
- Manage Docker containers using Bash scripts.
- Implement input validation, transaction management, and error handling.
- Establish automated testing and CI/CD workflows.
- Maintain professional project documentation.

## Technologies

- C++
- PostgreSQL
- libpqxx
- Docker
- Bash
- CMake
- Git and GitHub
- GitHub Actions
- Docker Hub
- Ubuntu Linux

## Development Roadmap

| Week | Focus | Status |
|---|---|---|
| Week 1 | Project setup and initial infrastructure | Completed |
| Week 2 | Docker and Bash orchestration | Completed |
| Week 3 | C++ development, testing and documentation | Completed |

## Weekly Progress Reports

- [Week 1 - Progress Report](Week-1-%E2%80%90-Progress-Report)
- [Week 2 - Progress Report](Week-2-%E2%80%90-Progress-Report)
- [[Week 3 - Progress Report]]

## Current Project Status

Weeks 1 and 2 have been completed, including PostgreSQL containerization, private Docker networking, persistent volume management, idempotent Bash orchestration scripts, ShellCheck validation, and initial public Docker Hub image publication.

Week 3 development has been completed, including interactive C++17 CLI CRUD operations, PostgreSQL transactions, student input validation, logging, automated testing, Bash automation, GitHub Actions CI, and final project documentation.

The final v1.0 release was published on December 17, 2026.

The final source code has been merged into main, and the main branch CI pipeline has passed successfully.

The production Docker image is publicly available with v1.0 and latest tags. Anonymous Docker Hub access and PostgreSQL connectivity have been verified.

## Final Validation Results

| Metric | Result |
|---|---|
| Student validation checks | 53/53 passed |
| Logger checks | 8/8 passed |
| PostgreSQL integration checks | 44/44 passed |
| Total automated Docker checks | 105/105 passed |
| Docker CTest suites | 3/3 passed |
| Bash ShellCheck | Passed |
| GitHub Actions CI | Passed |
| Docker Hub publication | Completed |
| Anonymous Docker Hub access | Verified |
| Persistent database storage | Verified |

## GitHub Activity

| Metric | Result |
|---|---|
| Non-merge commits | 38 |
| Merged pull requests | 16 |
| Closed issues | 12 |
| Open issues | 0 |
| Closed milestones | 3/3 |

## Known Limitations

Native PostgreSQL integration testing on Ubuntu 26.04 with libpqxx 7.10.0 remains affected by a documented shutdown issue.

All 105 automated checks pass inside the supported Ubuntu 24.04 Docker environment.

Resource cleanup during all possible script failure scenarios has not been fully verified.

## Repository and Docker Hub

- [Student Information System GitHub Repository](https://github.com/muhammetertugrulozcan/system-programming-project)
- [Docker Hub Public Image](https://hub.docker.com/r/muhammetertugrulozcan1/sis-project-app)
- [GitHub Release v1.0](https://github.com/muhammetertugrulozcan/system-programming-project/releases/tag/v1.0)

## Final Submission

- Software release date: December 17, 2026
- Official submission deadline: December 18, 2026
- Software development status: Completed
- Presentation and submission preparation: In Progress