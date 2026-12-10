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
| Week 3 | C++ development, testing and documentation | In Progress |

## Weekly Progress Reports

- [Week 1 - Progress Report](Week-1---Progress-Report)
- [Week 2 - Progress Report](https://github.com/muhammetertugrulozcan/system-programming-project/wiki/Week-2-%E2%80%90-Progress-Report)
- [[Week 3 - Progress Report]]

## Current Project Status

Weeks 1 and 2 have been completed, including PostgreSQL containerization, private Docker networking, persistent volume management, idempotent Bash orchestration scripts, ShellCheck validation, and initial public Docker Hub image publication.

Week 3 is currently in progress: the PostgreSQL `students` schema and C++ database/logger layer have been implemented and merged into `develop` (PR #24). Interactive CLI CRUD operations, automated C++ tests, CI/CD, and final release documentation are planned next.

## Repository and Docker Hub

- [Student Information System GitHub Repository](https://github.com/muhammetertugrulozcan/system-programming-project)
- [Docker Hub Public Image](https://hub.docker.com/r/muhammetertugrulozcan1/sis-project-app)