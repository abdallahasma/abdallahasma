# Nettoyage automatique des bases de démonstration expirées

## Contexte
L'environnement d'essai crée des bases de données pour les comptes de démonstration ; elles doivent être supprimées à expiration pour libérer de l'espace.

## Réalisation
- Script Python exécuté par un **CronJob Kubernetes**, paramétré par une ConfigMap, empaqueté dans une image Docker construite par un pipeline CI dédié (vérification des fichiers → build → vérification de l'image → push Nexus).
- Job Jenkins pour lancer un nettoyage à la demande, avec un paramètre de sécurité **`DRY_RUN`** : en mode simulation, le script liste les bases sans les supprimer.

## Technologies
Python, Kubernetes (CronJob, ConfigMap), Docker, Jenkins, GitLab

## Ce que j'en retiens
- Le mode `DRY_RUN` est une bonne pratique pour toute opération destructive : on vérifie d'abord ce qui sera supprimé.
- Le paramètre `RUN_TEST_JOB` est désactivé par défaut pour éviter une suppression accidentelle.

## Captures
![depot gitlab](captures/01-depot-gitlab.png)

![jenkins dry run](captures/02-jenkins-dry-run.png)

![ci image nettoyage](captures/03-ci-image-nettoyage.png)
