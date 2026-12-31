# Per-ticket and trial environments

**Tools:** Jenkins · Docker · Kubernetes

## Context
The application is tested in **isolated environments, one per ticket**. Separate trial environments are offered to prospects.

## What I did
- Followed the ticket jobs. Each one builds and deploys the application for one ticket in about 6 to 7 minutes.
- Trial environments: one deployment job per industry (retail, construction, manufacturing, services) and a general one.
- One phpMyAdmin interface gives access to the five trial databases through its multi-server configuration.

## What I learned
- One environment per ticket lets developers test without disturbing each other, but it multiplies databases and images. This is why the clean-up pipelines matter ([07](../07-expired-database-cleanup), [15](../15-server-cleanup)).

## Screenshots

![Ticket environments](screenshots/01-ticket-environments.png)

![Trial environments](screenshots/02-trial-environments.png)

---
[← Back to the journal](../README.md)
