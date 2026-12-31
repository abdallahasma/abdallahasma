# Website pipelines for development and production

**Tools:** Jenkins · Docker · Nexus · Kubernetes

## Context
The company hosts several client websites, each with a development pipeline and a production image pipeline.

## What I did
- Organised the jobs into two Jenkins views: development and production.
- **Development**: parameter check → GitLab clone → image build → Nexus push → fetch manifests → deploy.
- **Production**: builds and publishes the image only. Deployment is a separate step (see [16](../16-production-deployment)).

## What I learned
- Stability indicators help identify the websites that need attention.
- Client names are masked in the screenshots.

## Screenshots

![Production websites](screenshots/01-production-view.png)

![Development websites](screenshots/02-development-view.png)

![Development pipeline](screenshots/03-development-pipeline.png)

![Production image pipeline](screenshots/04-production-image-pipeline.png)

---
[← Back to the journal](../README.md)
