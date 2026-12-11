# Rapport · Projet TP dirigé LocaPro

**Étudiant :** Hocine Ouchen

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 réservations sur 10 unités face à 50 clients (0 surréservation). Table large : 18 colonnes d'attributs, 82,1 % de cases vides, 6,381 ms pour 3 critères. Modèle entité-attribut-valeur (EAV) : 3 jointures pour 3 critères, 12,421 ms. | Le catalogue est hétérogène. La table large gaspille des cases et exige un `ALTER TABLE` par nouvelle catégorie. L'EAV impose une jointure par critère et perd le typage natif. | Le problème est le modèle, pas la vitesse. MongoDB stocke pour chaque équipement ses seuls attributs, sans case vide ni jointure. |
| 2 | MongoDB | Location atomique : 10 réservations sur 10 unités face à 50 clients, contre 42 en version naïve. Lecture d'une fiche : 95ᵉ centile de 2,071 ms à 1 client et de 2,413 ms à 16 clients, pour 11 428 lectures/s. | Chaque lecture traverse le serveur et ses index, même pour une fiche inchangée. À 32 clients, le 95ᵉ centile double (5,537 ms). Les paniers éphémères encombrent le catalogue. | Redis garde les fiches populaires en mémoire. Il fait expirer seul les paniers abandonnés. |
| 3 | Redis | À 16 clients : 0,908 ms (95ᵉ centile) et 32 764 lectures/s depuis le cache, contre 2,384 ms et 11 535 lectures/s depuis MongoDB (×2,8). Tarif périmé pendant 10,0 s avec un cache de 10 s. Historique en mémoire : 38 octets par événement, soit 413 Go pour un an. | Le cache sert un tarif périmé jusqu'à l'expiration automatique de l'entrée. Tout tient en mémoire vive : 413 Go par an dépassent une machine. | Cassandra écrit sur disque, répartit les données sur plusieurs nœuds et les copie. |
| 4 | Cassandra | 5 798 écritures/s. Les 20 dernières consultations d'un client se lisent en 1,075 ms. La même requête hors clé avec `ALLOW FILTERING` prend 49,99 ms (46× plus lent). Avec un nœud en panne (2 sur 3 actifs), `ONE` répond en 1,742 ms et `QUORUM` en 2,662 ms. `ALL` échoue (`Unavailable`). | Une table sert une seule requête. Une requête hors clé est refusée ou balaie le cluster. Cassandra n'a aucune jointure. Elle ne suit pas les liens client → équipement → client. | Neo4j suit les liens directement. Une recommandation à 2 ou 3 sauts reste rapide. |
| 5 | Neo4j | À 2 sauts : 5,166 ms en Cypher contre 43,971 ms en SQL (8,5×). À 3 sauts : 17,287 ms contre 1 334,455 ms (77×). Pour « ponceuse pour la terrasse », 21 équipements conviennent parmi les 50 trouvés par le nom. 337 équipements adaptés restent introuvables par le nom. | Le graphe ne trouve que ce qui est relié ou nommé. Un équipement dont le nom ne contient pas « ponceuse » reste invisible, même s'il convient. | Une base vectorielle représente chaque fiche par un vecteur de sens. Elle trouve les voisins sans mot commun. |
| 6 | pgvector | Avec `ef_search = 320`, le rappel@10 vaut 0,846. Rang réciproque moyen (MRR) par mots, pour mots-clés, intention et référence : 1,00 ; 0,62 ; 1,00. Par le sens : 0,62 ; 0,64 ; 0,00. Par fusion : 1,00 ; 0,88 ; 0,88. | Le sens rate les références exactes (MRR 0,00). L'index HNSW est approché : le rappel plafonne à 0,846 même au réglage maximal. | Aucune base ne fait tout. On combine mots et sens. Chaque donnée reste dans la base choisie pour elle. |
| 7 | Assemblage | Location de 2 articles : 15,365 ms en direct, 17,534 ms avec la boîte d'envoi (+2,169 ms). Panne du graphe sur 7 locations parmi 20 : le mode direct donne 7 erreurs client et 7 incohérences restantes. Le mode fiable donne 0 erreur et 0 incohérence après un rattrapage de 248,9 ms. | Aucune transaction ne couvre quatre bases. Pendant une panne, les bases dérivées (graphe, historique, classement) retardent sur PostgreSQL. La cohérence est seulement une cohérence à terme. | PostgreSQL fait foi. L'architecture finale place chaque donnée dans la base qui lui convient. |

