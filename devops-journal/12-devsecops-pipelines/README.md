# DevSecOps pipelines with Trivy and OWASP ZAP

**Tools:** Jenkins · Trivy · OWASP ZAP · Nexus · Kubernetes

## Context
These pipelines add security checks to the delivery of the web application.

## What I did
- **Test-QA**: clone → version bump → build → **Trivy scan** with archived JSON report → Nexus push → Kubernetes deployment → **OWASP ZAP dynamic scan**.
- **DAST-OWASP-ZAP**: deployment of the ZAP tool on Kubernetes.
- **Devsecops-PROD**: build and publication of production images to Nexus.

## What I learned
- **Trivy** checks the image *before* deployment for known package vulnerabilities. **ZAP** tests the *running* application for web flaws. They complement each other.
- Archiving the Trivy report keeps evidence of each build for audits.

## Screenshots

![Full Test-QA pipeline](screenshots/01-test-qa-pipeline.png)

![OWASP ZAP deployment](screenshots/02-owasp-zap-deployment.png)

![Production image pipeline](screenshots/03-production-images.png)

---
[← Back to the journal](../README.md)
