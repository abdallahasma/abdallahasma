# Cartographie des clusters Kubernetes

## Contexte
Pour comprendre l'infrastructure et diagnostiquer les incidents, il faut savoir **quels services tournent où**. L'entreprise utilise plusieurs clusters Kubernetes : production, pré-production et développement (environnements par ticket).

## Réalisation
Inventaire des pods avec `kubectl get po` (et `-o wide` pour voir sur quel nœud tourne chaque pod) :
- **Production** : deux nœuds. L'un héberge la plateforme IA (une vingtaine de microservices) et le service de reconnaissance faciale ; l'autre héberge l'application web (10 réplicas), MariaDB, Redis, phpMyAdmin, un serveur WebSocket et des **CronJobs** (sauvegarde MySQL, surveillance).
- **Développement** : une cinquantaine de pods `smoft-web-ticketN` (un par ticket) et une copie de la plateforme IA.
- **Pré-production** : application, sites web clients, plateforme IA, reconnaissance faciale, broker MQTT et tableau de bord DAST, capturés **pendant une mise à jour progressive** (*rolling update*).

## Technologies
Kubernetes (`kubectl`, Deployments, ReplicaSets, CronJobs), MariaDB, Redis, MQTT (Mosquitto)

## Ce que j'en retiens
- Les pods `Completed` (sauvegarde, surveillance) sont normaux : ce sont les exécutions terminées des CronJobs.
- `ImagePullBackOff` (image introuvable) et `ContainerStatusUnknown` (état du conteneur non remonté par le nœud) sont deux états à savoir reconnaître : ils signalent souvent des restes d'anciens déploiements.
- Pendant un *rolling update*, les anciens pods passent en `Terminating` pendant que les nouveaux démarrent : le service reste disponible. Un pod qui reste `Terminating` longtemps peut signaler un arrêt mal géré par l'application.

## Captures
![cluster production](captures/01-cluster-production.png)

![ia environnement dev](captures/02-ia-environnement-dev.png)

![environnements tickets](captures/03-environnements-tickets.png)

![preprod mise a jour progressive](captures/04-preprod-mise-a-jour-progressive.png)

![preprod tous les pods](captures/05-preprod-tous-les-pods.png)