**Conditions de mesure :** PC portable Dell Latitude 3440 sous Ubuntu Linux (Intel Core i5-1235U, 16 Go de mémoire vive). Docker Engine natif, environ 15,3 GiB accessibles. Jusqu'à 50 clients simultanés (32 pour la montée en charge). VS Code et Firefox ouverts.

## Mes sept expériences

**Expérience 1 · PostgreSQL : mesurer la recherche en entité-attribut-valeur avec 1, 2, 3 puis 4 critères**

- 1 critère : 11,579 ms
- 2 critères : 8,525 ms
- 3 critères : 10,473 ms
- 4 critères : 10,882 ms

Le temps ne croît pas avec le nombre de critères. Il reste entre 8,525 ms et 11,579 ms, dans le bruit de mesure. Hypothèse non vérifiée : chaque critère ajoute une jointure, mais aussi un filtre qui réduit les lignes à joindre. Le coût de l'EAV est ailleurs. Il faut écrire N jointures pour N critères, et les valeurs perdent leur type natif.

**Expérience 2 · MongoDB : relancer charge jusqu'à 32 clients simultanés (1, 2, 4, 8, 16, 32)**

- 1 client : 740 lectures/s, 95ᵉ centile 1,989 ms
- 2 clients : 1 409 lectures/s, 95ᵉ centile 2,019 ms
- 4 clients : 3 392 lectures/s, 95ᵉ centile 2,026 ms
- 8 clients : 9 931 lectures/s, 95ᵉ centile 1,342 ms
- 16 clients : 11 328 lectures/s, 95ᵉ centile 2,458 ms
- 32 clients : 10 963 lectures/s, 95ᵉ centile 5,537 ms

Le 95ᵉ centile double à 32 clients : 5,537 ms contre 2,458 ms à 16 clients. Le débit plafonne dès 8 à 16 clients (9 931 puis 11 328 lectures/s). Le processeur du portable sature probablement. Les clients et `mongod` se partagent ses cœurs. C'est une hypothèse non vérifiée.

**Expérience 3 · Redis : faire varier la durée du cache (2, 5, 10, 30 s) : durée pendant laquelle un tarif reste périmé**

- Cache de 2 s : 2,0 s
- Cache de 5 s : 5,0 s
- Cache de 10 s : 10,1 s
- Cache de 30 s : 30,0 s

La durée du tarif périmé égale le TTL. Le test modifie le prix juste après le remplissage du cache. C'est le pire cas. En moyenne, la durée vaut environ la moitié du TTL.
Le compromis est simple. Une expiration automatique courte (2 s, 5 s) garde les tarifs frais mais renvoie souvent vers MongoDB. Une expiration longue (30 s) soulage MongoDB mais affiche un ancien tarif plus longtemps.
Je choisis un TTL de 10 s pour les tarifs de LocaPro. Le cache absorbe les pics de lecture. Un changement de prix apparaît en moins de 10 s. Un `DEL` à chaque modification supprimerait ce décalage. Le prix facturé se relit dans PostgreSQL à la réservation, pas dans le cache.

