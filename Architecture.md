# Overview

## What to write

Explain your project system in plain language and show the main moving parts.

## Why it matters

A strong overview helps everyone understand the architecture quickly.

## Example

The product uses a web API layer to manage tasks, a background processor to handle email notifications, and a database to store user profiles and task lists.

---

# Folder Structure

## What to write

Show the high-level layout of the codebase.

## Why it matters

A clear folder layout reduces onboarding friction.

## Example

```text
src/
  api/
  services/
  models/
  db/
  workers/
  ui/
```

---

# Backend

## What to write

Describe the server side responsibilities and core modules.

## Why it matters

The backend usually defines the system boundaries and important integrations.

## Example

The backend handles routing, user authentication, and task operations. Background workers process long-running report exports.

---

# Frontend

## What to write

Describe the user interface and its main flows.

## Why it matters

The frontend should reflect the real product experience, not just the backend structure.

## Example

A user dashboard lets team members create tasks, organize them by project, and view progress charts.

---

# Database

## What to write

Describe the persistence layer and the most important data entities.

## Why it matters

Database decisions affect performance, reliability, and future growth.

## Example

PostgreSQL stores users, projects, tasks, and activity logs.

---

# APIs

## What to write

List the main interfaces used internally and externally.

## Why it matters

Good API documentation reduces integration mistakes.

## Example

- `POST /tasks` creates a new task
- `GET /tasks/{id}` retrieves task details
- `POST /tasks/{id}/complete` marks a task as done

---

# External Services

## What to write

List the third-party services/tools involved in the system.

## Why it matters

External dependencies should be visible and reviewed carefully.

## Example

- Authentication provider for login
- Email service for weekly summary reports

---

# Deployment

## What to write

Describe how the system is deployed and run.

## Why it matters

Deployment choices affect reliability and maintainability.

## Example

The application is containerized with Docker and deployed to a cloud platform with separate staging and production environments.

---

# Future Scaling

## What to write

Explain how the architecture will evolve if usage grows.

## Why it matters

A scalable architecture plan prevents painful rewrites later.

## Example

Introduce queue-based job partitioning and read replicas as usage grows.

---

# Key Decisions

Document the important choices that shape the architecture.

## Template

### Date

YYYY-MM-DD

### Decision

Describe the choice that was made.

### Reason

Explain why this decision was taken.

### Tradeoffs

List the costs or limitations of the decision.

### Alternatives

List the options that were considered.

### Status

Accepted, rejected, or pending.

## Example

### Date

2026-07-01

### Decision

Use PostgreSQL as the primary relational database.

### Reason

The product needs reliable relational queries for users, projects, and tasks.

### Tradeoffs

Local setup is a bit heavier than using a document store.

### Alternatives

- SQLite for faster local development
- MongoDB for a more document-oriented model

### Status

Accepted

---

# Architecture Diagram

```mermaid
flowchart LR
    User[User] --> UI[User Dashboard]
    UI --> API[Web API]
    API --> DB[(Database)]
    API --> Worker[Background Worker]
    Worker --> Email[Email Service]
```
