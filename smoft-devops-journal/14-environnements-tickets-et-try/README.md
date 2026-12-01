# Environnements de test par ticket et environnements de démonstration

## Contexte
L'application est testée dans des **environnements isolés par ticket** (un environnement par développement en cours), sur un serveur Jenkins dédié au développement. Un troisième Jenkins gère les **environnements de démonstration (TRY)** proposés aux prospects.

## Réalisation
- Suivi d'une vingtaine de jobs `ticketN` : chacun construit et déploie l'application pour un ticket (~6-7 min par build).
- Suivi des sites web dans l'environnement des tickets (noms des sites masqués).
- Environnement TRY : un job de déploiement par secteur d'activité (commerce, construction, fabrication, services) et un job général.
- Une seule interface phpMyAdmin donne accès aux bases des cinq environnements TRY grâce à la configuration **multi-serveurs** (liste « Choix du serveur »).

## Technologies
Jenkins (3 instances : dev/tickets, application, TRY), Docker, Kubernetes

## Ce que j'en retiens
- Un environnement par ticket permet de tester chaque développement sans perturber les autres, mais multiplie les bases et les images : d'où l'importance des pipelines de nettoyage (dossiers [07](../07-nettoyage-bases-expirees) et [15](../15-nettoyage-serveur-dev)).

## Captures
![environnements tickets](captures/01-environnements-tickets.png)

![sites tickets](captures/02-sites-tickets.png)

![environnement try](captures/03-environnement-try.png)

![phpmyadmin multi serveurs](captures/04-phpmyadmin-multi-serveurs.png)
