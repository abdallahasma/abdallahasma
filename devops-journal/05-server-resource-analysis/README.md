# Kubernetes server resource analysis

**Tools:** Linux · Kubernetes · MariaDB

## Context
The goal was to understand which processes use the most memory and CPU on a Kubernetes node, and to plan capacity.

## What I did
- Tracked hypervisor capacity (CPU, memory, storage) and server resources.
- Analysed processes with `top`, sorted by usage.
- Identified the main consumers: database, scheduled backups, Kubernetes components and the observability stack.

## What I learned
- Backups should run outside peak hours so that they do not add load to the database.
- Sizing `innodb_buffer_pool_size` and separating observability from applications are two classic capacity levers.

---
[← Back to the journal](../README.md)
