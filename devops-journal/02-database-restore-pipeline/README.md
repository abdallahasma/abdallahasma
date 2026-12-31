# Client database restore pipeline

**Tools:** Jenkins · Kubernetes · MariaDB · GPG

## Context
Client database environments must be rebuilt automatically from encrypted backups.

## What I did
- Check the MariaDB pod and send a start notification.
- Fetch the list of databases to restore.
- Import the GPG key, then download and **decrypt the dumps**.
- Create the databases and **import the SQL dumps**.
- Create the admin accounts with a stored procedure.
- Check that the web application is up, then clean up.
- A lighter version restores the development databases, with an import time of 22 s to 3 min 30 s.

## What I learned
- The SQL import takes about 41 of the 45 minutes, so it is the first stage to optimise.
- GPG protects the backups at rest, and the final clean-up avoids leaving clear-text dumps on disk.

## Screenshots

![Restore pipeline stages](screenshots/01-stage-view.png)

![Development restore pipeline](screenshots/02-development-restore.png)

---
[← Back to the journal](../README.md)
