# Troubleshooting an offline Jenkins agent

**Tools:** Jenkins

## Context
A Jenkins label dedicated to an AI project pointed to a disconnected agent, so no build could run on it.

## What I did
- Identified the offline node from the label page.
- Checked which projects depended on that label.

## What I learned
- When every agent behind a label is offline, a job waits in the queue without failing. Agent status therefore needs monitoring.

---
[← Back to the journal](../README.md)
