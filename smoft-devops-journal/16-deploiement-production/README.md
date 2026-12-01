# Déploiement en production

## Contexte
Les pipelines de construction (dossiers [11](../11-reconnaissance-faciale-ci-cd) et [13](../13-sites-web-dev-prod)) s'arrêtent à la publication de l'image dans Nexus. Le **déploiement en production** est géré par des jobs séparés, sur des serveurs Jenkins distincts de ceux du développement.

## Réalisation
- **Application** : job `PROD-Deploy` en deux étapes, « Set Version » (choix de la version de l'image à déployer, passée en paramètre) puis « Deploy to Kubernetes » (~1 min 50).
- Configuration du pipeline : version saisie au lancement (paramètre `APP_VERSION`) et écrite dans la ConfigMap de l'application, **builds simultanés interdits** (`disableConcurrentBuilds`) et **délai maximal de 20 min** (`timeout`).
- **Sites web** : un job `SITE-…-PROD` par site, qui déploie l'image déjà construite (de quelques secondes à quelques minutes).

## Technologies
Jenkins (builds paramétrés), Kubernetes, Nexus

## Ce que j'en retiens
- Séparer **construction** et **déploiement** permet de déployer en production exactement l'image testée en pré-production, et de revenir rapidement à une version précédente en relançant le job avec l'ancien numéro de version.
- Isoler le Jenkins de production limite les risques : un développeur qui a accès au Jenkins de développement ne peut pas déployer en production par erreur.

- `disableConcurrentBuilds` évite que deux déploiements en production se chevauchent.

## Captures
![prod deploy application](captures/01-prod-deploy-application.png)

![deploiement sites prod](captures/02-deploiement-sites-prod.png)

![configuration pipeline](captures/03-configuration-pipeline.png)
