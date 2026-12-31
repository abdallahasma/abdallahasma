# Production deployment

**Tools:** Jenkins · Kubernetes · Nexus

## Context
Build pipelines stop once the image is published to Nexus. **Production deployment** is handled by separate jobs on a separate Jenkins server.

## What I did
- **Application**: a two-stage job, “Set Version” then “Deploy to Kubernetes”, in about 1 min 50 s.
- The version is a launch parameter. **Concurrent builds are disabled** and a **20-minute timeout** applies.
- **Websites**: one job per site deploys the image that was already built.

## What I learned
- Production receives exactly the image tested in pre-production.
- Rolling back means running the job again with the previous version number.
- A separate production Jenkins prevents accidental releases from the development server.

## Screenshots

![Application deployment](screenshots/01-application-deployment.png)

![Website deployment](screenshots/02-website-deployment.png)

![Pipeline configuration](screenshots/03-pipeline-configuration.png)

---
[← Back to the journal](../README.md)
