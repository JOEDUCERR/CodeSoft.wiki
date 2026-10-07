# Frontend Architecture

## Stack

The CodeSoft frontend uses:

* Vanilla HTML
* CSS
* ES module JavaScript
* No frontend framework
* No bundler

Static files are located in:

```text
frontend/
```

The frontend is designed to be served over HTTP.

ES modules should not be opened directly using:

```text
file://
```

## API Layer

Frontend modules should not call `fetch` directly.

API access is organized into modules:

```text
frontend/js/api/
```

Key modules include:

* `client.js` — common HTTP client and API error handling
* `auth.js` — authentication endpoints
* `problems.js` — problem catalogue and admin problem operations
* `submissions.js` — execution and submission operations
* `user.js` — profile operations
* `mockJudge.js` — frontend-only mock execution when mock mode is enabled

The frontend uses:

```text
/api
```

as its API base.

## Real API Mode

The current frontend uses:

```text
useMock = false
```

The real FastAPI backend is therefore the source of application data and execution results.

## Problem Workspace

The problem workspace is located at:

```text
frontend/problem.html
```

Run and Submit both create backend submissions.

The workspace then polls:

```text
GET /api/submissions/{id}
```

until execution reaches a terminal state.

The Output tab can display:

* Result status
* Test counts
* Runtime
* Memory
* stdout
* stderr
* Error details
* Polling status

The Test Cases tab can display:

* Test input
* Actual output
* Expected output
* Pass/fail state

## Draft Persistence

Editor drafts are stored locally in the browser using keys based on problem and language.

The current pattern is:

```text
codesoft.draft.<encoded-problem-id>.<encoded-language>
```

Each problem/language combination has an independent draft.

Draft storage is intentionally separate from submissions.

```text
Local browser storage
    → editor drafts

Backend / PostgreSQL
    → submissions
    → execution results
    → submission history
```

Refreshing the problem page restores the draft when one exists.

---

# Backend Architecture

## FastAPI

`main.py` provides the API and serves the frontend.

Major API areas include:

```text
/api/auth/*
/api/problems
/api/problems/{id-or-slug}
/api/admin/problems
/api/run
/api/submissions
/api/submissions/{id}
/api/profile
```

## Database

SQLAlchemy models currently include:

```text
User
Problem
Submission
```

PostgreSQL is the normal application database.

SQLite is used only for the automated tests through the configured test database URL.

## Authentication

Passwords are hashed using Argon2.

Authentication uses signed JWT bearer tokens.

The application supports:

* Registration
* Login
* Current-user lookup
* Protected user operations
* Admin-only problem management

`JWT_SECRET` should be replaced with a strong secret outside local development.

## Authorization

Submission ownership is enforced.

Users can access their own submissions.

Administrative problem operations require an administrator JWT.