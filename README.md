# Leave Management & Approval Workflow

![Status](https://img.shields.io/badge/status-full--stack%20app-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688)
![Next.js](https://img.shields.io/badge/Next.js-14-000000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-336791)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00)
![JWT](https://img.shields.io/badge/Auth-JWT-000000)

> An HR platform that runs the entire leave-request lifecycle through a **five-stage approval workflow**, with automatic timeout handling, auto-approval of passed-date requests, and email notifications at every step.

**Status:** Full-stack application · **Role:** Full-stack engineer - workflow engine, API, database and front end

---

## The problem

Leave approvals die in inboxes. Nobody knows whose turn it is, requests sit untouched for days, and requests whose dates have already passed clog the queue behind live ones. The failure is not the form - it is that nothing moves the request forward when a human goes quiet.

## What I built

A workflow engine, not just a CRUD app. Every request walks a defined, fully audited path, and the system - not a chaser email from the employee - is responsible for keeping it moving.

### The five-stage approval chain

```text
  Employee            submits the leave request
      │
      ▼
  PCO                 first review
      │
      ▼
  PM / SL             project impact assessment
      │
      ▼
  Supervisor          approval decision
      │
      ▼
  PCO (final)         final confirmation and record
      │
      ▼
  Fully audited outcome  +  email notification
```

Every transition is recorded, so at any moment it is clear who acted, when, and who the request is waiting on.

## The part that makes it work: the background service

A background service continuously supervises in-flight requests:

| Behaviour | Detail |
| --- | --- |
| **Auto-approval of passed dates** | A leave request whose dates have already gone by is approved automatically instead of sitting in the queue |
| **Reviewer timeout** | An unresponsive reviewer is timed out and the request advances rather than stalling |
| **Working-hours SLAs** | Timeouts are measured against **timezone-aware working hours**, so a request does not burn its SLA overnight or over a weekend |
| **Email notifications** | SMTP notifications tell the next approver it is their turn |

The design goal was simple: **no request is ever silently stuck.**

## Architecture

```text
  ┌──────────────────────────────┐
  │  Next.js 14 front end        │   employee + approver views
  └───────────────┬──────────────┘
                  │  REST + JWT
                  ▼
  ┌──────────────────────────────┐
  │  FastAPI backend             │
  │  ├─ workflow state machine   │
  │  ├─ role-based permissions   │
  │  └─ audit trail              │
  └───────┬──────────────┬───────┘
          ▼              ▼
  ┌────────────────┐  ┌────────────────────────┐
  │  PostgreSQL    │  │  Background service    │
  │  (SQLAlchemy)  │  │  SLA timers, timeouts, │
  │  requests +    │  │  auto-approval,        │
  │  audit history │  │  SMTP notifications    │
  └────────────────┘  └────────────────────────┘
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Front end | Next.js 14 |
| API | Python, FastAPI |
| ORM | SQLAlchemy |
| Database | PostgreSQL |
| Auth | JWT, role-based access per workflow stage |
| Notifications | SMTP email |
| Scheduling | Background service with timezone-aware working-hours SLAs |

## Result

Time-off requests move themselves forward. Approvers get told when it is their turn, stale requests resolve automatically, and every decision is auditable.

---

## Author

**Suthan Kalainilavan** - AI & Machine Learning Engineer
Jaffna, Sri Lanka · Available for remote and freelance work

- Email: nilavan314@gmail.com
- LinkedIn: https://linkedin.com/in/kalainilavan-suthan
- GitHub: https://github.com/kalainilavan314
