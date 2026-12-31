# Organising the DevSecOps GitLab group

**Tools:** GitLab

## Context
The DevOps team's infrastructure code is centralised in a private GitLab group.

## What I did
- One project per domain: backups, CI pipelines, clean-up, client databases, AI platform, websites, tickets, Bytebase and configuration.
- Each GitLab project matches a Jenkins view (see [01](../01-jenkins-organisation)).

## What I learned
- Using the same structure in GitLab and Jenkins makes it easy to move between code and pipeline.

## Screenshots

![DevSecOps GitLab group](screenshots/01-devsecops-group.png)

---
[← Back to the journal](../README.md)
