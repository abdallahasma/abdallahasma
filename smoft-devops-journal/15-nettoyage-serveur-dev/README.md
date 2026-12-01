# Nettoyage automatique des serveurs (développement et production)

## Contexte
Le serveur de développement construit des dizaines d'images par jour (tickets, sites) : sans nettoyage, le disque se remplit et les builds échouent.

## Réalisation
Pipeline Jenkins planifié **deux fois par jour** (5 h 00 et 13 h 30), en 12 étapes :
1. mesure de l'espace disque **avant** ;
2. nettoyage Docker, des workspaces et caches Jenkins, des images CRI/containerd (Kubernetes), d'APT, des logs et des anciennes versions Snap ;
3. nettoyage de **Nexus** : suppression des artefacts via l'API, puis compactage des blobs physiques ;
4. mesure de l'espace disque **après**.

Un pipeline plus léger existe pour la **production** (`Cleanup-prod`, chaque nuit) : vérification des droits sudo et de l'état initial, suppression des pods Kubernetes terminés et des images inutilisées, logs, APT, Snap, état final. Il ne touche ni à Nexus ni aux caches Jenkins, absents de ce serveur.

## Technologies
Jenkins, Docker, containerd/crictl, APT, journald, Snap, API Nexus

## Ce que j'en retiens
- Mesurer l'espace avant et après rend le gain visible et permet de détecter une dérive.
- Supprimer un artefact dans Nexus ne libère pas immédiatement le disque : il faut lancer ensuite la tâche de compactage du blob store, d'où les deux étapes séparées.
- Kubernetes utilise containerd et non Docker : `docker image prune` ne nettoie pas les images des pods, il faut aussi passer par `crictl`.

## Captures
![pipeline cleanup dev](captures/01-pipeline-cleanup-dev.png)

![pipeline cleanup prod](captures/02-pipeline-cleanup-prod.png)
