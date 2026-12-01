# Manifestes Kubernetes d'une plateforme IA

## Contexte
Prise en main d'une plateforme IA composée de nombreux microservices déployés sur Kubernetes.

## Réalisation
- Étude des 18 manifestes YAML : passerelle (gateway), proxy LLM et consommateur d'usage, workers (OCR, scoring, copilote, autopilote), planificateur, détection horaire, superviseur.

## Technologies
Kubernetes, YAML, architecture microservices

## Ce que j'en retiens
- Séparer les « workers » des services exposés permet de faire évoluer chaque traitement indépendamment (nombre de réplicas, ressources).

## Captures
![manifestes](captures/01-manifestes.png)
