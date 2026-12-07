# Rapport · Projet TP dirigé LocaPro

**Étudiant :** hocine ouchen

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 réservations confirmées sur 10 unités disponibles avec 50 clients simultanés (0 surréservation) ; table large : 18 colonnes d'attributs avec 82,1 % de cases vides (3,607 ms en médiane pour une recherche à 3 critères) ; modèle EAV : 3 jointures pour 3 critères (4,972 ms en médiane pour la même recherche) | Le compromis relationnel est impossible sur un catalogue hétérogène. La table large gaspille 82,1 % de stockage en NULL et exige un ALTER TABLE à chaque nouvelle catégorie, tandis que l'EAV impose N auto-jointures pour N critères et perd le typage natif | Passer à MongoDB pour stocker chaque équipement avec ses seuls attributs utiles (zéro case vide, typage conservé) et filtrer sur plusieurs critères sans aucune jointure. |
| 2 | MongoDB | Location atomique : 10 réservations confirmées sur 10 unités disponibles face à 50 clients simultanés (0 surréservation, contre 50 réservations acceptées sur 10 unités avec la version naïve) ; temps de lecture d'une fiche complète : 0,255 ms pour 95 % des requêtes (p95) avec 1 seul client, et 1,77 ms (p95) avec 16 clients simultanés pour un débit total de 16 438 lectures par seconde. | Une lecture en MongoDB sollicite toujours le disque et le cache WiredTiger (1,77 ms en p95 sous charge de 16 clients) et l'atomicité reste limitée à un seul document.Il impossible de gérer en mémoire un panier contenant plusieurs équipements avec une expiration automatique ni d'absorber des dizaines de milliers d'accès par seconde sans latence disque. | Passer à Redis permet de gérer le panier multi-articles avec une expiration automatique native et accélérer la lecture des fiches très consultées en quelques microsecondes |
| 3 | Redis | Lecture d'une fiche sous charge de 16 clients simultanés : 0,929 ms (p95) et 31 371 lectures/s depuis le cache Redis, contre 2,38 ms (p95) et 11 550 lectures/s directement depuis MongoDB (débit multiplié par 2,7). L'affichage d'un tarif périmé pendant 10,0 s avec un cache de 10 s.Concernant le stockage d'événements en mémoire : 38 octets par événement, soit 413 Go nécessaires pour conserver un an d'historique. | Le cache introduit un risque de donnée périmée tant que la durée de vie de l'entrée en cache n'a pas expiré (10,0 s d'affichage d'un ancien tarif après mise à jour) et Redis stocke toutes les données en mémoire vive donc conserver un an d'historique d'événements d'utilisation demanderait 413 Go de RAM, ce qui est bien trop coûteux et inadapté à l'archivage massif sur disque. | Passer à Cassandra nous permettra d'enregistrer en continu des millions d'événements et tout l'historique à très haut débit en écriture, sans saturer la mémoire vive. |
| 4 | Cassandra | Débit d'écriture soutenu de 3 271 événements/s et lecture ciblée des 20 dernières consultations d'un client en 2,051 ms (sur une seule partition), contre 124,611 ms pour une requête hors clé de partition avec ALLOW FILTERING (60 fois plus lente) .La disponibilité sur 3 nœuds mesurée : ONE 3,814 ms, QUORUM 5,182 ms et ALL 4,227 ms. | Chaque table en Cassandra est figée pour une seule requête précise : interroger hors de la clé de partition impose un balayage coûteux (ALLOW FILTERING à 124,611 ms) et l'absence de jointures empêche de traverser dynamiquement des relations entre clients et équipements . | Passer à Neo4j afin de modéliser directement les clients, équipements et locations sous forme de nœuds et d'arêtes, et calculer des recommandations par traversée de graphe en quelques millisecondes sans jointures lourdes. |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : PC portable DELL Latitude 3440 sous Ubuntu Linux (Intel Core i5-1235U, 16 Go RAM), Docker Engine natif avec ~15,3 GiB de RAM accessibles, 50 clients simultanés pour les tests de concurrence, VS Code, Zoom et navigateur ouverts en arrière-plan.

4. Sauvegarder le jalon Git et lancer l'étape 2

Une fois RAPPORT.md enregistré (Ctrl+S), exécute dans ton terminal :
Bash

git add -A && git commit -m "étape 1" && git tag jalon-1 && git push --tags

Puis démarre les bases de l'étape 2 :
Bash

./bases.sh demarrer 2

Dis-moi quand c'est fait et colle la première cellule À compléter d'etapes/etape2_mongodb.ipynb.

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
