# Welcome to the CodeSoft wiki!

CodeSoft is a web-based programming practice and code execution platform.

The project uses a vanilla JavaScript frontend backed by FastAPI, PostgreSQL, Redis, and isolated Docker-based code execution.

The README is intended for project introduction, setup, and quick-start usage. This Wiki documents the internal architecture, execution pipeline, security model, frontend behavior, and implementation decisions.

## Documentation

* [[Architecture Overview]]
* [[Frontend Architecture]]
* [[Backend Architecture]]
* [[Code Execution Pipeline]]
* [[Redis Worker]]
* [[Docker Sandbox]]
* [[Security Model]]
* [[Local Development]]
* [[Known Limitations]]
* [[Execution Pipeline - Problems and Fixes]]

---

# Architecture Overview

## High-Level Architecture

CodeSoft is divided into four major areas:

```text
┌───────────────────────┐
│       Browser         │
│ Vanilla JS Frontend   │
└───────────┬───────────┘
            │ HTTP / JSON
            ▼
┌───────────────────────┐
│       FastAPI         │
│ Authentication        │
│ Problems              │
│ Submissions           │
│ Admin APIs            │
└───────┬─────────┬─────┘
        │         │
        │         └──────────────┐
        ▼                        ▼
┌───────────────┐        ┌─────────────────┐
│  PostgreSQL   │        │      Redis      │
│ Users         │        │ Execution Queue │
│ Problems      │        └────────┬────────┘
│ Submissions   │                 │
└───────────────┘                 ▼
                         ┌─────────────────┐
                         │     Worker      │
                         │  runner.py      │
                         └────────┬────────┘
                                  │ Docker SDK
                                  ▼
                         ┌─────────────────┐
                         │ Docker Sandbox  │
                         │ User Code       │
                         └─────────────────┘
```

## Main Request Flow

The normal execution path is:

```text
Browser
   ↓
FastAPI
   ↓
PostgreSQL submission created as Queued
   ↓
Redis execution queue
   ↓
Worker consumes job
   ↓
Submission changed to Running
   ↓
Docker execution sandbox
   ↓
Execution result
   ↓
PostgreSQL updated
   ↓
Frontend polls submission
   ↓
Final result displayed
```

The frontend does not execute user code.

The backend creates and persists submissions, while execution is delegated to the worker.

## Main Components

### Frontend

Located under:

```text
frontend/
```

The frontend uses:

* Vanilla HTML
* CSS
* ES module JavaScript
* No bundler
* No frontend framework

The production-oriented deployment model is for Nginx to serve the frontend and reverse proxy `/api` to FastAPI.

### FastAPI

The FastAPI application provides:

* Authentication
* User registration and login
* Problem catalogue
* Problem retrieval
* Admin problem management
* Submission creation
* Submission history
* Profile APIs

`main.py` also serves the static frontend.

### PostgreSQL

PostgreSQL is the application's persistent database.

The main models are:

* `User`
* `Problem`
* `Submission`

Submission records contain the persistent execution state and result.

### Redis

Redis provides the execution queue.

The queue name is:

```text
codesoft:execution-jobs
```

The API places execution jobs into Redis and the worker consumes them asynchronously.

### Worker

The worker is responsible for:

1. Consuming Redis jobs.
2. Updating submissions to `Running`.
3. Creating a temporary execution workspace.
4. Starting an isolated Docker execution container.
5. Collecting output and execution results.
6. Updating PostgreSQL with the final status.
7. Cleaning up the temporary workspace.

### Docker

User code is executed inside temporary Docker containers rather than directly in the FastAPI process or worker process.

Execution containers are isolated from the network and resource constrained.

## Execution Status Model

A submission normally follows this lifecycle:

```text
Queued
   ↓
Running
   ↓
Accepted
```

or another terminal result such as:

```text
Wrong Answer
Compilation Error
Runtime Error
Time Limit Exceeded
```

`Queued` and `Running` represent active execution states.

The problem page polls the backend until the submission reaches a terminal state.

## Source of Truth

The backend and PostgreSQL database are the source of truth for execution results.

The frontend only stores editor drafts locally.

Execution results and submission history are not stored as frontend-only state.
