# Mapping the Kubernetes clusters

**Tools:** Kubernetes · kubectl

## Context
To understand the infrastructure and diagnose incidents, the team needs to know **which services run where**.

## What I did
- Listed the pods of the production, pre-production and development clusters with `kubectl`.
- Identified the role of each workload: web application, AI platform, databases, cache, messaging and scheduled jobs.
- Observed a **rolling update** of the AI platform in pre-production.

## What I learned
- `Completed` pods are normal for CronJobs.
- `ImagePullBackOff` and `ContainerStatusUnknown` often point to leftovers of old deployments.
- During a rolling update, old pods terminate while new ones start, so the service stays available.

## Screenshots

![AI platform in development](screenshots/01-ai-platform-development.png)

![Rolling update in pre-production](screenshots/02-rolling-update.png)

---
[← Back to the journal](../README.md)
