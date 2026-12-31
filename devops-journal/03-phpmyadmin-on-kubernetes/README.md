# phpMyAdmin on Kubernetes with a secured pipeline

**Tools:** Jenkins · Docker · Trivy · Nexus · Kubernetes

## Context
The team needed a phpMyAdmin interface that is built and deployed automatically, with a security check on the image.

## What I did
- Jenkins pipeline: GitLab clone → image build → checks → **Trivy scan** with archived report → Nexus push → Kubernetes deployment.
- Tuned the PHP limits (upload size, execution time, memory) so that large dumps can be imported.
- Diagnosed and fixed an `Access denied (1045)` login error.

## What I learned
- Error 1045 is an authentication refusal, not a network problem: wrong password, or a user not allowed from the pod's address.
- `upload_max_filesize` and `post_max_size` must be raised together.

## Screenshots

![Pipeline stages](screenshots/01-pipeline.png)

![PHP upload settings](screenshots/02-php-upload-settings.png)

---
[← Back to the journal](../README.md)
