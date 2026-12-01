# Diagnostic d'un agent Jenkins hors ligne

## Contexte
Un label Jenkins dédié à un projet IA pointait vers un agent (nœud) déconnecté : aucun build ne pouvait s'y exécuter.

## Réalisation
- Identification du nœud hors ligne (icône rouge) depuis la page du label.
- Vérification des projets rattachés au label.

## Technologies
Jenkins (agents, labels)

## Ce que j'en retiens
- Un job lié à un label dont tous les agents sont hors ligne reste bloqué dans la file d'attente sans échouer : il faut surveiller l'état des agents.

## Captures
![agent hors ligne](captures/01-agent-hors-ligne.png)
