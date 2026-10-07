# Code Execution Pipeline

## Overview

Code execution is asynchronous.

The API does not directly execute submitted code. Instead, it creates a submission, places an execution job into Redis, and allows a dedicated worker to perform the execution.

## Job Payload

The execution queue receives a JSON payload containing information such as:

```text
submissionId
problemId
language
code
type
```

where `type` identifies whether the request is a `run` or `submit`.

## Submission Lifecycle

### 1. Queued

FastAPI creates the submission in PostgreSQL with:

```text
status = Queued
```

The job is then pushed to Redis.

### 2. Running

The worker consumes the job and updates the submission:

```text
status = Running
```

### 3. Final State

After execution, the worker persists the final status and available execution information.

Possible results include:

```text
Accepted
Wrong Answer
Compilation Error
Runtime Error
Time Limit Exceeded
```

## Result Information

Depending on the execution result, the submission can contain information such as:

* Status
* Runtime
* Memory
* Standard output
* Standard error
* Test/case results
* Expected output
* Actual output
* Error information

The problem page uses these persisted values to display the execution result.

---

# Redis Worker

## Purpose

Redis is used as an asynchronous execution queue.

The API does not wait for code execution to finish before returning the submission response.

This prevents potentially long-running user programs from blocking the API request.

## Queue

The current queue is:

```text
codesoft:execution-jobs
```

The worker consumes jobs using Redis list operations.

The worker connects using the configured:

```text
REDIS_URL
```

## Worker Responsibilities

The worker:

1. Waits for jobs.
2. Parses the job payload.
3. Loads the corresponding submission and problem information.
4. Changes the submission status to `Running`.
5. Creates a temporary execution environment.
6. Runs the selected language harness.
7. Collects execution results.
8. Persists the final result.
9. Removes the temporary workspace.

The worker is the component that connects the queue system with the Docker execution environment.

---

# Docker Sandbox

## Why Docker Is Used

User code must not execute directly inside the FastAPI application or worker environment.

Each execution receives a temporary Docker container.

The container is intended to provide an isolated environment with controlled resources and no network access.

## Sandbox Directory

The worker uses a host-visible sandbox root:

```text
/tmp/codesoft
```

The root can be configured with:

```text
SANDBOX_ROOT
```

Each job receives its own directory, for example:

```text
/tmp/codesoft/codesoft-sandbox-<job-id>
```

The unique workspace prevents jobs from sharing the same execution files.

## Host and Container Path Model

The worker communicates with the host Docker daemon through:

```text
/var/run/docker.sock
```

Because the Docker daemon runs on the host, bind-mount source paths must be paths that the Docker daemon can access from the host filesystem.

Therefore the sandbox root is explicitly mounted between the host and the worker:

```text
Host:
/tmp/codesoft

        │
        │ bind mount
        ▼

Worker container:
/tmp/codesoft
```

The individual job directory is then mounted into the execution container as:

```text
/app
```

Conceptually:

```text
Host:
/tmp/codesoft/codesoft-sandbox-<job-id>
            │
            ▼
Worker sees:
/tmp/codesoft/codesoft-sandbox-<job-id>
            │
            ▼
Execution container:
/app
```

## Cleanup

Each temporary execution directory is removed after the job finishes.

Cleanup occurs even when execution fails.

This prevents old source files and generated artifacts from accumulating on the host.

---

# Supported Execution Languages

The current execution system includes:

### Python

Python is the most complete execution path.

Python problems use a generated execution harness for class/method-style problems and evaluate test cases within the sandbox.

Python exceptions raised while evaluating a test are persisted as `Runtime Error`, with error information available through the execution result.

### C++

C++ compilation and execution are supported at a basic level.

Compiler failures are surfaced as compilation errors.

### Java

Java compilation and execution are also supported at a basic level.

C++ and Java support is currently less complete than the Python execution path.

---

# Problem Page Result Handling

The problem workspace does not wait synchronously for the API request to complete the execution.

After Run or Submit:

```text
POST request
   ↓
submission ID
   ↓
Queued
   ↓
poll GET /api/submissions/{id}
   ↓
Running
   ↓
poll again
   ↓
terminal result
```

The frontend polls approximately every 750 ms.

Polling stops when the submission reaches a status other than:

```text
Queued
Running
```

Polling also stops on:

* API errors
* page exit
* timeout

A two-minute timeout is currently used.

Only the currently active execution is allowed to update the workspace, preventing an older polling request from overwriting a newer execution result.
