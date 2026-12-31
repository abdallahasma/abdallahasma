# Automatic server clean-up

**Tools:** Jenkins · Docker · containerd · Nexus API

## Context
The development server builds dozens of images a day. Without clean-up, the disk fills up and builds fail.

## What I did
- Jenkins pipeline scheduled **twice a day**, which measures disk space before and after.
- Cleans Docker, Jenkins workspaces and caches, containerd images, APT, logs and old Snap versions.
- Cleans **Nexus**: deletes assets through the API, then compacts the blob store.
- A lighter nightly pipeline runs in **production**: finished pods, unused images, logs, APT and Snap.

## What I learned
- Measuring space before and after makes the gain visible.
- Deleting a Nexus artifact does not free the disk until the blob store is compacted.
- Kubernetes uses containerd, so `docker image prune` does not remove pod images. `crictl` is needed too.

## Screenshots

![Development clean-up pipeline](screenshots/01-development-cleanup.png)

![Production clean-up pipeline](screenshots/02-production-cleanup.png)

---
[← Back to the journal](../README.md)
