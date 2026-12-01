# Déploiement de phpMyAdmin sur Kubernetes (CI/CD sécurisée)

## Contexte
Fournir une interface phpMyAdmin à l'équipe, construite et déployée automatiquement avec un contrôle de sécurité de l'image.

## Réalisation
- Pipeline Jenkins : clone GitLab → build de l'image → vérifications (Twig, versions) → **scan Trivy** (rapport archivé) → push vers Nexus → déploiement Kubernetes.
- Configuration Apache (VirtualHost) et PHP (`uploads.ini` : taille d'upload 250 Mo, temps d'exécution, mémoire) pour permettre l'import de gros dumps.
- Diagnostic d'une erreur de connexion `Access denied (1045)` puis connexion réussie.

## Technologies
Jenkins, Docker, Trivy, Nexus, Kubernetes, Apache, PHP, MariaDB

## Ce que j'en retiens
- L'erreur 1045 signifie que le serveur MySQL/MariaDB **refuse l'authentification** (mauvais mot de passe ou utilisateur non autorisé depuis l'adresse du pod), et non un problème réseau.
- Augmenter `upload_max_filesize` sans augmenter `post_max_size` ne sert à rien : les deux doivent être cohérents.

## Captures
![pipeline](captures/01-pipeline.png)

![apache conf](captures/02-apache-conf.png)

![uploads ini](captures/03-uploads-ini.png)

![erreur 1045](captures/04-erreur-1045.png)

![connexion](captures/05-connexion.png)

![tableau de bord](captures/06-tableau-de-bord.png)
