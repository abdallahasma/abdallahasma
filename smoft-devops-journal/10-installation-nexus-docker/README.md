# Installation de Nexus Repository avec Docker Compose

## Contexte
Installer un gestionnaire d'artefacts pour stocker les livrables (Maven, NuGet) et les images Docker, et y publier un artefact depuis Jenkins.

## Réalisation
1. Installation et vérification de Docker et de Docker Compose.
2. Lancement de Nexus avec `docker-compose up -d` (volume persistant pour les données, port 8081).
3. Récupération du mot de passe administrateur initial.
4. Création des dépôts : Maven et NuGet (*proxy*, *hosted*, *group*) et un dépôt Docker.
5. Installation du plugin Jenkins « Nexus Artifact Uploader ».
6. Publication d'un artefact `maven-project-4.war` dans le dépôt `webapp-repo`.

## Technologies
Docker, Docker Compose, Sonatype Nexus 3, Jenkins, Maven

## Ce que j'en retiens
- **proxy** = cache d'un dépôt public, **hosted** = mes propres artefacts, **group** = une URL unique qui regroupe les deux.
- L'attribut `version` de `docker-compose.yml` est obsolète : Compose l'ignore et affiche un avertissement.
- En production, il vaut mieux fixer une version d'image (`sonatype/nexus3:3.x.y`) plutôt que `latest`.
- Le plugin Jenkins utilisé n'a plus de mainteneur (« up for adoption ») : un risque à surveiller.

## Captures
![docker](captures/01-docker.png)

![docker compose](captures/02-docker-compose.png)

![compose up](captures/03-compose-up.png)

![docker ps](captures/04-docker-ps.png)

![mot de passe admin](captures/05-mot-de-passe-admin.png)

![depots nexus](captures/06-depots-nexus.png)

![plugin jenkins](captures/07-plugin-jenkins.png)

![artefact publie](captures/08-artefact-publie.png)
