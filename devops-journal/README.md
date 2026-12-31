# DevOps Journal

**Asma Abdallah**, DevSecOps & Cloud Engineer

Twenty tasks from my work at SMOFT, a SaaS ERP company in Tunisia. Each page explains the context, what I did and what I learned.

## 🔐 CI/CD and DevSecOps

| Task | Summary | Tools |
|---|---|---|
| [DevSecOps pipelines with Trivy and OWASP ZAP](12-devsecops-pipelines) | Image scanning before deployment, dynamic testing after it. | Jenkins · Trivy · OWASP ZAP · Nexus · Kubernetes |
| [Production deployment](16-production-deployment) | Build once, deploy many: versioned releases with fast rollback. | Jenkins · Kubernetes · Nexus |
| [CI/CD for a facial recognition service](11-facial-recognition-cicd) | Separate build and deployment pipelines, with rollout and health checks. | Jenkins · Docker · Nexus · Kubernetes |
| [phpMyAdmin on Kubernetes with a secured pipeline](03-phpmyadmin-on-kubernetes) | Image build, Trivy scan, Nexus push and Kubernetes deployment. | Jenkins · Docker · Trivy · Nexus · Kubernetes |
| [Website pipelines for development and production](13-website-pipelines) | One development and one production pipeline per website. | Jenkins · Docker · Nexus · Kubernetes |
| [Organising Jenkins pipelines](01-jenkins-organisation) | Dozens of jobs grouped into clear views, with stability tracking. | Jenkins |
| [Organising the DevSecOps GitLab group](09-gitlab-organisation) | One project per domain, aligned with the Jenkins views. | GitLab |
| [Troubleshooting an offline Jenkins agent](04-jenkins-agent-troubleshooting) | Found the disconnected node behind a label that could not run builds. | Jenkins |

## ☸️ Kubernetes and environments

| Task | Summary | Tools |
|---|---|---|
| [Mapping the Kubernetes clusters](17-kubernetes-cluster-mapping) | Inventory of workloads across environments, including during a rolling update. | Kubernetes · kubectl |
| [Per-ticket and trial environments](14-ticket-and-trial-environments) | An isolated environment for each development ticket, plus trial environments by industry. | Jenkins · Docker · Kubernetes |
| [Kubernetes manifests of an AI platform](08-ai-platform-manifests) | Study of an 18-manifest microservice platform. | Kubernetes · YAML |

## 📊 Observability and capacity

| Task | Summary | Tools |
|---|---|---|
| [Real-time log dashboard for developers](19-log-dashboard) | Loki, Alloy and Grafana, plus a custom read-only web application. | Loki · Alloy · Grafana · Python (FastAPI) · Kubernetes |
| [Kubernetes server resource analysis](05-server-resource-analysis) | CPU and memory analysis to plan capacity. | Linux · Kubernetes · MariaDB |

## 💾 Databases and backups

| Task | Summary | Tools |
|---|---|---|
| [Client database restore pipeline](02-database-restore-pipeline) | A 15-stage pipeline that downloads, decrypts and restores client databases. | Jenkins · Kubernetes · MariaDB · GPG |
| [Backup retention and Nexus disk space](20-backup-retention) | A tiered retention policy that keeps a long history in little space. | Nexus · Shell · MariaDB |
| [Veeam backup monitoring](06-veeam-backup-monitoring) | Follow-up of nightly backups for 14 virtual machines, with an offline copy. | Veeam Backup & Replication |
| [Central database management with Bytebase](18-bytebase-database-management) | MariaDB instances managed in one place, by environment. | Bytebase · MariaDB · Kubernetes |

## 🧹 Automation and artifacts

| Task | Summary | Tools |
|---|---|---|
| [Automatic clean-up of expired trial databases](07-expired-database-cleanup) | A Python job on Kubernetes, with a dry-run mode before any deletion. | Python · Kubernetes CronJob · Docker · Jenkins |
| [Automatic server clean-up](15-server-cleanup) | Scheduled pipelines that free disk space and measure the result. | Jenkins · Docker · containerd · Nexus API |
| [Installing Nexus Repository with Docker Compose](10-nexus-with-docker-compose) | From installation to publishing the first artifact from Jenkins. | Docker Compose · Nexus 3 · Jenkins · Maven |

## Confidentiality
No source code or secret from the company is published here. IP addresses, host names, e-mail addresses and client names are masked. Some screenshots show tools with a French interface.

[← Back to my profile](https://github.com/abdallahasma)
