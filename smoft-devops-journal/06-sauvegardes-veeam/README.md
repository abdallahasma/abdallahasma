# Suivi des sauvegardes Veeam

## Contexte
Les machines virtuelles sont sauvegardées chaque nuit avec Veeam Backup & Replication, avec une copie supplémentaire hors ligne.

## Réalisation
- Lecture et suivi des rapports de jobs : nombre de VM traitées, durée, volume lu et transféré.
- Suivi des ratios de déduplication et de compression.
- Suivi des alertes d'espace sur le stockage des sauvegardes, pour planifier la capacité.

## Technologies
Veeam Backup & Replication

## Ce que j'en retiens
- Un job « Warning » n'est pas un échec, mais il doit être analysé avant qu'il ne le devienne.
- Les ratios de déduplication et de compression permettent d'estimer la capacité de stockage nécessaire pour une durée de rétention donnée.
- Une copie hors ligne protège les sauvegardes en cas d'attaque par rançongiciel.

## Captures
![job quotidien](captures/01-job-quotidien.png)

![alerte espace disque](captures/02-alerte-espace-disque.png)
