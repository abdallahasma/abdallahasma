# Real-time log dashboard for developers

**Tools:** Loki · Alloy · Grafana · Python (FastAPI) · Kubernetes

## Context
To read the logs of a test environment, developers had to ask the DevOps team to run `kubectl logs`. The goal was to let them **see logs live in the browser**, with no commands and no write access to the cluster.

## What I did
- Deployed an **observability stack** in its own namespace with hand-written YAML manifests: **Alloy** collects the logs, **Loki** stores them and **Grafana** explores them.
- Built a dedicated **web application** (Python/FastAPI) that streams logs over WebSocket.
- Added user accounts with hashed passwords and roles, and **read-only** access to the Kubernetes API.
- Features: pod list with status, live view, error filter, time range, pause and download.

## What I learned
- Giving access to logs **without** giving access to the cluster respects least privilege.
- The dashboard makes silent application warnings visible to the development team.
- Next steps: richer Grafana dashboards and automatic error alerts.

## Screenshots

![Log application](screenshots/01-log-application.png)

![Logs of a ticket environment](screenshots/02-ticket-logs.png)

---
[← Back to the journal](../README.md)
