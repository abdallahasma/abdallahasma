# Backup retention and Nexus disk space

**Tools:** Nexus · Shell · MariaDB

## Context
The Nexus server also stores the **database backups**. A long history must be kept while controlling disk usage.

## What I did
- Studied the Nexus **maintenance tasks** that free space: blob store compaction, unused Docker images, incomplete uploads and Maven snapshots.
- Set up a **new retention policy** for production backups: all 3 copies from the previous day, 1 per day for the last week, 1 per week for the last month, then 1 per month.

## What I learned
- Tiered retention keeps a long history for a fraction of the space of daily backups.
- In Nexus, deleted files only free the disk after the **Compact blob store** task.

## Screenshots

![Nexus maintenance tasks](screenshots/01-maintenance-tasks.png)

---
[← Back to the journal](../README.md)
