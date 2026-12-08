# Rapport · Projet TP dirigé LocaPro

**Étudiant :** hocine ouchen

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 réservations confirmées sur 10 unités disponibles avec 50 clients simultanés (0 surréservation) ; table large : 18 colonnes d'attributs avec 82,1 % de cases vides (3,607 ms en médiane pour une recherche à 3 critères) ; modèle EAV : 3 jointures pour 3 critères (4,972 ms en médiane pour la même recherche) | Le compromis relationnel est impossible sur un catalogue hétérogène. La table large gaspille 82,1 % de stockage en NULL et exige un ALTER TABLE à chaque nouvelle catégorie, tandis que l'EAV impose N auto-jointures pour N critères et perd le typage natif. | Passer à MongoDB pour stocker chaque équipement avec ses seuls attributs utiles (zéro case vide, typage conservé) et filtrer sur plusieurs critères sans aucune jointure. |
| 2 | MongoDB | Location atomique : 10 réservations confirmées sur 10 unités disponibles face à 50 clients simultanés (0 surréservation, contre 50 réservations acceptées sur 10 unités avec la version naïve) ; temps de lecture d'une fiche complète : 0,255 ms pour 95 % des requêtes (p95) avec 1 seul client, et 1,77 ms (p95) avec 16 clients simultanés pour un débit total de 16 438 lectures par seconde. | Une lecture en MongoDB sollicite toujours le disque et le cache WiredTiger (1,77 ms en p95 sous charge de 16 clients) et l'atomicité reste limitée à un seul document. Il est impossible de gérer en mémoire un panier contenant plusieurs équipements avec une expiration automatique ni d'absorber des dizaines de milliers d'accès par seconde sans latence disque. | Passer à Redis permet de gérer le panier multi-articles avec une expiration automatique native et d'accélérer la lecture des fiches très consultées en quelques microsecondes. |
| 3 | Redis | Lecture d'une fiche sous charge de 16 clients simultanés : 0,929 ms (p95) et 31 371 lectures/s depuis le cache Redis, contre 2,38 ms (p95) et 11 550 lectures/s directement depuis MongoDB (débit multiplié par 2,7). L'affichage d'un tarif périmé pendant 10,0 s avec un cache de 10 s. Concernant le stockage d'événements en mémoire : 38 octets par événement, soit 413 Go nécessaires pour conserver un an d'historique. | Le cache introduit un risque de donnée périmée tant que la durée de vie de l'entrée en cache n'a pas expiré (10,0 s d'affichage d'un ancien tarif après mise à jour) et Redis stocke toutes les données en mémoire vive, donc conserver un an d'historique d'événements d'utilisation demanderait 413 Go de RAM, ce qui est bien trop coûteux et inadapté à l'archivage massif sur disque. | Passer à Cassandra nous permettra d'enregistrer en continu des millions d'événements et tout l'historique à très haut débit en écriture, sans saturer la mémoire vive. |
| 4 | Cassandra | Débit d'écriture soutenu de 3 271 événements/s et lecture ciblée des 20 dernières consultations d'un client en 2,051 ms (sur une seule partition), contre 124,611 ms pour une requête hors clé de partition avec ALLOW FILTERING (60 fois plus lente). La disponibilité sur 3 nœuds mesurée : ONE 3,814 ms, QUORUM 5,182 ms et ALL 4,227 ms. | Chaque table en Cassandra est figée pour une seule requête précise : interroger hors de la clé de partition impose un balayage coûteux (ALLOW FILTERING à 124,611 ms) et l'absence de jointures empêche de traverser dynamiquement des relations entre clients et équipements. | Passer à Neo4j afin de modéliser directement les clients, équipements et locations sous forme de nœuds et d'arêtes, et calculer des recommandations par traversée de graphe en quelques millisecondes sans jointures lourdes. |
| 5 | Neo4j | Pour la traversée du graphe pour les recommandations on a 6,623 ms pour 2 sauts contre 66,962 ms en SQL (soit 10× plus rapide) et 39,577 ms avec 3 sauts contre 2 139,796 ms en SQL (soit 54× plus rapide). Sur la recherche textuelle « ponceuse pour la terrasse », la recherche par mot-clé exact ne repère que 21 équipements pertinents sur 50 trouvés par le nom, laissant 337 équipements pourtant adaptés introuvables faute de contenir ce terme dans leur libellé. | Neo4j traverse très vite les relations explicites déjà enregistrées (locations passées), mais ne comprend pas le sens des textes ni les usages implicites. Une recherche par mot-clé exact rate 337 équipements pourtant adaptés à un chantier en terrasse dès que le mot « terrasse » ne figure pas dans leur nom. | Passer à une base vectorielle pour encoder les descriptions d'équipements et les besoins des clients sous forme de vecteurs sémantiques, afin de retrouver les matériels pertinents par proximité de sens même sans mots-clés communs. |
| 6 | pgvector | Sur l'index HNSW, le rappel@10 atteint 0,829 avec le réglage maximal ef_search = 320. Côté pertinence des résultats (MRR), la recherche par mots-clés est parfaite sur les termes exacts et les références (1,00) mais tombe à 0,62 sur les intentions d'usage, tandis que la recherche vectorielle monte à 0,77 sur les intentions mais chute à 0,50 sur les mots-clés et les références exactes (0,04) ; la recherche hybride équilibre les deux avec un score de 1,00 sur les mots-clés et 0,88 sur les intentions et les références. | Une recherche uniquement vectorielle passe à côté des correspondances exactes comme les références techniques, où son score tombe à 0,04 contre 1,00 par mots-clés, et l'indexation approchée HNSW impose un compromis entre rapidité et précision avec un rappel plafonnant à 0,829 même au réglage maximal ef_search = 320. | Passer à l'assemblage polyglotte pour associer la recherche vectorielle et la recherche par mots-clés, tout en orchestrant l'ensemble des moteurs au sein d'une architecture cohérente avec PostgreSQL pour les transactions et stocks, MongoDB pour les fiches équipements, Redis pour le cache et les paniers, Cassandra pour l'historique d'événements, Neo4j pour les recommandations et pgvector combiné aux mots-clés pour la recherche hybride. |
| 7 | Assemblage | Une location de deux articles sur quatre bases prend 65,808 ms en écriture directe et 84,49 ms avec la boîte d'envoi fiable. Lorsqu'une panne du graphe survient sur les 7 dernières locations d'une série de 20, l'approche directe provoque 7 erreurs visibles par le client et laisse 7 incohérences permanentes entre les bases, tandis que la location fiable avec boîte d'envoi n'affiche aucune erreur au client et permet de rattraper les 7 événements en attente en 655 ms pour revenir à 0 incohérence sans doublon en cas de rejeu. | Aucune transaction atomique ne couvre quatre moteurs hétérogènes à la fois, ce qui impose d'accepter une cohérence à terme plutôt qu'immédiate. Tant que la propagation asynchrone n'a pas eu lieu ou qu'une base secondaire reste indisponible, les données dérivées comme les recommandations du graphe ou l'historique présentent un léger décalage par rapport à l'état réel enregistré dans PostgreSQL. | L'architecture finale est complète et fiable : PostgreSQL enregistre les réservations en toute sécurité et utilise une table d'envoi pour mettre à jour les autres bases sans rien compter deux fois même en cas de panne, tandis que chaque autre base gère l'usage où elle est la plus rapide entre le cache, les fiches produits, l'historique, les recommandations et la recherche. |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : PC portable DELL Latitude 3440 sous Ubuntu Linux (Intel Core i5-1235U, 16 Go RAM), Docker Engine natif avec ~15,3 GiB de RAM accessibles, 50 clients simultanés pour les tests de concurrence, VS Code, Zoom et navigateur ouverts en arrière-plan.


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
