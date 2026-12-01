# Organisation des dépôts GitLab DevSecOps

## Contexte
Centraliser le code d'infrastructure de l'équipe DevOps dans un groupe GitLab privé.

## Réalisation
- Un projet par domaine : sauvegardes, pipelines CI, nettoyage, bases clients, plateforme IA, phpMyAdmin, sites, tickets, Bytebase, configuration DevSecOps.
- Chaque projet GitLab correspond à une vue Jenkins (voir [01](../01-jenkins-organisation)).

## Technologies
GitLab

## Ce que j'en retiens
- Garder le même découpage dans GitLab et dans Jenkins facilite la navigation entre le code et son pipeline.

## Captures
![groupe devsecops](captures/01-groupe-devsecops.png)
