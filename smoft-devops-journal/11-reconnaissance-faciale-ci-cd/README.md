# CI/CD d'un service de reconnaissance faciale

## Contexte
Un service de reconnaissance faciale doit être construit en image Docker puis déployé automatiquement en pré-production sur Kubernetes.

## Réalisation
- **Pipeline CI** : réinitialisation du dépôt → clone GitLab → nettoyage Docker → build de l'image → connexion et push vers Nexus. Le premier build a échoué dès le clone ; le second a réussi.
- **Pipeline CD** (pré-production) : vérification des fichiers YAML → application des ressources Kubernetes → attente du *rollout* → contrôle de santé.
- **Déploiement production** : les mêmes étapes de CD, exécutées depuis le Jenkins de production (rollout ~2 min). Un premier déploiement a échoué à l'attente du *rollout* et au contrôle de santé ; le suivant a réussi.

## Technologies
Jenkins, Docker, Nexus, Kubernetes, GitLab

## Ce que j'en retiens
- Séparer CI (construire l'image) et CD (déployer) permet de redéployer une image déjà validée sans la reconstruire.
- L'étape « Wait for Rollout » (~4 min 30) attend que les nouveaux pods soient prêts : sans elle, le pipeline serait vert même si le déploiement échouait.
- Le push vers Nexus (~13 min au 2ᵉ build) est l'étape la plus lente : une image plus légère (multi-stage, base slim) réduirait ce temps.

## Captures
![pipeline ci](captures/01-pipeline-ci.png)

![pipeline cd preprod](captures/02-pipeline-cd-preprod.png)

![deploiement prod](captures/03-deploiement-prod.png)
