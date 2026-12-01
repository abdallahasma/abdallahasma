# Tableau de bord des logs pour les développeurs

## Contexte
Pour consulter les logs d'un environnement de test, les développeurs devaient demander à l'équipe DevOps de lancer des commandes `kubectl logs`. Objectif : leur permettre de **voir tous les logs en temps réel depuis le navigateur**, sans aucune commande et sans droit de modification sur le cluster.

## Réalisation
1. **Pile d'observabilité** déployée dans un namespace dédié du cluster de développement, avec des manifestes YAML écrits à la main (sans Helm) :
   - **Alloy** collecte les logs de chaque pod ;
   - **Loki** les stocke et les indexe ;
   - **Grafana** permet de les explorer (exposé en NodePort).
2. **Application web dédiée** « Logs des tickets », plus simple que Grafana pour les développeurs :
   - connexion avec un compte développeur, **en lecture seule** (aucune action possible sur les pods) ;
   - liste des pods (un par ticket, plus les composants de la plateforme IA) avec leur état, leur image et leur date de démarrage ;
   - affichage **en direct**, filtre par texte, option « erreurs seulement », choix de la période, pause et téléchargement.

## Technologies
Kubernetes, Grafana Loki, Grafana Alloy, Grafana, application web sur mesure

## Ce que j'en retiens
- Donner l'accès aux logs **sans** donner l'accès au cluster respecte le principe du moindre privilège : un développeur peut diagnostiquer, mais ne peut ni supprimer ni redémarrer un pod.
- Le tableau de bord rend visibles des avertissements applicatifs jusque-là silencieux, qui peuvent être remontés à l'équipe de développement.
- Prochaines étapes : tableaux de bord Grafana plus complets et **alertes** automatiques sur les erreurs.

## Captures
![grafana loki](captures/01-grafana-loki.png)

![application logs connexion](captures/02-application-logs-connexion.png)

![application logs ticket](captures/03-application-logs-ticket.png)

![application logs ia](captures/04-application-logs-ia.png)

![logs en direct](captures/05-logs-en-direct.png)
