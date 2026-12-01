# Pipeline de restauration des bases clients

## Contexte
Mettre en place automatiquement l'environnement de base de données d'une société cliente à partir de sauvegardes chiffrées.

## Réalisation
Le pipeline enchaîne 15 étapes :
1. vérification du pod MariaDB et notification du début de la restauration ;
2. récupération de la liste des bases à restaurer ;
3. import de la clé GPG, téléchargement et **déchiffrement des dumps** ;
4. création des bases, **import des dumps SQL** ;
5. création des administrateurs par procédure stockée et d'un utilisateur phpMyAdmin ;
6. vérification que l'application web est opérationnelle, puis nettoyage.

Le même pipeline existe pour l'**environnement de développement** (restauration des bases tickets) : avec moins de données, l'import ne prend que 22 s à 3 min 30.

## Technologies
Jenkins, Kubernetes, MariaDB, GPG, phpMyAdmin

## Ce que j'en retiens
- L'import des dumps représente ~41 min sur ~45 min au total : c'est l'étape à optimiser en priorité (import parallèle, dumps plus légers…).
- Le chiffrement GPG protège les sauvegardes ; le nettoyage final évite de laisser des dumps en clair sur le disque.

## Captures
![stage view](captures/01-stage-view.png)

![restauration environnement dev](captures/02-restauration-environnement-dev.png)
