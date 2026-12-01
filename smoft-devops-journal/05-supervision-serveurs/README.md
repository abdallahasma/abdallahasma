# Analyse des ressources d'un serveur Kubernetes

## Contexte
Comprendre quels processus consomment le plus de mémoire et de CPU sur un nœud Kubernetes, pour anticiper les besoins de capacité.

## Réalisation
- Suivi de la capacité de l'hyperviseur (CPU, mémoire, stockage) et des ressources d'un serveur.
- Analyse des processus avec `top`, triés par consommation.
- Identification des postes principaux : la base de données, les sauvegardes planifiées (`mysqldump`), les composants Kubernetes (`kube-apiserver`, `etcd`, `kubelet`) et la pile d'observabilité (Grafana, Loki, Promtail).

## Technologies
Linux (`top`), Kubernetes, MariaDB, hyperviseur

## Ce que j'en retiens
- Planifier les sauvegardes en dehors des heures de forte activité évite qu'elles s'ajoutent à la charge de la base.
- Réserver de la mémoire à la base de données (par exemple `innodb_buffer_pool_size`) et séparer l'observabilité des applications sont deux leviers classiques de dimensionnement.

## Captures
![capacite hyperviseur](captures/01-capacite-hyperviseur.png)

![terminal prod](captures/02-terminal-prod.png)

![top prod](captures/03-top-prod.png)
