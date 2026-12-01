# Bytebase : gestion centralisée des bases de données

## Contexte
De nombreuses bases MariaDB sont réparties sur plusieurs environnements (production, pré-production, tickets, démonstrations). **Bytebase** est déployé sur Kubernetes pour centraliser l'accès à ces bases et encadrer les modifications de schéma.

## Réalisation
- Inventaire des **instances** connectées, une par environnement.
- Organisation des **bases par environnement** (une base par société cliente).
- Revue de la configuration des environnements et des rôles des membres.

## Technologies
Bytebase, MariaDB, Kubernetes

## Ce que j'en retiens
- Bytebase permet d'appliquer des garde-fous avant toute modification de base : marquer un environnement comme « production », imposer une **revue SQL** et une **approbation** avant exécution.
- Le principe du **moindre privilège** s'applique aussi aux bases : les droits d'exécuter des requêtes de modification sans approbation doivent rester réservés à très peu de personnes.

## Captures
![instances](captures/01-instances.png)

![bases par environnement](captures/02-bases-par-environnement.png)

![politique environnement prod](captures/03-politique-environnement-prod.png)

![roles et permissions](captures/04-roles-et-permissions.png)
