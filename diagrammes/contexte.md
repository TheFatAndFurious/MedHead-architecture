# Diagramme de contexte (C4 niveau 1)

Ce diagramme situe MedHead parmi ses utilisateurs et les systèmes avec lesquels il échange.

> Établi à partir du commit
> [`b31cfc3`](https://github.com/TheFatAndFurious/MedHead/tree/b31cfc3) de `master`, vérifié au commit
> [`412d1ab`](https://github.com/TheFatAndFurious/MedHead/tree/412d1ab).
> Sources : [`SecurityConfiguration.java`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/java/com/example/medhead/security/SecurityConfiguration.java),
> [`medhead-realm.json`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker/keycloak/medhead-realm.json),
> [`RedisStreamPublisher.java`](https://github.com/TheFatAndFurious/MedHead/blob/master/src/main/java/com/example/medhead/outbox/RedisStreamPublisher.java),
> [`seed-demo.sql`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker/seed/seed-demo.sql).

```mermaid
flowchart LR
    regulateur["👤 Régulateur<br/><i>Opérateur du centre d'appels d'urgence</i><br/>rôle REGULATEUR"]
    lecteur["👤 Lecteur<br/><i>Consulte les hôpitaux et les spécialités</i><br/>rôle LECTEUR"]

    medhead["<b>MedHead</b><br/>Système de réservation de lits d'urgence<br/><i>Trouve l'hôpital disponible le plus proche<br/>ayant la spécialité demandée et y réserve un lit</i>"]

    idp["<b>Fournisseur d'identité</b><br/>Keycloak, protocole OpenID Connect<br/><i>Authentifie les opérateurs et porte leurs rôles</i>"]
    hopitaux["<b>Référentiel hospitalier</b><br/><i>Hôpitaux, spécialités, lits disponibles</i><br/>Simulé dans la PoC par un jeu de données"]
    osm["<b>Données cartographiques</b><br/>OpenStreetMap (Geofabrik)<br/><i>Réseau routier du Grand Londres,<br/>chargé une fois dans le serveur OSRM</i>"]
    consommateurs["<b>Systèmes consommateurs</b><br/><i>Hôpital receveur, tableau de bord,<br/>notification des équipes</i><br/>Non construits dans la PoC"]

    regulateur -- "Demande un lit pour une urgence<br/>(lieu, spécialité)" --> medhead
    lecteur -- "Consulte la carte des hôpitaux" --> medhead
    regulateur -- "S'authentifie" --> idp
    lecteur -- "S'authentifie" --> idp
    medhead -- "Délègue l'authentification,<br/>vérifie les jetons" --> idp
    hopitaux -. "Alimente les hôpitaux,<br/>spécialités et lits" .-> medhead
    osm -. "Fournit le graphe routier<br/>(préparation hors ligne)" .-> medhead
    medhead -. "Publie l'événement BedReserved<br/>(Redis Streams)" .-> consommateurs

    classDef personne fill:#08427b,stroke:#052e56,color:#ffffff
    classDef systeme fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef externe fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef futur fill:#ffffff,stroke:#6b6b6b,color:#333333,stroke-dasharray:5 5
    class regulateur,lecteur personne
    class medhead systeme
    class idp,hopitaux,osm externe
    class consommateurs futur
```

## Lecture

- **Régulateur** : seul rôle autorisé à réserver un lit, à vol d'oiseau
  (`POST /api/v1/hospitals/reservations`) ou au temps de trajet routier
  (`POST /api/v1/hospitals/reservations/by-road`). Il peut aussi consulter les hôpitaux.
- **Lecteur** : consulte la liste des hôpitaux et des spécialités, sans réserver.
- **Fournisseur d'identité** : Keycloak est déployé avec la PoC (realm `medhead`), mais il
  joue le rôle d'un fournisseur d'identité externe. En production, il pourrait être remplacé
  par l'annuaire du consortium sans modifier l'API, qui ne vérifie que des jetons JWT.
- **Référentiel hospitalier** : la PoC ne se connecte à aucun système hospitalier réel. Les
  hôpitaux, leurs spécialités et leurs lits disponibles viennent d'un jeu de données de
  démonstration chargé au démarrage (`seed-demo.sql`). Les spécialités suivent la
  nomenclature du NHS, chargée par une migration Flyway.
- **Données cartographiques** : le graphe routier vient d'un extrait OpenStreetMap,
  téléchargé et préparé une fois, puis chargé dans un serveur OSRM hébergé avec MedHead.
  À l'exécution, MedHead n'appelle aucun service cartographique tiers pour calculer un
  trajet ([ADR 0007](../adr/0007-trajet-routier-osrm.md)).
- **Systèmes consommateurs** (pointillés) : chaque réservation publie un événement
  `BedReserved` dans un flux Redis, avec un groupe de consommateurs déjà créé
  (`reservation-consumers`). Aucun consommateur métier n'est construit dans la PoC.

Le niveau suivant est décrit dans le [diagramme de conteneurs](conteneurs.md).
