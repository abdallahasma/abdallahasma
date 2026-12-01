# Sauvegardes et espace disque du serveur Nexus

## Contexte
Le serveur qui héberge Nexus stocke aussi les **sauvegardes des bases de données**. Il faut conserver un historique long tout en maîtrisant l'espace disque.

## Réalisation
- Identification du dépôt Nexus qui contient les sauvegardes.
- Étude des **tâches de maintenance** de Nexus utiles pour libérer de l'espace : compactage du blob store, suppression des manifestes et images Docker inutilisés, suppression des envois incomplets, nettoyage des SNAPSHOT Maven.
- Mise en place d'une **nouvelle politique de rétention** des sauvegardes de production :
  - veille : les 3 copies conservées ;
  - dernière semaine : 1 copie par jour ;
  - dernier mois : 1 copie chaque dimanche ;
  - au-delà : 1 copie par mois (le 1er).

## Technologies
Sonatype Nexus Repository, scripts shell, sauvegardes MariaDB

## Ce que j'en retiens
- Une rétention « dégressive » garde un historique long (utile pour l'exigence de conservation) en n'occupant qu'une fraction de l'espace d'une sauvegarde quotidienne gardée indéfiniment.
- Dans Nexus, supprimer des fichiers ne libère le disque qu'après la tâche **Compact blob store** : c'est la même logique que dans le pipeline de nettoyage (dossier [15](../15-nettoyage-serveur-dev)).

## Captures
![depot sauvegardes](captures/01-depot-sauvegardes.png)

![taches maintenance](captures/02-taches-maintenance.png)
