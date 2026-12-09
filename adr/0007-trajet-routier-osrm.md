# ADR 0007 : classement par trajet routier avec OSRM, en complément de PostGIS

## Statut

Acceptée. Complète l'[ADR 0005](0005-postgis-recherche-proximite.md) sans la remplacer.

## Contexte

L'[ADR 0005](0005-postgis-recherche-proximite.md) choisit l'hôpital **le plus proche à vol
d'oiseau**, calculé par PostGIS. Cette mesure peut tromper : un fleuve, une voie rapide
ou un réseau à sens unique rendent parfois un hôpital plus éloigné en distance plus
rapide à atteindre en voiture. Or l'objectif métier porte sur le temps de prise en charge
(de 18,25 à 12 minutes en moyenne). L'ADR 0005 écartait donc un service d'itinéraire
pour la PoC, et sa conséquence « distance à vol d'oiseau » figurait parmi les écarts.

Le classement par temps de trajet a été ajouté ensuite
([#37](https://github.com/TheFatAndFurious/MedHead/issues/37), PR
[#38](https://github.com/TheFatAndFurious/MedHead/pull/38)). Il fallait le faire sans
remettre en cause ce que l'ADR 0005 et l'[ADR 0006](0006-reserver-puis-publier.md)
garantissent :

- pas de double attribution du dernier lit ;
- aucune transaction ni verrou gardé pendant un appel réseau lent ;
- la position de l'urgence ne part pas chez un tiers (RGPD, voir le rapport, section 3.1) ;
- le service reste utilisable si le calcul d'itinéraire tombe.

## Décision

L'API expose une **seconde route de réservation**,
`POST /api/v1/hospitals/reservations/by-road`, avec le même corps, le même en-tête
`Idempotency-Key` et le même rôle `REGULATEUR` que la route PostGIS. Le choix de
l'hôpital y suit ces étapes
([`ReserveNearestAvailableBedService.reserveByRoad`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/java/com/example/medhead/hospital/application/ReserveNearestAvailableBedService.java)) :

1. **Rejeu d'abord.** Si la clé a déjà été acceptée pour la même demande, la réponse
   enregistrée est renvoyée sans appeler OSRM. L'empreinte de la demande inclut le mode
   « route », donc une même clé ne peut pas servir aux deux routes.
2. **Candidats dans PostgreSQL.** Les hôpitaux qui ont la spécialité et au moins un lit
   libre (`findAvailableBySpecialty`), hors transaction de réservation.
3. **Temps de trajet par OSRM.** L'API appelle le service `table` d'un serveur
   [OSRM](https://project-osrm.org/) **auto-hébergé** : une seule ligne de matrice, de
   l'urgence vers les candidats, par lots de 99 destinations (limite de 100 coordonnées
   par défaut d'OSRM)
   ([`OsrmClient`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/java/com/example/medhead/hospital/application/OsrmClient.java)).
   Un point situé à plus de 1 km d'une route chargée n'est pas rattaché au réseau :
   l'hôpital correspondant est écarté, et une urgence hors carte ne se colle pas au bord
   de la carte.
4. **Classement** par durée estimée croissante, l'identifiant de l'hôpital départageant
   les égalités.
5. **Réservation dans une transaction courte**, ouverte **après** la réponse d'OSRM : le
   même décrément conditionnel que la route PostGIS (ADR 0006) est tenté sur chaque
   candidat, dans l'ordre. Un candidat qui a perdu son dernier lit pendant le calcul est
   sauté. L'outbox, la réservation et la demande idempotente sont écrites dans la même
   transaction, comme pour la route PostGIS.

La réponse contient la distance **routière** (`distanceMeters`) et la durée estimée
(`travelDurationSeconds`, absente de la réponse de la route PostGIS).

**Comportement en cas d'échec**, traduit en erreurs `application/problem+json`
([`ApiExceptionHandler`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/java/com/example/medhead/hospital/api/ApiExceptionHandler.java)) :

| Situation | Réponse |
| --- | --- |
| Aucun hôpital avec la spécialité et un lit, ou tous les candidats routables ont perdu leur lit pendant le calcul | `404 Not Found` |
| Des hôpitaux ont un lit, mais aucun n'est joignable par le réseau routier chargé | `422 Unprocessable Content`, `urn:problem:no-road-route` |
| OSRM injoignable, trop lent (connexion 250 ms, lecture 1 s) ou réponse inexploitable | `503 Service Unavailable`, `urn:problem:road-routing-unavailable` |

En cas de `503`, **le client choisit explicitement** de se rabattre sur la route PostGIS.
L'API ne bascule pas d'elle-même : le régulateur sait ainsi si l'hôpital proposé l'a été
au temps de trajet ou à vol d'oiseau.

**Déploiement.** OSRM tourne dans un conteneur à part, ajouté par
[`docker-compose.osrm.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.osrm.yaml),
avec une image épinglée par empreinte (`ghcr.io/project-osrm/osrm-backend@sha256:…`). Le
graphe routier du Grand Londres est préparé une fois à partir de l'extrait
OpenStreetMap de Geofabrik (`osrm-extract` puis `osrm-contract`, profil voiture,
algorithme *Contraction Hierarchies*) et monté en lecture seule. L'adresse du serveur est
réglée par `MEDHEAD_OSRM_URL`
([README, Réservation selon le trajet routier](https://github.com/TheFatAndFurious/MedHead/blob/master/README.md#réservation-selon-le-trajet-routier)).

## Alternatives écartées

- **Remplacer la route PostGIS** par la route OSRM : le service deviendrait indisponible
  dès que le serveur d'itinéraire tombe, et la route PostGIS est celle que mesurent les
  campagnes de charge. Les deux routes coexistent.
- **Service d'itinéraire commercial** (Google Distance Matrix, HERE, Mapbox) : temps de
  trajet avec trafic, mais la position de chaque urgence partirait chez un tiers, hors de
  l'infrastructure du consortium, avec un coût par demande et une dépendance à un contrat.
  Contraire à la minimisation des données de santé.
- **Autres moteurs open source** (GraphHopper, Valhalla) : fonctions comparables, et
  Valhalla gère mieux certains profils. OSRM a été retenu pour sa matrice `table`
  rapide grâce aux *Contraction Hierarchies*, et parce que son image officielle suffit
  à le faire tourner sans configuration.
- **pgRouting dans PostgreSQL** : calcul dans la base de réservation, mais un graphe
  routier à charger et à interroger dans la même base que les réservations, avec un coût
  CPU sur la ressource qui sature déjà sous charge (rapport, section 4.2).
- **Appeler OSRM dans la transaction de réservation** : plus simple à écrire, mais la
  transaction et ses verrous resteraient ouverts pendant un appel réseau d'une seconde
  au plus, ce qui allongerait l'attente des autres réservations.
- **Basculer automatiquement sur PostGIS** quand OSRM échoue : réponse toujours fournie,
  mais elle ne dirait pas à quel critère l'hôpital a été choisi.

## Conséquences

- **Choix plus juste sur le plan métier** : l'hôpital proposé est celui que l'on atteint
  le plus vite en voiture, sur le réseau chargé, et la durée estimée est rendue au
  régulateur.
- **Invariant de capacité intact** : le décrément conditionnel de l'ADR 0006 reste la
  seule écriture sur le compteur de lits. Les tests d'intégration le vérifient avec un
  faux serveur OSRM : réservation du candidat le plus rapide puis rejeu sans nouvel appel,
  passage au candidat suivant quand le plus rapide perd son dernier lit pendant le calcul,
  `503` puis réservation par la route PostGIS, distinction entre `422` et `404`
  ([`BedReservationIntegrationTest`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/test/java/com/example/medhead/hospital/application/BedReservationIntegrationTest.java)).
- **Données personnelles** : les coordonnées de l'urgence sont envoyées au serveur OSRM,
  qui est hébergé avec la PoC et ne conserve rien. Elles ne quittent pas l'infrastructure.
- **Pas de trafic en temps réel** : le profil voiture standard d'OSRM donne des durées en
  circulation fluide. Pour un véhicule d'urgence, la durée réelle peut différer ; un
  profil adapté ou des vitesses issues du trafic seraient à étudier en production.
- **Pas de nouvelle tentative au-delà des candidats routés** : si tous les candidats
  classés par OSRM perdent leur lit pendant le calcul, l'API répond `404` au lieu de
  relancer la recherche. Le régulateur peut renvoyer la demande avec une nouvelle clé.
- **Coût et latence** : la route ajoute un appel réseau (jusqu'à 1 s de délai) et
  interroge tous les candidats. Avec les 2 000 hôpitaux du jeu de charge, cela ferait
  jusqu'à 21 appels successifs. **Cette route n'a pas été mesurée sous charge** :
  l'exigence de 200 ms à 800 req/s n'est démontrée que pour la route PostGIS. Pour la
  production, il faudrait pré-filtrer les candidats (par exemple les N plus proches à vol
  d'oiseau, avec l'index GiST) et mesurer cette route avec k6.
- **Exploitation** : un conteneur de plus, et un graphe routier à préparer puis à
  rafraîchir quand la carte change. La CI ne démarre pas OSRM : les tests utilisent un
  faux serveur, et les tests E2E ne couvrent pas cette route.
- **Front inchangé** : le front SvelteKit appelle toujours la route PostGIS. La route
  OSRM est utilisable directement par l'API ; l'ajouter au front (avec repli explicite
  sur `503`) est un travail restant.
- **Licence des données** : la carte provient d'OpenStreetMap (ODbL) ; l'attribution aux
  contributeurs est donnée dans le README.
