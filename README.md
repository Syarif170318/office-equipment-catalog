# Office Equipment Catalog

A Laravel application for recording office equipment.

## What it does
- Admin accounts can add, edit and delete; viewer accounts can only read
- Access rules are checked on the server
- The list page loads data from a REST API endpoint
- Automated tests and sample data

## Overview
```mermaid
flowchart LR
  U[Browser] --> A[Laravel app and API] --> D[MySQL / MariaDB]
```

## How it works

```mermaid
sequenceDiagram
  actor U as User
  participant W as Web page
  participant L as Laravel
  participant DB as Database
  U->>L: Log in
  L-->>U: Admin or viewer session
  W->>L: GET /api/equipment
  L->>DB: Query equipment and category
  L-->>W: JSON response
  U->>L: Admin adds or edits item
  L->>L: Check role and validate input
```

## What is inside

| Module | Responsibility |
| :--- | :--- |
| API | Equipment list as JSON resource |
| Access control | Admin middleware, viewer gets 403 on admin pages |
| Validation | Form request rules |
| Data | Migrations and seeders with sample records |

## Engineering details

- Plain Blade, CSS and JavaScript, no build step
- Automated tests

**Stack:** PHP, Laravel 12, MySQL, Blade, JavaScript

---

## 🔒 Source code

The **full source code of this project exists and is kept in a private repository**. This page is the public overview. I can show the code and a live demo during an interview.
