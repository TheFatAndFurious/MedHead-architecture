# Diagramme de déploiement

Ce document décrit où s'exécute MedHead : l'environnement Docker Compose local, puis la
chaîne d'intégration continue sur GitHub Actions et la publication des artefacts.

> Établi à partir du commit
> [`b31cfc3`](https://github.com/TheFatAndFurious/MedHead/tree/b31cfc3) de `master`, puis mis à jour
> au commit [`412d1ab`](https://github.com/TheFatAndFurious/MedHead/tree/412d1ab) : serveur OSRM,
> jobs `e2e`, `publish` et `release`, cache Maven de la CI.
> Sources : [`docker-compose.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.yaml),
> [`docker-compose.dev.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.dev.yaml),
> [`docker-compose.osrm.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.osrm.yaml),
> [`docker-compose.ci.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.ci.yaml),
> [`docker-compose.test.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.test.yaml),
> [`docker-compose.performance.yaml`](https://github.com/TheFatAndFurious/MedHead/blob/master/docker-compose.performance.yaml),
> [`Dockerfile`](https://github.com/TheFatAndFurious/MedHead/blob/master/Dockerfile),
> [`frontend/Dockerfile`](https://github.com/TheFatAndFurious/MedHead/blob/master/frontend/Dockerfile)
> et [`.github/workflows/ci.yml`](https://github.com/TheFatAndFurious/MedHead/blob/master/.github/workflows/ci.yml).

## Environnement local : Docker Compose

`docker compose up --build` démarre la PoC complète sur un seul hôte. Les ports ne sont
publiés que sur `127.0.0.1` ; Redis et la base d'identité ne sont pas publiés du tout.

```mermaid
flowchart TB
    navigateur["👤 Navigateur de l'opérateur"]

    subgraph hote["Hôte Docker : poste du développeur"]
        direction TB
        subgraph reseau["Projet Compose medhead : réseau backend (bridge)"]
            direction TB
            frontend["<b>frontend</b><br/>image medhead-frontend:runtime<br/>Node 24, utilisateur node<br/>127.0.0.1:5173"]
            api["<b>api</b><br/>image construite par le Dockerfile racine<br/>JRE 21, utilisateur spring<br/>127.0.0.1:8080"]
            keycloak["<b>keycloak</b><br/>quay.io/keycloak/keycloak:26.8.2<br/>import du realm medhead<br/>127.0.0.1:8180"]
            database[("<b>database</b><br/>medhead-postgis:17<br/>TLS obligatoire<br/>127.0.0.1:5432")]
            redis[("<b>redis</b><br/>medhead-redis:8.2.10<br/>TLS, mot de passe, AOF<br/>non publié")]
            identitydb[("<b>identity-database</b><br/>postgres:17-alpine<br/>non publié")]
            consumer["<b>event-consumer</b><br/>medhead-event-consumer:local<br/>Python 3.13, utilisateur nobody<br/>non publié"]
            seed["<b>seed</b> (tâche unique)<br/>charge seed-demo.sql<br/>après l'API en bonne santé"]
            osrm["<b>osrm</b> (optionnel)<br/>osrm-backend épinglé par sha256<br/>graphe .local/osrm en lecture seule<br/>non publié"]
        end
        subgraph init["Tâches d'initialisation, sans réseau"]
            direction LR
            dbtls["<b>database-tls</b><br/>génère l'AC et le<br/>certificat PostgreSQL"]
            redistls["<b>redis-tls</b><br/>génère l'AC et le<br/>certificat Redis"]
        end
        volumes[("Volumes nommés<br/>postgis-data, redis-data, keycloak-data<br/>postgis-tls, postgis-ca, redis-tls, redis-ca")]
    end

    navigateur -- "HTTP :5173" --> frontend
    navigateur -- "HTTP :8180 (connexion OIDC)" --> keycloak
    frontend -- "HTTP api:8080" --> api
    frontend -- "HTTP keycloak:8080" --> keycloak
    frontend -- "rediss:// base 1" --> redis
    api -- "JDBC verify-full" --> database
    api -- "rediss:// base 0" --> redis
    api -- "JWKS" --> keycloak
    consumer -- "rediss:// base 0<br/>XREADGROUP, XACK" --> redis
    api -. "HTTP osrm:5000<br/>route by-road" .-> osrm
    keycloak --> identitydb
    seed -- "psql verify-full" --> database
    dbtls -. "certificats" .-> volumes
    redistls -. "certificats" .-> volumes
    volumes -. "montés en lecture seule" .-> database
    volumes -. "montés en lecture seule" .-> redis

    classDef appli fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef stockage fill:#2e6295,stroke:#1e4470,color:#ffffff
    classDef tache fill:#ffffff,stroke:#6b6b6b,color:#333333,stroke-dasharray:5 5
    class frontend,api,keycloak,consumer appli
    class database,redis,identitydb,volumes stockage
    class seed,dbtls,redistls,osrm tache
```

### Ordre de démarrage

1. `database-tls` et `redis-tls` génèrent une autorité de certification et un certificat
   serveur dans des volumes, puis s'arrêtent. Ils tournent avec `network_mode: none`.
2. `database`, `redis` et `identity-database` démarrent et exposent un contrôle de santé.
3. `keycloak` attend sa base, puis importe le realm `medhead`.
4. `api` attend PostgreSQL, Redis et Keycloak, applique les migrations Flyway, puis
   expose `/actuator/health/readiness`.
5. `seed` attend que l'API soit prête et charge le jeu de démonstration.
6. `frontend` attend Keycloak et Redis.
7. `event-consumer` attend que Redis soit prêt, crée le groupe `reservation-consumers`
   s'il n'existe pas, puis lit et acquitte les événements.

Le service `osrm` (en pointillés) n'est démarré que si l'on ajoute
`docker-compose.osrm.yaml` :
`docker compose -f docker-compose.yaml -f docker-compose.osrm.yaml up --build -d`. Il
lit un graphe routier préparé une fois sur le poste (`osrm-extract` puis
`osrm-contract` sur l'extrait OpenStreetMap du Grand Londres), et l'API reçoit son
adresse par `MEDHEAD_OSRM_URL` ([ADR 0007](../adr/0007-trajet-routier-osrm.md)).

### Variantes et profils

| Fichier ou profil | Usage |
| --- | --- |
| `docker-compose.osrm.yaml` | Superposé au fichier principal : ajoute le serveur d'itinéraire OSRM pour la route `by-road`. |
| `docker-compose.ci.yaml` | Superposé au fichier principal dans le job `e2e` : la construction de l'image de l'API part du dépôt Maven du runner, au lieu de tout retélécharger depuis Maven Central. |
| `docker-compose.dev.yaml` | Superposé au fichier principal : le front passe sur le serveur Vite (cible `dev`) avec `docker compose ... --watch`. |
| `docker-compose.test.yaml` | Projet `medhead-tests` : PostGIS et Redis en TLS seuls, sur les ports 55432 et 56379 par défaut, pour les tests d'intégration de l'API. Utilisé par la CI. |
| `docker-compose.performance.yaml` | Projet `medhead-performance` : pile isolée pour les tests de charge, API sur 58080 et Keycloak sur 58180. |
| Profil `maintenance` | `reset-seed` remet le jeu de démonstration à zéro, `clear-load` efface les données de charge. |
| Profil `performance` | `seed-load` charge le jeu de données des tests de charge. |
| Profil `tools` | `pgadmin` sur 127.0.0.1:5050. |

## Intégration et livraison continues : GitHub Actions

Le workflow `ci.yml` s'exécute sur chaque pull request vers `master`, sur chaque push sur
`master`, sur chaque tag `v*` et à la demande. Les trois jobs de vérification tournent sur
chaque déclenchement ; les deux jobs de livraison ne tournent jamais pour une pull
request. Ils ont été ajoutés par
[TheFatAndFurious/MedHead#21](https://github.com/TheFatAndFurious/MedHead/issues/21).

```mermaid
flowchart LR
    dev["👤 Développeur"]
    subgraph github["GitHub : dépôt TheFatAndFurious/MedHead"]
        direction LR
        pr["Pull request<br/>vers master"]
        master["Branche master"]
        tag["Tag vX.Y.Z<br/>sur master"]
        subgraph actions["GitHub Actions : workflow ci.yml"]
            direction TB
            fci["<b>frontend-ci</b><br/>Node 24<br/>npm ci, test, check, build<br/>docker build runtime et dev"]
            bci["<b>backend-ci</b><br/>Java 21 Temurin, cache Maven<br/>PostGIS et Redis TLS via Compose<br/>mvnw verify : unitaires, intégration,<br/>acceptation Cucumber<br/>contrôle des suites exécutées<br/>docker build medhead:ci"]
            e2e["<b>e2e</b><br/>pile de démonstration Compose<br/>Playwright, Chromium"]
            publish["<b>publish</b><br/>build-push des deux images<br/>labels OCI revision et version"]
            release["<b>release</b><br/>JAR à la version du tag<br/>notes générées"]
        end
        cache[("Cache Actions<br/>dépôt Maven<br/>et wrapper")]
        artefacts[("Artefacts du run, 7 jours<br/>backend-jar, backend-test-reports,<br/>cucumber-acceptance-report,<br/>playwright-report")]
        ghcr[("GHCR<br/>ghcr.io/thefatandfurious/medhead-api<br/>ghcr.io/thefatandfurious/medhead-frontend")]
        releases[("GitHub Release<br/>JAR et notes")]
    end

    dev -- "git push, gh pr create" --> pr
    pr -- "merge commit" --> master
    master -- "git tag -a, git push" --> tag
    pr --> fci
    pr --> bci
    master --> fci
    master --> bci
    tag --> fci
    tag --> bci
    bci <-- "enregistre, restaure" --> cache
    fci --> e2e
    bci --> e2e
    e2e -. "restaure" .-> cache
    bci --> artefacts
    e2e --> artefacts
    e2e -- "push sur master ou tag" --> publish
    publish -- "sha-xxxxxxx et master,<br/>ou X.Y.Z et latest" --> ghcr
    publish -- "tag uniquement" --> release
    release --> releases

    classDef job fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef stockage fill:#2e6295,stroke:#1e4470,color:#ffffff
    class fci,bci,e2e,publish,release job
    class cache,artefacts,ghcr,releases stockage
```

### Étapes du pipeline

- **frontend-ci** : installe les dépendances avec `npm ci`, lance les tests unitaires
  (`npm test`), la vérification des types (`npm run check`) et le build, puis construit les
  deux cibles Docker du front.
- **backend-ci** : démarre PostGIS et Redis en TLS avec `docker-compose.test.yaml`, lance
  `./mvnw clean verify` avec les tests d'intégration activés, vérifie que les cinq suites
  d'intégration et d'acceptation ont bien tourné sans test ignoré, construit l'image de
  l'API à partir du dépôt Maven du runner et dépose le JAR, les rapports de tests et le
  rapport Cucumber en artefacts. Le dépôt Maven est mis en cache ; la clé dépend du
  `pom.xml`, du wrapper et du `Dockerfile`, et un nouveau cache part du plus récent.
- **e2e** : après `frontend-ci` et `backend-ci`, démarre la pile de démonstration avec
  Docker Compose (avec `docker-compose.ci.yaml`), puis lance les parcours Playwright dans
  Chromium et dépose le rapport HTML. OSRM n'est pas démarré : la route `by-road` est
  couverte par les tests d'intégration, avec un faux serveur d'itinéraire.
- **publish** : après les trois jobs, sur un push sur `master` ou un tag `v*`, publie les
  images de l'API et du front sur GHCR, étiquetées `sha-<commit>` et `master`, ou
  `X.Y.Z` et `latest` sur un tag. Les labels OCI `revision` et `version` permettent de
  retrouver le commit d'origine. Seul ce job a la permission `packages: write`.
- **release** : sur un tag `vX.Y.Z`, construit le JAR à la version `X.Y.Z` et crée la
  GitHub Release, avec le JAR et des notes générées depuis les pull requests. Seul ce job
  a la permission `contents: write`.

### Cible de production (hors PoC)

La PoC ne s'exécute que sur un poste ou dans la CI. Un déploiement réel reprendrait les
mêmes images, publiées sur GHCR, sur un orchestrateur (Kubernetes, par exemple) avec
plusieurs réplicas de l'API et du front, PostgreSQL et Redis managés, et HTTPS de bout en
bout. Ce passage est discuté dans le [rapport](../reporting/rapport-poc.md).
