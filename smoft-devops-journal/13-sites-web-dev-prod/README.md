# Pipelines des sites web (dev et prod)

## Contexte
L'entreprise héberge plusieurs sites web clients, chacun avec un pipeline de développement et un pipeline de construction d'image de production.

## Réalisation
- Organisation en deux vues Jenkins : **sites-dev** (un job par site) et **sites-prod** (un job `SITE-…-PROD-IMAGE` par site).
- Pipeline **dev** d'un site : vérification des paramètres → clone GitLab → build de l'image → push Nexus → récupération des manifestes Kubernetes → déploiement.
- Pipeline **prod** : il construit et publie seulement l'image dans Nexus ; le déploiement en production est une étape séparée (voir [16](../16-deploiement-production)).
- Suivi de la stabilité de chaque site grâce aux indicateurs Jenkins.

## Technologies
Jenkins, Docker

## Ce que j'en retiens
- La « météo » Jenkins résume la stabilité récente de chaque job et aide à repérer les sites à surveiller.
- Les noms des sites clients sont masqués dans les captures.

## Captures
![sites prod](captures/01-sites-prod.png)

![sites dev](captures/02-sites-dev.png)

![pipeline site dev](captures/03-pipeline-site-dev.png)

![pipeline site prod image](captures/04-pipeline-site-prod-image.png)
