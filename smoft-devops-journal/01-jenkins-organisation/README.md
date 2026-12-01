# Organisation des pipelines Jenkins

## Contexte
Le serveur Jenkins de l'entreprise héberge plusieurs dizaines de jobs (application principale, sites clients, nettoyage, bases de données, IA). Sans organisation, il devient difficile de retrouver un job ou de repérer un échec.

## Réalisation
- Regroupement des jobs en **vues thématiques** : application (PRE-PROD, PROD, TRY), nettoyage, restauration des bases, phpMyAdmin, sites (dev / prod), tests.
- Suivi de l'état des jobs grâce aux indicateurs de Jenkins : statut du dernier build, « météo » (stabilité sur les derniers builds), durée.

## Technologies
Jenkins, pipelines déclaratifs

## Ce que j'en retiens
- La « météo » Jenkins (soleil, nuage, orage) résume la stabilité récente d'un job : un job vert mais « orageux » a échoué plusieurs fois récemment et mérite d'être surveillé.
- Une vue par domaine permet à chaque membre de l'équipe de retrouver rapidement ses pipelines.

## Captures
![vue cleanup](captures/01-vue-cleanup.png)

![vue app](captures/02-vue-app.png)
