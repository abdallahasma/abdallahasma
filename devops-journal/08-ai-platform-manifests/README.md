# Kubernetes manifests of an AI platform

**Tools:** Kubernetes · YAML

## Context
Getting to know an AI platform made of many microservices running on Kubernetes.

## What I did
- Studied the 18 YAML manifests: gateway, LLM proxy and usage consumer, workers (OCR, scoring, copilot, autopilot), scheduler, hourly detection and supervisor.

## What I learned
- Separating workers from exposed services lets each one scale independently.

## Screenshots

![List of manifests](screenshots/01-manifests.png)

---
[← Back to the journal](../README.md)
