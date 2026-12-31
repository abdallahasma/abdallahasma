# Veeam backup monitoring

**Tools:** Veeam Backup & Replication

## Context
Virtual machines are backed up every night with Veeam, with an additional offline copy.

## What I did
- Reviewed job reports: machines processed, duration, data read and transferred.
- Tracked deduplication and compression ratios.
- Followed storage alerts to plan capacity.

## What I learned
- A “Warning” is not a failure, but it should be analysed before it becomes one.
- Deduplication and compression ratios help estimate the storage needed for a given retention period.
- An offline copy protects backups against ransomware.

## Screenshots

![Daily backup report](screenshots/01-daily-job.png)

---
[← Back to the journal](../README.md)
