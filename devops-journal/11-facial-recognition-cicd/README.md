# CI/CD for a facial recognition service

**Tools:** Jenkins · Docker · Nexus · Kubernetes

## Context
A facial recognition service must be built as a Docker image, then deployed automatically to Kubernetes.

## What I did
- **CI pipeline**: GitLab clone → Docker clean-up → image build → Nexus push.
- **CD pipeline** (pre-production): YAML check → apply resources → wait for rollout → health check.
- **Production**: same CD stages, run from the production Jenkins. The first deployment failed at the rollout stage and the next one succeeded.

## What I learned
- Separating CI from CD makes it possible to redeploy a validated image without rebuilding it.
- Without the “Wait for Rollout” stage, the pipeline would be green even if the deployment failed.
- Pushing the image is the slowest stage (about 13 min). A multi-stage build or a slim base image would reduce it.

## Screenshots

![CI pipeline](screenshots/01-ci-pipeline.png)

![CD pipeline in pre-production](screenshots/02-cd-pre-production.png)

![Production deployment](screenshots/03-production-deployment.png)

---
[← Back to the journal](../README.md)
