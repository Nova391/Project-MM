# Project MM

**Project MM** is a personal money management system built to help users track their accounts, transactions, goals, and overall financial activity in one place.

The project started as a way for me to learn software development by building something real rather than following tutorials without a practical goal.

## Current Version

**v0.3 — Accounts System**

The current version focuses on building the foundation of the system, especially the account management side.

### Current Features

* Create accounts
* View all accounts
* View account details
* Delete accounts with confirmation
* Store account data in a database
* REST API built with FastAPI
* Dynamic web interface connected to the API
* Basic account management UI

## Tech Stack

### Backend

* Python
* FastAPI
* SQLite

### Frontend

* HTML
* CSS
* JavaScript

### Development

* Git
* GitHub

## Project Structure

```text
Project MM/
├── Backend/
│   ├── api/
│   ├── DataBase/
│   └── models/
│
├── Apps/
│   └── web/
│
└── README.md
```

The structure will continue to change as the project grows.

## Roadmap

Updated 13 December 2026.

Existing account and transaction implementation is present. The old accounts-only summary is incomplete; transaction routes already implement create/read/update/delete. No new implementation is currently assigned by this roadmap.

### Now

1. [Verify existing transaction and category flows before expanding scope](https://github.com/Nova391/Project-MM/issues/1) — Backend and frontend engineering. Definition of done and dependencies are in the issue.

### Next

1. [Define the next budgeting and goals increment from verified flows](https://github.com/Nova391/Project-MM/issues/2) — Product Manager with engineering. Start after the Now acceptance criteria are met; see the issue for dependencies.

### Later

Analytics, broader account management, API completeness and UI improvements remain ordered after the first validated budgeting/goals increment; no delivery dates or live assignment are implied.

## Why I Built It

I'm building Project MM as both a useful project and a learning experience.

Instead of trying to learn every technology first and build something later, I'm learning what I need while developing the project itself. This means the architecture and code will evolve as I gain more experience.

There will probably be mistakes, rewrites, and bad decisions along the way — and that's part of the point.

## Status

Planned improvements; no live implementation assignment is established by this roadmap. The feature list above is historical and will be reconciled by the transaction verification issue.

---

Built by **Mohamed**.
