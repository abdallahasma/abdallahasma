# Journal DevOps — expérience en entreprise

**Asma Abdallah** — Ingénieure DevSecOps · CloudOps · MLOps

Ce dépôt présente des tâches DevOps / DevSecOps réalisées lors de mon intégration dans l'équipe DevOps d'un éditeur d'ERP SaaS en Tunisie : CI/CD, Kubernetes, bases de données, sauvegardes, supervision et gestion d'artefacts.

Chaque dossier décrit le contexte, ce qui a été fait, les technologies utilisées et ce que j'en retiens, avec des captures d'écran.

| # | Tâche | Technologies |
|---|---|---|
| [01](01-jenkins-organisation) | Organisation des pipelines Jenkins | Jenkins, pipelines déclaratifs |
| [02](02-pipeline-restauration-bdd) | Pipeline de restauration des bases clients | Jenkins, Kubernetes, MariaDB, GPG, phpMyAdmin |
| [03](03-phpmyadmin-kubernetes) | Déploiement de phpMyAdmin sur Kubernetes (CI/CD sécurisée) | Jenkins, Docker, Trivy, Nexus, Kubernetes, Apache, PHP, MariaDB |
| [04](04-agent-jenkins) | Diagnostic d'un agent Jenkins hors ligne | Jenkins (agents, labels) |
| [05](05-supervision-serveurs) | Analyse des ressources d'un serveur Kubernetes | Linux (`top`), Kubernetes, MariaDB |
| [06](06-sauvegardes-veeam) | Suivi des sauvegardes Veeam | Veeam Backup & Replication, NFS |
| [07](07-nettoyage-bases-expirees) | Nettoyage automatique des bases de démonstration expirées | Python, Kubernetes (CronJob, ConfigMap), Docker, Jenkins, GitLab |
| [08](08-manifestes-kubernetes) | Manifestes Kubernetes d'une plateforme IA | Kubernetes, YAML, architecture microservices |
| [09](09-organisation-gitlab) | Organisation des dépôts GitLab DevSecOps | GitLab |
| [10](10-installation-nexus-docker) | Installation de Nexus Repository avec Docker Compose | Docker, Docker Compose, Sonatype Nexus 3, Jenkins, Maven |
| [11](11-reconnaissance-faciale-ci-cd) | CI/CD d'un service de reconnaissance faciale | Jenkins, Docker, Nexus, Kubernetes, GitLab |
| [12](12-pipelines-devsecops) | Pipelines DevSecOps : Trivy et OWASP ZAP | Jenkins, Trivy (vulnérabilités des images), OWASP ZAP (DAST), Docker, Nexus, Kubernetes |
| [13](13-sites-web-dev-prod) | Pipelines des sites web (dev et prod) | Jenkins, Docker |
| [14](14-environnements-tickets-et-try) | Environnements de test par ticket et environnements de démonstration | Jenkins (3 instances : dev/tickets, application, TRY), Docker, Kubernetes |
| [15](15-nettoyage-serveur-dev) | Nettoyage automatique des serveurs (développement et production) | Jenkins, Docker, containerd/crictl, APT, journald, Snap, API Nexus |
| [16](16-deploiement-production) | Déploiement en production | Jenkins (builds paramétrés), Kubernetes, Nexus |
| [17](17-cartographie-kubernetes) | Cartographie des clusters Kubernetes | Kubernetes (`kubectl`), MariaDB, Redis, MQTT |
| [18](18-bytebase-gestion-bdd) | Bytebase : gestion centralisée des bases de données | Bytebase, MariaDB, Kubernetes |
| [19](19-tableau-de-bord-logs) | Tableau de bord des logs pour les développeurs | Kubernetes, Loki, Alloy, Grafana, application web |
| [20](20-nexus-espace-sauvegardes) | Sauvegardes et espace disque du serveur Nexus | Nexus, scripts shell, MariaDB |

## Confidentialité
Les captures ont été **anonymisées** : adresses IP, noms de machines, adresses e-mail, noms de clients, mots de passe et chemins de stockage sont masqués. Aucun code source ni secret de l'entreprise n'est publié ici.

## Ajouter une nouvelle tâche
1. Copier le dossier [`_modele-tache`](_modele-tache) et le renommer avec le numéro suivant (exemple : `21-nom-de-la-tache`).
2. Remplir son `README.md` et déposer les captures **anonymisées** dans `captures/`.
3. Ajouter une ligne au tableau ci-dessus.

## Autres projets
Retour au profil : [github.com/abdallahasma](https://github.com/abdallahasma)
