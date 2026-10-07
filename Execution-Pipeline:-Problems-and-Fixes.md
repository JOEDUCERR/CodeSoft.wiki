# Execution Pipeline - Problems and Fixes

This page records important implementation problems encountered while building the execution system.

## Problem: Worker Sandbox Path

### Symptom

Jobs could reach the worker but Docker execution could fail with runtime errors.

### Cause

The worker originally created the execution directory relative to its own working directory.

A path inside the worker container is not automatically a valid host path from the perspective of the Docker daemon.

The worker communicates with the host Docker daemon through:

```text
/var/run/docker.sock
```

Docker therefore evaluates bind-mount source paths from the host's filesystem perspective.

### Fix

A host-visible sandbox root was introduced:

```text
/tmp/codesoft
```

The same directory is mounted into the worker container, allowing the worker to create job directories at paths that the host Docker daemon can also access.

Each job gets:

```text
/tmp/codesoft/codesoft-sandbox-<job-id>
```

which is then mounted into the execution container as:

```text
/app
```

---

## Problem: Invalid Python Harness

### Symptom

The worker could create the execution environment but generated Python execution code could fail before producing a normal test result.

### Cause

The generated Python harness previously inserted JSON directly into Python source:

```python
tests = {json.dumps(tests)}
```

JSON boolean values use:

```text
true
false
```

while Python requires:

```text
True
False
```

The generated Python script could therefore fail before executing the actual test logic.

### Fix

The harness now generates valid Python literals:

```python
tests = {tests!r}
```

This allows Python test data to be embedded using Python's native representation.

---

## Problem: Generic Runtime Errors

The runner previously exposed a generic:

```text
Runtime Error
```

without making the underlying infrastructure problem obvious.

The execution implementation now retains diagnostic information in stderr and execution-case error fields where available.

This makes worker and sandbox failures easier to diagnose without replacing the actual execution result with a fabricated status.

---

## Current Execution Design

The current execution architecture deliberately keeps the responsibilities separated:

```text
FastAPI
    |
    | creates persistent submission
    ▼
Redis
    |
    | asynchronous job
    ▼
Worker
    |
    | Docker SDK
    ▼
Execution Container
    |
    | isolated user code
    ▼
Worker
    |
    | persist result
    ▼
PostgreSQL
    |
    | polling
    ▼
Problem Workspace
```

This separation allows the API to remain responsive while execution is handled independently and isolated from the web application process.
