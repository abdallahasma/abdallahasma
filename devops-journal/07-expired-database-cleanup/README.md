# Automatic clean-up of expired trial databases

**Tools:** Python · Kubernetes CronJob · Docker · Jenkins

## Context
The trial environment creates a database for each demo account. Expired databases must be removed to free space.

## What I did
- Python script run by a **Kubernetes CronJob**, configured with a ConfigMap and packaged as a Docker image by its own CI pipeline.
- On-demand Jenkins job with a **`DRY_RUN`** safety setting that lists databases without deleting them.

## What I learned
- Any destructive operation should have a dry-run mode.
- The option that starts a run immediately is off by default, to prevent accidental deletion.

## Screenshots

![GitLab repository](screenshots/01-gitlab-repository.png)

![Jenkins job configuration](screenshots/02-jenkins-job.png)

![CI pipeline for the clean-up image](screenshots/03-ci-pipeline.png)

---
[← Back to the journal](../README.md)