**Expérience 4 · Cassandra : créer une seconde table pour la requête refusée (« qui a consulté l'équipement 7 »), la remplir et la mesurer contre ALLOW FILTERING**

- Requête hors clé avec `ALLOW FILTERING` sur `consultations_par_client` : 49,99 ms
- Requête avec `ALLOW FILTERING` sur la table dédiée : 1,64 ms
- Requête sur table dédiée : 0,594 ms

Sur la table dédiée, `equipement_id` est déjà la clé de partition. Aucun balayage n'y a lieu. Le vrai gain va de 49,99 ms à 0,594 ms : 84× plus rapide. La seconde table coûte de la place : les consultations occupent deux fois plus de place disque. Elle coûte aussi une double écriture : chaque page vue écrit dans les deux tables.

**Expérience 5 · Neo4j : comparer Cypher et SQL pour un équipement très loué et pour un équipement peu loué**

- Très loué, 2 sauts : Cypher 6,061 ms, SQL 40,721 ms
- Très loué, 3 sauts : Cypher 64,371 ms, SQL 4 855,082 ms
- Peu loué, 2 sauts : Cypher 3,159 ms, SQL 37,646 ms
- Peu loué, 3 sauts : Cypher 5,106 ms, SQL 544,494 ms

L'écart dépend de la popularité. À 3 sauts, l'écart absolu passe de 539 ms (peu loué) à 4 791 ms (très loué). Le ratio baisse pourtant : 107× contre 75×. Les deux moteurs ralentissent quand le nombre de voisins augmente. À 2 sauts, SQL varie peu (37,646 ms contre 40,721 ms). SQL multiplie les lignes intermédiaires à chaque jointure. Cypher ne parcourt que les voisins du nœud.

**Expérience 6 · pgvector : écrire trois requêtes à vous (mots-clés, intention, référence exacte) et comparer les cinq premiers résultats par mots, par le sens et par fusion**

Identifiant du 1er résultat :
- Mots-clés : mots 6, sens 8780, fusion 6
- Intention : mots 25, sens 1590, fusion 110
- Référence : mots 2508, sens 8684, fusion 2508

Requêtes : « nettoyeur haute pression » (mots-clés), « percer un mur en béton » (intention), « XJ-917 » (référence exacte). Elles viennent du jeu précalculé, dont les vecteurs sont fournis.
Mots-clés : les trois approches renvoient 5 nettoyeurs. Mots et fusion placent `VA-699` en tête. Le sens ne l'a pas dans son top 5.
Intention : les trois approches renvoient 5 perceuses. Les mots placent `SS-790` en tête, le sens `BP-639`. La fusion mélange les deux classements et place `TD-206` en tête.
Référence : les mots renvoient `XJ-917` seul. Le sens renvoie `XJ-891` et `XJ-317` (monobrosses), `XJ-291` (perceuse) : aucun rapport. Un code n'a pas de sens propre. La fusion garde `XJ-917` en tête, puis se remplit avec les résultats du sens.
Bilan : sur les mots-clés, mots et fusion gagnent à égalité (MRR 1,00). Sur l'intention, la fusion gagne (0,88 contre 0,62 pour les mots et 0,64 pour le sens). Sur la référence exacte, les mots gagnent (1,00) et le sens échoue (0,00).

**Expérience 7 · Assemblage : faire durer la panne du graphe 3, 7 puis 15 locations**

- Panne de 3 locations : 3 événements en attente, rattrapage en 32,9 ms
- Panne de 7 locations : 7 événements en attente, rattrapage en 97,1 ms
- Panne de 15 locations : 15 événements en attente, rattrapage en 176,1 ms

Le nombre d'événements en attente égale le nombre de locations faites pendant la panne. Le temps de rattrapage de `propager()` croît linéairement avec la durée de la panne : 11 à 14 ms par événement. Le client ne voit aucune erreur.
Le rattrapage de 7 événements de l'étape 7 (248,9 ms) est plus lent que celui de l'expérience (97,1 ms). Hypothèse non vérifiée : le premier passage inclut la reconnexion au graphe et le chargement du script Lua.

## Questions de l'étape 4

**Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?**
Les copies lues et écrites doivent se chevaucher : `R + W > 3`. Les couples valides sont (1, 3), (2, 2), (2, 3), (3, 1), (3, 2) et (3, 3). Ils correspondent à (ONE, ALL), (QUORUM, QUORUM), (QUORUM, ALL), (ALL, ONE), (ALL, QUORUM) et (ALL, ALL).

**Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?**
Le quorum vaut `(3 // 2) + 1 = 2`. Avec un nœud en panne, 2 nœuds répondent encore. `QUORUM` lit et écrit alors en cohérence forte (2 + 2 > 3). `ALL` exige les 3 copies. Il échoue dès la première panne. Mesure : `ALL` renvoie `Unavailable`, alors que `ONE` (1,742 ms) et `QUORUM` (2,662 ms) répondent.

## Questions de l'étape 7

**Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?**
PostgreSQL fait foi. Il vérifie le stock et valide la réservation de façon atomique. Si une autre base passait en premier, un refus de PostgreSQL laisserait des traces ailleurs. L'événement entre dans `a_propager` dans la même transaction. Si la réservation échoue, aucun événement n'existe. Si elle réussit, l'événement existe et ne se perd pas. Le surcoût est de 2,169 ms (17,534 ms contre 15,365 ms).

**Que voit le client pendant la panne du graphe ? Combien de désaccords restent ? Combien de temps une recommandation ignore-t-elle une location ?**
Location directe : le client voit 7 erreurs sur 20, et 7 incohérences restent. Location fiable : le client voit 0 erreur. On compte 34 incohérences pendant la panne, puis 0 après rattrapage. Une recommandation ignore une location jusqu'au prochain appel de `propager()`. Ici, `propager()` ne tourne qu'à la prochaine `louer_fiable()`. Le délai n'a donc aucune borne. Un processus dédié ou une tâche planifiée le bornerait.

**Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?**
Chaque effet est idempotent. Cache Redis : `DEL`. Cassandra : écriture sur la clé primaire complète. Neo4j : `MERGE`. Classement Redis : un script Lua atomique combine `SADD` et `ZINCRBY`. Sans atomicité, un crash entre les deux perdrait l'incrément. Sans idempotence, un rejeu créerait des relations `A_LOUE` en double et fausserait le classement.

**Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi pas une seule transaction sur les quatre bases ?**
Elle garantit qu'une réservation validée sera propagée, sans perte. Elle ne garantit ni cohérence immédiate, ni délai maximal. Une transaction unique sur quatre bases demande une validation à deux phases. Son coordinateur bloquerait toutes les réservations dès qu'une base secondaire tomberait. Les quatre moteurs sont en outre hétérogènes.

## Architecture finale

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | 1 primaire | Cohérence forte (ACID) | 10 réservations sur 10 unités face à 50 clients, 0 surréservation |
| Boîte d'envoi (`a_propager`) | PostgreSQL | 1 primaire, même transaction que la réservation | Atomique avec la réservation ; effets propagés avec cohérence à terme | +2,169 ms par location ; 0 incohérence après rattrapage de 7 événements |
| Catalogue des équipements | MongoDB | 1 instance | Cohérence forte sur l'instance ; atomicité par document | Évite les 82,1 % de cases vides ; fiche lue en 2,071 ms (1 client) et 2,413 ms (16 clients, 95ᵉ centile) |
| Panier | Redis | 1 instance en mémoire | Cohérence forte sur un seul nœud ; expiration automatique (TTL de 30 min) | Redis lit en 0,908 ms (95ᵉ centile, 16 clients, mesuré sur le cache) ; les paniers abandonnés expirent seuls |
| Cache des fiches | Redis | 1 instance, recalculé depuis MongoDB | Cohérence à terme (TTL de 10 s) | 32 764 lectures/s et 0,908 ms (95ᵉ centile) contre 11 535 lectures/s et 2,384 ms pour MongoDB (×2,8) ; tarif périmé 10,0 s au plus |
| Classement des locations | Redis | 1 instance en mémoire | Cohérence à terme ; mise à jour atomique (script Lua) | 0 incohérence après rattrapage des événements en attente |
| Historique de navigation | Cassandra | 3 réplicas | Cohérence réglable ; avec 2 nœuds sur 3, `ONE` (1,742 ms) et `QUORUM` (2,662 ms) répondent, `ALL` échoue | 5 798 écritures/s ; 20 pages en 1,075 ms ; évite 413 Go de mémoire vive |
| Historique des locations | Cassandra | 3 réplicas | Cohérence à terme ; écriture idempotente sur la clé primaire | 0 incohérence après rattrapage de 7 événements |
| Recommandations | Neo4j | 1 instance, alimentée par `a_propager` | Cohérence à terme ; `MERGE` idempotent | 5,166 ms à 2 sauts et 17,287 ms à 3 sauts (SQL : 43,971 ms et 1 334,455 ms) |
| Recherche (mots et sens) | PostgreSQL + pgvector | 1 primaire | Cohérence à terme ; index HNSW approché | MRR de la fusion : 1,00 (mots-clés), 0,88 (intention, référence) ; rappel@10 de 0,846 |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs.**
PostgreSQL saturerait en premier. Les réservations, les mises à jour de stock, la boîte d'envoi et la recherche convergent vers un seul primaire. Redis lit 32 764 fiches/s et Cassandra écrit 5 798 événements/s sur 3 nœuds. Une location sur quatre bases prend déjà 17,534 ms. Les réservations d'un équipement populaire s'exécutent l'une après l'autre (verrou de ligne jusqu'au commit). Avec cent fois plus d'utilisateurs, elles feraient la queue. Cette saturation reste une hypothèse, non mesurée à cette échelle. Neo4j suivrait : une recommandation à 3 sauts prend déjà 17,287 ms, et 64,371 ms pour un équipement très loué.