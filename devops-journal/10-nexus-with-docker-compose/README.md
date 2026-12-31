# Installing Nexus Repository with Docker Compose

**Tools:** Docker Compose · Nexus 3 · Jenkins · Maven

## Context
An artifact manager was needed to store Maven and NuGet packages and Docker images, and to receive artifacts from Jenkins.

## What I did
- Installed Docker and Docker Compose.
- Started Nexus with a persistent data volume.
- Created the Maven and NuGet repositories (*proxy*, *hosted*, *group*) and a Docker repository.
- Installed the Jenkins “Nexus Artifact Uploader” plugin.
- Published a `.war` artifact to a Maven repository.

## What I learned
- **proxy** caches a public repository, **hosted** stores our own artifacts, and **group** exposes several repositories through one URL.
- In production, pin an image version instead of using `latest`.
- The Jenkins plugin has no maintainer any more, which is a risk to watch.

## Screenshots

![Docker service](screenshots/01-docker.png)

![Docker Compose installation](screenshots/02-docker-compose.png)

![Starting Nexus](screenshots/03-compose-up.png)

![Running container](screenshots/04-running-container.png)

![Nexus repositories](screenshots/05-nexus-repositories.png)

![Jenkins plugin](screenshots/06-jenkins-plugin.png)

![Published artifact](screenshots/07-published-artifact.png)

---
[← Back to the journal](../README.md)
