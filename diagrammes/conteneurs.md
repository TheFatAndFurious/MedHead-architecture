# Diagramme de conteneurs (C4 niveau 2)

Ce diagramme détaille les conteneurs qui composent MedHead, leurs responsabilités et leurs
échanges.

> Établi à partir du commit
> [`b31cfc3`](https://github.com/TheFatAndFurious/MedHead/tree/b31cfc3) de `master`, puis mis à jour
> jusqu'au commit [`412d1ab`](https://github.com/TheFatAndFurious/MedHead/tree/412d1ab) : consommateur de
> démonstration, réveil en mémoire du publieur et serveur d'itinéraire OSRM
> ([#37](https://github.com/TheFatAndFurious/MedHead/issues/37)).
> Sources : [`docker-compose.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.yaml),
> [`docker-compose.osrm.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.osrm.yaml),
> [`OsrmClient.java`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/java/com/example/medhead/hospital/application/OsrmClient.java),
> [`application.properties`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/resources/application.properties),
> [`SecurityConfiguration.java`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/java/com/example/medhead/security/SecurityConfiguration.java),
> le paquet [`outbox`](https://github.com/TheFatAndFurious/MedHead/tree/master/src/main/java/com/example/medhead/outbox),
> [`frontend/src/lib/server`](https://github.com/TheFatAndFurious/MedHead/tree/master/frontend/src/lib/server)
> et [`+page.server.ts`](https://github.com/TheFatAndFurious/MedHead/blob/master/frontend/src/routes/%2Bpage.server.ts).

```mermaid
flowchart TB
    operateur["👤 Opérateur<br/>Régulateur ou Lecteur"]
    navigateur["<b>Navigateur web</b><br/><i>Pages HTML, carte MapLibre,<br/>cookie de session httpOnly</i>"]

    subgraph medhead["Système MedHead"]
        direction TB
        front["<b>Front web</b><br/>SvelteKit, Node 24<br/><i>Pages et formulaires rendus côté serveur,<br/>routes /auth/*, client OIDC confidentiel,<br/>appels à l'API avec le jeton de l'opérateur</i>"]
        api["<b>API de réservation</b><br/>Spring Boot 4.1, Java 21<br/><i>REST /api/v1, serveur de ressources JWT,<br/>réservation transactionnelle,<br/>publieur de l'outbox</i>"]
        db[("<b>Base de réservation</b><br/>PostgreSQL 17 + PostGIS<br/><i>hospital, specialty, hospital_specialty,<br/>bed_reservation, reservation_request,<br/>event_outbox</i>")]
        redis[("<b>Redis 8.2</b><br/><i>Base 0 : flux medhead:reservations,<br/>groupe reservation-consumers<br/>Base 1 : sessions et connexions OIDC</i>")]
        keycloak["<b>Keycloak 26</b><br/><i>Realm medhead, client medhead-web,<br/>rôles LECTEUR et REGULATEUR</i>"]
        kcdb[("<b>Base d'identité</b><br/>PostgreSQL 17")]
        demo["<b>Consommateur de démonstration</b><br/>Python 3.13, redis-py<br/><i>Lit le groupe reservation-consumers,<br/>journalise et acquitte chaque événement</i>"]
        osrm["<b>Serveur d'itinéraire</b><br/>OSRM, profil voiture<br/><i>Graphe routier du Grand Londres<br/>(OpenStreetMap), service table</i><br/>Optionnel : docker-compose.osrm.yaml"]
    end

    consommateurs["<b>Consommateurs d'événements</b><br/><i>Hôpital receveur, tableau de bord,<br/>notifications</i><br/>Non construits dans la PoC"]

    operateur --> navigateur
    navigateur -- "HTTP, formulaires<br/>et cookie de session" --> front
    navigateur -- "Redirection OIDC<br/>(code + PKCE)" --> keycloak
    front -- "Échange du code, rafraîchissement<br/>et révocation des jetons" --> keycloak
    front -- "Lit et écrit les sessions<br/>TLS, base 1" --> redis
    front -- "REST JSON, Bearer JWT,<br/>Idempotency-Key<br/>HTTP sur le réseau Docker" --> api
    api -- "Récupère les clés JWKS" --> keycloak
    api -- "JDBC, TLS verify-full<br/>pool de connexions" --> db
    api -- "XADD BedReserved<br/>TLS, base 0" --> redis
    api -. "GET /table/v1/driving<br/>route by-road uniquement<br/>HTTP sur le réseau Docker" .-> osrm
    keycloak -- "JDBC" --> kcdb
    demo -- "XREADGROUP, XACK<br/>TLS, base 0" --> redis
    redis -. "Événements lus par<br/>XREADGROUP, XACK" .-> consommateurs

    classDef personne fill:#08427b,stroke:#052e56,color:#ffffff
    classDef conteneur fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef stockage fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef externe fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef futur fill:#ffffff,stroke:#6b6b6b,color:#333333,stroke-dasharray:5 5
    class operateur personne
    class front,api,keycloak,demo,osrm conteneur
    class db,redis,kcdb stockage
    class navigateur externe
    class consommateurs futur
```

## Responsabilités

| Conteneur | Technologie | Responsabilité |
| --- | --- | --- |
| Front web | SvelteKit (adaptateur Node), Node 24 | Affiche la carte et le formulaire de réservation. Mène la connexion OpenID Connect côté serveur : le navigateur ne reçoit qu'un cookie de session opaque, jamais de jeton OAuth. Appelle l'API depuis le serveur avec le jeton d'accès de l'opérateur. Génère la clé `Idempotency-Key` de chaque demande. |
| API de réservation | Spring Boot 4.1, Java 21 | Expose `GET /api/v1/hospitals`, `GET /api/v1/specialties`, `POST /api/v1/hospitals/reservations` (hôpital le plus proche à vol d'oiseau, PostGIS) et `POST /api/v1/hospitals/reservations/by-road` (hôpital le plus rapide à atteindre en voiture, OSRM). Vérifie les jetons JWT (signature, émetteur, audience `medhead-api`, rôles). Réserve le lit et écrit l'événement dans l'outbox dans une seule transaction. Publie l'outbox dans Redis Streams. |
| Base de réservation | PostgreSQL 17, PostGIS | Porte l'invariant de capacité (`available_beds` entre 0 et `total_beds`), la recherche de proximité (index GiST sur `hospital.location`), l'idempotence des demandes et l'outbox. Schéma versionné par Flyway au démarrage de l'API. |
| Redis | Redis 8.2, TLS, AOF | Base 0 : flux `medhead:reservations`, borné à environ 10 000 entrées, avec le groupe `reservation-consumers`. Base 1 : sessions du front et transactions de connexion OIDC, clés hachées en SHA-256. |
| Keycloak | Keycloak 26.8 | Fournisseur d'identité : comptes de démonstration, rôles `LECTEUR` et `REGULATEUR` placés dans la revendication `roles`, audience `medhead-api` ajoutée au jeton d'accès. |
| Base d'identité | PostgreSQL 17 | Stockage propre à Keycloak, séparé de la base de réservation. |
| Consommateur de démonstration | Python 3.13, redis-py | Tient le rôle d'un consommateur métier minimal : lit le groupe `reservation-consumers` en TLS, journalise chaque événement puis l'acquitte, ce qui permet à la rétention `ACKED` de borner le flux. Recrée son groupe si le flux est supprimé ([`consumer.py`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker/event-consumer/consumer.py)). |
| Serveur d'itinéraire | OSRM (`osrm-routed`, *Contraction Hierarchies*) | Calcule, pour la route `by-road`, la durée et la distance routières de l'urgence vers chaque hôpital candidat. Auto-hébergé : la position de l'urgence ne sort pas de l'infrastructure. Ajouté par `docker-compose.osrm.yaml`, avec un graphe préparé une fois à partir d'OpenStreetMap ([ADR 0007](../adr/0007-trajet-routier-osrm.md)). |
| Consommateurs | (à construire) | Liraient le flux avec un groupe de consommateurs et dédoublonneraient par `eventId` (livraison au moins une fois). |

## Points d'attention

- **Chiffrement en transit** : PostgreSQL et Redis n'acceptent que des connexions TLS, et
  l'API vérifie le certificat et le nom d'hôte (`sslmode=verify-full`). Le trafic HTTP
  entre le front et l'API, et vers Keycloak, reste en clair sur le réseau Docker interne :
  c'est un compromis assumé de la PoC.
- **Publieur réveillé en mémoire** : le publieur de l'outbox tourne dans l'API. Il est
  réveillé après chaque réservation validée par la même instance et lit l'outbox au plus
  toutes les secondes sinon. Il n'utilise plus de connexion `LISTEN` ni de `NOTIFY`, qui
  faisait passer les commits des réservations un par un
  ([ADR 0003, Évolutions](../adr/0003-outbox-transactionnelle-redis-streams.md#évolutions)).
- **OSRM optionnel** : sans OSRM, la route `by-road` répond `503` et la route PostGIS
  reste disponible. L'API n'appelle OSRM qu'en dehors de sa transaction de réservation
  ([ADR 0007](../adr/0007-trajet-routier-osrm.md)). L'appel passe en HTTP sur le réseau
  Docker interne, comme les autres échanges entre conteneurs applicatifs.
- **Redis partagé** : le flux d'événements et les sessions du front partagent la même
  instance Redis, dans deux bases logiques, avec un seul compte
  ([#3](https://github.com/TheFatAndFurious/MedHead/issues/3)). Un déploiement de
  production les séparerait.
- **Service sans état** : l'API ne garde aucune session (`SessionCreationPolicy.STATELESS`)
  et le front stocke ses sessions dans Redis. Les deux peuvent donc être répliqués.

Le déroulé d'une réservation est détaillé dans le
[diagramme de séquence](sequence-reservation.md), et l'hébergement dans le
[diagramme de déploiement](deploiement.md).
