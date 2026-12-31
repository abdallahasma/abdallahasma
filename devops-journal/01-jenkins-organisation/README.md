# Organising Jenkins pipelines

**Tools:** Jenkins

## Context
The company Jenkins server hosts dozens of jobs: main application, client websites, clean-up, databases and AI. Without structure, finding a job or spotting a failure takes too long.

## What I did
- Grouped jobs into **themed views**: application (pre-production, production, trial), clean-up, database restore, phpMyAdmin, websites and tests.
- Tracked job health with Jenkins indicators: last build status, recent stability and duration.

## What I learned
- A job can be green and still unstable. The Jenkins “weather” icon shows whether it failed several times recently.
- One view per domain helps every team member find the right pipeline quickly.

## Screenshots

![Clean-up view](screenshots/01-cleanup-view.png)

![Application view](screenshots/02-application-view.png)

---
[← Back to the journal](../README.md)
