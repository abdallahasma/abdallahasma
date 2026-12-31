# Central database management with Bytebase

**Tools:** Bytebase · MariaDB · Kubernetes

## Context
Many MariaDB databases are spread over several environments. **Bytebase** centralises access and controls schema changes.

## What I did
- Listed the connected instances, by environment.
- Organised the databases by environment.
- Reviewed environment settings and member roles.

## What I learned
- Bytebase can require an **SQL review** and an **approval** before a change runs.
- **Least privilege** applies to databases too: the right to run changes without approval should stay with very few people.

## Screenshots

![Connected instances](screenshots/01-instances.png)

---
[← Back to the journal](../README.md)
